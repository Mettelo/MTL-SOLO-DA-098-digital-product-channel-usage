# Acceptance criteria — Digital Product Channel Usage

## Data readiness (mandatory)
Open every approved input and inspect ≥5 rows/cells; confirm exact schema, period and grain, correct source and reuse terms, source size/hash, download date, row counts and scope. Save evidence in D1. If download fails, use documented equivalent route or obtain Mettelo approval; no made-up rows or alternate dataset. Pending source packs must not be marked ready.

## Scenario-specific validation

| Test | Pass condition | Evidence |
|---|---|---|
| T1 | 365 unique consecutive timestamps per access, 1,460 records including control; expected project/agent/granularity; views non-negative integer. | Record actual count/value and source or output row/formula; status PASS/FAIL/BLOCKED. |
| T2 | 365 joined dates, difference = sum three channels−all-access exactly; count and magnitude of discrepancies documented; control never included in channel total. | Record actual count/value and source or output row/formula; status PASS/FAIL/BLOCKED. |
| T3 | 12 monthly rows; 3 separate shares sum to 1 within 0.0001 (mobile_share combines web+app); Jan MoM null, subsequent (current−prior)/prior where prior>0. | Record actual count/value and source or output row/formula; status PASS/FAIL/BLOCKED. |
| T4 | Annual shares sum to 1, weekdays/weekends 261/104 days per channel; monthly totals reconcile to annual counts. | Record actual count/value and source or output row/formula; status PASS/FAIL/BLOCKED. |
| T5 | Five source daily values checked; priority channel and peak months reproducible, no user-count or conversion claim. | Record actual count/value and source or output row/formula; status PASS/FAIL/BLOCKED. |

## Sign-off gates
| Gate | Pass condition |
|---|---|
| A1 | D1 actual approved data opened and provenance complete; Q1–Q5 and scope recorded. |
| A2 | D2 same results when rerun from approved inputs; correct grain, filters, missing values and exclusions; no hidden manual steps. |
| A3 | D3 CSV header/order, row coverage and calculations meet [deliverables](DELIVERABLES.md), including `outputs/daily_reconciliation.csv`, `outputs/weekday_weekend.csv`, `outputs/annual_channel_share.csv`; report quantitatively answers all Q1–Q5. |
| A4 | All three charts labelled with units, dates, cohort and source; figures trace to summary; T1–T5 executed, five source checks recorded; no unresolved material discrepancy. |
| A5 | D5 follows the decision rule below with evidence, comparator, practical owner/timeframe/KPI and limitations. |
| A6 | D6 repository is the participant's assigned delivery repository under Mettelo, reviewer has access; tag and SHA match, contributions/attribution complete; no prohibited data committed. |

## Decision rule
Choose the highest annual verified channel share as the primary discovery candidate; note a materially changing or smaller channel if evidence justifies alternative. Identify top three months by total volume and weekday/weekend pattern; recommend two research questions and measurable future UX KPI (e.g. task completion, not derived from current pageviews).

Material gate or test failure blocks sign-off. Unknown, unavailable, suppressed or excluded values must be stated; a BLOCKED test is not a pass. No marks for fictional findings.