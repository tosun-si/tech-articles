# tech-articles

My technical articles on AI agents, Google Cloud and data engineering, published on [Medium](https://medium.com/@mazlum.tosun) and cross-posted to [dev.to](https://dev.to/mazlum_tosun). The code of each article lives in its companion repository.

## Articles

| Article | Status | Companion repository |
|---|---|---|
| [Same prompt, two codebases: our team conventions as Agent Skills](agent-skills-team-conventions/article.md) | [Medium](https://medium.com/@mazlum.tosun/same-prompt-two-codebases-our-team-conventions-as-agent-skills-e1b2a6220ab8) | [pollen-skills-core-cloud-run](https://github.com/tosun-si/pollen-skills-core-cloud-run) |
| [Investigating a Cloud Run incident across a whole Google Cloud organization, from Antigravity](orbee-cloud-run-incident/article.md) | draft | [orbee](https://github.com/tosun-si/orbee) |
| [Six Degrees of Mbappé: BigQuery Graph vs SQL vs Dataform, Measured](bigquery-graph-world-cup/article.md) | draft | [bigquery-graph-world-cup](https://github.com/tosun-si/bigquery-graph-world-cup) |
| [Talk to your BigQuery data: ADK and Conversational Analytics](talk-to-your-data-conversational-analytics/article.md) | draft | [adk-conversational-analytics](https://github.com/tosun-si/adk-conversational-analytics) |
| [One glossary for every data agent: Knowledge Catalog and BigQuery](knowledge-catalog-shared-glossary/article.md) | draft | [adk-knowledge-catalog](https://github.com/tosun-si/adk-knowledge-catalog) |
| [Claude Code on BigQuery in a Docker Sandbox, without your credentials](claude-code-sandbox-bigquery-gcp/article.md) | draft | [gcp-sandbox-kits](https://github.com/tosun-si/gcp-sandbox-kits) |

Published before this repository existed: [Pin your coding agent's skills to a commit](https://medium.com/@mazlum.tosun/pin-your-coding-agents-skills-to-a-commit-adk-agents-cli-antigravity-and-pollen-fd3aa066125f).

## Layout

One folder per article, named by its slug and never renamed: the dev.to version reads its images from `raw.githubusercontent.com/tosun-si/tech-articles/main/<folder>/images/`. Publication dates live in the table above, not in folder names.

```text
<slug>/
  article.md          Medium version (source of truth)
  article-devto.md    generated from article.md: front matter, raw GitHub image URLs
  social/linkedin.md  LinkedIn post and its comments
  images/             architecture.excalidraw + exported architecture.png
```
