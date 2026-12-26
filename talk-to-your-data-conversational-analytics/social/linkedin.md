# Social posts: "Talk to your BigQuery data: ADK and Conversational Analytics"

## LinkedIn

Image: `images/architecture.png`.

---

Same 24 questions. Same score. And not a single column name left in my agent's prompt.

🧪 My World Cup 2026 agent on BigQuery used to write its own SQL. All the knowledge about the data lived in its prompt: 106 lines of schema, business rules and query tricks. Every new rule meant a redeploy, and nothing else could reuse it.

🎯 So I moved that knowledge into a Conversational Analytics data agent on Google Cloud: tables, synonyms, a glossary and verified queries, written as code and pushed with one make command. The ADK agent now has 39 lines of prompt and one tool. It handles the conversation, and CA handles the data, natively or through MCP Toolbox.

📊 Then I measured both on a golden dataset, plus 11 held-out questions that no verified query covers. To be honest, CA isn't more accurate here: both versions end at 24/24. What changes is where the semantics live. They're versioned, staged, tested before publishing, and any client gets them: ADK, MCP or the BigQuery console.

⚡ Verified queries also take a fast path: about 5 seconds instead of 10.

🚀 Try it on your data: write your team's five most common questions as verified queries, then ask five rephrased ones. The gap between the two scores shows how much your context really does.

Full article in the first comment 👇

#GoogleCloud #BigQuery #ADK #AIAgents #GDE

---

**First comment:**

> The article: https://medium.com/@mazlum.tosun/<medium-slug>
> Companion repo: https://github.com/tosun-si/adk-conversational-analytics
