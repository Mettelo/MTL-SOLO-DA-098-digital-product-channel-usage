# Digital Product Channel Usage

**Project:** MTL-SOLO-DA-098 · **Solo** · Product · digital product analyst · **Level:** beginner–intermediate · **Estimated effort:** 6–8 hours

## 1. The case study

You are the analyst commissioned by the **Digital Product Manager**. A digital product team must decide which access experience deserves optimisation resources by understanding how recorded pageviews vary across desktop, mobile web and mobile app.

**Business decision:** Recommend a channel and specific periods for user-experience investigation backed by usage trends.

This is a simulated business commission using real public data, not a claim of work commissioned by the data publisher. One participant owns all stages; no team, paid cloud service or advanced machine learning is required.

**Scope:** English Wikipedia, daily user pageviews Jan–Dec 2025, desktop/mobile-web/mobile-app; all-access control; pageviews not people, retention or conversions.

## 2. Get the data first

## Exact input files

| Local filename | Official source |
|---|---|
| `desktop.json` | [Open/download](https://wikimedia.org/api/rest_v1/metrics/pageviews/aggregate/en.wikipedia.org/desktop/user/daily/2025010100/2025123100) |
| `mobile-web.json` | [Open/download](https://wikimedia.org/api/rest_v1/metrics/pageviews/aggregate/en.wikipedia.org/mobile-web/user/daily/2025010100/2025123100) |
| `mobile-app.json` | [Open/download](https://wikimedia.org/api/rest_v1/metrics/pageviews/aggregate/en.wikipedia.org/mobile-app/user/daily/2025010100/2025123100) |
| `all-access.json` | [Open/download](https://wikimedia.org/api/rest_v1/metrics/pageviews/aggregate/en.wikipedia.org/all-access/user/daily/2025010100/2025123100) |

**Publisher page:** [Source and documentation](https://doc.wikimedia.org/generated-data-platform/aqs/analytics-api/)

**Fallback:** [Publisher or documented alternative](https://wikitech.wikimedia.org/wiki/Analytics/AQS/Pageviews)

**Expected size/scope:** Four bounded JSON responses, each 365 daily observations.

Click each direct URL. Save displayed JSON as the listed filename using Ctrl+S (not HTML); browsers may download automatically. If using requests, set descriptive User-Agent and real contact. If error, use API docs Pageviews > aggregate, same en.wikipedia.org, user, daily, access, date range. No token expected.

**Required data fields:** items[].project, access, agent, granularity, timestamp (YYYYMMDD00), views.

**Licence and attribution:** Wikimedia aggregate pageview data; consult dataset/API rights and credit Wikimedia. https://foundation.wikimedia.org/wiki/Policy:Terms_of_Use; no article text or user data.

**Data readiness (31 December 2026):** SOURCE ROUTE IDENTIFIED — original payload has not been downloaded or opened in this workspace. Before participant release, Mettelo should validate the download/import and optionally upload a fixed source pack.


Read [download guide](data/DOWNLOAD_GUIDE.md) and [data access verification](data/ACCESS_VERIFICATION.md) before importing. If the file is unavailable, follow the fallback above and contact Mettelo only if both routes fail; do not invent the dataset. Raw data goes in `data/raw/`. 

## 3. Questions to answer

Q1 — Which access channel represents most recorded views?

Q2 — How do channel shares shift over the year?

Q3 — Which months or weekdays differ?

Q4 — Does sum of channels reconcile with all-access?

Q5 — What user-experience investigation should be prioritised?

## 4. How to complete the project

1. Expand JSON items, convert timestamp to date, validate four sets of 365 dates and non-negative counts.
2. Join channel totals to all-access daily control; record any differences rather than forcing values.
3. Aggregate by calendar month and channel; divide sum of channel views by sum of three channel views; compute month-on-month change with Jan null.
4. Compare weekday vs weekend average daily volume, seasonal peaks and channel contribution.
5. Recommend focus channel and research questions; distinguish traffic volume from unique users and impact.

**Illustrative calculation (fictional numbers):** Desktop 40, mobile web 50, app 10 = 100 views; mobile share 60%, not 60% of distinct users.

Recommended tools: Excel/LibreOffice for small CSVs, Power Query for JSON and workbooks, or Python/pandas or SQL. Choose one reproducible workflow; Power BI is optional for visuals, not a requirement.

## 5. Deliverables

| ID | Deliverable and exact submission location | Minimum acceptance |
|---|---|---|
| D1 | `docs/01-discovery/analysis_plan.md` + completed `data/source_manifest.csv` | Decision, Q1–Q5, scope, source URLs, actual download date and version, row counts, exclusions and data limitations. |
| D2 | `analysis/analysis.xlsx`, `analysis/analysis.ipynb` or `analysis/analysis.sql` plus import/run instructions; `data/processed/clean_data.csv` | Repeatable source-to-clean-to-output workflow; cleaned grain: one date × access channel; fields as specified below. |
| D3 | `outputs/summary.csv` + `outputs/report.pdf` (or `report.md`) + editable analysis file | All Q1–Q5 answered with correct values, counts, denominators; three relevant visuals: Monthly stacked shares, daily view trends, weekday/weekend comparison. |
| D4 | `docs/03-validation/test_results.csv` + `outputs/quality_log.csv` | T1–T5 passed or exception justified; at least five traced source checks; corrections/exclusions logged. |
| D5 | `outputs/recommendations.md` | 2–3 decision-ready actions, each with evidence, owner, timeframe, follow-up KPI and limitation. |
| D6 | `submission/FINAL_SUBMISSION.md` | Link to own repo/workspace; run instructions, file links, source credit and self-assessment; no raw restricted files. |

Clean CSV columns: `date,access,views`.

Summary CSV columns: `month,desktop_views,mobile_web_views,mobile_app_views,total_views,mobile_share,desktop_share,mobile_app_share,mom_total_change`.

Quality log columns: `check_id,issue,affected_rows,action,evidence`.


## 6. Acceptance and success

T1 — 365 unique dates per access; expected 1,460 rows including control.

T2 — All agent=user, project=en.wikipedia.org and granularity=daily; validate returned project label.

T3 — No duplication of all-access in totals; flag control variance.

T4 — Monthly shares sum to one subject to rounding; January MoM null.

T5 — Five day or month checks; no unique-user or causality claim.

Success means evidence is complete, traceable, repeatable and actionable. No target business improvement is assumed from historical data. Read [acceptance criteria](project/ACCEPTANCE_CRITERIA.md) and [assessment rubric](project/ASSESSMENT_RUBRIC.md).

## 7. Where to work

- [Getting started](project/GETTING_STARTED.md) and [local build](project/LOCAL_BUILD_GUIDE.md)
- [Business context](project/BUSINESS_CONTEXT.md) and [project brief](project/PROJECT_BRIEF.md)
- [Data sources](data/DATA_SOURCES.md), [download guide](data/DOWNLOAD_GUIDE.md), [source register](data/SOURCE_REGISTER.md)
- [Deliverables](project/DELIVERABLES.md), [traceability](project/REQUIREMENTS_TRACEABILITY.md), [success metrics](project/SUCCESS_METRICS.md)
- [Analysis](analysis/README.md), [outputs](outputs/README.md), [tests](tests/README.md)

## 8. Submission

Use your own authorised workspace/repository; preserve the original Mettelo brief. Complete [submission guide](submission/SUBMISSION_GUIDE.md) and [final submission](submission/FINAL_SUBMISSION.md). Do not share private data, raw restricted files or credentials. Credit Mettelo as the project brief and the original publisher as data source.
