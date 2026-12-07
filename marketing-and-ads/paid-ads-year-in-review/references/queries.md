# Queries

Seven queries over the combined table (source-mapping.md), one per dashboard source. Each one is
run on the saved combined dataset, where the table is called `data`. The dashboard stores the same
call with the same SQL, so every number on it can be re-run and checked.

Fill the placeholders before running:

| Placeholder | Value |
|---|---|
| `{{YEAR}}` | The year under review, e.g. `2026` |
| `{{PREV}}` | The year before, e.g. `2025` |
| `{{MIN_MONTH_SPEND}}` | Smallest monthly spend that counts as a real month for best and worst: T (SKILL.md, F), rounded. Without a result, leave the best and worst query out |
| `{{BRAND_SQL}}` | A condition on `campaign` for the brand terms, e.g. `campaign ILIKE '%brand%' OR campaign ILIKE '%acme%'` |
| `{{SEARCH_CHANNELS}}` | The search channels present, e.g. `'Google Ads', 'Microsoft Ads'` |
| `{{PEAK_START}}`, `{{PEAK_END}}` | This year's peak period. Black Friday week by default: the Monday before Black Friday to Cyber Monday. Black Friday is the day after the fourth Thursday of November |
| `{{PEAK_PREV_START}}`, `{{PEAK_PREV_END}}` | The same period last year, day of the week matched, not the calendar date |

All dates as `DATE 'YYYY-MM-DD'`. Every query starts with the same base:

```sql
WITH d AS (
  SELECT CAST(day AS DATE) AS day, channel, campaign,
         COALESCE(spend, 0) AS spend, COALESCE(impressions, 0) AS impressions,
         COALESCE(clicks, 0) AS clicks, COALESCE(results, 0) AS results, result_value
  FROM data
  WHERE spend > 0 OR impressions > 0 OR clicks > 0
)
```

## channels — the year by channel (questions 2 and 5)

```sql
<base>, y AS (SELECT * FROM d WHERE day >= DATE '{{YEAR}}-01-01' AND day < DATE '{{YEAR}}-12-31' + 1)
SELECT channel,
  ROUND(SUM(spend), 0) AS spend,
  ROUND(100.0 * SUM(spend) / SUM(SUM(spend)) OVER (), 1) AS spend_share,
  SUM(impressions) AS impressions, SUM(clicks) AS clicks,
  ROUND(1000.0 * SUM(spend) / NULLIF(SUM(impressions), 0), 2) AS cpm,
  ROUND(100.0 * SUM(clicks) / NULLIF(SUM(impressions), 0), 2) AS ctr,
  ROUND(SUM(spend) / NULLIF(SUM(clicks), 0), 2) AS cpc,
  SUM(results) AS results,
  ROUND(SUM(spend) / NULLIF(SUM(results), 0), 0) AS cost_per_result,
  ROUND(SUM(result_value), 0) AS result_value,
  ROUND(SUM(result_value) / NULLIF(SUM(spend), 0), 2) AS roas,
  ROUND(SUM(spend) FILTER (WHERE day < DATE '{{YEAR}}-07-01') / NULLIF(SUM(results) FILTER (WHERE day < DATE '{{YEAR}}-07-01'), 0), 0) AS cpr_h1,
  ROUND(SUM(spend) FILTER (WHERE day >= DATE '{{YEAR}}-07-01') / NULLIF(SUM(results) FILTER (WHERE day >= DATE '{{YEAR}}-07-01'), 0), 0) AS cpr_h2,
  CAST(MIN(day) FILTER (WHERE spend > 0) AS VARCHAR) AS first_day,
  CAST(MAX(day) FILTER (WHERE spend > 0) AS VARCHAR) AS last_day,
  COUNT(DISTINCT campaign) AS campaigns
FROM y GROUP BY channel ORDER BY spend DESC
```

## monthly — spend and results by month and channel (questions 1 and 5)

```sql
<base>
SELECT strftime(day, '%Y-%m') AS month, channel,
  ROUND(SUM(spend), 0) AS spend, SUM(impressions) AS impressions, SUM(clicks) AS clicks,
  SUM(results) AS results
FROM d WHERE day >= DATE '{{PREV}}-01-01'
GROUP BY 1, 2 ORDER BY 1, 2
```

## campaigns — every campaign that spent this year (question 4)

```sql
<base>
SELECT channel, campaign,
  ROUND(SUM(spend), 0) AS spend, SUM(clicks) AS clicks, SUM(results) AS results,
  ROUND(SUM(spend) / NULLIF(SUM(results), 0), 0) AS cost_per_result,
  CAST(MIN(day) AS VARCHAR) AS first_day, CAST(MAX(day) AS VARCHAR) AS last_day
FROM d WHERE day >= DATE '{{YEAR}}-01-01' AND day < DATE '{{YEAR}}-12-31' + 1
GROUP BY 1, 2 HAVING SUM(spend) > 0 ORDER BY spend DESC
```

## yoy — this year against the same dates last year (question 6)

```sql
<base>, m AS (SELECT MAX(day) AS last_day FROM d WHERE day < DATE '{{YEAR}}-12-31' + 1),
w AS (
  SELECT d.*, CASE
    WHEN d.day BETWEEN DATE '{{YEAR}}-01-01' AND m.last_day THEN {{YEAR}}
    WHEN d.day BETWEEN DATE '{{PREV}}-01-01' AND CAST(m.last_day - INTERVAL 1 YEAR AS DATE) THEN {{PREV}}
  END AS yr
  FROM d, m
)
SELECT channel,
  ROUND(SUM(spend) FILTER (WHERE yr = {{PREV}}), 0) AS spend_prev,
  ROUND(SUM(spend) FILTER (WHERE yr = {{YEAR}}), 0) AS spend_this,
  SUM(results) FILTER (WHERE yr = {{PREV}}) AS results_prev,
  SUM(results) FILTER (WHERE yr = {{YEAR}}) AS results_this,
  ROUND(SUM(spend) FILTER (WHERE yr = {{PREV}}) / NULLIF(SUM(results) FILTER (WHERE yr = {{PREV}}), 0), 0) AS cpr_prev,
  ROUND(SUM(spend) FILTER (WHERE yr = {{YEAR}}) / NULLIF(SUM(results) FILTER (WHERE yr = {{YEAR}}), 0), 0) AS cpr_this,
  CAST(MIN(day) FILTER (WHERE yr = {{PREV}} AND spend > 0) AS VARCHAR) AS first_day_prev
FROM w WHERE yr IS NOT NULL
GROUP BY channel ORDER BY spend_this DESC NULLS LAST
```

## bestworst — best and worst month per channel (question 3)

```sql
<base>, mm AS (
  SELECT channel, strftime(day, '%Y-%m') AS month, SUM(spend) AS spend, SUM(results) AS results
  FROM d WHERE day >= DATE '{{YEAR}}-01-01' AND day < DATE '{{YEAR}}-12-31' + 1
  GROUP BY 1, 2 HAVING SUM(spend) >= {{MIN_MONTH_SPEND}} AND SUM(results) > 0
), r AS (
  SELECT *, spend / results AS cpr,
    ROW_NUMBER() OVER (PARTITION BY channel ORDER BY spend / results) AS rb,
    ROW_NUMBER() OVER (PARTITION BY channel ORDER BY spend / results DESC) AS rw,
    COUNT(*) OVER (PARTITION BY channel) AS n
  FROM mm
)
SELECT channel,
  MAX(month) FILTER (WHERE rb = 1) AS best_month, ROUND(MAX(cpr) FILTER (WHERE rb = 1), 0) AS best_cpr,
  MAX(results) FILTER (WHERE rb = 1) AS best_results,
  MAX(month) FILTER (WHERE rw = 1) AS worst_month, ROUND(MAX(cpr) FILTER (WHERE rw = 1), 0) AS worst_cpr,
  MAX(results) FILTER (WHERE rw = 1) AS worst_results,
  MAX(n) AS months_counted
FROM r GROUP BY channel HAVING MAX(n) >= 3 ORDER BY best_cpr
```

## brand_split — brand search against the rest of search (question 2, caveat)

```sql
<base>
SELECT CASE WHEN {{BRAND_SQL}} THEN 'Brand search' ELSE 'Everything else' END AS segment,
  ROUND(SUM(spend), 0) AS spend,
  ROUND(100.0 * SUM(spend) / SUM(SUM(spend)) OVER (), 0) AS spend_share,
  SUM(results) AS results,
  ROUND(100.0 * SUM(results) / NULLIF(SUM(SUM(results)) OVER (), 0), 0) AS result_share,
  ROUND(SUM(spend) / NULLIF(SUM(results), 0), 0) AS cost_per_result
FROM d
WHERE channel IN ({{SEARCH_CHANNELS}}) AND day >= DATE '{{YEAR}}-01-01' AND day < DATE '{{YEAR}}-12-31' + 1
GROUP BY 1 ORDER BY 1
```

Results here add across the search channels in `{{SEARCH_CHANNELS}}`. Only list more than one
channel if the user agrees; otherwise run it for the largest search channel alone and name it on
the dashboard.

## peak — the peak period against a usual week (question 7)

```sql
<base>, p AS (
  SELECT *,
    CASE WHEN day BETWEEN DATE '{{PEAK_START}}' AND DATE '{{PEAK_END}}' THEN '{{YEAR}}'
         WHEN day BETWEEN DATE '{{PEAK_PREV_START}}' AND DATE '{{PEAK_PREV_END}}' THEN '{{PREV}}' END AS peak_year,
    CASE WHEN day BETWEEN DATE '{{PEAK_START}}' - 28 AND DATE '{{PEAK_START}}' - 1 THEN '{{YEAR}}'
         WHEN day BETWEEN DATE '{{PEAK_PREV_START}}' - 28 AND DATE '{{PEAK_PREV_START}}' - 1 THEN '{{PREV}}' END AS base_year
  FROM d
)
SELECT COALESCE(peak_year, base_year) AS year, channel,
  ROUND(SUM(spend) FILTER (WHERE base_year IS NOT NULL) / 28, 0) AS daily_spend_usual,
  ROUND(SUM(spend) FILTER (WHERE peak_year IS NOT NULL) / (DATE '{{PEAK_END}}' - DATE '{{PEAK_START}}' + 1), 0) AS daily_spend_peak,
  ROUND(SUM(results) FILTER (WHERE base_year IS NOT NULL) * (DATE '{{PEAK_END}}' - DATE '{{PEAK_START}}' + 1) / 28.0, 1) AS results_usual,
  SUM(results) FILTER (WHERE peak_year IS NOT NULL) AS results_peak,
  ROUND(SUM(spend) FILTER (WHERE base_year IS NOT NULL) / NULLIF(SUM(results) FILTER (WHERE base_year IS NOT NULL), 0), 0) AS cpr_usual,
  ROUND(SUM(spend) FILTER (WHERE peak_year IS NOT NULL) / NULLIF(SUM(results) FILTER (WHERE peak_year IS NOT NULL), 0), 0) AS cpr_peak
FROM p WHERE peak_year IS NOT NULL OR base_year IS NOT NULL
GROUP BY 1, 2 ORDER BY 1 DESC, daily_spend_usual DESC NULLS LAST
```

The usual week is the four weeks before the peak, scaled to the peak's length. The two years' peak
periods must be the same length.

## Before the queries go on the dashboard

Run each one once in the conversation. Compare the channels query's yearly spend with the sum of
each platform's own dataset for the year. If a number looks off, fix it here, not on the page.
