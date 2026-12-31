# Analytical requirements — Digital Product Channel Usage

## Assignment
Compare English Wikipedia pageview usage across the three access channels in 2025, identify the channel that merits further product discovery, and specify the usage patterns and questions the product team should investigate.

## Scope
English Wikipedia daily user-agent pageviews (agent=user) for January–December 2025: desktop, mobile-web and mobile-app, plus all-access for reconciliation only. No individual-user data, conversion, retention or causal claims.

## Requirements
1. Construct the daily channel series and reconcile the sum of three access channels against all-access; quantify discrepancies instead of hiding them.
2. Compare monthly and annual view totals, channel shares and month-on-month changes. Identify which channel accounts for the largest share and where changes are visible.
3. Identify peak months and compare mean daily traffic on weekdays and weekends by channel. Use date denominators rather than raw weekday/weekend totals alone.
4. Recommend one channel for discovery, with usage evidence, two research questions and an appropriate future user-experience metric that the current dataset cannot measure.

## Expected evidence
### Deliverable 1 — Channel usage and reconciliation analysis
- A reusable daily channel dataset, daily all-access reconciliation, monthly channel volume/share table, annual channel shares and weekday/weekend comparison. Include dates, channel, views, totals and differences, with missing dates explicitly flagged.
- Keep the all-access control separate from the three contributing channels and document source query parameters.

Acceptable format: an editable workbook, SQL project, notebook/script, BI model, or equivalent working analysis with accessible supporting data or source references.

### Deliverable 2 — Digital channel performance review
- A digital usage dashboard or report presenting monthly channel volumes and shares, annual access mix, peak periods and weekday/weekend patterns. Include the reconciliation outcome and show whether discrepancies affect the interpretation.
- Give a concise comparison of the leading channel with alternatives, including annual view share and noteworthy monthly change.

Acceptable format: dashboard, analytical report or presentation, with supporting figures/tables and an accessible export or preview if the authoring platform requires a licence or login.

### Deliverable 3 — Channel discovery recommendation
- A product discovery recommendation for one channel, with numerical rationale, two specific user-research questions, a proposed UX success measure (e.g. task completion) and the additional data required to measure it.

Acceptable format: concise action brief, written recommendations or a clearly labelled recommendation section within Deliverable 2. The three outcomes must be identifiable; they need not be three separate files.

You may use any suitable analytical or reporting tools, including Excel, Power BI, Tableau, SQL, Python, R, Google Sheets, or a combination. A dashboard is not mandatory if an analytical report communicates the required evidence clearly. No specific language, software licence, dashboard layout or file format is prescribed. The submitted analytical work must be editable or reproducible with the chosen tools; a screenshot alone is not sufficient.

The example headers in templates/ are optional structures. Preserve the analytical meaning and coverage of the deliverables, not a particular CSV header order.