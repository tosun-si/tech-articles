---
title: "Talk to your BigQuery data: ADK and Conversational Analytics"
published: false
description: "Same 24 questions, same score, no column name left in the prompt: an ADK agent backed by a Conversational Analytics data agent on BigQuery."
tags: ai, googlecloud, bigquery, python
cover_image: https://raw.githubusercontent.com/tosun-si/tech-articles/main/talk-to-your-data-conversational-analytics/images/architecture.png
canonical_url: https://medium.com/@mazlum.tosun/<medium-slug>
---

> *This article was originally published on [Medium](https://medium.com/@mazlum.tosun/<medium-slug>).*

*The same 24 questions, the same score, and not a single column name left in the agent's prompt.*

I've built the same agent several times now. It's a 2026 World Cup stats assistant: you ask "Who scored the most goals?" in plain French or English, it writes SQL, runs it on BigQuery and answers with the numbers. In my [first version](https://medium.com/google-cloud/end-to-end-ai-agent-on-gcp-adk-bigquery-mcp-agent-engine-and-cloud-run-4843fec27c13), an ADK agent wrote the SQL itself through the BigQuery MCP server.

It works. But all the knowledge about the data lives in the prompt: 68 lines of schema, the business rules, the French to English team names, the trick to filter player names without accents. Every new rule means editing a Markdown file and redeploying the agent. And no one else can reuse that knowledge: not the BigQuery console, not another agent, not a colleague's MCP client.

So I moved it out. In this version, the ADK agent no longer writes SQL. It talks to the user and hands every data question to a **Conversational Analytics data agent**, a Google Cloud resource that holds the schema, the glossary and the verified queries. Then I measured both versions on the same golden dataset.

The scores are the same. What changes is everything around them.

![Architecture: ADK orchestrator, CA data agent, BigQuery](https://raw.githubusercontent.com/tosun-si/tech-articles/main/talk-to-your-data-conversational-analytics/images/architecture.png)

*Authoring: the semantic layer is Python and YAML, pushed to a staging or published context. Run time: ADK calls the data agent natively or through MCP Toolbox, and CA runs the SQL on BigQuery with the caller's identity.*

## 1. Before: the semantics in the prompt

The baseline is the BigQuery MCP agent of my [A2UI repository](https://github.com/tosun-si/adk-a2ui-copilotkit). It's a good agent. Its prompt is split into files, and its tools are the BigQuery MCP server found through Agent Registry:

```
prompts/
  role.md             12 lines
  schema.md           68 lines   tables, columns, which table for which question
  query_workflow.md   16 lines   projectId not project_id, LIKE on names, FR -> EN
  business_rules.md   10 lines   180 min for efficiency, knockout = stage_order >= 2
```

The model reads all of it on every turn, then writes its own SQL. Nothing is wrong with that. But the schema is copied from BigQuery into a prompt, the rules exist only for this agent, and the only way to test a change is to run the agent.

## 2. The data agent: the semantic layer as code

A CA data agent is a resource (`projects/<project-id>/locations/global/dataAgents/football_world_cup_2026`) that bundles three things:

- the **datasources** (my five BigQuery tables),
- the **authored context**,
- **options**, such as a cap on the bytes billed per query (1 GB here, the tables are tiny).

You can click it together in the BigQuery console. I didn't. The context is a Python file and a YAML file in the repo, pushed by a script. A console edit is overwritten by the next push, so git stays the source of truth.

The context has four parts, and each one replaces a piece of the old prompt.

**Fields with synonyms.** CA already reads the column descriptions from BigQuery. I only author the columns that need French vocabulary or a usage rule:

```python
ca.Field(
    name="player_search_name",
    description="Lower-case ASCII player name ('kylian mbappe'). "
                "Filter on it with LIKE '%<last name>%'.",
    synonyms=["recherche joueur"],
),
ca.Field(name="assists", description="Assists (FBref).",
         synonyms=["passes décisives", "passeurs", "offrandes"]),
```

**Glossary terms.** The business vocabulary. Ten of them, such as "joueur décisif" (goals + assists), "phase finale" (`stage_order >= 2`) or "PSG":

```python
ca.GlossaryTerm(
    display_name="Efficiency ranking",
    description="Rankings on goals_per_90 or minutes_per_goal only include "
                "players with minutes_played >= 180; otherwise a one-goal "
                "cameo tops the list. Say so.",
    labels=["efficacité", "le plus efficace", "buts par 90", "ratio"],
),
```

One lesson here: a synonym is another *name* of the object. I first put "classement" as a synonym of the `teams` table, and "classement des buteurs" (the scorers' ranking) went to `teams` too. It's now a glossary term that says what a final ranking is, and that a scorers' ranking is a ranking of players.

**Verified queries.** Question and SQL pairs that CA reuses when a question matches. Eight of them, two with a parameter:

```python
ca.ExampleQuery(
    natural_language_question="Profil complet de {player}",
    sql_query="SELECT player_name, team, club, ... FROM `<project-id>.fifa_world_cup_2026.players` "
              "WHERE player_search_name LIKE CONCAT('%', LOWER(@player), '%')",
    parameters=[ca.QueryParameter(name="player", data_type="STRING",
                description="Player last name, lower-case without accents.")],
),
```

**A system instruction** in YAML, for what has no structured field: the persona, the joins, the French to English team names, and one rule that matters a lot: the data has no shots and no xG, so say it instead of estimating.

The data agent has a **staging** and a **published** context. `make data-agent-stage` pushes only staging, `make data-agent` publishes. ADK, MCP Toolbox and the console only ever see the published one. Keep that in mind, it comes back in section 5.

## 3. ADK as the orchestrator

The ADK agent is now small. Its prompt is two files, 39 lines, and not one of them names a column or a table. It has one tool, `ask_data_agent`, and its job is the conversation:

- understand the intent,
- rewrite follow-ups into self-contained questions,
- ask for a chart when the user compares or ranks,
- keep the answer short.

The rewriting matters because the CA tools are stateless: the data agent doesn't see the conversation. When the user says "Et pour l'Argentine ?" after a question on France's top scorers, the orchestrator must send "Top 3 buteurs de l'Argentine". That's rule 3 of the prompt, with that exact example.

Two callbacks do the rest. The first one pins the data agent. The native tool takes the data agent's name as an argument, so the LLM could in theory pick another one. It can't:

```python
def pin_data_agent(tool, args, tool_context):
    if tool.name == "ask_data_agent" and "data_agent_name" in args:
        args["data_agent_name"] = DATA_AGENT_NAME  # one governed data agent
    return None
```

The second one handles charts. CA answers with a **Vega-Lite spec** when a chart helps (the v1 API returns no PNG). The spec carries its data inline, it's large, and the LLM doesn't need it. The callback renders it to PNG with `vl-convert`, saves it as an ADK artifact (shown in `adk web`) and replaces it with one line: "Chart rendered and shown to the user". The prompt says to mention a chart only when that line is there, so the model never describes a chart that doesn't exist.

## 4. Native or MCP: one data agent, two transports

ADK can call the data agent in two ways, and the repo runs both side by side (`make up`, ports 8080 and 8081).

**Native**, with ADK's `DataAgentToolset`. The call happens in-process, with the agent's credentials:

```python
DataAgentToolset(
    credentials_config=DataAgentCredentialsConfig(credentials=credentials),
    data_agent_tool_config=DataAgentToolConfig(
        max_query_result_rows=50,
        location="global",
        enable_data_agent_modification=False,  # ask, never create or update
    ),
    tool_filter=["ask_data_agent"],  # fewer tools, fewer wrong calls
)
```

**MCP**, through [MCP Toolbox for Databases](https://github.com/googleapis/genai-toolbox). The Toolbox holds the GCP identity and exposes the data agent as an MCP tool. The agent only knows a URL:

```yaml
kind: tool
name: ask_data_agent
type: conversational-analytics-ask-data-agent
source: ca-source
location: global
description: |
  Answer a question about 2026 FIFA World Cup player, team and match statistics
  by asking a Conversational Analytics data agent. [...] The data agent does not
  see the conversation: the question must be self-contained.
```

On the ADK side, `bound_params={"data_agent_id": ...}` removes the parameter from what the LLM sees and injects it at call time. Same pinning, other mechanism.

My rule of thumb: native inside an ADK app (one process less, one identity), MCP when other clients need the same governed tool (Gemini CLI, an IDE, another framework). Whichever you pick, it's the same data agent behind it.

One trap if you write callbacks for both: the responses don't have the same shape. Native returns a list of messages. Toolbox returns a JSON-encoded string of NDJSON, one CA message per line, and ADK wraps it in `{"result": ...}` only after your callback. I lost some time on that one.

## 5. Measuring it

I didn't want to write "it's more accurate" without checking. The A2UI repository has a golden dataset: 13 questions with the facts their answer must contain, computed from BigQuery. Some examples:

- "Qui a marqué le plus de buts ?" must contain Mbappé and 10.
- "Quels sont les xG de Mbappé ?" must contain a negation and no invented value.
- Every case fails if no SQL ran, because a right number from memory is still a bug.

I ported the dataset, and the first run taught me something about CA. Several answers came back without any `generated_sql` in the stream, yet with correct numbers. CA has a **fast path**: when a question matches a verified query, it reuses its SQL. You get a `matched_query` message and a real BigQuery job, but no generated SQL. So the runner now checks the BigQuery job, and it says which path answered each question.

It also showed a bias in my own dataset. Four verified queries repeat golden questions almost word for word. A pass on those measures me, the author of the context, not CA. So I added **11 held-out questions** that no verified query covers, on all five tables: cards, efficiency over 90 minutes, penalty shoot-outs, attendance, the referee of the final, the best African team, and a trap on ball possession.

Here are the results, the same 24 questions on every target:

| Target | Golden (13) | Held-out (11) |
|---|---|---|
| BigQuery MCP agent, semantics in the prompt | 13/13 | 11/11 |
| CA data agent alone, no ADK (first run) | 12/13 | 11/11 |
| CA data agent alone, after one fix | 13/13 | 11/11 |
| ADK + CA, native | 13/13 | 11/11 |
| ADK + CA, MCP Toolbox | 13/13 | 11/11 |

Let's be honest about this table. **CA is not more accurate than a well-prompted agent on this dataset.** Both get everything right. My data is clean and small (five tables, 1,248 players), and a good prompt is enough there. On a warehouse with hundreds of tables, I expect the gap to show, but I haven't measured it, so I won't claim it.

Latency is where the paths differ (typical values from the runs):

| | Verified query | Generated SQL |
|---|---|---|
| CA data agent alone | ~5 s | ~10 s |
| ADK + CA (native or MCP) | ~10 s | ~15 to 21 s |

The fast path halves the time. And ADK adds 5 to 8 seconds: one more model call to understand the question and another one to write the answer.

## 6. Stage, measure, publish

The one failure of the first run is the most interesting result. "Qui a gagné la finale ?" (who won the final): CA answered "Spain 1-0 Argentina after extra time", and stopped there. The expected answer names the scorer, Ferran Torres. The MCP agent named him because it writes its own queries and ran one more for the scorer. CA answered the question as it was asked.

The fix is one rule in the system instruction:

```yaml
- text: >-
    Match results (who won a match, the final, a semi-final...): give the
    score, say if it went to extra time or penalties, and name the goal
    scorers from player_matches (goals > 0 for that match_id).
```

And the loop to ship it:

```bash
make data-agent-stage   # push to the staging context only
make golden-stage       # the 24 cases against staging
make data-agent         # publish
make golden             # through ADK native
make golden-mcp         # through MCP Toolbox
```

The staging run:

```
→ final_winner                 ok     [generated  10.1s]
→ ho_argentina_goals           ok     [generated   9.2s]
→ ho_final_referee             ok     [generated  10.7s]
→ ho_trap_possession           ok     [NO SQL      6.5s]

=== raw: 24/24 passed (golden 13/13, holdout 11/11), 7 answered by a verified query ===
```

For me, that's the real argument for CA. The rule went into the data agent, not into the ADK prompt. I tested it on staging while the published context kept serving every client. Then I published it, and native ADK and MCP Toolbox got it at once, like any other client of the published context, with nothing redeployed. With the prompt approach, the same change means editing `business_rules.md`, redeploying the agent, and copying the rule into every other agent that queries these tables.

## 7. Governance

CA runs the generated SQL on BigQuery with the **caller's identity**. Dataset ACLs and row-level security still apply, and the `big_query_max_billed_bytes` option caps a runaway query. The IAM split is clean:

| Role | For |
|---|---|
| `geminidataanalytics.dataAgentCreator` | create the data agent (the creator owns it) |
| `geminidataanalytics.dataAgentStatelessUser` | stateless chat, as ADK and Toolbox use it |
| `bigquery.jobUser` + `bigquery.dataViewer` | run the SQL |

But be careful about who the caller is. In my setup, it's the agent's credentials in native mode and the Toolbox's in MCP mode (`useClientOAuth: false`). So every user of the chat shares one identity, and row-level security can't tell them apart. If your users must see different rows, set `useClientOAuth: true` in the Toolbox so it forwards each user's OAuth token, and give the BigQuery roles to the users, not to a service account.

## 8. What CA doesn't do

- **It doesn't remember the conversation** in the stateless mode ADK uses. Your orchestrator rewrites follow-ups, or you use the stateful API with a `Conversation` resource, outside the built-in ADK tool.
- **It doesn't stream to your UI** through the ADK tool. The tool buffers the whole stream (thoughts, progress, SQL), so the user waits 10 to 20 seconds without feedback.
- **Charts are Vega-Lite specs only.** Rendering them is your job: PNG on the server, as here, or `vega-embed` in the frontend.
- **Its glossary belongs to one agent.** The terms in `context.py` live in this data agent, and another agent on the same tables never sees them. Since then, I moved the same ten terms to Knowledge Catalog, attached them to the columns, and left them out of two new data agents. Both passed every question, including seven that only a term can answer, and picked up a changed definition 30 seconds later without being republished. One catch: the glossary has to be in the region of the tables. The details are for the next article.
- **It doesn't make a bad schema good.** The accuracy above comes from clean tables with descriptions, plus a context that took several iterations. CA gives you the place to put that work, and the tools to test it. You still have to do the work.

## 9. Takeaways

- Put the semantics of your data in a **data agent**, not in the prompt of every agent that queries it.
- Keep the context **as code**: reviewable, versioned, pushed by a script, with a staging context to test it.
- **Measure** with a golden dataset, and keep held-out questions that no verified query covers. Otherwise the score measures you.
- Use ADK for the conversation and CA for the data. Native or MCP, it's the same data agent behind it.

Try it on your own data: take the five questions your team asks most often, write them as verified queries, then ask five rephrased ones that aren't there. The difference between the two scores tells you how much your context is really doing.

## Resources

- Companion repository: [tosun-si/adk-conversational-analytics](https://github.com/tosun-si/adk-conversational-analytics)
- The BigQuery MCP baseline: [tosun-si/adk-a2ui-copilotkit](https://github.com/tosun-si/adk-a2ui-copilotkit)
- Previous article on this use case: [End-to-end AI agent on GCP: ADK, BigQuery MCP, Agent Engine and Cloud Run](https://medium.com/google-cloud/end-to-end-ai-agent-on-gcp-adk-bigquery-mcp-agent-engine-and-cloud-run-4843fec27c13)
- [Conversational Analytics API documentation](https://cloud.google.com/gemini/docs/conversational-analytics-api/overview)
- [MCP Toolbox for Databases](https://github.com/googleapis/genai-toolbox)

---

If you enjoyed this article, follow me for more content on AI agents, Google Cloud, BigQuery, Software and data engineering:

- [dev.to](https://dev.to/mazlum_tosun)
- [Medium](https://medium.com/@mazlum.tosun)
- [YouTube](https://bit.ly/gcp-learning-mazlum-gb)
- [X](https://x.com/MazlumTosun3)
- [LinkedIn](https://www.linkedin.com/in/mazlum-tosun-900b1812)
