# Data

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


Never edit the original files. Process a separate copy in data/processed. Record actual download date, source revision, row counts, SHA-256 where possible and any transformations in [source manifest](source_manifest.csv).