---
title: "Investigating a Cloud Run incident across a whole Google Cloud organization, from Antigravity"
published: false
description: A real Cloud Run incident, investigated from the Antigravity App with Orbee, a read-only MCP server that reads the project, its Shared VPC host, its folders and its organization in one call.
tags: googlecloud, mcp, sre, devops
cover_image: https://raw.githubusercontent.com/tosun-si/orbee/main/website/public/og.png
canonical_url: MEDIUM_URL
---

> *This article was originally published on [Medium](MEDIUM_URL).*

Last Sunday at 10:29 UTC, a Cloud Run service in our organization returned 502s and 504s. Three requests, then nothing. Small, but the question it raises is the one every platform team gets: what changed?

In a single project, the Console answers that. In an organization, the answer is spread out. This service runs on a Shared VPC, so a firewall rule changed in the host project can break it without leaving a trace in its own audit logs. Its IAM comes from four folders and the organization. The deploy came from a CI service account. Ask an agent that only has `gcloud`, and it will read the logs of the service's project, find a deploy, and call it the cause.

I built [Orbee](https://github.com/tosun-si/orbee) to answer this kind of question across an organization: a read-only CLI and MCP server, with an Agent Skill that tells the agent how to use it. Here is that Sunday's incident, investigated from Google Antigravity, on our real organization of 87 projects. Project, service and account names are masked; everything else is what Orbee returned.

## Setup

The Antigravity CLI and the Antigravity App share plugins, so one install covers both:

```bash
agy plugin install https://github.com/tosun-si/orbee
```

The plugin contains the MCP server (run with `uvx orbee mcp`) and the skill. It stays disabled until two values are set: `ORBEE_PROJECT`, the project Orbee's API calls are billed to, and `ORBEE_PARENT`, the organization or folder to read. In `agy`, it's `/plugin`, then Space on `orbee`; in the App, Customizations > Installed.

Before asking anything, check what your credentials can read:

```bash
gcloud auth application-default login
uvx orbee doctor
```

```
Check         Resource                     Status
parent        organizations/123456789012   ok
host_project  projects/acme-platform       ok
Every source Orbee is configured to read is readable.
```

Every permission Orbee uses is a read: `logging.logEntries.list`, `monitoring.timeSeries.list`, three Cloud Asset permissions, `compute.projects.get`, `bigquery.jobs.listAll` and two `resourcemanager.*.get`. When one is missing, `doctor` prints the `gcloud` command that grants it. There's also a [Terraform module](https://tosun-si.github.io/orbee/start/permissions/) for a custom *Orbee Reader* role.

## The question

In the Antigravity App:

> portal-bff in acme-portal-dev returned 502s on Sunday morning. What happened?

<!-- CAPTURE 1: the prompt and the investigate_incident tool call in the App -->
![The question and the investigate_incident call in the Antigravity App](TODO-capture-1.png)

The agent makes one call, `investigate_incident`, with the project and the service. Orbee then reads:

- the failures of the service over the last 7 days, from Cloud Logging, split into episodes: failures more than 30 minutes apart are separate incidents;
- the Admin Activity audit logs before the latest episode, in the project, in its Shared VPC host (`acme-net-dev`, found with `projects.getXpnHost`), in its four parent folders and in the organization;
- the Cloud Run metrics around the start, from Cloud Monitoring;
- who can invoke the service, from Cloud Asset Inventory.

## The incident page

The Antigravity App supports MCP Apps, so the answer comes with Orbee's incident page, rendered in the conversation under the agent's reply.

<!-- CAPTURE 2: the incident page in the App, names masked -->
![The incident page in the Antigravity App](TODO-capture-2.png)

The chart at the top has three panels on the same time axis, one point per minute from Cloud Monitoring: requests with the 5xx in red, the p95 latency, and the number of instances. Vertical lines mark when the 5xx started according to the metrics, and each change Orbee found, labelled.

<!-- CAPTURE 3: the timeline chart, from assets/incident-masked.html -->
![Requests, 5xx, p95 latency and instances of portal-bff, with the deploy marker](TODO-capture-3.png)

On this incident, the chart shows:

- a deploy (`ReplaceService`) at 10:06;
- a p95 latency between 50 and 90 ms, with a few short spikes to about half a second;
- at 10:30, the p95 jumping to 20 seconds, then 25 seconds the next minute, with the three 5xx;
- back to normal at 10:32, still on one instance: the service only scaled to two at 11:08, during a burst of requests forty minutes later.

Hovering a bar or a point gives its values. Under the chart, the page lists the leads with a link to each audit log entry, the failures with a link to each log entry, who can invoke the service, the other episodes of the week, and what Orbee did not check.

Under the hood, `investigate_incident` declares a `ui://orbee/incident.html` view. The tool renders the page, the same one as `orbee incident -o html`, and returns it in the `_meta` of its result. The host passes `_meta` to the view and keeps it out of the model's context, so the agent works on a few kilobytes of JSON and never reads the SVG. A client without MCP Apps, like the Antigravity CLI, gets the same answer without the page.

## The answer

| | |
| --- | --- |
| Latest episode | 2026-12-20 10:29:37 UTC: `HTTP 502 GET /presentation` (2 entries), `HTTP 504 GET /favorites` (1) |
| Episodes in 7 days | 34 |
| Top lead | possible: `Services.ReplaceService` on `portal-bff`, 23 min before the first failure, by the CI service account |
| Other changes read | 12, ranked unlikely; none strong |
| p95 latency | 556 ms at most before, 25,219 ms after |
| Who can invoke it | one service account, the one of the front end (`roles/run.invoker`) |
| Read in | the project, its Shared VPC host, 4 folders, the organization |

The lead is "possible", and the page shows the rule behind it. A change to the failing service is a strong lead when it lands at most 15 minutes before the first failure. This deploy landed 23 minutes before, so it's the first thing to check, nothing more. The agent reported it the same way, because the skill tells it to keep leads as hypotheses.

My own reading of the chart: a two-minute stall half an hour after a deploy, on a service that recovers by itself on one instance, looks more like a slow dependency than a broken revision. The 504 on a second route points the same way. That's a hypothesis too, and the next step is the logs of what `portal-bff` calls.

The answer ends with what Orbee did not check: changes in projects that share a secret or a database with this one but weren't named, and metrics other than Cloud Run's, like CPU and memory. When no lead explains a failure, that list is where I look next.

The 34 episodes matter as much as the latest one. Orbee analyzes the 15 most recent, each with its own top lead, and an older one is a follow-up question with its time. A service failing every night at the same hour is a different problem from a service broken by a deploy.

## When the logs are cut

The follow-up question was: which services failed the most this week?

<!-- CAPTURE 4: the list_failures answer in the App -->
![The list_failures answer in the Antigravity App](TODO-capture-4.png)

The agent calls `list_failures` over the 87 projects. At the top, a registry backend in another project:

| Source | Count over 7 days |
| --- | ---: |
| Error log entries, `HTTP 500 GET /actuator/health` | 432 |
| HTTP 500 in Cloud Monitoring | 58,298 |
| HTTP 503 in Cloud Monitoring | 2,185 |

The log message says why: *"The request failed because the instance could not start successfully."* The service failed its health check sixty thousand times, and the logs held a few hundred entries. Cloud Run doesn't log every failed request, and Orbee caps what it reads per project, so it counts 5xx from Cloud Monitoring, and it marks the answer incomplete: three projects were truncated, and the answer says which.

An agent reading only the logs would have reported 432 errors.

## Same plugin, in the terminal

The Antigravity CLI uses the plugin installed above:

```bash
agy
> Anything I should worry about this morning in our Google Cloud organization?
```

<!-- CAPTURE 5: agy, the morning_brief call and its answer -->
![The same plugin in the Antigravity CLI](TODO-capture-5.png)

The agent calls `morning_brief`: what failed and what changed in the last 24 hours, and which changes are sensitive, like IAM policies, service account keys or firewall rules. The CLI doesn't render MCP Apps, so there's no page, but the answer carries the same source, window and collection time.

Without an agent, in a script or a CI job, the `orbee` CLI gives the same answers, with an exit code of `3` when one is incomplete:

```bash
orbee incident -p acme-portal-dev --workload portal-bff --since 7d
orbee failures --since 24h --service cloud_run --kind request -o json
```

Orbee also answers who has access (`orbee access`, `orbee can` with Policy Analyzer) and what BigQuery costs across the organization (`orbee bigquery-costs`, from `INFORMATION_SCHEMA.JOBS_BY_ORGANIZATION`). That last one gets its own article.

## Why not let the agent use gcloud

It can, and it will get part of the way. On a question across projects, it reads one project at a time, skips the Shared VPC host, trusts a truncated log, and names the closest deploy as the cause.

With Orbee, these decisions are code, with tests: which projects an incident reads, how failures split into episodes, which change is a strong lead and which is only nearby, when an answer is incomplete. The skill tells the agent which tool to call and how to report what comes back.

None of this depends on Antigravity. The same server and skill run in Claude Code, Claude Desktop, VS Code with GitHub Copilot, Goose or any MCP client. I used the Antigravity App here for the incident page in the conversation.

## The short version

- Install: `agy plugin install https://github.com/tosun-si/orbee`, set `ORBEE_PROJECT` and `ORBEE_PARENT`, run `orbee doctor`.
- One question about a service reads its project, its Shared VPC host, its folders and its organization.
- Leads come with the rule that ranked them, and stay hypotheses.
- 5xx are counted from Cloud Monitoring, where the logs are cut, and an incomplete answer says so.
- In the Antigravity App, the incident page and its chart show up in the conversation, outside the model's context.
- Every permission is a read.

Orbee is open source under Apache 2.0: [github.com/tosun-si/orbee](https://github.com/tosun-si/orbee), with the documentation at [tosun-si.github.io/orbee](https://tosun-si.github.io/orbee/). I'd like to hear which questions about your organization it can't answer yet.

---

If you enjoyed this article, follow me for more content on AI agents, Google Cloud, platform engineering and DevOps:

- [dev.to](https://dev.to/mazlum_tosun)
- [Medium](https://medium.com/@mazlum.tosun)
- [YouTube](https://bit.ly/gcp-learning-mazlum-gb)
- [X](https://x.com/MazlumTosun3)
- [LinkedIn](https://www.linkedin.com/in/mazlum-tosun-900b1812)
