---
title: "Claude Code on BigQuery in a Docker Sandbox, without your credentials"
published: false
description: "Run Claude Code in a Docker Sandbox and let it work on BigQuery and Cloud Storage as a dedicated service account, with no real token in the microVM."
tags: ai, docker, googlecloud, security
cover_image: https://raw.githubusercontent.com/tosun-si/tech-articles/main/claude-code-sandbox-bigquery-gcp/images/architecture.png
canonical_url: https://medium.com/@mazlum.tosun/<medium-slug>
---

> *This article was originally published on [Medium](https://medium.com/@mazlum.tosun/<medium-slug>).*

*Docker Sandbox Kits, a dedicated service account and Credential Access Boundaries: the agent works on BigQuery and Cloud Storage, and a `bq rm` is refused by IAM.*

When I let a coding agent work on a data project, it runs with my Application Default Credentials. On my laptop, those credentials are owner or editor on several Google Cloud projects. So when the agent decides that a table is "obsolete" and runs `bq rm`, nothing stops it. The permission prompt is the only safety net, and by the end of the day it's easy to click yes without reading.

Docker Sandboxes fix half of the problem: the agent runs in a microVM, with its own filesystem and network policy. The other half is the cloud. Copy your ADC file into the sandbox and the agent has your identity again, refresh token included.

So I built two Sandbox Kits and a small host-side helper. The agent works on BigQuery and Cloud Storage as a dedicated service account, with tokens minted on my laptop, and no real Google Cloud token ever enters the microVM. Here is the test I wanted to pass:

```text
$ bq rm -f -t <dataset>_ro.t
Permission bigquery.tables.delete denied on table <project>:<dataset>_ro.t
```

It does. Here is how, and where it broke on the way.

> Disclosure: I am the author of gcp-sandbox-kits, the open-source project this article uses. I am also a Docker Captain and a Google Developer Expert.

![Architecture](https://raw.githubusercontent.com/tosun-si/tech-articles/main/claude-code-sandbox-bigquery-gcp/images/architecture.png)

*In the sandbox, the agent and the Google clients only see a sentinel. On the host, the sbx proxy swaps it for a token that `gsk` mints by impersonating the agent's service account; sbx runs `gsk` and refreshes the tokens. In Google Cloud, IAM decides for BigQuery, and Credential Access Boundaries narrow Cloud Storage to a prefix.*

## 1. Why not just mount the ADC file?

It's the first thing everybody tries, and it works. That's the problem.

- **The identity is yours.** Whatever you can do, the agent can do, on every project you can reach.
- **The credential is long-lived.** The ADC file holds a refresh token. Anything running in the sandbox can read it, and it doesn't expire in an hour.
- **The sandbox is not the boundary any more.** The microVM isolates the filesystem and the network, but a token in its memory is a token that can leave.

What I wanted is the opposite: an identity made for the agent (a service account with the roles of the task, nothing else), short-lived tokens, and none of them readable from inside the sandbox.

## 2. How Docker Sandboxes handle credentials

Docker Sandboxes (`sbx`, v0.57.0 here) already have the right mechanism for API keys. Every request of the sandbox goes through a proxy on the host. A kit declares a credential, and the proxy injects it on given domains. Inside the sandbox, the environment variable holds a sentinel, not the key.

Two details make it work for Google Cloud:

- **A secret can be a command.** `sbx secret set gcp --command "<cmd>" --refresh 45m` runs the command on the host and runs it again every 45 minutes. Google access tokens live one hour, so that's enough.
- **The proxy replaces the header.** The client sends `Authorization: Bearer <sentinel>`, the proxy rewrites it with the real token. I checked it with plain `curl` before writing any code: BigQuery read 200, delete 403.

So the design came down to one question: what command does sbx run? I first planned a broker daemon. In the end, a token helper was enough.

## 3. gsk: the token helper on the host

`gsk` is a small Python CLI, published on PyPI. Install it as a tool, on the host:

```bash
uv tool install gcp-sandbox-kits
```

A profile is a service account, plus optionally the Cloud Storage prefixes its token is limited to:

```bash
gsk profile add dev --sa sandbox-agent@<project>.iam.gserviceaccount.com \
  --gcs-boundary "gs://<bucket>/data/:roles/storage.objectViewer" \
  --gcs-boundary "gs://<bucket>/out/:roles/storage.objectAdmin"
```

```bash
gsk bind dev
```

`gsk bind` stores two sbx secrets, as commands sbx runs on the host:

```text
sbx secret gcp: `<home>/.local/share/uv/tools/gcp-sandbox-kits/bin/gsk --config-dir <home>/.config/gsk token dev --target default` every 45m
sbx secret gcp-storage: `<home>/.local/share/uv/tools/gcp-sandbox-kits/bin/gsk --config-dir <home>/.config/gsk token dev --target storage` every 45m
```

`gsk token` uses my ADC on the host to impersonate the service account (I need `roles/iam.serviceAccountTokenCreator` on it). No key is ever created.

Two guards came from thinking about what sbx actually runs. The command runs on the host, with my rights. If the `gsk` executable sat in the workspace (a `.venv` in the repo), the sandbox could replace it and get code execution on my laptop. Same thing for the profile directory: a sandbox that rewrites a profile could point it at a more privileged service account. So `gsk bind` refuses both:

```text
error: the profile directory <scratch>/gsk-config is inside the workspace <scratch>: a sandbox could rewrite a profile to act as another service account; keep it outside (default ~/.config/gsk)
```

I hit that one myself during the tests, which is a good sign.

When something doesn't work, `gsk doctor` checks the whole chain in one command: the `gsk` path sbx runs, the sbx version, the allowed kit sources, the two secrets, the ADC on the host and the token of each profile. On my laptop, its first run told me I had no profile at all: my secrets still came from the spike.

## 4. Two tokens, because BigQuery rejects downscoped ones

The plan was simple: one token, downscoped with Credential Access Boundaries (CAB), for everything. CAB lets you mint a token that has fewer rights than its service account, for example only `objectViewer` on `gs://<bucket>/data/`.

Then I tested it on BigQuery. 403. The documentation says it plainly once you look: CAB only supports Cloud Storage. So the kit declares two credentials:

| Secret | Token | Injected on |
|---|---|---|
| `gcp` | the service account token | `bigquery.googleapis.com` |
| `gcp-storage` | downscoped to the profile's prefixes, when it has some | `storage.googleapis.com` |

For BigQuery, the limit is IAM on the service account: `dataViewer` on a read-only dataset, `dataEditor` on a scratch dataset whose tables expire. That's not a weakness of the design, it's how BigQuery works. But it means BigQuery is protected by the roles you grant, not by the token.

## 5. The kits: every Google client sees only a sentinel

Sandbox Kits v3 are OCI artifacts: a YAML descriptor plus optional files, built with BuildKit. Two mixins compose on top of an agent:

```bash
sbx run claude --kit docker.io/groupbees/sbx-kit-gcp-auth:0.4.0 \
  --kit docker.io/groupbees/sbx-kit-bigquery:0.4.0 --kit-arg project=<project> .
```

The hard part of `gcp-auth` is that Google clients don't read a token from the same place:

- **gcloud and bq** read `CLOUDSDK_AUTH_ACCESS_TOKEN_FILE`. A startup hook writes the sentinel there. `bq` also ships its own CA bundle, which doesn't trust the sbx proxy, so the kit points `CLOUDSDK_CORE_CUSTOM_CA_CERTS_FILE` at the system bundle.
- **The client libraries** (Python, Java, Go) use `google.auth.default()`. On Compute Engine, that's the metadata server. So the kit starts a tiny fake one on `127.0.0.1:8099` that serves only the sentinel, and sets `GCE_METADATA_HOST`. No code change in the agent's scripts.
- **The proxy** does the rest, for every one of them.

The credential part of the descriptor is short:

```yaml
- type: com.docker.sandbox/credential@1
  config:
    service: gcp
    phase: runtime
    apiKey:
      name: GSK_TOKEN
      proxyManaged: true
      inject:
        - {domain: bigquery.googleapis.com, header: Authorization, format: "Bearer %s"}
```

The kit also adds a short note to the agent's context: the token is a sentinel, don't run `gcloud auth login`, a permission error means a missing role. In a `claude` sandbox, sbx indexes it in the agent's `CLAUDE.md`. Without it, the first thing an agent does on a 403 is try to log in.

`bigquery` is simpler: the Google Cloud CLI 596.0.2, checked by SHA-256 per architecture, and the network policy. Both kits pin the kit frontend (`docker/sandbox-kit:3.0.0-m.14`) and their base image by digest, because the Kit spec is still experimental.

## 6. The Google Cloud side, in Terraform

The companion repository has a Terraform example for the least-privilege side: the service account, the token creator role for the developer, a read-only dataset, a scratch dataset with a 7-day table expiration, and a bucket with `objectAdmin` that each `gsk` profile narrows to prefixes. Its last output is the `gsk profile add` command that matches.

I applied it on a test project, ran the whole flow from its output, and destroyed it. 13 resources, about 30 seconds for the token creator role to propagate before the first `gsk token` passed.

## 7. The proof

Here is a run in a `claude` sandbox, with both kits pulled from Docker Hub (outputs trimmed to the relevant line):

```text
$ bq --location EU query -q --use_legacy_sql=false "SELECT COUNT(*) c FROM <dataset>_ro.t"
| 2 |
$ bq rm -f -t <dataset>_ro.t
Permission bigquery.tables.delete denied
$ gcloud storage cat gs://<bucket>/allowed/hello.txt
allowed
$ gcloud storage cat gs://<bucket>/denied/hello.txt
HTTPError 403
```

With the Terraform setup, every case behaved as planned:

| Operation | Result |
|---|---|
| `bq query` on the read-only dataset | ok |
| `bq rm` on the read-only dataset | denied by IAM |
| write to the scratch dataset | ok |
| read `data/`, write `out/` | ok |
| write or delete in `data/`, read `secret/`, list the bucket | denied |

In an earlier run on the spike resources, `google-cloud-bigquery` and `google-cloud-storage` gave the same results through the fake metadata server, with no code change. And the check that matters most:

```text
$ env | grep -c ya29
0
$ grep -rl ya29 $HOME /tmp | wc -l
0
```

No real token in the environment or the files of the sandbox. The jobs show up in BigQuery as the service account, not as me.

That proves what the agent can't do from the inside. For the other side, `gsk audit` reads the Cloud Audit Logs of the service account: everything it did, and what Google Cloud refused. Here on the spike resources, trimmed:

```text
$ gsk audit spike --since 30d
gsk-spike@<project>.iam.gserviceaccount.com on <project>, 2026-12-01 14:51 → 2026-12-31 14:51 UTC: 40 calls, 20 refused
2026-12-28 00:44:38  ok x2       bigquery  google.cloud.bigquery.v2.JobService.InsertJob  projects/<project>/jobs/<job-id>
2026-12-28 00:44:42  denied      bigquery  google.cloud.bigquery.v2.TableService.DeleteTable  projects/<project>/datasets/<dataset>_ro/tables/t
2026-12-28 00:44:46  ok          storage   storage.objects.get  projects/_/buckets/<bucket>/objects/allowed/hello.txt
2026-12-28 00:44:47  denied x2   storage   storage.objects.get  projects/_/buckets/<bucket>/objects/denied/hello.txt
```

Every refusal of the run above is there, recorded by Google Cloud, not reported by the agent. BigQuery writes these Data Access logs by default; Cloud Storage only when they are turned on for the project (the Terraform example has a switch for it, off by default).

## 8. What broke on the way

Four things didn't work the first time. They're the kind of thing you only find by running it.

- **gcloud ignored the project.** I wrote a gcloud config file at startup; gcloud 596 keeps its properties in SQLite and emptied it. `bq` then failed with "Cannot start a job without a project id". The kit now wraps `bq` and `gcloud` in launchers that set `CLOUDSDK_CORE_PROJECT` from `GOOGLE_CLOUD_PROJECT`.
- **The Python clients failed to refresh.** google-auth reads the account email from `/service-accounts/default`, then asks `/service-accounts/<email>/token`. My fake server only answered on `default`: 404.
- **`gcloud storage cp` was refused.** It lists the bucket before it writes, and my CAB condition only matched object names. It now also matches the listed prefix (`storage.googleapis.com/objectListPrefix`).
- **`gcloud storage ls gs://<bucket>/data/` is still refused.** gcloud also lists `data` without the trailing slash. Allowing it would open `database/` too, so I kept the limit strict: `gs://<bucket>/data/*` works, and the agent context says so.

## 9. What it does not do

- **BigQuery is protected by IAM only.** No token downscoping there. Grant the roles of the task, on datasets, not on the project.
- **The token is still usable from the sandbox.** It never sees it, but every request it makes to BigQuery goes out with the service account's rights. Scope the roles, not the hope.
- **Two domains only.** `bigquery.googleapis.com` and `storage.googleapis.com`. Vertex AI is covered by Docker's own `claude-vertex` kit, with your user identity.
- **It depends on an experimental spec.** Kits v3 is at milestone 14. I pin everything, and things may move.
- **Tested with two workloads**, `shell` and `claude`, on macOS. Not on Linux or Windows hosts yet.
- **The approval is interactive.** sbx asks once to approve a third-party kit's credentials. That's a feature, but it means a first run needs a human.

## Takeaways

- A sandbox isolates the machine, not the cloud identity. Give the agent its own service account.
- sbx command secrets make host-minted tokens easy: no broker, no token in the microVM.
- Credential Access Boundaries work for Cloud Storage only. BigQuery needs its least privilege in IAM.
- Run the real clients (gcloud, bq, the Python libraries) before you trust the design: each one reads its token differently.

Try it on a project you care about: create the service account with the Terraform example, `gsk bind` it, and ask your agent to clean up a dataset it can only read.

If gcp-sandbox-kits solves a problem you have, a ⭐ on [GitHub](https://github.com/tosun-si/gcp-sandbox-kits) helps other teams find it.

## Resources

- [gcp-sandbox-kits](https://github.com/tosun-si/gcp-sandbox-kits): the kits, `gsk` and the Terraform example
- [Docker Sandboxes documentation](https://docs.docker.com/ai/sandboxes/)
- [Sandbox Kit specification](https://github.com/docker/sandbox-kit-spec)
- [Credential Access Boundaries](https://cloud.google.com/iam/docs/downscoping-short-lived-credentials)
- [Service account impersonation](https://cloud.google.com/iam/docs/service-account-impersonation)

---

If you enjoyed this article, follow me for more content on AI agents, Google Cloud, Docker, DevOps and data engineering:

- [LinkedIn](https://www.linkedin.com/in/mazlum-tosun-900b1812)
- [YouTube](https://bit.ly/gcp-learning-mazlum-gb)
- [Medium](https://medium.com/@mazlum.tosun)
- [dev.to](https://dev.to/mazlum_tosun)
- [X (Twitter)](https://x.com/MazlumTosun3)
