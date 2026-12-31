# Analysis specification — Digital Product Channel Usage

## Decision
Choose the highest annual verified channel share as the primary discovery candidate; note a materially changing or smaller channel if evidence justifies alternative. Identify top three months by total volume and weekday/weekend pattern; recommend two research questions and measurable future UX KPI (e.g. task completion, not derived from current pageviews).

## Walkthrough
1. Download all four JSON files. Excel Power Query: Get Data > From JSON > items > To Table > expand access, timestamp, views; retain project/agent/granularity in quality staging, convert timestamp first eight digits YYYYMMDD to date.
2. Append four tables, group by date/access then pivot access; derive channel_total and difference. Do not fill missing day with zero. Group verified data by YYYY-MM and derive channel shares from sum counts.
3. Weekday: use WEEKDAY(date,2)<=5; average daily counts by channel and day_type. Calculate annual channel share from sums, not average of monthly ratios.

**Illustrative calculation (fictional):** Desktop 40, mobile web 50, app 10 = 100 views; mobile share 60%, not 60% of distinct users.

## Output contract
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

## Questions
Q1. Which channel has the highest annual share of recorded views?

Q2. How do three separate monthly channel shares shift?

Q3. Which three months have largest total views and how do weekdays/weekends differ?

Q4. How many dates reconcile exactly to all-access and what is unmatched volume?

Q5. Which access channel should be researched first and how would future UX be measured?

## Validation
See [acceptance criteria](ACCEPTANCE_CRITERIA.md).