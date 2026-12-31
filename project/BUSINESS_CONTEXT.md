# Project brief — Digital Product Channel Usage

## Commission and problem
**Your role:** Product · digital product analyst. You are the solo analyst reporting to the **Digital Product Manager** in a simulated commission using authentic published data.

A digital product manager has resources for one channel discovery sprint. Daily pageview traffic alone cannot reveal user satisfaction, but can identify which access experience has the largest recorded usage and when usage shifts. Compare desktop, mobile web and mobile app over a fixed year and reconcile the combined counts before using them.

## Decision and outcome
Choose the highest annual verified channel share as the primary discovery candidate; note a materially changing or smaller channel if evidence justifies alternative. Identify top three months by total volume and weekday/weekend pattern; recommend two research questions and measurable future UX KPI (e.g. task completion, not derived from current pageviews).

## In scope
English Wikipedia, daily user pageviews Jan–Dec 2025, desktop/mobile-web/mobile-app; all-access control; pageviews not people, retention or conversions.

Out of scope: work requiring team members, paid services or production infrastructure, unapproved data substitution, fabricated outcomes, and unsupported causal or individual-level conclusions. The dataset represents the specified published source, not a real engagement with its publisher.

## Required business questions
Q1. Which channel has the highest annual share of recorded views?

Q2. How do three separate monthly channel shares shift?

Q3. Which three months have largest total views and how do weekdays/weekends differ?

Q4. How many dates reconcile exactly to all-access and what is unmatched volume?

Q5. Which access channel should be researched first and how would future UX be measured?

## How to work
1. Download all four JSON files. Excel Power Query: Get Data > From JSON > items > To Table > expand access, timestamp, views; retain project/agent/granularity in quality staging, convert timestamp first eight digits YYYYMMDD to date.
2. Append four tables, group by date/access then pivot access; derive channel_total and difference. Do not fill missing day with zero. Group verified data by YYYY-MM and derive channel shares from sum counts.
3. Weekday: use WEEKDAY(date,2)<=5; average daily counts by channel and day_type. Calculate annual channel share from sums, not average of monthly ratios.

See [calculation and output specification](ANALYSIS_SPECIFICATION.md), [deliverables](DELIVERABLES.md), [acceptance criteria](ACCEPTANCE_CRITERIA.md) and [data download guide](../data/DOWNLOAD_GUIDE.md).
