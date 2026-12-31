# Project brief — Digital Product Channel Usage

Commissioner: Digital Product Manager. A digital product team must decide which access experience deserves optimisation resources by understanding how recorded pageviews vary across desktop, mobile web and mobile app.

## Decision
Recommend a channel and specific periods for user-experience investigation backed by usage trends.

## Scope and boundaries
English Wikipedia, daily user pageviews Jan–Dec 2025, desktop/mobile-web/mobile-app; all-access control; pageviews not people, retention or conversions.

## Requirements
Q1 — Which access channel represents most recorded views?

Q2 — How do channel shares shift over the year?

Q3 — Which months or weekdays differ?

Q4 — Does sum of channels reconcile with all-access?

Q5 — What user-experience investigation should be prioritised?

## Required method
1. Expand JSON items, convert timestamp to date, validate four sets of 365 dates and non-negative counts.
2. Join channel totals to all-access daily control; record any differences rather than forcing values.
3. Aggregate by calendar month and channel; divide sum of channel views by sum of three channel views; compute month-on-month change with Jan null.
4. Compare weekday vs weekend average daily volume, seasonal peaks and channel contribution.
5. Recommend focus channel and research questions; distinguish traffic volume from unique users and impact.

## Acceptance
See [criteria](ACCEPTANCE_CRITERIA.md) and [deliverables](DELIVERABLES.md).
