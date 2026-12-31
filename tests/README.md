# Tests

Run structural check with `python scripts/check_inputs.py` from repo root. It is not a substitute for analytical validation. Perform and record:

T1 — 365 unique dates per access; expected 1,460 rows including control.

T2 — All agent=user, project=en.wikipedia.org and granularity=daily; validate returned project label.

T3 — No duplication of all-access in totals; flag control variance.

T4 — Monthly shares sum to one subject to rounding; January MoM null.

T5 — Five day or month checks; no unique-user or causality claim.

Record five independent source spot checks and document any discrepancy before submission.