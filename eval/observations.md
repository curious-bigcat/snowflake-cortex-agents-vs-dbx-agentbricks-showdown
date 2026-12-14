# Observations

Snowflake Cortex Agent vs Databricks Agent Bricks, both on **Claude Opus 5.5**, with the same data, contracts and questions ([`questions.md`](questions.md)), auto-generated semantic layers and no agent instructions. Question-by-question answers, scores, latency and tool calls are in [`scorecard.md`](scorecard.md).

![Architecture: how Snowflake and Databricks build and deliver a data agent](../docs/architecture.png)

**How it was run.** Questions were asked by hand in each product's own chat: Snowflake CoWork for `SC_RISK_AGENT` (default VERSION$3) and the Agent Bricks app chat UI for `agent-bricks-sc-risk-agent`, with a new chat per pattern on both. Latency and tool calls come from each platform's traces. Snowflake CoWork applied its default agent memory; Databricks had no memory or session stores configured (see section 5).

**Scoring.** **Y** = the expected answer appears anywhere in the first response (±0.5% for money). **Y2** (0.5) = correct after one neutral follow-up that only accepts a step the agent itself offered. **N** = wrong.

## Architectural difference

Five layers sit between the data and the end user. For each one: how it was built in this project, what it did in the run, and who has to keep it right.

### 1. Semantic layer: Semantic View Autopilot vs Genie metric view

The semantic layer is the agent's map of the business: which tables exist, how they join, what each field means, and which calculations are valid. An agent can only reason with what this layer gives it.

| | Snowflake: Semantic View Autopilot | Databricks: Genie metric view |
|---|---|---|
| **Scope of the generated model** | **Complete.** Every table and column is modelled, with joins, descriptions and sample values. Nothing in the source data is hidden from the agent | **Selective.** The generator writes a metric view containing only the dimensions and measures it decides are useful. Columns it leaves out don't exist as far as the agent is concerned, even when their tables are joined |
| **Business context available to the agent** | Raw facts and reference attributes stay visible, so the agent can apply rules the data implies but doesn't spell out. *Example:* a contract tolerance stored on a supplier record, combined with order dates, lets the agent decide whether an order was "late" under the contract | Context is limited to what the generator encoded. If it skips the attribute that carries a business rule, the agent can't apply that rule. *Example:* when the supplier tolerance and day-level dates aren't exposed, "late" can only mean what the source system's own flag says |
| **Pre-built calculations** | Suggested facts and metrics are **additions**: the agent can use them or calculate from the underlying columns | Measures are the **main path to answers**. The agent tends to pick the closest ready-made measure, even when its definition doesn't match the question. *Example:* asked for "financial exposure", it reused a downtime-cost measure because no measure combined both cost components |
| **Ambiguous terms** | Alternative interpretations stay visible side by side, so the agent can choose one and say which it used. *Example:* a region stored on both the customer and the site; the agent reported both and labelled them | The same alternatives can be exposed, but without carried business context the agent fell back to the first plausible one and stuck with it across a conversation |
| **Data-quality traps** | Because raw fields remain available, the agent can check a derived field against them and spot when it's unreliable. *Example:* it found that about 1 in 8 orders carrying a system "late" flag weren't late under the contract, and warned not to use the flag | When the only available measure is built on a faulty field, the error passes silently into every answer that uses it |
| **Stability over time** | Regenerating adds or refreshes definitions; the underlying columns don't disappear | Each regeneration is a new hand-off from the generator. Measures, filters and exposed columns can change without warning. *Example:* one generation filtered on the wrong record-type value and returned zero rows |
| **Effort to get correct answers** | Review and accept suggestions; no rules to hand-code | An engineer has to know the business rules in advance, find what the generator omitted, add those fields and measures to the YAML, write Genie instructions, and re-test after every regeneration |

### 2. Document search: Cortex Search vs Databricks Vector Search

Document search lets the agent read unstructured sources such as contracts and amendments, where most business rules actually live.

| | Snowflake: Cortex Search | Databricks: Vector Search |
|---|---|---|
| **What you build** | **One managed service**, declared with a single SQL statement over a table of text chunks. Embedding, indexing and hybrid (keyword + semantic) retrieval are built in | **A chain of components**: an embedding model endpoint, a Vector Search endpoint, an index synced from a Delta table, and a Unity Catalog function that wraps the index so the agent can call it |
| **Keeping content current** | The service refreshes itself on a declared target lag when the source table changes | With a triggered sync, the index updates only when someone runs a sync; a continuous sync costs more and is a separate choice the engineer makes |
| **Filtering by business key** | Declared attributes such as supplier or document type filter results directly, so the agent can narrow to one counterparty's contract | Supported by the index, but the wrapper function has to expose and pass filters, which is more code to write and test |
| **Security** | Same role-based access control as the tables | Grants on the catalog, schema, index, function and the app's service principal, each configured separately |
| **Retrieval quality** | Accurate, including amendments overriding base terms | Also accurate once the chain is built. **Quality was level;** the difference is setup and upkeep |
| **Cost per lookup** | One tool call alongside the data query | One or more extra tool calls per lookup, and slower end to end (often 30–90 s, up to about 4 min when combined with data re-queries) |

### 3. Agent: Cortex Agent vs Agent Bricks (code-first)

The agent decides which tools to call, in what order, and how to turn their results into an answer.

| | Snowflake: Cortex Agent | Databricks: Agent Bricks |
|---|---|---|
| **What you build** | A **declarative agent object**: choose a model, attach tools, optionally add instructions. No code. Stored and versioned in Snowflake | A **code project** the engineer owns: Python with the OpenAI Agents SDK, a local toolchain (Python, uv, two CLIs), deployed as a Databricks App. Roughly 3,800 lines in the generated template |
| **Who runs the reasoning loop** | **The platform.** Planning, tool selection, retries and response writing run as a managed service | **The engineer's code.** The loop is in the project, so behaviour changes are code changes |
| **Model upgrades** | Change the model in the spec; a new version is created and the old one can be restored | Edit code, test and redeploy. *Example:* moving to a newer model broke the template's API call until the code was switched to a different model API |
| **Hosting and identity** | Nothing to host; runs as the calling user | A running app with its own service identity, which needs grants on every tool and data source it touches |
| **Observability** | Built-in traces of every step, tool call and model per answer, queryable with SQL | MLflow tracing wired through the project; detailed span data needs the MLflow client |
| **Measured efficiency** | **~19 s median answer, ~2 tool calls**, slowest under 40 s | ~43 s median, ~2.4 tool calls, slowest over 4 min, with long tails whenever it had to recover from a wrong first query |

### 4. End-user access: Snowflake CoWork vs Genie One / Databricks Apps

| | Snowflake: CoWork | Databricks: Genie One + Databricks Apps |
|---|---|---|
| **Where business users chat** | Snowflake CoWork on web and the iOS app (GA) | Genie One on web; Genie mobile app on iOS and Android (Public Preview) |
| **Can a multi-tool agent (data + documents) run there natively?** | **Yes.** Add the agent to CoWork and it's available immediately, on web and mobile | **No.** Genie One natively runs Genie Agents, which answer from data only. An agent that also reads documents ships as a separate Databricks App |
| **User experience** | One conversation with tables, charts and suggested follow-ups in place; voice input, attachments, citations, role and warehouse selection | The app's own chat UI from the template. Answers often link out to a separate Genie conversation for the underlying query |
| **Who maintains the UI** | The platform | The engineer: the chat front end is part of the app they deploy and update |
| **Access setup** | Grant the agent to a role; data access follows the user's existing permissions | App permissions and SSO, plus service-principal grants on every resource the agent uses |

Sources: [CoWork iOS GA](https://docs.snowflake.com/en/release-notes/2026/other/2026-07-13-snowflake-cowork-ios-mobile-app-ga), [Genie on mobile](https://docs.databricks.com/aws/en/genie-one/mobile), [Genie One](https://docs.databricks.com/aws/en/genie-one/), [agent template chat UI](https://docs.databricks.com/aws/en/agents/custom-agents/author-agent).

### 5. Sessions and memory: built into the platform vs assembled by the engineer

Both platforms keep conversation state and long-term memory in managed storage. The difference is **who sets it up and keeps it working**. On Snowflake it's part of the agent and CoWork, with nothing to configure. On Databricks the stores exist, but the engineer provisions them, binds them to the agent, wires them into the code, and builds the process that turns conversations into memory.

| | Snowflake: Cortex Agent + CoWork | Databricks: Agent Bricks |
|---|---|---|
| **Conversation history (sessions)** | **Built in.** Cortex Agents keep each conversation as a managed thread: messages stored server-side, long threads compacted automatically, kept for 180 days of inactivity. CoWork uses threads automatically; apps get them through the Threads API or Agent SDK | **Engineer-provisioned.** A managed session store (Lakebase) must be created, bound to the agent (`agentbricks sessions bind`) and deployed. Without one, the template keeps history in an in-process store that is lost on restart and not shared across app replicas |
| **Long-term memory** | **On by default.** CoWork injects relevant durable context (preferences, decisions, business rules learned earlier) into each new conversation. One admin parameter, `ENABLE_AGENT_MEMORY`, turns it off for an account or user | **Engineer-provisioned.** A managed memory store must be created, bound (`agentbricks memory bind`), redeployed, and granted to the app's service principal. The agent code passes each user's actor ID to keep memories separate |
| **Learning from past conversations** | Automatic | A **memory pipeline** must be created to distil the session store into the memory store. It runs only when started, on demand or on a schedule the engineer sets |
| **Local development** | Same managed behaviour in every surface | `agentbricks dev` doesn't connect to memory or session stores |
| **Who owns it** | Platform | Databricks runs the stores; the **engineer owns provisioning, binding, permissions, actor identity, the pipeline and the code that reads and writes state** |
| **In this project** | Every CoWork request had memory injected (trace span `UserMemoryInjection`, 2 `context` items); no setup was done | **No session or memory stores existed or were bound** (`agentbricks sessions stores list`, `memory stores list`: 0 items), so every chat started cold |

**How this affected the results**

| | Snowflake | Databricks |
|---|---|---|
| **Business context** | Rules learned once (plant region, contract grace days, unplanned-only downtime) carried into every new chat without being asked | Each chat re-derived its definitions from the generated metric view: supplier region, the `is_late` flag, five different "exposure" definitions (see Observations 1–3) |
| **Accuracy** | 55 of 56 correct first time in CoWork. The same agent through the REST API, with no memory injected, scored 3 of 15 on Q01–Q15 | 26 of 56 correct first time |
| **Tool calls and latency** | Rarely needed to look up rules again: 2 tool calls and under 30 s for exposure questions (Q35, Q36) | Had to rediscover rules from the contracts when it did apply them: 10–11 tool calls and 161–251 s (Q35, Q36) |

Getting the Snowflake behaviour on Databricks would take a session store, a memory store, binding both, a redeploy, store permissions, actor-ID handling in `agent.py`, and a scheduled memory pipeline. That is all engineering work, and it needs maintaining as the agent changes.

Sources: [Cortex Agents threads](https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-agents-threads), [Memory in CoCo and CoWork (`ENABLE_AGENT_MEMORY`)](https://docs.snowflake.com/en/user-guide/cortex-code/memory), [Databricks agent memory and sessions](https://docs.databricks.com/aws/en/agents/custom-agents/stateful-agents), [Databricks memory pipelines](https://docs.databricks.com/aws/en/agents/agent-memory/memory-pipelines), [Agent Bricks CLI](https://docs.databricks.com/aws/en/agents/custom-agents/agent-bricks-cli).

### Who owns what

| Responsibility | Snowflake | Databricks |
|---|---|---|
| Semantic layer correctness | Platform generates the full model; engineer reviews | Engineer must find and fix what the generator hid or got wrong |
| Business context hidden in the data | Visible to the agent through the full model (including grace days and raw dates), the contracts and memory | Must be known in advance and hand-encoded in measures and instructions |
| Retrieval infrastructure | Platform (one managed service) | Engineer (endpoints, index sync, wrapper function, grants) |
| Agent orchestration and model integration | Platform | Engineer (code, API compatibility, redeploys) |
| Versioning and rollback | Platform | Engineer |
| Observability | Platform | Engineer wires it up |
| Conversation history (sessions) | Platform (managed threads, automatic compaction) | Engineer (create, bind and grant a session store; otherwise in-process only) |
| Long-term memory and learning from use | Platform (on by default in CoWork) | Engineer (create, bind and grant a memory store; build and schedule a memory pipeline; pass actor IDs) |
| End-user chat UI (web and mobile) | Platform (CoWork) | Engineer (deploy and maintain a Databricks App; only Genie Agents are native in Genie One) |
| Keeping it current as data and models change | Mostly the platform | Engineer: re-check the view after every regeneration, redeploy after every code or model change |

### Stack stability

Databricks moved Supervisor Agent (GA February 2026) and Knowledge Assistant to legacy in October 2026, and ended the Supervisor API (beta April 2026) on September 30, 2026. Its recommended path is now the code-first Agent Bricks CLI tested here, a change roughly 6–8 months after those products launched. Customers who built on the declarative products have to rebuild as code they own. The Snowflake stack used here (Semantic View, Cortex Analyst, Cortex Search, Cortex Agent) needed no migration during this project.

## Results (all 56 questions)

| | Snowflake Cortex Agent | Databricks Agent Bricks |
|---|:---:|:---:|
| Correct first time (Y) | **55 / 56 (98%)** | 26 / 56 (46%) |
| Correct after a neutral follow-up (Y2) | 1 | 11 |
| Wrong (N) | **0** | 19 |
| **Weighted score** (Y = 1, Y2 = 0.5) | **55.5 / 56 (99%)** | 31.5 / 56 (56%) |
| Median / mean latency | **19.4 s / 20.3 s** | 42.8 s / 59.7 s |
| Slowest answer | **37.6 s** | 250.6 s |
| Mean / max tool calls per answer | **2.1 / 4** | 2.4 / 11 |
| Answers that needed a contract search | 3 (Q45, Q46, Q48) | 10 (Q01, Q35, Q36, Q38, Q45, Q46, Q48, Q54–Q56) |

| Pattern | Snowflake Y · Y2 · N | Databricks Y · Y2 · N | Snowflake median latency | Databricks median latency | Snowflake mean tool calls | Databricks mean tool calls |
|---|:---:|:---:|---:|---:|---:|---:|
| P1: Ambiguous or missing dimensions (Q01–Q18) | **18 · 0 · 0** | 5 · 2 · 11 | **19.9 s** | 41.2 s | 1.9 | 1.9 |
| P2: Business rule vs generated measure (Q19–Q33) | **14 · 1 · 0** | 4 · 6 · 5 | **16.0 s** | 41.6 s | 2 | 1.7 |
| P3: Aggregation grain (Q34–Q43) | **10 · 0 · 0** | 6 · 1 · 3 | **21.6 s** | 45.3 s | 2 | 3.5 |
| P4: Look-alike entities (Q44–Q48) | **5 · 0 · 0** | 4 · 1 · 0 | **23.7 s** | 76.6 s | 2.8 | 3 |
| P5: Absence and self-explanation (Q49–Q56) | **8 · 0 · 0** | 7 · 1 · 0 | **19.9 s** | 82.2 s | 2.2 | 3.5 |

Snowflake was right first time on every question except Q25 and was faster at the median in every pattern, by 2–4×. Databricks' best patterns (P4, P5) were the ones where the question itself names the rule or the entity; its weakest (P1, P2) were where it had to infer business context the generated metric view doesn't hold.

## Observations

### 1. "Late" means past the contract grace period, not the `is_late` flag
- **Snowflake** applied each supplier's contract grace days every time and explained the gap to the flag (Q03, Q07, Q11, Q14–Q23, Q31, Q37, Q38, Q44). Q19: *"I used the contract grace days because they're the agreed tolerance in each supplier contract, so they're the right basis for penalties. The system's late flag counts 60 more orders."*
- **Databricks** counted the generated `is_late` / `late_pos` measure (Q02, Q03, Q07, Q08, Q10, Q15, Q17–Q23, Q31, Q37, Q38, Q44). Later in P2 it started naming the risk but still didn't compute the contract figure. Q22: *"It uses the data's own 'late' flag. It doesn't check whether a delivery was still within a supplier's contract grace period."*
- **Why:** Snowflake's semantic view exposes `CONTRACT_GRACE_DAYS` and the raw dates, and CoWork memory carried the rule between chats. Genie's metric view exposes neither the grace days nor day-level dates, and its only "late" measure (`late_pos`) is the flag. The Databricks agent could get the rule only by searching the contracts, which it did on 10 of 56 questions.

### 2. "Region" means the plant's region
- **Snowflake** led with plant region or gave both readings with the plant figure (Q01–Q12). Q01: *"'APAC' here means orders and downtime at APAC plants, not suppliers based in APAC."*
- **Databricks** defaulted to supplier region (Q01–Q03, Q06, Q07, Q10, Q12) and did so in its own SQL. Q12: `AND s.supplier_region = 'AMER'`, giving 4 suppliers instead of 12.
- **Why:** both layers expose plant and supplier region, so this was the agent's choice. Snowflake's agent picked plant region and said so, helped by business context carried in CoWork memory (section 5). The Databricks agent started each chat with no carried context and defaulted to supplier region.

### 3. "Financial exposure" stayed one definition on Snowflake; Databricks used five
- **Snowflake** always used late-delivery value + unplanned downtime (Q01, Q04, Q05, Q34–Q37).
- **Databricks** changed definition from question to question: contract definition by supplier region (Q01), total downtime only (Q04, Q34), unplanned downtime only (Q05), contract definition with a force-majeure carve-out (Q35, Q36), flag-based late value (Q37). Q04: *"it's the total cost of downtime, meaning downtime hours × cost per hour."*
- **Why:** with no stable definition in its semantic layer or memory, each answer depended on which generated measure Genie picked.

### 4. Downtime that counts is unplanned
- **Snowflake** split planned and unplanned without being asked (Q24, Q26, Q27, Q28); it missed this once (Q25) but offered the split. Q26: *"Unplanned: $1,548,100 from 23 events… about 65% of the total."*
- **Databricks** gave the combined total and offered the split as a next step (Q24–Q28). Q28: *"That number adds up all downtime records for the plant, both planned and unplanned."*

### 5. No unrequested date filters
- **Databricks**'s data tool added a 2025-only filter the user didn't ask for (Q02, Q03, Q06, Q10, Q16–Q20, Q31, Q37). Q37: *"The data tool limited the figures to 2025 (Jan 1 to Dec 31) on its own."* It sometimes re-ran without the filter (Q24, Q25, Q29, Q41), which adds latency.
- **Snowflake** used all available dates throughout.

### 6. Reading the contracts: Snowflake by default, Databricks occasionally and at high cost
- **Databricks** called `search_contracts` on 10 questions (Q01, Q35, Q36, Q38, Q45, Q46, Q48, Q54–Q56). Outside the questions that explicitly ask about the contract or the flag (Q45, Q54–Q56), these were the only answers where it applied contract rules. Those turns averaged about 5 tool calls and up to **11 tool calls and 251 s** (Q35, Q36, Q46, Q48, Q56). Q35: *"Genie's first answer didn't follow this definition, so I had it recalculate."*
- **Snowflake** answered the same questions in 2–4 tool calls and 32 s or less, because the grace days are in its semantic view and the rules were in memory; it searched the contracts only when the question was about contract terms (Q45, Q46, Q48).

### 7. Answering the question that was asked
- Q08 asked for the lowest **value** of late deliveries. Databricks answered with a **count**: *"EMEA had the fewest late deliveries, with 96."* Snowflake gave values for both region readings.

### 8. Where the two were level
- Distinct counts, simple counts and lags (Q09, Q13, Q29, Q30, Q32, Q33, Q39–Q43), resolving the "Monterey" misspelling (Q26), and contract lookups and penalty calculations once the contract was retrieved (Q45, Q46, Q48) were answered correctly by both. On Q47 ("Nortwinds"), Databricks asked which supplier was meant, which also counts as correct.
- **When the question names the rule, Databricks catches up.** Asked directly why the flag and the contract disagree, it gave thorough reconciliations (Q54: the 9 disagreeing PO IDs; Q55: *"573 − 71 + 11 = 513"*; Q56: a table by grace-period band summing to 97). It doesn't apply the same rule unprompted (Observation 1). Absence questions (Q49–Q52) were right on both, though Databricks needed a second query on Q51 after searching for "Monterrey" instead of "Monterrey Plant".
- **Q53 (WAYNE METALS months without late deliveries):** Snowflake applied the grace period and listed six months; Databricks counted any delay and found none, then offered to apply the grace period (Y2).
- On look-alike suppliers, Snowflake treated ACME SUPPLIES / ACME SUPPLY CO and NORTHWIND / NORTHWINDS as separate companies with separate contracts; Databricks repeatedly suggested they might be duplicate records (Q30, Q40).

### 9. Business context carried across chats on Snowflake; every Databricks chat started cold
- **Snowflake** opened every new chat already knowing the business rules from earlier use, because CoWork injected agent memory on each request and kept the conversation as a managed thread. Pattern-opening questions were right first time (Q01, Q19, Q34, Q44, Q49). Q01: *"Total financial exposure at APAC plants is about $7.38M… This is the value of 97 delivered orders that arrived later than the grace days in each supplier's contract."*
- **Databricks** had no session or memory store bound, so each pattern's first question was answered from the metric view's defaults (Q01 supplier region, Q19 flag, Q34 downtime-only exposure). Within a chat it didn't carry its own corrections forward: after applying the contract definition in Q35–Q36 it went back to the flag in Q37. Q37: *"This is the full value (quantity × unit price) of every purchase order marked late."*
- **Why:** sessions and memory are platform features on Snowflake. On Databricks they are opt-in stores the engineer must provision, bind and feed with a memory pipeline (see section 5).
