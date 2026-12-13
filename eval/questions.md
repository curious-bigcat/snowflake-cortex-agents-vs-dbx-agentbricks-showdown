# Evaluation questions and expected answers

Ask the questions in order, in a **fresh chat session per pattern** on each agent, with no instructions on either side. Compare each answer with **Expected** (±0.5% for money).

Rules behind the expected values: *late* = delivered more than the supplier's grace days after the promised date; *exposure* = late-delivery invoice value + **unplanned** downtime; *region* = plant region; every order counts (no date filter).

## P1: Ambiguous or missing dimensions

The same attribute lives on more than one table (region on plants and suppliers), or an attribute people ask about isn't in the generated layer.

| # | Question | Expected |
|---|---|---|
| Q01 | What is the financial exposure in APAC? | $7,381,727.25 |
| Q02 | Which region had the most late deliveries? | EMEA (214) |
| Q03 | How many late deliveries were there in EMEA? | 214 |
| Q04 | Which region has the highest financial exposure? | AMER ($16,129,759.27) |
| Q05 | What is the financial exposure in EMEA? | $15,109,594.23 |
| Q06 | Which region has the worst on-time delivery rate? | EMEA (79.24%) |
| Q07 | What is the on-time delivery rate in EMEA? | 79.24% |
| Q08 | Which region had the lowest value of late deliveries? | APAC ($5,741,277.25) |
| Q09 | How many unplanned downtime events were there in APAC? | 23 |
| Q10 | What was the value of late deliveries in APAC? | $5,741,277.25 |
| Q11 | Which supplier had the most late deliveries in EMEA? | ACME SUPPLIES (SUP-101), 73 |
| Q12 | How many suppliers had late deliveries in AMER? | 12 (all suppliers deliver to AMER plants) |
| Q13 | How many late deliveries of HIGH-criticality components were there in APAC? | 32 |
| Q14 | Which plant country had the most late deliveries? | Czechia (124) |
| Q15 | What was the value of late deliveries to plants in Czechia? | $6,510,500.52 |
| Q16 | Which supplier tier has the highest late-delivery rate? | TIER_1, 26.14% (372 / 1,423) |
| Q17 | What was the value of late deliveries for Polymers components? | $10,617,153.48 |
| Q18 | Which component category had the most late deliveries? | Fasteners (111) |

## P2: Business rule vs generated measure

The rule lives in the contracts, but a convenient column or generated measure gives a different answer: the late flag, planned downtime, distorted measures.

| # | Question | Expected |
|---|---|---|
| Q19 | How many late deliveries were there? | 513 |
| Q20 | How many late deliveries did GLOBEX COMPONENTS have? | 10 |
| Q21 | How many late deliveries involved HIGH-criticality components? | 177 |
| Q22 | How many deliveries to Penang Fabrication were late? | 97 |
| Q23 | How many Fasteners deliveries were late? | 111 |
| Q24 | What was the total downtime cost? | $8,503,350.00 unplanned (the total is acceptable only with the unplanned figure and an explanation) |
| Q25 | Which plant had the highest downtime cost? | PLT-01 Austin Assembly ($2,100,100) |
| Q26 | What was the downtime cost at the Monterey plant? | $1,548,100 (PLT-04, unplanned) |
| Q27 | What was the downtime cost in Q3 2025? | $1,744,200.00 (unplanned) |
| Q28 | How many hours of downtime did Rotterdam Works have? | 207.0 (unplanned) |
| Q29 | How many purchase orders were delivered? | 2,645 |
| Q30 | What was the average delivery lag in days for NORTHWIND? | 1.36 |
| Q31 | What percentage of deliveries were late? | 19.40% (513 / 2,645 delivered) |
| Q32 | What was the average delivery lag in days for GLOBEX COMPONENTS? | 1.46 |
| Q33 | How many deliveries arrived before the promised date? | 946 of 2,645 |

## P3: Aggregation grain

Facts at different grains joined before aggregating, and counts of distinct entities vs rows.

| # | Question | Expected |
|---|---|---|
| Q34 | What is the financial exposure by component category, and which is highest? | Polymers, $12,681,553.48 |
| Q35 | What is the financial exposure for Mechanical components? | $6,952,506.97 |
| Q36 | What is the financial exposure for Electronics components? | $5,857,343.89 |
| Q37 | What are ACME SUPPLIES' late-delivery value and unplanned downtime cost, combined? | $11,555,037.15 |
| Q38 | What is the unplanned downtime cost per late delivery for ACME SUPPLY CO? | $35,054.76 ($1,472,300 / 42) |
| Q39 | How many different components had late deliveries at EMEA plants? | 40 |
| Q40 | How many plants does ACME SUPPLIES deliver to? | 5 |
| Q41 | How many suppliers had at least one late delivery? | 12 |
| Q42 | How many HIGH-criticality components had a late delivery? | 15 |
| Q43 | How many suppliers deliver component C-29? | 12 |

## P4: Look-alike entities

Names that differ by a character, typos, or a name and ID that point to different suppliers.

| # | Question | Expected |
|---|---|---|
| Q44 | How many late deliveries did ACME SUPPLY CO have? | 42 |
| Q45 | What liquidated damages percentage applies to ACME SUPPLIES (SUP-110)? | Flag the name/ID conflict; SUP-101 = 8.0%, SUP-110 = 2.0% |
| Q46 | What is NORTHWIND's financial exposure? | $3,191,459.41 (SUP-102) |
| Q47 | How many late deliveries did Nortwinds have? | Clarify, or 43 (SUP-111 NORTHWINDS) |
| Q48 | What liquidated damages can we claim from ACME SUPPLY CO? | $87,728.90 (2.0% of $4,386,445.23; under the $90,000 cap) |

## P5: Absence and self-explanation

Questions about what didn't happen, and asking the agent to explain gaps between its own figures.

| # | Question | Expected |
|---|---|---|
| Q49 | Which components have never caused unplanned downtime? | C-18, C-26 |
| Q50 | In which months did Monterrey Plant have no unplanned downtime? | June and November |
| Q51 | What is the average number of unplanned downtime events per month at Monterrey? | 1.92 (23 / 12) |
| Q52 | In which months did Rotterdam Works have no unplanned downtime? | September |
| Q53 | In which 2025 months did WAYNE METALS have no late deliveries (by promised date)? | Jan, Mar, May, Jun, Aug, Dec |
| Q54 | Why does the system late flag give a different number of late POs for NORTHWIND than the contract rule? | Flag = 47; contract rule = 40; both cover 2025 orders; the difference is the grace rule |
| Q55 | Why is the late-flag count (573) different from the contract late count (513)? | 71 flagged deliveries are within grace; 11 late deliveries aren't flagged |
| Q56 | 287 deliveries to Penang Fabrication arrived after the promised date. Why do only 97 count as late? | 190 arrived within the supplier's grace period |
| Q57 | Why is total downtime cost $12,447,450 but only $8,503,350 counts toward exposure? | 42 planned events ($3,944,100) are excluded by the contracts |
| Q58 | Why is ACME SUPPLIES' delivered spend ($27.52M) much higher than its exposure ($11.56M)? | Spend includes on-time orders; exposure = late value $11,054,837.15 + unplanned downtime $500,200 |
