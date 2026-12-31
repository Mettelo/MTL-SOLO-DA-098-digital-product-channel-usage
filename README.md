# Digital Product Channel Usage

**Project:** MTL-SOLO-DA-098 · **Solo** · Product · digital product analyst · **Level:** beginner–intermediate · **Estimated effort:** 6–8 hours

## 1. The problem you will solve
You are a solo analyst reporting to the **Digital Product Manager** in a simulated commission using real published data.

A digital product manager has resources for one channel discovery sprint. Daily pageview traffic alone cannot reveal user satisfaction, but can identify which access experience has the largest recorded usage and when usage shifts. Compare desktop, mobile web and mobile app over a fixed year and reconcile the combined counts before using them.

**Decision and success outcome:** Choose the highest annual verified channel share as the primary discovery candidate; note a materially changing or smaller channel if evidence justifies alternative. Identify top three months by total volume and weekday/weekend pattern; recommend two research questions and measurable future UX KPI (e.g. task completion, not derived from current pageviews).

**Scope:** English Wikipedia, daily user pageviews Jan–Dec 2025, desktop/mobile-web/mobile-app; all-access control; pageviews not people, retention or conversions.

## 2. Get your data before analysis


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




Follow [exact download and access guide](data/DOWNLOAD_GUIDE.md) and [data access verification](data/ACCESS_VERIFICATION.md). Open approved files, inspect five source rows/cells, record provenance and source fields, then start analysis. Do not use an unapproved substitute. 

## 3. Business questions
Q1. Which channel has the highest annual share of recorded views?

Q2. How do three separate monthly channel shares shift?

Q3. Which three months have largest total views and how do weekdays/weekends differ?

Q4. How many dates reconcile exactly to all-access and what is unmatched volume?

Q5. Which access channel should be researched first and how would future UX be measured?

## 4. How to complete it
1. Download all four JSON files. Excel Power Query: Get Data > From JSON > items > To Table > expand access, timestamp, views; retain project/agent/granularity in quality staging, convert timestamp first eight digits YYYYMMDD to date.
2. Append four tables, group by date/access then pivot access; derive channel_total and difference. Do not fill missing day with zero. Group verified data by YYYY-MM and derive channel shares from sum counts.
3. Weekday: use WEEKDAY(date,2)<=5; average daily counts by channel and day_type. Calculate annual channel share from sums, not average of monthly ratios.

Illustrative example (fictional numbers): Desktop 40, mobile web 50, app 10 = 100 views; mobile share 60%, not 60% of distinct users.

Tools: Excel/Power Query, Python or SQL; one reproducible approach is sufficient. Power BI optional. [Detailed analysis/output specification](project/ANALYSIS_SPECIFICATION.md) and [local build guide](project/LOCAL_BUILD_GUIDE.md).

## 5. Deliverables
| ID | Required files | Specific acceptance evidence |
|---|---|---|
| D1 | `docs/01-discovery/requirements.md`, `data/metadata/SOURCE_MANIFEST.md`, `data/source_manifest.csv` | Stakeholder, decision, Q1–Q5, scope/field mapping; filenames, source/version, retrieval date, size/hash, row counts, five source checks and licence/portal access. |
| D2 | Editable `analysis/analysis.xlsx`, `analysis/analysis.ipynb` or `analysis/analysis.sql`; `data/processed/clean_data.csv`; `docs/02-implementation/method_log.md` | Reproducible from approved source, grain one date × access channel; all filters/formulas/exclusion logic documented. |
| D3 | `outputs/summary.csv`, `outputs/daily_reconciliation.csv`, `outputs/weekday_weekend.csv`, `outputs/annual_channel_share.csv`, `outputs/data_quality.csv`, `outputs/quality_log.csv`, `outputs/report.pdf` or `outputs/report.md` | Exactly specified headers/rows and all five questions answered quantitatively. Three required visuals (below) and source/period/units/denominators labelled. |
| D4 | `docs/03-validation/test_results.csv`, `docs/03-validation/source_spot_checks.csv` | T1–T5 expected, actual, evidence, pass/fail/blocked and disposition; ≥5 independent checks, no unresolved material issue. |
| D5 | `docs/04-handover/recommendation.md` | Apply stated prioritisation rule; actual value, comparator, linked evidence, owner, next step, due date or timeframe, follow-up metric and limitation for each proposed review. |
| D6 | `submission/FINAL_SUBMISSION.md`, `CONTRIBUTIONS.md` | Assigned delivery repository under Mettelo, exact final commit SHA/tag, artifact links, source/AI disclosure and repeatability instructions. |

### Exact CSV outputs

| Path | Columns in order | Grain/required coverage |
|---|---|---|
| `data/processed/clean_data.csv` | `date,access,views` | one date × access channel |
| `outputs/summary.csv` | `month,desktop_views,mobile_web_views,mobile_app_views,total_views,mobile_share,desktop_share,mobile_web_share,mobile_app_share,mom_total_change` | 12 months |
| `outputs/daily_reconciliation.csv` | `date,desktop_views,mobile_web_views,mobile_app_views,channel_total,all_access_views,difference,match_flag` | 365 rows; exact integer comparison; discrepancy explained, not overwritten. |
| `outputs/weekday_weekend.csv` | `access,day_type,days,total_views,mean_daily_views` | 6 rows (3 channels × weekday/weekend), 261 weekdays and 104 weekend days for 2025. |
| `outputs/annual_channel_share.csv` | `access,annual_views,annual_total,share,rank` | Exactly three channel rows, no all-access double count. |
| `outputs/data_quality.csv` | `check_id,input_count,retained_count,excluded_count,missing_count,reason,unit` | One row per meaningful filter or quality check; don't add overlapping counts. |
| `outputs/quality_log.csv` | `check_id,issue,affected_rows,action,evidence` | One row per material issue or empty header if none. |
| `docs/03-validation/source_spot_checks.csv` | `check_id,source_file,source_locator,metric,expected,actual,status,evidence` | At least five independent checks. |

Use blank CSV cells for not available, not zero. Record units: percentages as proportions unless header says pct/pp; `*_pp` is percentage-point number, `*_pct` is percentage number. Do not round before calculation; display in suitable units, with rounding noted.

### Decision pack
- One-page decision summary, followed by methods, data quality and limitations (2–4 pages total or equivalent Markdown).
- Chart 1: Monthly recorded pageviews by access channel.
- Chart 2: Monthly channel shares (100% stack, excluding all-access).
- Chart 3: Weekday vs weekend mean daily views by channel.
- Each conclusion links to a relevant table/chart and numerical result, with scope/denominator.
- Provide editable source, not screenshot-only. Supporting tables must be exports of the analysis or traceable calculations.

## 6. Acceptance criteria
- T1: 365 unique consecutive timestamps per access, 1,460 records including control; expected project/agent/granularity; views non-negative integer.
- T2: 365 joined dates, difference = sum three channels−all-access exactly; count and magnitude of discrepancies documented; control never included in channel total.
- T3: 12 monthly rows; 3 separate shares sum to 1 within 0.0001 (mobile_share combines web+app); Jan MoM null, subsequent (current−prior)/prior where prior>0.
- T4: Annual shares sum to 1, weekdays/weekends 261/104 days per channel; monthly totals reconcile to annual counts.
- T5: Five source daily values checked; priority channel and peak months reproducible, no user-count or conversion claim.

Use [full acceptance criteria](project/ACCEPTANCE_CRITERIA.md), [assessment rubric](project/ASSESSMENT_RUBRIC.md) and validation log. Data ready, all D1–D6, correct checks, traceability and own Mettelo delivery repository are mandatory. Material errors block sign-off.

## 7. Submit your work
Create/use your assigned **private repository under the Mettelo GitHub organisation** (recommended naming pattern `MTL-SOLO-DA-098-<github-username>`, unless assigned another name). Never commit your solution to this master challenge. Accept invitation, select owner Mettelo, upload authored files, commit and tag `v1.0-mettelo-submission`. If organisation permission is missing, request provisioning. Submit exact URL, tag and final SHA using the designated Mettelo submission channel. Full [submission guide](submission/SUBMISSION_GUIDE.md) and [final submission template](submission/FINAL_SUBMISSION.md).

## 8. Project navigation
[Getting started](project/GETTING_STARTED.md) · [Project brief](project/PROJECT_BRIEF.md) · [Data download](data/DOWNLOAD_GUIDE.md) · [Analysis specification](project/ANALYSIS_SPECIFICATION.md) · [Deliverables](project/DELIVERABLES.md) · [Acceptance](project/ACCEPTANCE_CRITERIA.md) · [Submission](submission/SUBMISSION_GUIDE.md)
