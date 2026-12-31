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

**Data availability (31 December 2026):** SOURCE ROUTE IDENTIFIED — original payload has not been downloaded or opened in this workspace. Mettelo's actual-file validation remains pending; request the approved pack if access fails.

## Access and use

Download four JSON responses and retain the `items` records with timestamp, access, project, agent, granularity and views. The query requests user pageviews for English Wikipedia on each day of 2025. Use the first three access series to calculate total and the all-access response as a check. Save the responses as the filenames shown; if the browser displays JSON, save it as JSON, not HTML.

If Mettelo publishes an approved pack, use that fixed version. If the official route fails and no pack is available, report the project ID, filename and error before beginning. Do not use an unrelated dataset.

Open the file to confirm it contains the expected fields and scope rather than an error page. Record source/version, retrieval date, relevant field mapping and limitations in the analysis or accompanying documentation. Preserve original inputs; do not commit sensitive or restricted files. Use any suitable tool.