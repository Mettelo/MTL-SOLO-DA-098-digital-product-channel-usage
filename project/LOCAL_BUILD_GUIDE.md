# Local build guide

## Choose your workflow

- Excel: Data > Get Data > From Text/CSV, JSON or Workbook. For semicolon CSV set delimiter; for JSON expand list/record in Power Query. Save original data separately and add calculated columns/pivots on new sheets. LibreOffice works for CSV; use Python to flatten JSON if needed.
- Python: install Python 3, then optionally `python -m pip install pandas openpyxl matplotlib`. Place your notebook/script in analysis/ and use relative paths. Export CSV with headers and without row index. No cloud credential needed.
- SQL: import a clean CSV into a local engine (DuckDB/SQLite); retain import steps, SQL file and exported results.

## Exact project workflow
1. Download all four JSON files. Excel Power Query: Get Data > From JSON > items > To Table > expand access, timestamp, views; retain project/agent/granularity in quality staging, convert timestamp first eight digits YYYYMMDD to date.
2. Append four tables, group by date/access then pivot access; derive channel_total and difference. Do not fill missing day with zero. Group verified data by YYYY-MM and derive channel shares from sum counts.
3. Weekday: use WEEKDAY(date,2)<=5; average daily counts by channel and day_type. Calculate annual channel share from sums, not average of monthly ratios.

**Scope**: English Wikipedia, daily user pageviews Jan–Dec 2025, desktop/mobile-web/mobile-app; all-access control; pageviews not people, retention or conversions.

**Illustrative calculation:** Desktop 40, mobile web 50, app 10 = 100 views; mobile share 60%, not 60% of distinct users.

**Output contract:** [analysis specification](ANALYSIS_SPECIFICATION.md) and [deliverables](DELIVERABLES.md). Export exact required CSVs, not just screenshots. Record excluded rows, preserve source and rerun workflow.