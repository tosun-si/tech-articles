# Captures

Five screenshots and one optional GIF, referenced in medium.md and devto.md as `TODO-capture-N.png`.
Upload them to Medium and dev.to, then replace the TODO links.

| # | Where | What to show | Masking |
|---|---|---|---|
| 1 | Antigravity App | the prompt "portal-bff in acme-portal-dev returned 502s on Sunday morning. What happened?" and the `investigate_incident` call, arguments expanded | by hand: type the prompt with the real names, then blur them |
| 2 | Antigravity App | the incident page under the agent's reply, top of the page and chart visible | by hand: title, project, lead actor, tooltips, account avatar |
| 3 | `assets/incident-masked.html` in a browser | the Timeline section: before/after table and chart (deploy marker 10:06, 5xx start line, p95 spike 10:30-10:31) | none: rendered from the real incident with masked names |
| 4 | Antigravity App | "Which services failed the most this week?": the `list_failures` answer, logs vs Monitoring counts, the incomplete answer | by hand: project and service names |
| 5 | Antigravity CLI (`agy`) | "Anything I should worry about this morning in our Google Cloud organization?": the `morning_brief` call and the answer | by hand: everything the brief names |
| GIF | `assets/incident-masked.html` | 10-15 s: scroll from the header to the chart, hover the p95 spike and the deploy marker, open "The rule" of the lead | none |

`assets/incident-masked.html` is the page of the real incident of 2026-12-20 (`orbee incident --at 2026-12-20T10:29:40Z -o html`, run on 2026-12-22, names replaced): the full chart, 09:30 to 11:30 UTC. The episode count in its header (33) differs from the article (34, counted on 2026-12-21): the 7-day window moved. Its links point to masked log queries: don't
click them in the GIF.

## Mask on every capture taken in the App or agy

- The organization number, folder numbers.
- Every project ID: use the names of the article (acme-portal-dev, acme-net-dev, acme-platform).
- Every service name (portal-bff), every email and service account (ci-portal, ui-runtime).
- The avatar and account name of the window.
- Console and evidence links.
- Never capture `list_access` with the risky filter.

## Before publishing

- The article describes the incident of 2026-12-20: keep captures 1 and 2 from a question about
  that incident (`since` 7d covers it until 2026-12-26; after that, ask over 14 days).
- dev.to: replace `MEDIUM_URL` twice, `published: true`.
