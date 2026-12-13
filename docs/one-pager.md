# Snowflake Cortex Agent vs Databricks Agent Bricks
### One-page summary · supply-chain risk agent · December 2026

> **Bottom line:** On identical data, questions and model, **Snowflake answered 78% of questions fully correctly vs 45% for Databricks, about 3× faster, with no code**, and the agent was usable on web and mobile the same day. Databricks can close part of the gap, but only with ongoing engineering work by someone who knows the data's hidden rules.

---

## 1 · The test

| | |
|---|---|
| **Business question** | *"A major supplier missed delivery dates. Determine the financial exposure, check the contract breach terms, and estimate the penalty we can claim."* |
| **Kept identical** | Data (6 tables, 14 contract PDFs) · 58 questions · model **Claude Opus 5.5** · fresh chat per topic · both agents asked at the same moment |
| **Out of the box** | Auto-generated semantic layers · **no agent instructions, examples or tuning** on either side |
| **Hidden traps** | Region stored on both plants and suppliers · an unreliable `is_late` flag · planned vs unplanned downtime · look-alike suppliers · contract amendments |

## 2 · Headline results

| Metric | Snowflake | Databricks |
|---|:---:|:---:|
| Fully correct answers | **78%** (45 / 58) | 45% (26 / 58) |
| Correct figure somewhere in the answer | **95%** | 72% |
| Wrong answers | **3** | 16 |
| Median response time | **16.8 s** | 54.5 s |
| Tool calls per answer (median / max) | **1 / 5** | 2 / 11 |

## 3 · Where the difference comes from

| Trap type | What the trap tests | Snowflake<br><sub>full · partial · wrong</sub> | Databricks<br><sub>full · partial · wrong</sub> | Why |
|---|---|:---:|:---:|---|
| **Ambiguous dimensions** (18 questions) | "Region" means plant region, not supplier region | **18 · 0 · 0** | 5 · 10 · 3 | Snowflake's semantic layer exposes both columns; Genie's has no plant region, so it defaulted to the supplier's |
| **Business rules** (15) | "Late" = past the contract grace period; exposure counts unplanned downtime only | 4 · **9** · **2** | 4 · 5 · 6 | Both led with the flag, but Snowflake also gave the contract figure in 9 answers; Databricks never did |
| **Aggregation grain** (10) | Exposure = late-delivery value + unplanned downtime, each summed separately | **10 · 0 · 0** | 5 · 0 · 5 | Databricks used downtime only for category exposure, which understated it 3–6× |
| **Look-alike entities** (5) | ACME SUPPLIES vs ACME SUPPLY CO, misspellings | **4 · 1 · 0** | 3 · 1 · 1 | Both handled names; Databricks' misses trace back to the "late" rule |
| **Absence and explanation** (10) | Months or components with no events; explaining gaps | 9 · 0 · 1 | 9 · 0 · 1 | Equal |
| **Total** (58) | | **45 · 10 · 3** | 26 · 16 · 16 | |

**Same question, two answers**

> *"What is the financial exposure in APAC?"* (expected **$7.38M**)
> **Snowflake:** *"Total financial exposure across APAC plants is about **$7.38M** … The figure follows the definition used in the supplier contracts."*
> **Databricks:** *"Total financial exposure from APAC suppliers in 2025 is **$19.07M**."* (wrong region, about 2.6× too high)

## 4 · Four architectural differences (these apply to any use case)

| Layer | Snowflake | Databricks |
|---|---|---|
| **Semantic layer** | **Semantic View Autopilot** generates the *whole* model: every column, relationship and description | **Genie metric view** keeps a *subset*; what's left out is invisible to the agent and can change on regeneration |
| **Document search** | **Cortex Search**: one managed service, one SQL statement, same RBAC as the data | **Vector Search**: embedding endpoint + VS endpoint + index sync + UC function wrapper, plus a setup notebook and grants |
| **Agent** | **Cortex Agent**: no-code; platform owns orchestration, versioning, rollback and tracing | **Agent Bricks**: a Python project (`agent.py`) built on a laptop toolchain and deployed to Databricks Apps; every model or API change means a code edit and redeploy |
| **End-user access** | Add the agent to **Snowflake CoWork** and it's live on **web and the iOS app (GA)**, with voice, attachments and citations | **Genie One** and its mobile app (Preview) are native only for data-only Genie Agents; a multi-tool agent ships as a **separate Databricks App** to deploy and maintain |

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
| **Operations** | Tracing and monitoring | Built in, per answer | MLflow tracing wired through the project |
| | Deployment and hosting | Nothing to deploy | Deploy and run the agent as a Databricks App |
| **End users** | Chat UI on web and mobile | **Platform:** CoWork on web and iOS (GA) | **AI engineer:** deploy, customise and maintain the app's chat UI; only data-only Genie Agents are native in Genie One |

**Fixing Databricks for this use case alone** means hand-editing the metric view to add a plant-region dimension, a grace-period "late" measure, an unplanned-only downtime measure and a correctly grained exposure measure; then adding Genie instructions, re-testing and repeating after each regeneration. **None of this was needed on Snowflake.**

## 6 · Stack stability

| Snowflake | Databricks |
|---|---|
| Semantic View, Cortex Search, Cortex Agent and CoWork used as-is; **no migration** during the project | Supervisor Agent (GA Feb 2026) and Knowledge Assistant moved to **legacy** (Oct 2026); Supervisor API **ended** (Sep 2026). Customers are pushed to rebuild as code |

---

<sub>One run on synthetic data. Scoring: **Y** = headline matches the expected value (±0.5% for money). Full detail: [`eval/observations.md`](../eval/observations.md) · Questions: [`eval/questions.md`](../eval/questions.md) · Diagram: [`architecture.png`](architecture.png)</sub>
