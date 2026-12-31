# Analysis workspace

Create analysis.xlsx, analysis.ipynb or analysis.sql here; include instructions to reproduce all outputs. Follow [local build guide](../project/LOCAL_BUILD_GUIDE.md).

1. Expand JSON items, convert timestamp to date, validate four sets of 365 dates and non-negative counts.
2. Join channel totals to all-access daily control; record any differences rather than forcing values.
3. Aggregate by calendar month and channel; divide sum of channel views by sum of three channel views; compute month-on-month change with Jan null.
4. Compare weekday vs weekend average daily volume, seasonal peaks and channel contribution.
5. Recommend focus channel and research questions; distinguish traffic volume from unique users and impact.
