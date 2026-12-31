# Local build guide

## Choose your workflow

- Excel: Data > Get Data > From Text/CSV, JSON or Workbook. For semicolon CSV set delimiter; for JSON expand list/record in Power Query. Save original data separately and add calculated columns/pivots on new sheets. LibreOffice works for CSV; use Python to flatten JSON if needed.
- Python: install Python 3, then optionally `python -m pip install pandas openpyxl matplotlib`. Place your notebook/script in analysis/ and use relative paths. Export CSV with headers and without row index. No cloud credential needed.
- SQL: import a clean CSV into a local engine (DuckDB/SQLite); retain import steps, SQL file and exported results.

## Exact project workflow
1. Expand JSON items, convert timestamp to date, validate four sets of 365 dates and non-negative counts.
2. Join channel totals to all-access daily control; record any differences rather than forcing values.
3. Aggregate by calendar month and channel; divide sum of channel views by sum of three channel views; compute month-on-month change with Jan null.
4. Compare weekday vs weekend average daily volume, seasonal peaks and channel contribution.
5. Recommend focus channel and research questions; distinguish traffic volume from unique users and impact.



**Expected cleaned grain:** one date × access channel. **Columns:** `date,access,views`. Save to `data/processed/clean_data.csv`.

**Output columns:** `month,desktop_views,mobile_web_views,mobile_app_views,total_views,mobile_share,desktop_share,mobile_app_share,mom_total_change`. Save to `outputs/summary.csv`.

**Worked example — not source data:** Desktop 40, mobile web 50, app 10 = 100 views; mobile share 60%, not 60% of distinct users.

Use source documentation for definitions. Do not quietly drop rows: record exclusions and reasons. Avoid putting raw external data into your public repository unless redistribution is permitted.
