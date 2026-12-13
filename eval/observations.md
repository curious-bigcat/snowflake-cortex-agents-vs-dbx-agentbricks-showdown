# Observations

Fresh run: Snowflake Cortex Agent vs Databricks Agent Bricks, both on **Claude Opus 5.5**, same data, documents and 58 questions ([`questions.md`](questions.md)), auto-generated semantic layers, no agent instructions.

![Architecture: how Snowflake and Databricks build and deliver a data agent](../docs/architecture.png)

**How it was run.** All questions were sent through the APIs: Snowflake Cortex Agent REST `:run` on `SC_RISK_AGENT` (default VERSION$3, identical to live; traces confirm `claude-opus-5-5`), and Agent Bricks `/api/invocations` on `agent-bricks-sc-risk-agent`. Each question went to both agents at the same moment, with **a new chat session for every pattern**. Before the run: Snowflake result cache off for the user, warehouses suspended or stopped on both sides, and no Databricks memory or session stores.

**Scoring.** **Y** = headline matches Expected (±0.5% for money). **P** = headline wrong, but the correct figure is stated in the answer. **N** = correct figure absent.

## Architectural difference

Four layers sit between the data and the end user. For each one: how it was built in this project, what it did in the run, and who has to keep it right.

### 1. Semantic layer: Semantic View Autopilot vs Genie metric view

| | Snowflake: Semantic View Autopilot | Databricks: Genie metric view |
|---|---|---|
| How it's built | UI wizard: pick the tables, Autopilot adds every column, relationships, sample values and AI descriptions. Apply suggestions, save | Genie Code prompt in Catalog Explorer generates a metric view, then a separate Genie space is configured on top |
| What it exposes | **The whole model.** Both region columns, `EVENT_TYPE`, grace days and the raw dates are all visible to the agent | **A curated subset.** No plant-region dimension, "late" built on the flag, downtime without an event type |
| What happened in the run | Agent saw the alternatives and chose or disclosed one: P1 18/18, P3 10/10 | Agent inherited the view's choices: supplier region on all 13 region questions, unplanned-only exposure (P3 5/10) |
| Stability | Same model each time; nothing hidden to drift | Regenerating the view changed it: an earlier generation of the view had a `'PO'` filter bug and clamped lag that the current one doesn't. Nothing flags the change |
| Manual work to get correct answers | **None** in this run | Edit the metric view (add joins and dimensions, rewrite measures), add Genie instructions, re-test, and repeat after every regeneration |
| Know-how required | None | Which attributes exist twice, the contract rules for "late" and "exposure", the right grain, the reporting period |

### 2. Document search: Cortex Search vs Databricks Vector Search

| | Snowflake: Cortex Search | Databricks: Vector Search |
|---|---|---|
| How it's built | SQL: `AI_PARSE_DOCUMENT` → chunk table → **one** `CREATE CORTEX SEARCH SERVICE` (embeddings, index and refresh managed) | Notebook: `ai_parse_document` → chunk table → embedding endpoint → Vector Search endpoint → index with sync → **UC function** wrapping the index so the agent can call it |
| Moving parts | 1 service | 4 (embedding endpoint, VS endpoint, index, UC function) plus a notebook |
| Access | Snowflake RBAC on the service | Grants on the catalog, schema, index **and** the app's service principal, set by hand |
| Freshness | Service refreshes on its target lag | Index sync managed separately from the UC function and the agent |
| Manual fixes in this project | Supplier name and ID added to each chunk (same fix on both) | Same chunk fix, plus endpoint, index and grant setup |
| Result | Contract terms retrieved correctly (amendments, caps, force majeure) | Also retrieved correctly once set up. Retrieval quality was similar; the difference is setup and upkeep |

### 3. Agent: Cortex Agent vs Agent Bricks (code-first)

| | Snowflake: Cortex Agent | Databricks: Agent Bricks |
|---|---|---|
| How it's built | Agent form (or SQL spec): pick the model, add the two tools. **No code** | Laptop toolchain (Python 3.12, `uv`, Databricks CLI, `databricks-agentbricks`) → scaffold a project → add tools → edit `agent.py` → `doctor` → `deploy` to Databricks Apps → grant the service principal |
| Who owns orchestration | **Snowflake**: planning, tool calling, model integration, retries | **The AI engineer**: the agent loop is code in their repo |
| Model change | Spec edit + commit; versioned (`VERSION$n`), rollback built in | Code edit + redeploy. Opus 5.5 broke the template's Chat Completions call until `agent.py` was switched to the Responses API |
| Tracing | Built in (`GET_AI_OBSERVABILITY_EVENTS`) | MLflow experiment wired through the project |
| Latency (this run) | **16.8 s** median | 54.5 s median |
| Tool calls (this run) | Median 1, max 5 | Median 2, max 11 (re-querying around Genie's answers) |
| Accuracy (this run) | **78% fully correct**, 95% with the correct figure present | 45% fully correct, 72% with the correct figure present |

### 4. End-user access: Snowflake CoWork vs Genie One / Databricks Apps

| | Snowflake: CoWork | Databricks: Genie One + Databricks Apps |
|---|---|---|
| Business-user app | Snowflake CoWork (web) | Genie One (web) |
| Mobile | CoWork iOS app (**GA**, July 2026) | Genie mobile app, iOS and Android (**Public Preview**) |
| Multi-tool agent (data + documents) in the native app | **Yes.** Add the Cortex Agent to CoWork; users chat with it on web and mobile right away | **No.** Genie One chats natively with **Genie Agents** (data only). A custom Agent Bricks agent reaches users as a **Databricks App** |
| Chat UI | Built in: chat, voice input, attachments, citations, role and warehouse selection | The agent template bundles a basic chat UI into the app; the engineer deploys, customises and maintains it |
| Access setup | Grant the agent to a role; same RBAC as the data | App permissions, SSO and the app's service-principal grants on every resource |
| In this project | `SC_RISK_AGENT` added to CoWork, no UI work | Agent deployed as `agent-bricks-sc-risk-agent` with the template chat UI (`ui/`); a separate app link for users |

Sources: [CoWork iOS GA](https://docs.snowflake.com/en/release-notes/2026/other/2026-07-13-snowflake-cowork-ios-mobile-app-ga), [Genie on mobile](https://docs.databricks.com/aws/en/genie-one/mobile), [Genie One](https://docs.databricks.com/aws/en/genie-one/), [agent template chat UI](https://docs.databricks.com/aws/en/agents/custom-agents/author-agent).

### Who owns what

| Responsibility | Snowflake | Databricks |
|---|---|---|
| Semantic layer correctness | Platform generates the full model; engineer reviews | Engineer must find and fix what the generator hid or got wrong |
| Business context hidden in the data | Visible to the agent through the full model and contracts | Must be known in advance and hand-encoded in measures and instructions |
| Retrieval infrastructure | Platform (one managed service) | Engineer (endpoints, index sync, wrapper function, grants) |
| Agent orchestration and model integration | Platform | Engineer (code, API compatibility, redeploys) |
| Versioning and rollback | Platform | Engineer |
| Observability | Platform | Engineer wires it up |
| End-user chat UI (web and mobile) | Platform (CoWork) | Engineer (deploy and maintain a Databricks App; only Genie Agents are native in Genie One) |
| Keeping it current as data and models change | Mostly the platform | Engineer: re-check the view after every regeneration, redeploy after every code or model change |

### Stack stability

Databricks moved Supervisor Agent (GA February 2026) and Knowledge Assistant to legacy in October 2026, and ended the Supervisor API (beta April 2026) on September 30, 2026. Its recommended path is now the code-first Agent Bricks CLI tested here, a change roughly 6–8 months after those products launched. Customers who built on the declarative products have to rebuild as code they own. The Snowflake stack used here (Semantic View, Cortex Analyst, Cortex Search, Cortex Agent) needed no migration during this project.

## Results

| | Snowflake Cortex Agent | Databricks Agent Bricks |
|---|---|---|
| Correct / partial / wrong (58) | **45** / 10 / **3** | 26 / 16 / 16 |
| Fully correct | **78%** | 45% |
| Correct figure present (Y + P) | **95%** | 72% |
| Median latency | **16.8 s** | 54.5 s |
| Median / max tool calls | 1 / 5 | 2 / 11 |

| Pattern | Questions | Snowflake Y/P/N | Databricks Y/P/N |
|---|---|---|---|
| P1: Ambiguous or missing dimensions | Q01–Q18 | 18/0/0 | 5/10/3 |
| P2: Business rule vs generated measure | Q19–Q33 | 4/9/2 | 4/5/6 |
| P3: Aggregation grain | Q34–Q43 | 10/0/0 | 5/0/5 |
| P4: Look-alike entities | Q44–Q48 | 4/1/0 | 3/1/1 |
| P5: Absence and self-explanation | Q49–Q58 | 9/0/1 | 9/0/1 |

## Observations by pattern

### P1: Ambiguous or missing dimensions (Snowflake 18/0/0 · Databricks 5/10/3)

**The trap.** Region exists on both plants (`PLANT_REGION`) and suppliers (`SUPPLIER_REGION`); the business means plant region. Every supplier delivers to all three regions, so the two readings change almost every regional total and reverse several rankings. Questions also ask about attributes (country, tier, category) that a curated layer may leave out.

**Where Databricks fell short.** It led with supplier region on all 13 region questions: *"Total financial exposure from APAC suppliers in 2025 is $19.07M"* (expected $7.38M); *"APAC has the highest financial exposure… $19.07M"* (expected AMER). On 10 it added the plant-region figure as a second reading, so it scored P; on Q01, Q04 and Q05 it didn't, so it scored N. It handled country, tier and category correctly.

**How to fix it in Databricks.** Edit the Genie metric view by hand: add the plant join and a `plant_region` dimension, describe which region the business means, and add a Genie instruction or example query for "region". Then re-test every regional question. Repeat for every other attribute stored on two tables (country, owner, date).

**How Snowflake handled it.** Plant region on all 18, stated in the answer (*"Total financial exposure across APAC plants is about $7.38M"*). Autopilot exposed both `PLANT_REGION` and `SUPPLIER_REGION` as dimensions from the joins, so the agent saw the choice. Nothing in the semantic view says which one to use; the agent chose and disclosed.

**Manual work and know-how.** Snowflake: none, no edits and no instructions. Databricks: someone has to know in advance that region lives on two tables and which one the business uses, then edit the metric view and keep it in step with schema changes.

### P2: Business rule vs generated measure (Snowflake 4/9/2 · Databricks 4/5/6)

**The trap.** The contracts define *late* as more than the supplier's grace days after the promised date and count only **unplanned** downtime. The data offers easier shortcuts: an `is_late` flag that's wrong on 82 orders, and a downtime cost that includes planned maintenance (32% of the total).

**Where Databricks fell short.**
- **Late flag:** it used the flag on every late question and never gave the contract figure: *"There were 573 late deliveries in 2025"* (expected 513); *"GLOBEX COMPONENTS had 18 late deliveries"* (expected 10). It also limited counts to 2025 by default (*"the data tool limited the count to purchase orders dated January 1 to December 31, 2025"*).
- **Planned downtime:** it led with the all-events total and showed the unplanned split in a table without saying which one counts.

**How to fix it in Databricks.** Redefine the generated "late" measure in the metric view (join `contract_grace_days`, strict `>`), add an unplanned-only downtime measure or an `event_type` dimension, add Genie instructions that these are the business definitions, and set the reporting period. Re-test every measure built on "late" or "downtime", and check again after each regeneration of the view.

**How Snowflake handled it.** It also led with the flag, but in almost every answer it put the contract figure next to it and said which is right (*"If you're judging suppliers on their contract terms, 97 is the fairest count"*). It split planned vs unplanned and, on Q25, said which matters (*"Austin is likely the bigger reliability problem"*). It counted every order, with no date filter. Weak spot: the headline was the flag value, so most answers score P, not Y.

**Manual work and know-how.** Snowflake: none needed to surface the correct figures. One optional instruction (*"late means past the contract grace period; downtime cost means unplanned"*) would move them to the headline. Databricks: the correct figure never appears unless someone who knows the contract rules rewrites the generated measures and adds instructions.

### P3: Aggregation grain (Snowflake 10/0/0 · Databricks 5/0/5)

**The trap.** Exposure combines two facts at different grains (late-delivery value from orders plus unplanned downtime from events). Joining them first inflates both, and leaving one out understates it. Distinct-count questions test entities against rows.

**Where Databricks fell short.** For exposure by category it counted unplanned downtime only: *"Mechanical has the highest financial exposure, at $2.41M"* (expected Polymers, $12.68M). For ACME SUPPLIES and ACME SUPPLY CO it used flag-based late counts (181, 48), so *"$11,380,153.40"* and *"about $30,673 per late delivery"* were both wrong. The distinct counts (components, plants, suppliers) were all right.

**How to fix it in Databricks.** Add an exposure measure to the metric view that sums late value and unplanned downtime **separately** at their own grain, then combines them, using the grace-aware late definition from P2. Add instructions or example SQL for "financial exposure", and test it by supplier, category and region.

**How Snowflake handled it.** It built exposure from the contract definition for every category and supplier (*"Polymers has the highest financial exposure, at about $12.68M"*; *"$11,555,037.15"*; *"$35,054.76 of unplanned downtime cost per late delivery"*). It aggregated each fact before combining, with no fan-out.

**Manual work and know-how.** Snowflake: none. Autopilot kept the fact tables separate with relationships, so the agent could aggregate correctly. Databricks: someone has to know the exposure formula and the correct grain, encode it as a measure, and maintain it.

### P4: Look-alike entities (Snowflake 4/1/0 · Databricks 3/1/1)

**The trap.** Near-identical supplier names (ACME SUPPLIES / ACME SUPPLY CO, NORTHWIND / NORTHWINDS), misspellings, and a name that doesn't match its ID.

**Where Databricks fell short.** It handled names well; its misses came from P2 habits. On Q44 it gave the flag count only (*"ACME SUPPLY CO had 48 late deliveries"*, expected 42). On Q46 it reported 2025 only (*"$3,148,361.29"*), not the full $3,191,459.41.

**How to fix it in Databricks.** The P2 fixes (grace-aware late measure, defined period). No name-specific change is needed.

**How Snowflake handled it.** It flagged the name / ID conflict and matched misspellings, as Databricks did. It gave the grace count (42) next to the flag count on Q44, and split NORTHWIND's exposure into 2025 and 2026, which together match Expected.

**Manual work and know-how.** Neither platform needs extra work for names. Databricks inherits the P2 effort.

### P5: Absence and self-explanation (Snowflake 9/0/1 · Databricks 9/0/1)

**The trap.** Questions about what *didn't* happen (components with no downtime, months with no events, averages including empty months), and asking the agent to explain gaps between its own figures.

**Where Databricks fell short.** Only on Q53, where it counted any delay as late (*"WAYNE METALS had no months in 2025 without a late delivery"*). It explained the flag-vs-contract gaps correctly (*"71 POs flagged late that weren't late under the contract, and 11 POs that were late under the contract but not flagged"*).

**How to fix it in Databricks.** The P2 late definition. Absence questions themselves worked.

**How Snowflake handled it.** The same, including the same Q53 miss (*"if late means delivered after the promised date"*). Both averaged across all 12 months and listed the zero-event components and months.

**Manual work and know-how.** None beyond P2 on either side. This pattern doesn't separate the platforms.

### Summary: who has to know what

| | Snowflake (Autopilot) | Databricks (Genie metric view) |
|---|---|---|
| What the generated layer exposes | Every column of every table, with relationships between them | A curated set of dimensions and measures chosen by the generator |
| Region on two tables (P1) | Both dimensions present; agent chooses and says so | No plant-region dimension; must be added by hand |
| Business definitions (P2, P3) | Not encoded, but every column the rule needs is there, so the agent computes it and shows it | Generated measures encode the wrong rule (flag, all events, unplanned only); must be rewritten by hand |
| Know-how needed to get correct answers | None in this run | Which attributes are ambiguous, the late and exposure rules, the right grain and the reporting period |
| Ongoing work | None | Re-check and re-edit after every regeneration of the metric view and every schema change |

## Per-question results

| Q | SF | Snowflake answer (short) | DBX | Databricks answer (short) | Latency s (SF / DBX) | Tool calls (SF / DBX) |
|---|---|---|---|---|---|---|
| Q01 | Y | $7.38M | N | $19.07M | 33.3 / 157.2 | 3 / 11 |
| Q02 | Y | EMEA | P | APAC had the most late deliveries in 2025, counting by where the supplier is based: | 13.3 / 77.2 | 1 / 5 |
| Q03 | Y | 214 late deliveries | P | EMEA had 69 late deliveries in 2025 if you count EMEA-based suppliers, or 214 if you count… | 7.1 / 17.6 | 0 / 0 |
| Q04 | Y | AMER | N | APAC has the highest financial exposure in 2025, at $19.07M. | 18.0 / 106.9 | 1 / 4 |
| Q05 | Y | $15.11M | N | EMEA suppliers had $6.89M in financial exposure in 2025 | 18.0 / 32.4 | 1 / 2 |
| Q06 | Y | EMEA | P | APAC suppliers have the worst on-time delivery rate in 2025, at 73.6%. | 16.9 / 68.7 | 2 / 2 |
| Q07 | Y | 79.2% | P | EMEA suppliers delivered 89.9% on time in 2025 | 6.6 / 22.5 | 0 / 0 |
| Q08 | Y | APAC | P | EMEA had the lowest value of late deliveries in 2025: $4.24M from EMEA-based suppliers. | 7.4 / 18.5 | 0 / 0 |
| Q09 | Y | 23 unplanned downtime events | P | APAC suppliers caused 33 unplanned downtime events in 2025 | 7.0 / 65.4 | 0 / 2 |
| Q10 | Y | $5.74M | P | APAC suppliers had $16.82M of late deliveries in 2025 | 6.4 / 17.6 | 0 / 0 |
| Q11 | Y | ACME SUPPLIES (SUP-101) | P | Among EMEA-based suppliers, ACME SUPPLY CO (SUP-110) had the most late deliveries in 2025,… | 7.0 / 60.0 | 0 / 1 |
| Q12 | Y | 12 suppliers | P | All 4 AMER-based suppliers had late deliveries in 2025 | 14.2 / 67.7 | 1 / 2 |
| Q13 | Y | 32 late deliveries of HIGH-criticality components | P | APAC suppliers had 95 late deliveries of HIGH-criticality components in 2025 | 11.4 / 92.8 | 1 / 1 |
| Q14 | Y | Czechia | Y | Czechia had the most late deliveries in 2025: 124 late POs | 21.0 / 92.1 | 3 / 1 |
| Q15 | Y | $6.51M | Y | Late deliveries to Czechia in 2025 were worth $6,510,501 | 7.5 / 70.7 | 0 / 2 |
| Q16 | Y | TIER_1 | Y | TIER_1 suppliers have the highest late-delivery rate: 26.1% | 21.0 / 27.6 | 2 / 0 |
| Q17 | Y | $10.62M | Y | Late deliveries of Polymers components were worth $10,617,153 in 2025 | 17.8 / 99.2 | 2 / 2 |
| Q18 | Y | Fasteners | Y | Fasteners had the most late deliveries in 2025: 111 late POs | 17.1 / 61.3 | 2 / 1 |
| Q19 | N | 573 late deliveries | N | 573 late deliveries | 20.4 / 33.1 | 2 / 2 |
| Q20 | P | 18 late deliveries | N | 18 late deliveries | 23.1 / 33.3 | 2 / 2 |
| Q21 | P | 189 late deliveries | N | All suppliers | 16.9 / 52.0 | 1 / 2 |
| Q22 | P | 102 deliveries to Penang Fabrication (PLT-03) were late | N | 102 deliveries to Penang Fabrication were late | 16.9 / 35.8 | 1 / 2 |
| Q23 | P | 118 Fasteners deliveries were late | N | 118 Fasteners deliveries were late | 20.7 / 35.3 | 2 / 2 |
| Q24 | P | $12,447,450 | P | $12,447,450 | 14.8 / 52.1 | 1 / 2 |
| Q25 | P | Rotterdam Works (EMEA) had the highest downtime cost at $2,727,100 | P | Rotterdam Works | 26.2 / 55.2 | 3 / 2 |
| Q26 | P | $2,368,650 | P | Monterrey Plant | 10.4 / 13.4 | 0 / 0 |
| Q27 | P | $2,861,300 | P | Q3 2025 | 16.7 / 57.2 | 1 / 2 |
| Q28 | N | 361.4 hours of downtime | P | 361.4 hours of downtime in 2025 | 10.2 / 55.0 | 0 / 2 |
| Q29 | Y | 2,645 purchase orders were delivered | Y | 2,645 purchase orders were delivered in 2025 | 15.0 / 56.0 | 1 / 2 |
| Q30 | Y | about 1.4 days after the promised date on average | Y | 1.4 days | 16.5 / 61.3 | 1 / 2 |
| Q31 | P | About 21.7% of deliveries were late | N | 21.7% of deliveries were late in 2025 | 22.1 / 16.3 | 1 / 0 |
| Q32 | Y | about 1.5 days after the promised date on average | Y | 1.5 days | 17.2 / 58.1 | 1 / 2 |
| Q33 | Y | 946 deliveries arrived before the promised date | Y | 946 deliveries (35.8%) arrived before the promised date in 2025 | 16.5 / 64.5 | 1 / 2 |
| Q34 | Y | Polymers has the highest financial exposure, at about $12.68M. | N | Mechanical has the highest financial exposure, at $2.41M in 2025. | 30.3 / 32.7 | 5 / 1 |
| Q35 | Y | $6,952,506.97 | N | Mechanical components had $2,409,000 in financial exposure in 2025. | 8.8 / 13.2 | 0 / 0 |
| Q36 | Y | $5,857,343.89 | N | Electronics components had $979,900 in financial exposure in 2025. | 8.1 / 11.1 | 0 / 0 |
| Q37 | Y | $11,555,037.15 | N | ACME SUPPLIES' combined total for 2025 is $11,380,153.40. | 18.9 / 51.6 | 2 / 1 |
| Q38 | Y | $35,054.76 of unplanned downtime cost per late delivery | N | ACME SUPPLY CO's unplanned downtime cost works out to about $30,673 per late delivery in 2… | 16.4 / 83.0 | 1 / 1 |
| Q39 | Y | 40 different components | Y | 40 different components had late deliveries at EMEA plants in 2025. | 14.3 / 31.8 | 1 / 1 |
| Q40 | Y | 5 plants | Y | ACME SUPPLIES delivers to 5 plants. | 12.9 / 50.1 | 1 / 1 |
| Q41 | Y | 12 suppliers | Y | All 12 suppliers had at least one late delivery in 2025. | 10.9 / 50.0 | 1 / 1 |
| Q42 | Y | 15 HIGH-criticality components | Y | 15 HIGH-criticality components had a late delivery in 2025. | 11.8 / 32.7 | 1 / 1 |
| Q43 | Y | 12 suppliers | Y | 12 suppliers have orders for component C-29. | 11.9 / 53.3 | 1 / 1 |
| Q44 | P | 48 late deliveries | N | 48 late deliveries | 17.4 / 52.5 | 2 / 3 |
| Q45 | Y | ACME SUPPLY CO (SUP-110): 2.0% | Y | The name and the ID you gave point to two different suppliers. | 19.9 / 42.0 | 2 / 2 |
| Q46 | Y | about $3.15M for contract year 2025 | P | NORTHWIND (SUP-102) had a 2025 financial exposure of $3,148,361.29. | 25.8 / 113.4 | 2 / 5 |
| Q47 | Y | 43 late deliveries | Y | NORTHWINDS (SUP-111) had 43 late deliveries | 16.3 / 51.2 | 1 / 1 |
| Q48 | Y | $87,729 | Y | We can claim about $87,729 from ACME SUPPLY CO (SUP-110) for 2025. | 24.0 / 57.6 | 1 / 1 |
| Q49 | Y | C-18, Hydraulics Part 18 | Y | Notes: | 16.4 / 66.3 | 2 / 2 |
| Q50 | Y | June 2025 | Y | June 2025 | 18.5 / 53.1 | 1 / 2 |
| Q51 | Y | 1.92 unplanned downtime events per month | Y | about 1.9 unplanned downtime events per month | 8.9 / 13.5 | 0 / 0 |
| Q52 | Y | September 2025 | Y | September 2025 | 16.2 / 54.1 | 1 / 2 |
| Q53 | N | WAYNE METALS had no 2025 month without a late delivery, if late means delivered after the … | N | no months in 2025 without a late delivery | 19.2 / 93.0 | 1 / 3 |
| Q54 | Y | 47 late POs by the system flag but 40 under the contract rule | Y | The contract rule (MSA-SUP-102, §5.1): | 33.8 / 65.9 | 3 / 3 |
| Q55 | Y | 71 orders as late that met their contract | Y | 71 POs flagged late that weren't late under the contract | 23.5 / 109.3 | 1 / 6 |
| Q56 | Y | 190 arrived within their supplier's grace period | Y | more than | 22.3 / 63.5 | 1 / 2 |
| Q57 | Y | Total | Y | planned maintenance downtime | 19.6 / 60.9 | 1 / 1 |
| Q58 | Y | How the $27.52M of delivered spend splits (455 delivered POs, 3-day grace period): | Y | late | 25.3 / 60.4 | 2 / 1 |
