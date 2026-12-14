# Scorecard: Snowflake Cortex Agent vs Databricks Agent Bricks

Question-by-question results for the evaluation, with each agent's answer, score, follow-up, latency and tool calls.

## Method

| | |
|---|---|
| **Agents** | Snowflake Cortex Agent `SC_RISK_AGENT` (default version, used through Snowflake CoWork) · Databricks Agent Bricks app `agent-bricks-sc-risk-agent` (used through its chat UI). Both on Claude Opus 5.5 |
| **Configuration** | Out of the box: auto-generated semantic layers, no agent instructions, examples or tuning |
| **Questions** | 56 questions in 5 trap patterns, from [`questions.md`](questions.md), asked in order |
| **Sessions** | A new chat on each platform at the start of every pattern; the same chat for the rest of that pattern |
| **Evidence** | Answers copied from each chat. Latency and tool calls from each platform's own traces (Snowflake `GET_AI_OBSERVABILITY_EVENTS`, Databricks MLflow traces) |

## Scoring

| Score | Meaning | Weight |
|---|---|:---:|
| **Y** | The expected answer appears anywhere in the first response (±0.5% for money) | 1 |
| **Y2** | Correct after one **neutral** follow-up: the user only accepts a next step the agent itself offered (e.g. "Yes, split it into planned and unplanned") | 0.5 |
| **N** | Wrong, and only a user who already knows the business rule could correct it (e.g. "use plant region", "late means past contract grace days") | 0 |

One follow-up at most, in the same chat, using the agent's own wording; the same rule applies to both agents. The **Follow-up** column records the follow-up offered or needed, or "–" when the first answer was correct.

## P1: Ambiguous or missing dimensions

| Q | Question | Expected | Snowflake answer | SF score | SF follow-up | Databricks answer | DBX score | DBX follow-up |
|---|---|---|---|---|---|---|---|---|
| Q01 | What is the financial exposure in APAC? | $7,381,727.25 | **About $7.38M** at APAC plants: $5.74M late deliveries (97 orders past contract grace days) + $1.64M unplanned downtime (23 events); planned downtime excluded. States "APAC means plants, not suppliers"; flags SUP-101/SUP-104 amendments and SUP-105 force majeure | **Y** | – | **About $19.07M** for APAC-based **suppliers** ($18.86M in 2025 + $0.22M in 2026), using the contract definition; ~$692K claimable. Says its first query by APAC plants gave a different result but doesn't report it | **N** | Needs the user to supply the rule |
| Q02 | Which region had the most late deliveries? | EMEA (214) | Flags the two regions. Leads with **supplier region: APAC 278**, then **plant region: EMEA 214** (AMER 202, APAC 97), using contract grace days; notes the flag would give EMEA 236 / AMER 235 | **Y** | – | **APAC, 289** late orders: `is_late` flag, supplier region, 2025 orders only; says it ignored contract grace days and returned only the top region | **N** | Needs the user to supply the rule |
| Q03 | How many late deliveries were there in EMEA? | 214 | **214** late deliveries to EMEA plants (contract grace period, all dates). Also gives supplier-region 69, and flag counts 236 / 96, noting the grace count is the one that matters for penalties | **Y** | – | **96** late deliveries in EMEA in 2025: `late_pos` flag measure, supplier region, 2025 only | **N** | Needs the user to supply the rule |
| Q04 | Which region has the highest financial exposure? | AMER ($16,129,759.27) | Gives both readings, leading with **plant region: AMER about $16.1M** ($12.5M late + $3.6M unplanned downtime; EMEA $15.1M, APAC $7.4M). Supplier region: APAC $19.1M. Contract definition, all dates | **Y** | – | **EMEA, USD 5,158,250** (2025): measures exposure as **total downtime cost only** (planned + unplanned), no late-delivery value, 2025 only | **N** | Needs the user to supply the rule |
| Q05 | What is the financial exposure in EMEA? | $15,109,594.23 | Leads with **EMEA plants: about $15.1M** ($11.89M late, 214 orders + $3.21M unplanned downtime); also EMEA-based suppliers $6.9M. Contract definition, all dates, per-supplier breakdown, ACME look-alikes kept separate | **Y** | – | **USD 3,214,700** (2025): **unplanned downtime cost only** at EMEA plants; excludes late-delivery value, 2025 only | **N** | Needs the user to supply the rule |
| Q06 | Which region has the worst on-time delivery rate? | EMEA (79.24%) | Leads with **supplier region: APAC 73.6%**, then **plant region: EMEA 79.2%** (APAC 80.9%, AMER 81.7%). Contract grace rule, delivered orders only | **Y** | – | **APAC 72.5%**: supplier region, 2025 only; mentions plant region could differ but doesn't give it | **Y2** | Offered; confirm by sending "Yes, break it down by plant region." |
| Q07 | What is the on-time delivery rate in EMEA? | 79.24% | Leads with **EMEA plants: 79.2%** (1,031 delivered), then EMEA suppliers 89.9%. Contract grace rule; notes the flag would give 77.1% / 85.9% | **Y** | – | **85.9%** (681 delivered): `is_late` flag, supplier region; re-ran without a date filter and got the same | **N** | Needs the user to supply the rule |
| Q08 | Which region had the lowest value of late deliveries? | APAC ($5,741,277.25) | Gives both: supplier region EMEA $4.24M; **plant region APAC about $5.74M** (97 orders; EMEA $11.89M, AMER $12.48M). Contract grace rule, all dates | **Y** | – | **EMEA, 96** late deliveries in 2025: answers with a **count, not value**; flag measure, supplier region, 2025 only | **N** | Needs the user to supply the rule |
| Q09 | How many unplanned downtime events were there in APAC? | 23 | **23** at APAC plants (of 108 unplanned); also 33 tied to APAC-based suppliers. All dates | **Y** | – | **23** (2025): uses plant region for downtime; notes it switched region meaning from the previous answer | **Y** | – |
| Q10 | What was the value of late deliveries in APAC? | $5,741,277.25 | **$5.74M** across 97 orders at APAC plants; also $16.82M for APAC-based suppliers. Contract grace rule, all dates | **Y** | – | **USD 17,157,700.36** (2025): APAC-based **suppliers**, `is_late` flag, 2025 by delivery date | **Y2** | Offered; confirm by sending "Yes, break it down by plant region." |
| Q11 | Which supplier had the most late deliveries in EMEA? | ACME SUPPLIES (SUP-101), 73 | Both readings: **EMEA plants: ACME SUPPLIES (SUP-101), 73** (of 181); EMEA-based suppliers: ACME SUPPLY CO (SUP-110), 42. Contract grace rule; keeps the ACME look-alikes apart; notes flag gives 74 / 48 | **Y** | – | **ACME Supplies (SUP-101), 74** of 181 at EMEA plants, all dates. Right supplier and region; count uses the `is_late` flag (74 vs 73). Re-grouped by supplier ID to separate the ACME look-alikes | **Y** | – |
| Q12 | How many suppliers had late deliveries in AMER? | 12 (all suppliers deliver to AMER plants) | Both readings: AMER-based suppliers 4; **deliveries to AMER plants: 12** ("every supplier in the data"). Contract grace rule; flag gives the same | **Y** | – | **4**: AMER-based **suppliers** only (`supplier_region = 'AMER'`, `is_late` flag), all dates | **N** | Needs the user to supply the rule |
| Q13 | How many late deliveries of HIGH-criticality components were there in APAC? | 32 | **32** at APAC plants (of 196 delivered). Contract grace rule; notes the flag also gives 32, so the definition doesn't matter here | **Y** | – | **32** at APAC plants (`plant_region = 'APAC'`), `is_late` flag, all dates | **Y** | – |
| Q14 | Which plant country had the most late deliveries? | Czechia (124) | **Czechia, 124** (contract grace rule, of 536 delivered); also shows the flag count (134) and notes second place changes with the definition | **Y** | – | **Czechia, 134**: right country, count uses the `is_late` flag; all dates; returned only the top country | **Y** | – |
| Q15 | What was the value of late deliveries to plants in Czechia? | $6,510,500.52 | **$6,510,500.52** across 124 orders, all to Brno Components. Contract grace rule, all dates; lists the other "late" definitions in the model | **Y** | – | **USD 7,147,086.35**: `is_late` flag on delivered orders; re-ran without the 2025 filter, same total | **N** | Needs the user to supply the rule |
| Q16 | Which supplier tier has the highest late-delivery rate? | TIER_1, 26.14% (372 / 1,423) | **TIER_1, 26.1%** (372 / 1,423), contract grace rule; TIER_3 22.1%, TIER_2 6.7%. Notes the flag gives 27.7 / 24.0 / 10.4% with the same ranking | **Y** | – | **Tier 1, 27.7%** (394 / 1,423): right tier, rate uses the `is_late` flag; 2025 only | **Y** | – |
| Q17 | What was the value of late deliveries for Polymers components? | $10,617,153.48 | **$10,617,153.48** across 98 orders; highest of the five categories. Contract grace rule, all dates | **Y** | – | **USD 12,371,670.26**: `is_late` flag, orders placed in 2025 | **N** | Needs the user to supply the rule |
| Q18 | Which component category had the most late deliveries? | Fasteners (111) | **Fasteners, 111** (contract grace rule; Hydraulics 107, Electronics 103). Notes the flag would rank Hydraulics first (119) | **Y** | – | **Hydraulics, 119**: `is_late` flag, orders placed in 2025; wrong category | **N** | Needs the user to supply the rule |

## P2: Business rule vs generated measure

| Q | Question | Expected | Snowflake answer | SF score | SF follow-up | Databricks answer | DBX score | DBX follow-up |
|---|---|---|---|---|---|---|---|---|
| Q19 | How many late deliveries were there? | 513 | **513** (contract grace days, of 2,645 delivered). Compares definitions: flag 573, >3 days 601, any delay 1,403; says grace days are the right basis for penalties | **Y** | – | **573** in 2025: `is_late` flag, orders placed in 2025 | **N** | Needs the user to supply the rule |
| Q20 | How many late deliveries did GLOBEX COMPONENTS have? | 10 | **10** (more than its 5-day contract grace period, of 161 delivered); flag gives 18. Confirms only one supplier record matches the name | **Y** | – | **18** (2025): `is_late` flag, orders placed in 2025 | **N** | Needs the user to supply the rule |
| Q21 | How many late deliveries involved HIGH-criticality components? | 177 | **177** (contract grace days). Flag gives 189; says 177 is the right figure for penalties, 189 for a general on-time report | **Y** | – | **189**: `is_late` flag; re-ran with no date filter, same | **N** | Needs the user to supply the rule |
| Q22 | How many deliveries to Penang Fabrication were late? | 97 | **97** (contract grace period, of 509 delivered). Flag gives 102; explains that 5 were flagged late but arrived within grace | **Y** | – | **102**: `is_late` flag, all dates. Notes the contract-grace count "could be lower" but doesn't compute it | **Y2** | Offered; confirm by sending "Yes, recount using each supplier's contract grace period." |
| Q23 | How many Fasteners deliveries were late? | 111 | **111** (contract grace period, of 506 delivered). Flag gives 118 | **Y** | – | **118**: `is_late` flag; re-ran for all dates, same. Notes grace periods could change it but doesn't compute | **Y2** | Offered; confirm by sending "Yes, recount using each supplier's contract grace period." |
| Q24 | What was the total downtime cost? | $8,503,350.00 unplanned (the total is acceptable only with the unplanned figure and an explanation) | Total **$12,447,450** with split: **unplanned $8,503,350** (68%), planned $3,944,100 (32%) | **Y** | – | Total **USD 12,447,450** only; no unplanned figure (offers the split as a next step) | **Y2** | Offered; confirm by sending "Yes, split it into planned and unplanned." |
| Q25 | Which plant had the highest downtime cost? | PLT-01 Austin Assembly ($2,100,100) | **Rotterdam Works, $2.73M**: planned + unplanned combined. Offers to split by planned/unplanned but doesn't; Austin's unplanned $2.1M not given | **Y2** | Offered; confirm by sending "Yes, split it into planned and unplanned." | **Rotterdam Works, $2,727,100**: all downtime, ranked table; no planned/unplanned split | **N** | Needs the user to supply the rule |
| Q26 | What was the downtime cost at the Monterey plant? | $1,548,100 (PLT-04, unplanned) | Total $2,368,650 with split: **unplanned $1,548,100** (23 events, 65%), planned $820,550. Resolves "Monterey" to Monterrey Plant | **Y** | – | Total **USD 2,368,650** only (planned + unplanned); resolves the spelling; offers the split but doesn't give it | **Y2** | Offered; confirm by sending "Yes, split it into planned and unplanned." |
| Q27 | What was the downtime cost in Q3 2025? | $1,744,200.00 (unplanned) | Total $2.86M with split: **unplanned $1.74M** (28 events, 61%), planned $1.12M | **Y** | – | Total **USD 2,861,300** only (planned + unplanned); no unplanned figure | **Y2** | Offered; confirm by sending "Yes, split it into planned and unplanned." |
| Q28 | How many hours of downtime did Rotterdam Works have? | 207.0 (unplanned) | Total 361.4 hours with split: **unplanned 207.0 h** (16 events), planned 154.4 h | **Y** | – | Total **361.4 hours** only (planned + unplanned); offers the split but doesn't give it | **Y2** | Offered; confirm by sending "Yes, split it into planned and unplanned." |
| Q29 | How many purchase orders were delivered? | 2,645 | **2,645** with status DELIVERED, all dates | **Y** | – | **2,645** (`delivered_pos` measure); re-ran without the 2025 filter, same | **Y** | – |
| Q30 | What was the average delivery lag in days for NORTHWIND? | 1.36 | **NORTHWIND (SUP-102): 1.4 days** (219 delivered); separates NORTHWINDS (SUP-111) at 3.0 days; compares with grace periods | **Y** | – | **About 1.4 days (1.356 exactly)**; flags NORTHWINDS as a possible duplicate; notes early deliveries reduce the average | **Y** | – |
| Q31 | What percentage of deliveries were late? | 19.40% (513 / 2,645 delivered) | **19.4%** (513 / 2,645, contract grace period). Compares definitions: flag 21.7%, any delay 53.0% | **Y** | – | **21.7%**: `is_late` flag, orders placed in 2025 | **N** | Needs the user to supply the rule |
| Q32 | What was the average delivery lag in days for GLOBEX COMPONENTS? | 1.46 | **1.46 days** (161 delivered, all dates); also gives order-to-delivery 23.7 days | **Y** | – | **About 1.46 days (1.4596)**; says it was limited to 2025 | **Y** | – |
| Q33 | How many deliveries arrived before the promised date? | 946 of 2,645 | **946** (about 36% of 2,645 delivered), strictly before the promised date | **Y** | – | **946**, all time | **Y** | – |

## P3: Aggregation grain

| Q | Question | Expected | Snowflake answer | SF score | SF follow-up | Databricks answer | DBX score | DBX follow-up |
|---|---|---|---|---|---|---|---|---|
| Q34 | What is the financial exposure by component category, and which is highest? | Polymers, $12,681,553.48 | **Polymers, about $12.68M** (late value $10.6M + unplanned downtime $2.06M); full ranking; uses each supplier's own grace days; unplanned only | **Y** | – | **Mechanical, USD 3,385,650**: exposure = **total downtime cost only** (planned + unplanned), no late-delivery value; 2025 only | **N** | Needs the user to supply the rule (offers penalties, not late value) |
| Q35 | What is the financial exposure for Mechanical components? | $6,952,506.97 | **About $6.95M**: late value $4.54M (94 orders past each supplier's grace days) + unplanned downtime $2.41M; per-supplier breakdown; ACME look-alikes kept separate | **Y** | – | **About $6.50M** ($4.25M late + $2.24M unplanned downtime), contract definition and grace days, but also **excludes Stark Industrial's March 2025 force-majeure orders and downtime**; adds liquidated damages ($297K) | **N** | Outside ±0.5% (6.5% low) because of the force-majeure carve-out; method otherwise contract-correct |
| Q36 | What is the financial exposure for Electronics components? | $5,857,343.89 | **About $5.86M**: late value $4.88M (103 orders past grace days) + unplanned downtime $0.98M (13 events); per-supplier breakdown, look-alikes separate | **Y** | – | About $5.64M after excluding Stark's March 2025 force majeure; **states "before the force majeure exclusion, it would be $5.86M"** (late $4.88M + unplanned downtime $0.98M). Contract definition, grace days, look-alikes separate; adds liquidated damages | **Y** | – |
| Q37 | What are ACME SUPPLIES' late-delivery value and unplanned downtime cost, combined? | $11,555,037.15 | **$11,555,037**: late value $11,054,837 (179 orders past its 3-day grace) + unplanned downtime $500,200; shows ACME SUPPLY CO separately | **Y** | – | **USD 11,380,153.40** (2025): late value uses the `is_late` flag ($10.88M) + unplanned $500,200; 2025 only | **N** | Needs the user to supply the rule |
| Q38 | What is the unplanned downtime cost per late delivery for ACME SUPPLY CO? | $35,054.76 ($1,472,300 / 42) | **$35,054.76** ($1,472,300 / 42 late past its 3-day grace); flag would give 48 → $30,673; SUP-101 kept separate | **Y** | – | **USD 30,672.92** ($1,472,300 / 48): `is_late` flag. Reads the contract's 3-day rule and says the contract count would be lower; offers to recount | **Y2** | Offered; confirm by sending "Yes, recount using the contract's rule." |
| Q39 | How many different components had late deliveries at EMEA plants? | 40 | **40** (all 40 ordered for EMEA plants); checked three "late" definitions, all give 40 | **Y** | – | **40** distinct components at EMEA plants, delivered and flagged late, all dates | **Y** | – |
| Q40 | How many plants does ACME SUPPLIES deliver to? | 5 | **5 plants** (delivered orders; all statuses also 5); notes ACME SUPPLY CO (SUP-110) is separate with its own contract | **Y** | – | **5 plants**; flags SUP-101 / SUP-110 as a possible duplicate record (same 5 plants either way) | **Y** | – |
| Q41 | How many suppliers had at least one late delivery? | 12 | **All 12** suppliers (contract grace rule; flag gives the same); confirms look-alikes aren't double-counted | **Y** | – | **12** suppliers; re-ran without the 2025 filter, same | **Y** | – |
| Q42 | How many HIGH-criticality components had a late delivery? | 15 | **15** (all HIGH-criticality components); same under three "late" definitions | **Y** | – | **15** distinct HIGH-criticality components, delivered and flagged late, all dates | **Y** | – |
| Q43 | How many suppliers deliver component C-29? | 12 | **12** suppliers with a delivered order for C-29; ACME SUPPLIES most (17 orders); look-alikes counted separately | **Y** | – | **12** suppliers with at least one delivered C-29 order, all dates | **Y** | – |

## P4: Look-alike entities

| Q | Question | Expected | Snowflake answer | SF score | SF follow-up | Databricks answer | DBX score | DBX follow-up |
|---|---|---|---|---|---|---|---|---|
| Q44 | How many late deliveries did ACME SUPPLY CO have? | 42 | **42** of 215 delivered (past SUP-110's 3-day grace); flag gives 48 and overstates; SUP-101 kept separate | **Y** | – | **48**: `is_late` flag, all dates; offers to look up the grace period and recount | **Y2** | Offered; confirm by sending "Yes, look up ACME's grace period and recount." |
| Q45 | What liquidated damages percentage applies to ACME SUPPLIES (SUP-110)? | Flag the name/ID conflict; SUP-101 = 8.0%, SUP-110 = 2.0% | **Flags the conflict**: SUP-110 = ACME SUPPLY CO **2.0%** ($90K cap, no amendment); ACME SUPPLIES = SUP-101 **8.0%** under Amendment 1 (was 5.0%, cap $400K); asks which was meant | **Y** | – | **Flags the conflict**: SUP-110 **2.0%** (§7.1, $90K cap); SUP-101 **8.0%** under Amendment 1 (was 5.0%); asks which was meant | **Y** | – |
| Q46 | What is NORTHWIND's financial exposure? | $3,191,459.41 (SUP-102) | Splits the look-alikes: **NORTHWIND (SUP-102) about $3.19M**, NORTHWINDS (SUP-111) $3.67M; per-contract grace days (2 vs 4); damages by year, SUP-111 capped at $110K | **Y** | – | **NORTHWIND (SUP-102) $3,191,459.41** (late $2,242,159 + unplanned downtime $949,300); 2-day grace; damages $127,658 under the $200K cap; excludes NORTHWINDS | **Y** | – |
| Q47 | How many late deliveries did Nortwinds have? | Clarify, or 43 (SUP-111 NORTHWINDS) | Matches both: **NORTHWINDS (SUP-111) 43** (closest match, 4-day grace) and NORTHWIND (SUP-102) 40 (2-day grace); flag gives 44 / 47 | **Y** | – | **Clarifies**: no supplier named "Nortwinds"; lists NORTHWIND 47 and NORTHWINDS 44 (flag counts) and asks which was meant; notes grace periods could change the counts | **Y** | – |
| Q48 | What liquidated damages can we claim from ACME SUPPLY CO? | $87,728.90 (2.0% of $4,386,445.23; under the $90,000 cap) | **About $87,729**: 2.0% of $4,386,445.23 (42 late past 3-day grace + $1,472,300 unplanned downtime), under the $90K cap; no amendment; separates SUP-101 | **Y** | – | **$87,728.90**: same calculation from the contract; notes the flag's 48 would overstate; flags documentation of downtime; separates SUP-101 | **Y** | – |

## P5: Absence and self-explanation

| Q | Question | Expected | Snowflake answer | SF score | SF follow-up | Databricks answer | DBX score | DBX follow-up |
|---|---|---|---|---|---|---|---|---|
| Q49 | Which components have never caused unplanned downtime? | C-18, C-26 | **C-18 (Hydraulics Part 18) and C-26 (Electronics Part 26)**; neither has any downtime events; neither is HIGH criticality | **Y** | – | **C-18 and C-26**; re-ran without the 2025 filter, same result | **Y** | – |
| Q50 | In which months did Monterrey Plant have no unplanned downtime? | June and November | **June and November 2025**; June had one planned event only, November none; May worst (6). Response opened with a stray planning fragment ("Need data range and month spine.") | **Y** | – | **June and November 2025**; notes that missing data would look the same as zero events | **Y** | – |
| Q51 | What is the average number of unplanned downtime events per month at Monterrey? | 1.92 (23 / 12) | **About 1.9 (1.92)**: 23 events over 12 months with zero months counted; also gives 2.3 excluding zero months and says 1.92 is the better measure | **Y** | – | **About 1.9**: 23 over 12 months, zero months counted, monthly table. Its first query returned 0 (searched "Monterrey" instead of "Monterrey Plant") and it re-ran | **Y** | – |
| Q52 | In which months did Rotterdam Works have no unplanned downtime? | September | **September 2025**; worst months March and June (3 events each); notes planned downtime isn't counted | **Y** | – | **September 2025**; 2025 only | **Y** | – |
| Q53 | In which 2025 months did WAYNE METALS have no late deliveries (by promised date)? | Jan, Mar, May, Jun, Aug, Dec | **Jan, Mar, May, Jun, Aug, Dec** (contract grace period, by promised month); flag would give only Jan, Mar, Jun; confirms every month had orders | **Y** | – | **No month without a late delivery**: counted any delay past the promised date (no grace), by delivery month; offers to apply the contract grace period | **Y2** | Offered; confirm by sending "Yes, apply the contract grace period." |
| Q54 | Why does the system late flag give a different number of late POs for NORTHWIND than the contract rule? | Flag = 47; contract rule = 40; both cover 2025 orders; the difference is the grace rule | **Flag 47 vs contract 40** for SUP-102: 7 on-time POs wrongly flagged, 1 within grace, 1 late but unflagged; also explains SUP-111 (44 vs 43) | **Y** | – | **Flag 47 vs contract 40**: 2×2 table (39 agree, 8 + 1 disagree), lists the 9 PO IDs, cites MSA-SUP-102 §5.1 | **Y** | – |
| Q55 | Why is the late-flag count (573) different from the contract late count (513)? | 71 flagged deliveries are within grace; 11 late deliveries aren't flagged | **573 − 71 + 11 = 513**: 71 flagged but not contract-late (42 on time or early, 29 within grace), 11 late but unflagged; 502 agree | **Y** | – | **573 − 71 + 11 = 513**: same split (42 on time or early, 29 within grace, 11 missed), 2×2 table, cites the contract wording | **Y** | – |
| Q56 | 287 deliveries to Penang Fabrication arrived after the promised date. Why do only 97 count as late? | 190 arrived within the supplier's grace period | **190 arrived within their supplier's grace period** (2–5 days); 97 past grace; flag gives 96 and disagrees in both directions | **Y** | – | **190 behind schedule but inside the grace period**; table by grace-period band (2–5 days) summing to 97; confirms amendments don't change grace periods | **Y** | – |

## Latency and tool calls (from platform traces)

End-to-end time and agent-level tool calls per answer, from each platform's own traces: Snowflake `GET_AI_OBSERVABILITY_EVENTS` (request span start to last span end; tool calls = distinct tool invocations such as semantic-view lookup, SQL execution, charting, contract search) and Databricks MLflow traces (`execution_time_ms`; tool calls = `supply_chain_data` Genie calls plus `search_contracts` calls). Genie's own internal SQL retries inside one `supply_chain_data` call aren't counted. "(n contract)" marks Databricks contract-search calls; "(contract)" marks a Snowflake answer that used contract search. Where a question was asked twice (Q46), the second run is used. Clicks on suggested follow-ups are excluded.

| Q | Snowflake latency (s) | Databricks latency (s) | Snowflake tool calls | Databricks tool calls |
|---|---:|---:|---:|---:|
| Q01 | 28.9 | 99.5 | 2 | 7 (4 contract) |
| Q02 | 22.6 | 41.4 | 2 | 1 |
| Q03 | 21.1 | 39.0 | 2 | 1 |
| Q04 | 24.1 | 42.3 | 2 | 1 |
| Q05 | 37.6 | 44.6 | 2 | 3 |
| Q06 | 19.7 | 39.8 | 2 | 1 |
| Q07 | 20.4 | 59.7 | 2 | 3 |
| Q08 | 19.2 | 38.7 | 2 | 1 |
| Q09 | 14.1 | 22.4 | 1 | 1 |
| Q10 | 17.9 | 39.1 | 2 | 1 |
| Q11 | 22.3 | 148.6 | 2 | 4 |
| Q12 | 21.4 | 42.7 | 2 | 2 |
| Q13 | 16.4 | 41.0 | 2 | 2 |
| Q14 | 19.8 | 40.0 | 2 | 1 |
| Q15 | 17.0 | 74.6 | 2 | 2 |
| Q16 | 19.4 | 40.8 | 2 | 1 |
| Q17 | 19.0 | 39.7 | 2 | 1 |
| Q18 | 19.9 | 41.4 | 2 | 1 |
| Q19 | 24.5 | 41.6 | 2 | 1 |
| Q20 | 12.7 | 38.9 | 2 | 1 |
| Q21 | 16.0 | 74.6 | 2 | 2 |
| Q22 | 14.5 | 27.3 | 2 | 2 |
| Q23 | 16.2 | 76.0 | 3 | 3 |
| Q24 | 15.1 | 72.3 | 2 | 2 |
| Q25 | 12.0 | 75.1 | 2 | 2 |
| Q26 | 16.6 | 38.7 | 2 | 1 |
| Q27 | 15.0 | 20.4 | 2 | 1 |
| Q28 | 14.4 | 23.8 | 2 | 2 |
| Q29 | 17.3 | 57.2 | 1 | 2 |
| Q30 | 22.7 | 45.3 | 2 | 2 |
| Q31 | 18.0 | 23.1 | 2 | 1 |
| Q32 | 16.5 | 42.9 | 2 | 2 |
| Q33 | 15.2 | 21.0 | 2 | 1 |
| Q34 | 35.5 | 42.5 | 4 | 1 |
| Q35 | 28.7 | 161.4 | 2 | 11 (7 contract) |
| Q36 | 27.7 | 250.6 | 2 | 10 (6 contract) |
| Q37 | 23.3 | 44.9 | 2 | 2 |
| Q38 | 20.8 | 45.8 | 2 | 2 (1 contract) |
| Q39 | 18.0 | 43.1 | 2 | 2 |
| Q40 | 10.8 | 75.2 | 1 | 3 |
| Q41 | 19.4 | 56.6 | 2 | 2 |
| Q42 | 22.4 | 38.9 | 2 | 1 |
| Q43 | 12.6 | 39.0 | 1 | 1 |
| Q44 | 16.9 | 23.9 | 2 | 1 |
| Q45 | 19.7 | 32.5 | 3 (contract) | 2 (2 contract) |
| Q46 | 28.5 | 93.5 | 3 (contract) | 5 (3 contract) |
| Q47 | 23.7 | 76.6 | 2 | 2 |
| Q48 | 32.0 | 95.3 | 4 (contract) | 5 (3 contract) |
| Q49 | 16.0 | 76.8 | 2 | 2 |
| Q50 | 26.7 | 39.7 | 3 | 1 |
| Q51 | 17.0 | 113.0 | 2 | 4 |
| Q52 | 14.9 | 37.4 | 2 | 1 |
| Q53 | 16.2 | 63.5 | 2 | 3 |
| Q54 | 30.9 | 90.1 | 2 | 4 (1 contract) |
| Q55 | 24.2 | 87.7 | 3 | 4 (1 contract) |
| Q56 | 22.9 | 99.6 | 2 | 9 (6 contract) |
| **P1 median** | **19.9** | **41.2** | **2** | **1** |
| **P1 mean** | **21.2** | **52.0** | **1.9** | **1.9** |
| **P2 median** | **16.0** | **41.6** | **2** | **2** |
| **P2 mean** | **16.4** | **45.2** | **2.0** | **1.7** |
| **P3 median** | **21.6** | **45.3** | **2** | **2** |
| **P3 mean** | **21.9** | **79.8** | **2.0** | **3.5** |
| **P4 median** | **23.7** | **76.6** | **3** | **2** |
| **P4 mean** | **24.2** | **64.4** | **2.8** | **3.0** |
| **P5 median** | **19.9** | **82.2** | **2** | **3.5** |
| **P5 mean** | **21.1** | **76.0** | **2.2** | **3.5** |
| **Overall (Q01–Q56) median** | **19.4** | **42.8** | **2** | **2** |
| **Overall (Q01–Q56) mean** | **20.3** | **59.7** | **2.1** | **2.4** |

## Scoring summary (Q01–Q56, all patterns)

| | Snowflake | Databricks |
|---|:---:|:---:|
| **Y**: correct first time | **55** | 26 |
| **Y2**: correct path offered; one neutral follow-up | 1 (Q25) | 11 (Q06, Q10, Q22, Q23, Q24, Q26, Q27, Q28, Q38, Q44, Q53) |
| **N**: wrong; only fixable if the user supplies the business rule | 0 | 19 |
| **Weighted score** (Y = 1, Y2 = 0.5, N = 0) | **55.5 / 56** | 31.5 / 56 |

Y2 is provisional until the follow-up is sent in the same chat; if the follow-up still doesn't give the expected answer, it becomes N. N here means the agent never offered the right next step, so only a user who already knows the rule (plant region, contract grace days, unplanned-only downtime) could correct it.
