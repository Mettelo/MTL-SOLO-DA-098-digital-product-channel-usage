# Download and prepare the data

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


## Step by step
1. Open the official link in a browser. If a JSON response displays as text, Ctrl+S (Windows) or Cmd+S (Mac); ensure extension is .json, not .html. If CSV is displayed, save as .csv. For XLSX or ZIP save downloaded file rather than its web preview. Rename to the local filename above where appropriate.
2. If ZIP, extract the stated CSV; if XLSX, open the relevant table and consult notes, not all worksheets. 
3. Put the required input in `data/raw/` and check the file isn't an HTML error page. 
4. From repo root optionally run `python scripts/check_inputs.py`; follow errors. Where manual fallback is used, record the equivalent source and adjust read instructions, rather than claiming the checker passed unchanged.
5. Complete `data/source_manifest.csv` with actual retrieval and source version. Use an immutable copy for analysis; note any revised vintage.
6. If both official routes fail, request the exact data pack from Mettelo and provide project ID and error; do not invent data or use a non-equivalent mirror.



## Mettelo data-pack handoff and mandatory readiness check

When Mettelo has published an approved data pack, use that fixed copy first. Download the exact project files, do not extract unrelated datasets or overwrite the original. Save in local `data/raw/` (unless 095 large original: outside repo). Check file opens, required field names, time/cohort, size and record count. Run `python scripts/check_inputs.py` where available; if using equivalent manual route, document the structural validation in manifest. Inspect five source rows/cells, record their original row/worksheet/ID, values, retrieval date and SHA-256 if possible (Windows PowerShell `Get-FileHash -Algorithm SHA256 <path>`).

If download returns HTML, sign-in page, empty file, missing columns or a wrong period, do not analyse it. Use the exact fallback API/file route above. If still unavailable, send Mettelo the project ID, filename, link, error and attempt. No substitute data without sign-off. Do not upload the original to a public GitHub repository; use approved data portal, share authorised extracts only.
