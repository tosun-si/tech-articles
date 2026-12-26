---
title: "What changed, what failed, who has access: asking a whole Google Cloud organization from Antigravity"
published: false
description: Orbee, a read-only MCP server, answers incident, access and BigQuery cost questions across a whole Google Cloud organization. Shown in the Antigravity App and CLI, on a real 87-project organization.
tags: googlecloud, mcp, ai, devops
cover_image: https://raw.githubusercontent.com/tosun-si/orbee/main/website/public/og.png
canonical_url: MEDIUM_URL
---

> *This article was originally published on [Medium](MEDIUM_URL).*

A Cloud Run service returns 502s on a Sunday morning. The first question is always the same: *what changed?*

In a real organization, that question doesn't stay in one project. The service runs on a Shared VPC whose firewall rules live in a host project. Its IAM is inherited from four folders and the organization. The deploy came from a CI pipeline in yet another project. The Console answers one project at a time, and an AI agent that only has `gcloud` will happily run thirty commands and still miss the host project.

I built [Orbee](https://github.com/tosun-si/orbee) for that question: a read-only CLI and MCP server that answers *what changed, what failed, who has access, what happened to this service* across a whole Google Cloud organization, with evidence links, and says what it could not see. This article shows it in **Google Antigravity**: the Antigravity App for the investigation, the Antigravity CLI for the terminal.

Everything below ran this week on a real organization of 87 projects, not a staged demo. Project names and people are masked; the numbers, timings and messages are real.

## What Orbee is

- **A CLI** (`orbee incident`, `orbee changes`, `orbee failures`, `orbee access`, `orbee can`, `orbee bigquery-costs`, `orbee coverage`), installed from PyPI.
- **An MCP server** exposing the same operations as tools: `investigate_incident`, `list_changes`, `list_failures`, `list_access`, `check_access`, `bigquery_costs`, `coverage`, `morning_brief`, `doctor`.
- **An Agent Skill** that teaches the agent how to use them: narrow before widening, read every episode of an incident, never turn a correlation into a cause.

Three design rules matter more than the feature list:

1. **Read-only, always.** Every permission Orbee needs is a read, and the list is short enough for a security team to review: `logging.logEntries.list`, `monitoring.timeSeries.list`, three Cloud Asset permissions, `compute.projects.get`, `bigquery.jobs.listAll` and two `resourcemanager.*.get`.
2. **Read at the source.** Audit logs, workload logs and metrics are read where Google keeps them: Cloud Logging (400 days of Admin Activity), Cloud Monitoring, Cloud Asset Inventory. No pipeline to build before the first answer.
3. **An answer contract.** Every answer states its source, its scope, its time window and when it was collected. A project Orbee cannot read is reported as unknown, never as healthy. A change near a failure is a *lead*, with its evidence link and the rule that ranked it.

## Setup in Antigravity

One install covers the Antigravity CLI and the Antigravity App, which share plugins:

```bash
agy plugin install https://github.com/tosun-si/orbee
```

The plugin bundles the MCP server (started with `uvx orbee mcp`) and the skill. It installs disabled until two values are set: `ORBEE_PROJECT`, the project that Orbee's API calls are billed to, and `ORBEE_PARENT`, the organization or folder to cover. In `agy`, open `/plugin`, select `orbee` and press Space; in the App, it's under Customizations > Installed.

Then check what you can actually read, before asking anything:

```bash
gcloud auth application-default login
uvx orbee doctor
```

```
Check         Resource                     Needed by                         Status
parent        organizations/123456789012   access, bigquery-costs, brief,    ok
                                           can, changes, coverage,
                                           failures, incident
host_project  projects/acme-platform       bigquery-costs, changes,          ok
                                           coverage
Every source Orbee is configured to read is readable.
```

When a check is missing, `doctor` prints the exact `gcloud` commands that grant it: a custom *Orbee Reader* role with only the permissions above, or the equivalent predefined roles. A [Terraform module](https://tosun-si.github.io/orbee/start/permissions/) does the same in IaC.

## The incident, in the Antigravity App

The question, as I typed it:

> portal-bff in acme-portal-dev returned 502s yesterday morning. What happened?

<!-- CAPTURE 1: the Antigravity App conversation, the prompt and the investigate_incident tool call -->
![The question in the Antigravity App, and the investigate_incident call](TODO-capture-1.png)

The agent loads the skill and makes one call, `investigate_incident`, with the project and the workload. That single call reads:

- the failures of the service over 7 days, from Cloud Logging, split into **episodes** (failures more than 30 minutes apart are separate incidents);
- the Admin Activity changes before the latest episode, in the project, **in its Shared VPC host** (`acme-net-dev`, found with `projects.getXpnHost`), in its four parent folders and in the organization;
- the Cloud Run metrics around the start, from Cloud Monitoring;
- who can invoke the service, from Cloud Asset Inventory.

## The incident page, in the conversation

The Antigravity App renders MCP Apps, so the answer doesn't stop at text: Orbee's incident page shows up in the conversation, under the agent's reply.

<!-- CAPTURE 2: the whole incident page rendered in the App, names masked -->
![The Orbee incident page, rendered in the Antigravity App](TODO-capture-2.png)

At the top, the timeline of the service, one step per minute from Cloud Monitoring, in three stacked panels on the same time axis:

- requests per step, with the 5xx in red;
- the p95 latency;
- the number of instances.

On top of the panels, a shaded band marks the episode, a vertical line marks when the 5xx started according to the metrics, and each lead is a labelled marker at the time of its change.

<!-- CAPTURE 3: zoom on the chart, the deploy marker 23 min before the band, the latency curve -->
![The timeline: requests, 5xx, p95 latency and instances, with the deploy marker](TODO-capture-3.png)

On this incident, the chart shows what the table below can't: the deploy marker at 10:06, a p95 latency flat around 60 to 90 ms with a few spikes to half a second, then at 10:30 the p95 jumping to 20, then 25 seconds, the three 5xx, and everything back to normal at 10:32. Hovering a bar or a point gives its exact values.

My reading, and it is only that: a two-minute stall half an hour after a deploy, on a service that then recovers on its own, looks more like a slow dependency than a broken revision. The chart doesn't prove it either, which is exactly why the lead stays "possible".

Under the chart:

- a before/after table (requests per minute, 5xx, p95, instances), split at the first failure;
- the leads, ranked, each with its strength, its rule, who made the change and a link to the audit log entry;
- the failures, with a link to each log entry;
- who can invoke the service;
- the other episodes of the week with their top lead;
- what was not checked.

The links open the Cloud Console through the App, and a button switches the page to full screen.

How it works is worth knowing if you build MCP servers. `investigate_incident` declares a `ui://orbee/incident.html` view. The tool renders the page (the same one as `orbee incident -o html`) and puts it in the `_meta` of its result. The host gives `_meta` to the view and keeps it out of the model's context: the agent reasons on the structured answer, a few kilobytes of JSON, and never pays tokens for SVG. A client without MCP Apps, like the Antigravity CLI, gets the same answer without the page.

Here is what it found, summarized:

| | |
| --- | --- |
| Latest episode | 2026-12-20 10:29:37 UTC, `HTTP 502 GET /presentation` |
| Episodes in 7 days | 34 |
| Top lead | **possible**: `Services.ReplaceService` on `portal-bff`, 23 min before the first failure, by a developer, with its audit log link |
| Other changes | 12 unlikely, 0 strong |
| Metrics before → after | p95 latency 556 ms → 25,219 ms, instances 1 → 2, 5xx 0 → 3 |
| Access | `roles/run.invoker` for one service account, no risky binding |
| Read in | the project, its Shared VPC host, 4 folders, the organization |

Two things in that answer are what I wanted from the tool, more than the lead itself.

**The lead is "possible", not "strong", and the answer says why.** A deploy of the failing service is strong when it lands at most 15 minutes before the first failure. This one landed 23 minutes before, so it's a lead to check, not a verdict. The agent, guided by the skill, reports it that way: a new revision deployed 23 minutes earlier, the first thing to check, not a proven cause. A p95 latency jumping from half a second to 25 seconds points the same way: a 502 from Cloud Run is often an upstream timeout.

**It says what it did not check.** Every incident answer ends with a `not_checked` list. Here: changes in projects that share a secret or a database with this one but weren't named, and metrics other than Cloud Run's (CPU, memory). When nothing explains a failure, that list is where to look next.

The 34 episodes are the other half of the story. One call analyzes the 15 most recent, each with its own top lead; asking about an older one is a follow-up question with `at`. A service that fails every night at the same time is a different problem from a service that broke after a deploy, and the agent sees both.

## Logs lie by omission

Another service in the same organization, asked as a follow-up: *"Which services failed the most this week?"*

<!-- CAPTURE 4: the list_failures answer in the App -->
![list_failures in the Antigravity App](TODO-capture-4.png)

The agent calls `list_failures` over the 87 projects. The top entry is a registry backend:

- **432** error log entries, `HTTP 500 GET /actuator/health`: *"The request failed because the instance could not start successfully."*
- **58,298** HTTP 500 and **2,185** HTTP 503 in Cloud Monitoring, over the same week.

Same service, same week, two orders of magnitude apart. Cloud Run doesn't log every failed request, and Orbee caps what it reads per project. So Orbee counts 5xx from Cloud Monitoring, which is exact, and marks the answer as incomplete: three projects were truncated in the logs, and the answer says so, with `complete: false`. An agent working only from logs would have reported a few hundred errors on a service that failed sixty thousand health checks.

## Who has access, and who can reach this?

Two questions, two different tools.

*"Is anything in the organization public, or granted to someone outside our domain?"* calls `list_access` with the risky filter: every IAM binding of the organization in one Cloud Asset search, a few seconds, flagged as `public` (`allUsers`, `allAuthenticatedUsers`), `basic_role` (owner or editor granted to a person) or `external`.

I'm not showing that output: a real organization's public resources and external members don't belong in an article or on a conference slide. Yours don't either. Read it before it reaches a screen.

*"Can this service account read that bucket?"* is a different question: a binding can come from a group, a folder or the organization. `check_access` (`orbee can` on the CLI) asks Policy Analyzer, which resolves groups and inheritance:

```bash
orbee can serviceAccount:ci@acme-platform.iam.gserviceaccount.com \
  //storage.googleapis.com/projects/_/buckets/acme-releases -P storage.objects.get
```

It answers with the bindings that grant the access, and where each one is set. One caveat, stated in the answer: without Security Command Center Premium, Policy Analyzer allows 20 queries per organization per day.

## What BigQuery costs, and who

*"What did BigQuery cost us this month, and who ran the most expensive queries?"*

<!-- CAPTURE 5: the bigquery_costs answer in the App -->
![bigquery_costs in the Antigravity App](TODO-capture-5.png)

`bigquery_costs` reads `INFORMATION_SCHEMA.JOBS_BY_ORGANIZATION`, which holds 180 days of query jobs for every project, with no export to set up. It's a regional view, so Orbee first lists where the organization has datasets (Cloud Asset Inventory), adds the US and EU multi-regions, and runs one small query per region. Simplified:

```sql
SELECT project_id, user_email, COUNT(*) AS jobs,
       SUM(total_bytes_billed) AS bytes_billed, SUM(total_slot_ms) AS slot_ms
FROM `region-eu`.INFORMATION_SCHEMA.JOBS_BY_ORGANIZATION
WHERE creation_time >= @since
  AND job_type = 'QUERY'
  AND IFNULL(statement_type, '') != 'SCRIPT'   -- a script's job already sums its children
GROUP BY project_id, user_email
```

On this organization, over 30 days: 3 regions read, 2,602 query jobs, 15.5 GiB billed, about **$0.09** at the on-demand list price, 76 slot-hours, 99% of it from one sandbox project. A small bill, which is the honest result for this organization; on a large one, the same answer names the projects, the people and the ten costliest jobs, each with a link to open it in the console.

The answer is precise about what that dollar figure is: bytes billed × $6.25/TiB, before the free tier, discounts and regional prices; jobs on a reservation pay in slots, so the slot time is shown next to the bytes. And it says what is not counted: storage, streaming inserts, BI Engine, reservation commitments. The query text is never selected: whoever is allowed to read it opens the job from its link.

Two permissions make it work: `bigquery.jobs.listAll` on the organization (`roles/bigquery.resourceViewer`) and `bigquery.jobs.create` on `ORBEE_PROJECT`, where the query runs.

## The same plugin in the terminal

The Antigravity CLI shares the plugin: nothing else to install.

```bash
agy
> Anything I should worry about this morning in our Google Cloud organization?
```

<!-- CAPTURE 6: agy session, the morning_brief call and the answer -->
![The same question in the Antigravity CLI](TODO-capture-6.png)

The CLI doesn't render MCP Apps, so it gets the plain answer: `morning_brief` summarizes the last 24 hours: what failed, what changed, and which changes are sensitive (IAM policies, service account keys, custom roles, organization policies, firewall rules), with the same source, window and collection time as in the App.

And when there's no agent at all, in a script, a cron job or CI, the `orbee` CLI gives the same answers with exit codes: `0` for a complete answer, `3` when it is partial (a region, a project or a log page couldn't be read). That's the answer contract, made scriptable:

```bash
orbee failures --since 24h --service cloud_run --kind request -o json > failures.json
orbee bigquery-costs --since 30d --top 10
```

## Why an MCP server, and not just `gcloud`

An agent with `gcloud` can answer all of this, eventually. In practice, on a multi-project question, it pages through logs one project at a time, forgets the Shared VPC host, reads a truncated log as the whole truth, and calls the deploy just before a failure "the root cause".

Orbee moves that knowledge out of the prompt and into code that can be tested: which projects to read for an incident, how to split failures into episodes, which change is a strong lead and which is merely nearby, when an answer is incomplete. The agent asks better questions; Orbee makes sure the answers carry their limits.

It's also client-neutral. The same server and skill run in Claude Code, Claude Desktop, VS Code with GitHub Copilot, Goose or any MCP client; I used Antigravity here because the App renders the incident page in the conversation, which is the most readable way to show an investigation.

## The short version

- `agy plugin install https://github.com/tosun-si/orbee`, set `ORBEE_PROJECT` and `ORBEE_PARENT`, run `orbee doctor`.
- One question about a service reads its project, its Shared VPC host, its folders and its organization, and returns episodes, ranked leads, metrics and access.
- Leads are hypotheses with a stated rule; unreadable sources are errors, never a healthy result.
- Failures are counted from Cloud Monitoring where the logs are cut.
- BigQuery costs come from `JOBS_BY_ORGANIZATION`, with no setup.
- Read-only: every permission is a read, and `orbee doctor` lists them.

Orbee is open source (Apache 2.0): [github.com/tosun-si/orbee](https://github.com/tosun-si/orbee), documentation at [tosun-si.github.io/orbee](https://tosun-si.github.io/orbee/). Issues and feedback from platform teams are welcome, especially the questions it can't answer yet.

---

If you enjoyed this article, follow me for more content on AI agents, Google Cloud, platform engineering and DevOps:

- [dev.to](https://dev.to/mazlum_tosun)
- [Medium](https://medium.com/@mazlum.tosun)
- [YouTube](https://bit.ly/gcp-learning-mazlum-gb)
- [X](https://x.com/MazlumTosun3)
- [LinkedIn](https://www.linkedin.com/in/mazlum-tosun-900b1812)
