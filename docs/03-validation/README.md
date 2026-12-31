# Validation

Complete test_results.csv and add five manual source spot checks with source row, calculation, expected and actual. Record all issues in outputs/quality_log.csv.

T1 — 365 unique dates per access; expected 1,460 rows including control.

T2 — All agent=user, project=en.wikipedia.org and granularity=daily; validate returned project label.

T3 — No duplication of all-access in totals; flag control variance.

T4 — Monthly shares sum to one subject to rounding; January MoM null.

T5 — Five day or month checks; no unique-user or causality claim.
