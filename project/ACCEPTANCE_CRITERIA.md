# Acceptance criteria

## Functional tests
T1 — 365 unique dates per access; expected 1,460 rows including control.

T2 — All agent=user, project=en.wikipedia.org and granularity=daily; validate returned project label.

T3 — No duplication of all-access in totals; flag control variance.

T4 — Monthly shares sum to one subject to rounding; January MoM null.

T5 — Five day or month checks; no unique-user or causality claim.

## Definition of done
- AC1: D1 includes exact original source/versions and input fields; all scope decisions documented.
- AC2: D2 workflow can be rerun from the documented inputs; no manual hidden calculations.
- AC3: D3 answers Q1–Q5 numerically, includes intended three visuals and clean/summary schemas; no invented results.
- AC4: D4 records T1–T5 with expected/actual/status and five independently traced values; unresolved material defects block submission.
- AC5: D5 supports the commissioned decision: Recommend a channel and specific periods for user-experience investigation backed by usage trends. Actions include role, timeframe, KPI, evidence and caveat.
- AC6: D6 gives a working project link, attribution, rerun steps and actual limitation disclosure.

A failed check must be corrected or clearly justified; unavailable data is never marked as passed.
