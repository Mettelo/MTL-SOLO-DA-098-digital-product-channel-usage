# Digital Product Channel Usage

**Project:** MTL-SOLO-DA-098 · **Solo project**  
**Career focus:** Product analyst / digital analytics analyst · **Stakeholder:** Digital Product Manager

## Business context and problem statement

A digital product team has resources for one discovery sprint to improve the access experience. It knows people use desktop browsers, mobile browsers and mobile apps, but has not consolidated the recorded traffic by channel, month or day type. A count of pageviews is not a count of users and cannot, by itself, establish satisfaction or usability.

## Your assignment

Compare English Wikipedia pageview usage across the three access channels in 2025, identify the channel that merits further product discovery, and specify the usage patterns and questions the product team should investigate.

**Scope:** English Wikipedia daily user-agent pageviews (agent=user) for January–December 2025: desktop, mobile-web and mobile-app, plus all-access for reconciliation only. No individual-user data, conversion, retention or causal claims.

## Data and resources

**Data availability:** The official source is identified; the exact downloaded payload is still pending validation by Mettelo. Use the approved data pack once available or the specified official download if accessible. If neither opens, report the issue before starting.

**How to save the file:** Right-click the exact API link below and choose **Save link as…** (Edge/Chrome on Windows); save with the listed filename. A JSON response opening as text is expected. If the browser will not save the response correctly, use the [file-download commands](data/DOWNLOAD_GUIDE.md#save-the-exact-files-on-windows).

| Save as | Download / source |
|---|---|
| `desktop.json` | [Save file / open](https://wikimedia.org/api/rest_v1/metrics/pageviews/aggregate/en.wikipedia.org/desktop/user/daily/2025010100/2025123100) |
| `mobile-web.json` | [Save file / open](https://wikimedia.org/api/rest_v1/metrics/pageviews/aggregate/en.wikipedia.org/mobile-web/user/daily/2025010100/2025123100) |
| `mobile-app.json` | [Save file / open](https://wikimedia.org/api/rest_v1/metrics/pageviews/aggregate/en.wikipedia.org/mobile-app/user/daily/2025010100/2025123100) |
| `all-access.json` | [Save file / open](https://wikimedia.org/api/rest_v1/metrics/pageviews/aggregate/en.wikipedia.org/all-access/user/daily/2025010100/2025123100) |

Download four JSON responses and retain the `items` records with timestamp, access, project, agent, granularity and views. The query requests user pageviews for English Wikipedia on each day of 2025. Use the first three access series to calculate total and the all-access response as a check. Save the responses as the filenames shown; if the browser displays JSON, save it as JSON, not HTML.

**Publisher:** [Source and documentation](https://doc.wikimedia.org/generated-data-platform/aqs/analytics-api/) · **Alternative access:** [Publisher or documented alternative](https://wikitech.wikimedia.org/wiki/Analytics/AQS/Pageviews). [Detailed download guide](data/DOWNLOAD_GUIDE.md) · [Source/access status](data/ACCESS_VERIFICATION.md).

**Attribution and handling:** Wikimedia aggregate pageview data; consult dataset/API rights and credit Wikimedia. https://foundation.wikimedia.org/wiki/Policy:Terms_of_Use; no article text or user data. Keep restricted or large original inputs outside the delivery repository; provide source links or an approved accessible data path instead.

## Analytical requirements

Your approach is your decision. Your work must address the following questions and evidence requirements:

1. Construct the daily channel series and reconcile the sum of three access channels against all-access; quantify discrepancies instead of hiding them.
2. Compare monthly and annual view totals, channel shares and month-on-month changes. Identify which channel accounts for the largest share and where changes are visible.
3. Identify peak months and compare mean daily traffic on weekdays and weekends by channel. Use date denominators rather than raw weekday/weekend totals alone.
4. Recommend one channel for discovery, with usage evidence, two research questions and an appropriate future user-experience metric that the current dataset cannot measure.

## Tools and approach

You may use any suitable analytical or reporting tools, including Excel, Power BI, Tableau, SQL, Python, R, Google Sheets, or a combination. A dashboard is not mandatory if an analytical report communicates the required evidence clearly. No specific language, software licence, dashboard layout or file format is prescribed. The submitted analytical work must be editable or reproducible with the chosen tools; a screenshot alone is not sufficient.

## Expected deliverables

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

## Acceptance criteria

The project is complete when all three outcomes are present and the following evidence can be reviewed:

- Four comparable daily series cover the requested 365 dates, or missing dates are explicitly reported; only the specified project/agent/access values are used.
- All-access is not added to channel totals. Daily reconciliation and its discrepancies are traceable; three channel shares sum to 100% where usable.
- Monthly and annual totals reconcile, month-on-month changes use valid prior periods, and weekday/weekend averages use the correct day counts.
- The recommendation is supported by pageview evidence and proposes further research; pageviews are not misrepresented as distinct people or user experience outcomes.
- The chosen approach is reproducible or auditable from accessible working files and sources; key figures in the decision product match the analysis. Record representative independent source checks and material limitations in a location the reviewer can identify.
- The submission is accessible to authorised Mettelo reviewers, and no unauthorised personal/restricted material or fabricated result is included.

## How to submit

1. Accept the Mettelo GitHub organisation invitation. Open your assigned delivery repository under [Mettelo](https://github.com/orgs/Mettelo/repositories), or create a **private repository owned by Mettelo** if you have permission. Recommended name: `MTL-SOLO-DA-098-<github-username>`. Use the assigned name if provided. If you cannot select Mettelo as owner, request provisioning rather than using a personal namespace.
2. Complete the analysis in your delivery repository, not in this master challenge. Organise your work so a reviewer can locate the three deliverables, source references, calculations and evidence. The provided folders and CSV headers are optional starting points, not a requirement to create separate files for every check.
3. Include a clear README in your delivery repository with the problem, tools used, source and version/access details, how to reproduce or inspect the analysis, links to the three deliverables, and any limitations or external/AI assistance. Commit your authored work; do not commit restricted or personal source data. Tag the final commit `v1.0-mettelo-submission`.
4. Submit the repository URL, tag and final commit SHA through the designated Mettelo submission channel; ensure Mettelo reviewers can access all necessary materials. See [submission guide](submission/SUBMISSION_GUIDE.md).

---

[Project brief](project/PROJECT_BRIEF.md) · [Deliverables](project/DELIVERABLES.md) · [Assessment rubric](project/ASSESSMENT_RUBRIC.md) · [Data access](data/DOWNLOAD_GUIDE.md) · [Submission guide](submission/SUBMISSION_GUIDE.md)
