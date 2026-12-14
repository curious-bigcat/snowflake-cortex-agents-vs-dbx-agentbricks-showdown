# Snowflake Cortex Agent vs Databricks Agent Bricks
### One-page summary · supply-chain risk agent · December 2026

> **Bottom line:** On identical data, questions and model, **Snowflake answered 55 of 56 questions correctly first time (98%) vs 26 for Databricks (46%), about 2× faster at the median, with no code**. It carried business context between chats with built-in memory, and was usable on web and mobile the same day. Databricks can close part of the gap, but only with engineering work by someone who knows the data's hidden rules, plus sessions and memory the engineer has to set up.

---

## 1 · The test

| | |
|---|---|
| **Business question** | *"A major supplier missed delivery dates. Determine the financial exposure, check the contract breach terms, and estimate the penalty we can claim."* |
| **Kept identical** | Data (6 tables, 14 contract PDFs) · 56 questions · model **Claude Opus 5.5** · a new chat per topic in each product's own chat (Snowflake CoWork, the Agent Bricks app) |
| **Out of the box** | Auto-generated semantic layers · **no agent instructions, examples or tuning** on either side |
| **Hidden traps** | Region stored on both plants and suppliers · an unreliable `is_late` flag · planned vs unplanned downtime · look-alike suppliers · contract amendments |

## 2 · Headline results

| Metric | Snowflake | Databricks |
|---|:---:|:---:|
| Correct first time | **98%** (55 / 56) | 46% (26 / 56) |
| Correct after one neutral follow-up | 1 | 11 |
| Wrong answers | **0** | 19 |
| **Weighted score** (follow-up = 0.5) | **55.5 / 56** | 31.5 / 56 |
| Median / mean response time | **19.4 s / 20.3 s** | 42.8 s / 59.7 s |
| Slowest answer | **37.6 s** | 250.6 s |
| Tool calls per answer (mean / max) | **2.1 / 4** | 2.4 / 11 |

## 3 · Where the difference comes from

| Trap type | What the trap tests | Snowflake<br><sub>Y · Y2 · N</sub> | Databricks<br><sub>Y · Y2 · N</sub> | Why |
|---|---|:---:|:---:|---|
| **Ambiguous dimensions** (18 questions) | "Region" means plant region, not supplier region | **18 · 0 · 0** | 5 · 2 · 11 | Both layers expose both region columns; Snowflake chose plant region (with business context carried in memory), Databricks defaulted to supplier region in every new chat |
| **Business rules** (15) | "Late" = past the contract grace period; downtime that counts is unplanned | **14 · 1 · 0** | 4 · 6 · 5 | Snowflake applied the grace days and split unplanned downtime unprompted; Databricks used the `is_late` flag and total downtime |
| **Aggregation grain** (10) | Exposure = late-delivery value + unplanned downtime, each summed separately | **10 · 0 · 0** | 6 · 1 · 3 | Databricks used four definitions of exposure; right only when it read the contracts, at 160–250 s |
| **Look-alike entities** (5) | ACME SUPPLIES vs ACME SUPPLY CO, misspellings | **5 · 0 · 0** | 4 · 1 · 0 | Both handled names; Databricks' one miss traces back to the "late" rule |
| **Absence and explanation** (8) | Months or components with no events; explaining gaps | **8 · 0 · 0** | 7 · 1 · 0 | Level, except where "late" had to be defined (Q53) |
| **Total** (56) | | **55 · 1 · 0** | 26 · 11 · 19 | |

**Same question, two answers**

> *"What is the financial exposure in APAC?"* (expected **$7.38M**)
> **Snowflake:** *"Total financial exposure at APAC plants is **about $7.38M**. That's $5.74M from late deliveries plus $1.64M from unplanned downtime."*
> **Databricks:** *"APAC suppliers account for **about $19.07M in financial exposure**."* (supplier region instead of plant region, about 2.6× too high)

## 4 · Five architectural differences (these apply to any use case)

| Layer | Snowflake | Databricks |
|---|---|---|
| **Semantic layer** | **Complete model.** Autopilot models every table and column, with joins and descriptions, so the agent can apply business rules the data implies (e.g. a contract tolerance on a supplier record plus order dates) | **Selective model.** The generated metric view exposes only the dimensions and measures the generator picks; anything it omits is invisible to the agent, so answers fall back to whatever ready-made measure exists |
| **Document search** | **One managed service** declared in SQL: embeddings, hybrid retrieval, refresh and filtering built in, same access control as the data | **A chain to assemble:** embedding endpoint, Vector Search endpoint, synced index and a wrapper function, each with its own grants and refresh |
| **Agent** | **Declarative and managed:** the platform runs planning and tool calls; versioned spec, built-in tracing | **Code the engineer owns:** an Agents SDK project deployed as an app; model or API changes mean code edits and redeploys |
| **Sessions and memory** | **Built in:** managed conversation threads; agent memory on by default carries business context into new chats | **Assembled by the engineer:** session and memory stores to create, bind, grant and redeploy, plus a memory pipeline to learn from use |
| **End-user access** | Add the agent to **CoWork**: live on web and iOS (GA) with charts, citations and voice | **Genie One** is native only for data-only Genie Agents; a data + documents agent ships as a **separate Databricks App** to maintain |

## 5 · Ownership: who is responsible for what

| Area | Responsibility | Snowflake | Databricks |
|---|---|---|---|
| **Agent accuracy** | Semantic model is complete and correct | **Platform:** Autopilot generates every table, column and relationship; data team reviews | **AI engineer:** finds what the generated metric view left out or got wrong, and rewrites it |
| | Business rules ("late", "exposure", which "region") | **Agent:** works them out from the full model and contracts, and shows the alternatives | **AI engineer:** must know them in advance and hand-code them as measures and Genie instructions |
| | Re-validating answers after changes | Spot-check | Re-test every affected question after each metric-view regeneration |
| **Configuration** | Data tool | Pick the semantic view in the agent form | Create the metric view, create a Genie Agent, register it as a tool in `agent.toml` |
| | Document search | One `CREATE CORTEX SEARCH SERVICE` | Notebook: embedding endpoint, Vector Search endpoint, index, UC function wrapper |
| | Model and orchestration | Select a model; planning and tool calling are built in | Write and maintain the agent loop in `agent.py`; pick and wire the model API |
| **Change management** | Model upgrade | Edit the spec; new version, rollback built in | Code change and redeploy (Opus 5.5 needed a switch to the Responses API) |
| | Schema or data change | Refresh the semantic view | Regenerate or hand-edit the metric view, then re-check measures and instructions |
| | Platform product changes | None during the project | Supervisor Agent and Knowledge Assistant moved to legacy and the Supervisor API ended; rebuild as code |
| **Security and access** | Permissions | Snowflake RBAC on the agent, data and search service | Grants on catalog, schema, index, endpoints and the app's service principal |
| | Conversation history and memory | **Platform:** managed threads; memory on by default | **AI engineer:** create, bind and grant session and memory stores; build and schedule a memory pipeline |
| **Operations** | Tracing and monitoring | Built in, per answer | MLflow tracing wired through the project |
| | Deployment and hosting | Nothing to deploy | Deploy and run the agent as a Databricks App |
| **End users** | Chat UI on web and mobile | **Platform:** CoWork on web and iOS (GA) | **AI engineer:** deploy, customise and maintain the app's chat UI; only data-only Genie Agents are native in Genie One |

**Fixing Databricks for this use case alone** means hand-editing the metric view to expose `contract_grace_days` and the promised and delivery dates, add a grace-period "late" measure and a late-delivery value measure, and define exposure; then adding Genie instructions (for example "region means plant region"), re-testing and repeating after each regeneration. **None of this was needed on Snowflake.**

## 6 · Stack stability

| Snowflake | Databricks |
|---|---|
| Semantic View, Cortex Search, Cortex Agent and CoWork used as-is; **no migration** during the project | Supervisor Agent (GA Feb 2026) and Knowledge Assistant moved to **legacy** (Oct 2026); Supervisor API **ended** (Sep 2026). Customers are pushed to rebuild as code |

---

<sub>One run on synthetic data, asked by hand in each product's chat. Scoring: **Y** = the expected answer appears in the first response (±0.5% for money); **Y2** = correct after one neutral follow-up the agent offered (0.5); **N** = wrong. Snowflake CoWork applied its default agent memory; Databricks had no stores configured. Full detail: [`eval/observations.md`](../eval/observations.md) · Every answer: [`eval/scorecard.md`](../eval/scorecard.md) · Questions: [`eval/questions.md`](../eval/questions.md) · Diagram: [`architecture.png`](architecture.png)</sub>
