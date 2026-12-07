# Queries

Eight queries, one per dashboard section. Every one runs against the store's orders-with-activities
dataset (one row per line item or activity, with Shopify's sales ladder as columns) and is
self-contained, so each can be stored as its own live dashboard source and re-run on open.

## Before you use them

**Column names.** The names below are the labels on a live Shopify Orders with activities dataset.
Read the schema first and swap in the store's own label wherever it differs. Never assume a label is
right because it is written here. Only the `base` block names columns; nothing below it does, so a
relabel is a one-block fix.

**A missing column never fails a query.** The prelude is shared by all eight queries, so one absent
column would break every section. Replace it in `base` with `NULL` (`0` for a money or quantity
column) under the same alias, and mark the section that needs it dead, as section C sets out. Total
returns is the usual one: it isn't on every Orders with activities dataset.

**Test orders.** If the dataset has a test-order flag (`test` by default), keep the `WHERE` line in
`base`. If it has none, delete the line and say test orders may be included.

**Tokens.** Replace before running:

| Token | Value |
|---|---|
| `{{YEAR}}` | The year under review, e.g. `2026` |
| `{{MIN_UNITS}}` | The units floor for a next-year call, agreed in section D (10 by default) |

**Signs.** Some stores' data has discounts and reversals as negative numbers and some as positive.
Every query takes the absolute value of their sums, and net sales is read from its own column rather
than rebuilt, so the sign convention doesn't matter. If net sales is missing, rebuild it as gross minus
discounts minus reversals, each as a positive amount.

**Orders.** Counted as distinct order ids on sale rows (rows with gross sales above zero), which works
on every setup. A reversal row doesn't count an order, so an order refunded this year but placed last
year doesn't land in this year's count. If the store's dataset has an orders measure that sums to a
whole count (check its values before trusting it), it can replace the distinct count. Say which one
you used.

**The window.** This year runs from 1 January to the last complete day: the earliest of yesterday,
31 December and the last day that has data. Last year is the same dates one year earlier. A dashboard
opened later in the year extends itself, and one opened in January shows the full year. All dates are
activity dates, which is how Shopify's own sales report books returns: a January return of a
December order lands in January.

**Running a query.** Don't run all eight in the chat. Section E says which numbers you need to speak.
The dashboard runs them all.

## The shared prelude

Every query starts with this block. It is repeated in each one on purpose: a live source has to stand
alone.

```sql
-- prelude
WITH base AS (
  SELECT
    CAST("Dimension: Report date" AS DATE)              AS day,
    "Order: Order Id"                                   AS order_id,
    "Activity: Reason"                                  AS reason,
    COALESCE("Order: Gross sales", 0)                   AS gross,
    COALESCE("Order: Discounts", 0)                     AS discounts,
    COALESCE("Order: Returns", 0)                       AS reversals,
    COALESCE("Order: Net sales", 0)                     AS net,
    COALESCE("Order: Taxes", 0)                         AS taxes,
    COALESCE("Shipping charged", 0)                     AS shipping,
    COALESCE("Order: Total sales", 0)                   AS total,
    COALESCE("Total returns", 0)                        AS returned_value,
    COALESCE("Line items: Net items sold", 0)           AS items,
    COALESCE("Line items: Quantity ordered", 0)         AS qty_ordered,
    COALESCE("Quantity returned", 0)                    AS qty_returned,
    "Line item: Variant product title"                  AS product,
    "Customer: Customer Id"                             AS customer,
    "Customer journey summary: Customer order index"    AS order_index,
    "Shipping address: Country"                         AS country,
    "Order: Source"                                     AS channel
  FROM data
  WHERE COALESCE(test, FALSE) = FALSE                   -- test orders out; delete if no flag
),
w AS (
  SELECT
    DATE '{{YEAR}}-01-01'                                                          AS ty_start,
    LEAST(CAST(CURRENT_DATE - 1 AS DATE), DATE '{{YEAR}}-12-31', MAX(day))         AS ty_end,
    CAST(DATE '{{YEAR}}-01-01' - INTERVAL 1 YEAR AS DATE)                          AS ly_start,
    CAST(LEAST(CAST(CURRENT_DATE - 1 AS DATE), DATE '{{YEAR}}-12-31', MAX(day))
         - INTERVAL 1 YEAR AS DATE)                                                AS ly_end,
    MIN(day)                                                                       AS data_start
  FROM base
),
t AS (
  SELECT b.*, w.*,
    CASE WHEN b.day BETWEEN w.ty_start AND w.ty_end THEN 'This year'
         WHEN b.day BETWEEN w.ly_start AND w.ly_end THEN 'Last year' END AS period
  FROM base b CROSS JOIN w
)
```

## 1. year — the year against last year

One row per period. `last_year_complete` is false when the data starts after last year's first day,
so last year's figures are short: say so and don't call a change.

```sql
-- query: year
<prelude>
SELECT
  period,
  STRFTIME(MIN(CASE WHEN period = 'This year' THEN ty_start ELSE ly_start END), '%Y-%m-%d') AS window_start,
  STRFTIME(MIN(CASE WHEN period = 'This year' THEN ty_end   ELSE ly_end   END), '%Y-%m-%d') AS window_end,
  ROUND(SUM(gross), 2)                                         AS gross_sales,
  ROUND(ABS(SUM(discounts)), 2)                                AS discounts,
  ROUND(ABS(SUM(reversals)), 2)                                AS reversals,
  ROUND(SUM(net), 2)                                           AS net_sales,
  ROUND(SUM(total), 2)                                         AS total_sales,
  COUNT(DISTINCT CASE WHEN gross > 0 THEN order_id END)        AS orders,
  ROUND((SUM(gross) - ABS(SUM(discounts)))
        / NULLIF(COUNT(DISTINCT CASE WHEN gross > 0 THEN order_id END), 0), 2) AS aov,
  ROUND(SUM(CASE WHEN gross > 0 THEN qty_ordered ELSE 0 END)
        / NULLIF(COUNT(DISTINCT CASE WHEN gross > 0 THEN order_id END), 0), 2) AS items_per_order,
  ROUND(ABS(SUM(discounts)) / NULLIF(SUM(gross), 0), 4)        AS discount_share,
  ROUND(SUM(returned_value) / NULLIF(SUM(gross), 0), 4)        AS refund_share,
  COUNT(DISTINCT CASE WHEN gross > 0 AND order_index = 1 THEN customer END) AS new_customers,
  MIN(data_start) <= MIN(ly_start)                             AS last_year_complete
FROM t
WHERE period IS NOT NULL
GROUP BY period
ORDER BY period DESC
```

## 2. months — net sales, orders and AOV by month, both years

`month` is 1–12. `partial` marks the month the window ends in, when it ends before that month's last
day. Last year's row for the same month is cut at the same day, so the two stay comparable.

```sql
-- query: months
<prelude>
SELECT
  CAST(MONTH(day) AS INTEGER)                                   AS month,
  STRFTIME(MIN(day), '%b')                                      AS month_name,
  period,
  ROUND(SUM(net), 2)                                            AS net_sales,
  COUNT(DISTINCT CASE WHEN gross > 0 THEN order_id END)         AS orders,
  ROUND((SUM(gross) - ABS(SUM(discounts)))
        / NULLIF(COUNT(DISTINCT CASE WHEN gross > 0 THEN order_id END), 0), 2) AS aov,
  BOOL_OR(MONTH(day) = MONTH(ty_end) AND ty_end < LAST_DAY(ty_end))           AS partial
FROM t
WHERE period IS NOT NULL
GROUP BY 1, period
ORDER BY 1, period DESC
```

## 3. products — every product, both years, with next year's call

One row per product. A product is "new" when it has no sales last year **and** the data reaches back to
the start of last year; otherwise `is_new` is null, because a product can't be called new on data that
doesn't go back far enough. Products are grouped by their title as it was at the time of each sale, so
a product renamed during the year shows as two rows: say so if two rows look like one product.

The call follows section F's rule, in this order (the first that applies wins):

1. Under the floor this year (`{{MIN_UNITS}}`, 10 by default) → `Too few to call`
2. No sale in the last 60 days of the window → `Gone quiet`
3. 5+ units returned and a return rate over twice the store's → `Fix returns`
4. New this year and in the top 10 by net sales → `New winner`
5. New this year otherwise → `New, watch`
6. Net sales up 20% or more on the same dates → `Push`
7. Net sales down 20% or more → `Review`
8. Otherwise → `Keep`

If the store sells gift cards and they appear here, add a first line to the call that returns
`Gift card` for their product title: they get no call (see the gift card rule in SKILL.md).

```sql
-- query: products
<prelude>,
p AS (
  SELECT
    COALESCE(NULLIF(TRIM(product), ''), '(no product title)')                    AS product,
    SUM(CASE WHEN period = 'This year' THEN net ELSE 0 END)                      AS net_ty,
    SUM(CASE WHEN period = 'Last year' THEN net ELSE 0 END)                      AS net_ly,
    SUM(CASE WHEN period = 'This year' THEN items ELSE 0 END)                    AS units_ty,
    SUM(CASE WHEN period = 'Last year' THEN items ELSE 0 END)                    AS units_ly,
    SUM(CASE WHEN period = 'This year' THEN qty_ordered ELSE 0 END)              AS ordered_ty,
    SUM(CASE WHEN period = 'This year' THEN qty_returned ELSE 0 END)             AS returned_ty,
    MAX(CASE WHEN period = 'This year' AND gross > 0 THEN day END)               AS last_sale,
    MIN(CASE WHEN gross > 0 THEN day END)                                        AS first_sale,
    MIN(ty_end)                                                                  AS ty_end,
    MIN(data_start) <= MIN(ly_start)                                             AS ly_complete
  FROM t
  WHERE period IS NOT NULL AND product IS NOT NULL
  GROUP BY 1
),
store AS (
  SELECT SUM(returned_ty) / NULLIF(SUM(ordered_ty), 0) AS store_return_rate,
         SUM(net_ty) AS store_net_ty
  FROM p
),
r AS (
  SELECT p.*, store.*,
    RANK() OVER (ORDER BY net_ty DESC)                                           AS rank_ty,
    returned_ty / NULLIF(ordered_ty, 0)                                          AS return_rate,
    CASE WHEN NOT ly_complete THEN NULL ELSE net_ly = 0 AND units_ly = 0 END     AS is_new,
    (net_ty - net_ly) / NULLIF(net_ly, 0)                                        AS change
  FROM p CROSS JOIN store
)
SELECT
  product,
  rank_ty                                                   AS rank,
  ROUND(net_ty, 2)                                          AS net_sales,
  ROUND(net_ly, 2)                                          AS net_sales_last_year,
  ROUND(net_ty - net_ly, 2)                                 AS change_amount,
  ROUND(change, 4)                                          AS change_share,
  ROUND(net_ty / NULLIF(store_net_ty, 0), 4)                AS share_of_sales,
  CAST(units_ty AS INTEGER)                                 AS units,
  CAST(units_ly AS INTEGER)                                 AS units_last_year,
  CAST(returned_ty AS INTEGER)                              AS units_returned,
  ROUND(return_rate, 4)                                     AS return_rate,
  ROUND(store_return_rate, 4)                               AS store_return_rate,
  STRFTIME(first_sale, '%Y-%m-%d')                          AS first_sale,
  STRFTIME(last_sale, '%Y-%m-%d')                           AS last_sale,
  is_new,
  CASE
    WHEN units_ty < {{MIN_UNITS}}                                            THEN 'Too few to call'
    WHEN last_sale IS NULL OR last_sale < ty_end - 60                        THEN 'Gone quiet'
    WHEN returned_ty >= 5 AND return_rate > 2 * store_return_rate            THEN 'Fix returns'
    WHEN is_new AND rank_ty <= 10                                            THEN 'New winner'
    WHEN is_new                                                              THEN 'New, watch'
    WHEN change >= 0.20                                                      THEN 'Push'
    WHEN change <= -0.20                                                     THEN 'Review'
    ELSE 'Keep'
  END                                                       AS next_year
FROM r
WHERE net_ty <> 0 OR net_ly <> 0
ORDER BY net_ty DESC
```

## 4. customers — who bought this year

One row. `came_back_share` only counts first-time buyers whose first order was at least 90 days before
the window ends, because a December buyer has had no time to come back. `top_decile_share` is the share
of this year's net sales from the top 10% of customers by their own net sales this year.

Orders with no customer id (guest checkout, point of sale without a customer) are counted in
`orders_without_customer` and left out of the customer figures.

```sql
-- query: customers
<prelude>,
ty AS (SELECT * FROM t WHERE period = 'This year'),
first_buyers AS (
  SELECT customer, MIN(day) AS first_day
  FROM ty
  WHERE gross > 0 AND order_index = 1 AND customer IS NOT NULL
  GROUP BY 1
),
came_back AS (
  SELECT f.customer, f.first_day,
         EXISTS (SELECT 1 FROM ty x
                 WHERE x.customer = f.customer AND x.gross > 0 AND x.order_index > 1) AS returned
  FROM first_buyers f
),
spend AS (
  SELECT customer, SUM(net) AS net, NTILE(10) OVER (ORDER BY SUM(net) DESC) AS decile
  FROM ty WHERE customer IS NOT NULL
  GROUP BY 1
)
SELECT
  (SELECT COUNT(DISTINCT customer) FROM ty WHERE gross > 0 AND customer IS NOT NULL)            AS customers,
  (SELECT COUNT(*) FROM first_buyers)                                                           AS new_customers,
  (SELECT COUNT(DISTINCT customer) FROM ty WHERE gross > 0 AND order_index > 1)                 AS returning_customers,
  (SELECT ROUND(SUM(CASE WHEN order_index = 1 THEN net ELSE 0 END) / NULLIF(SUM(net), 0), 4)
     FROM ty WHERE customer IS NOT NULL)                                                        AS new_customer_sales_share,
  (SELECT COUNT(*) FROM came_back, w WHERE first_day <= ty_end - 90)                            AS first_buyers_with_90_days,
  (SELECT ROUND(AVG(CASE WHEN returned THEN 1.0 ELSE 0.0 END), 4)
     FROM came_back, w WHERE first_day <= ty_end - 90)                                          AS came_back_share,
  (SELECT ROUND(SUM(CASE WHEN decile = 1 THEN net ELSE 0 END) / NULLIF(SUM(net), 0), 4) FROM spend) AS top_decile_share,
  (SELECT COUNT(DISTINCT order_id) FROM ty WHERE gross > 0 AND customer IS NULL)                AS orders_without_customer
```

## 5. peak — Black Friday to Cyber Monday, both years

Black Friday is the day after the fourth Thursday of November; Cyber Monday is three days later. If the
store ran its own sale dates, replace the two expressions in `peak_days` with them, for both years.
One row per period. `peak_share` is the peak's share of that period's net sales on the same dates.
`ran` is false when the window ends before this year's Black Friday: the section is dead, say so.

```sql
-- query: peak
<prelude>,
yrs AS (
  SELECT 'This year' AS period, {{YEAR}} AS yr UNION ALL SELECT 'Last year', {{YEAR}} - 1
),
peak_days AS (
  SELECT period,
    MAKE_DATE(yr, 11, 1)
      + CAST((4 - DAYOFWEEK(MAKE_DATE(yr, 11, 1)) + 7) % 7 + 22 AS INTEGER) AS peak_start,
    MAKE_DATE(yr, 11, 1)
      + CAST((4 - DAYOFWEEK(MAKE_DATE(yr, 11, 1)) + 7) % 7 + 25 AS INTEGER) AS peak_end
  FROM yrs
),
weekly AS (
  SELECT period, DATE_TRUNC('week', day) AS wk, SUM(net) AS net
  FROM t WHERE period IS NOT NULL GROUP BY 1, 2
),
best_week AS (
  SELECT period, wk, net, ROW_NUMBER() OVER (PARTITION BY period ORDER BY net DESC) AS rn FROM weekly
)
SELECT
  t.period,
  STRFTIME(MIN(pd.peak_start), '%Y-%m-%d')                                                    AS peak_start,
  STRFTIME(MIN(pd.peak_end), '%Y-%m-%d')                                                      AS peak_end,
  MIN(pd.peak_end) <= MIN(CASE WHEN t.period = 'This year' THEN t.ty_end ELSE t.ly_end END)   AS ran,
  ROUND(SUM(CASE WHEN t.day BETWEEN pd.peak_start AND pd.peak_end THEN t.net ELSE 0 END), 2)  AS peak_net_sales,
  COUNT(DISTINCT CASE WHEN t.day BETWEEN pd.peak_start AND pd.peak_end AND t.gross > 0
                      THEN t.order_id END)                                                    AS peak_orders,
  ROUND(SUM(CASE WHEN t.day BETWEEN pd.peak_start AND pd.peak_end THEN t.net ELSE 0 END)
        / NULLIF(SUM(t.net), 0), 4)                                                           AS peak_share,
  ROUND(SUM(CASE WHEN t.day BETWEEN pd.peak_start AND pd.peak_end THEN t.net ELSE 0 END)
        / 4.0 / NULLIF(SUM(t.net) / COUNT(DISTINCT t.day), 0), 2)                             AS peak_day_multiple,
  (SELECT STRFTIME(wk, '%Y-%m-%d') FROM best_week b WHERE b.period = t.period AND rn = 1)    AS best_week_start,
  (SELECT ROUND(net, 2) FROM best_week b WHERE b.period = t.period AND rn = 1)               AS best_week_net_sales
FROM t JOIN peak_days pd ON pd.period = t.period
GROUP BY t.period
ORDER BY t.period DESC
```

## 6. peak_days — the days around the peak, both years, lined up

For the chart: net sales per day from 14 days before Black Friday to 10 days after, keyed by days from
Black Friday so the two years sit on the same axis.

```sql
-- query: peak_days
<prelude>,
yrs AS (
  SELECT 'This year' AS period, {{YEAR}} AS yr UNION ALL SELECT 'Last year', {{YEAR}} - 1
),
bf AS (
  SELECT period,
    MAKE_DATE(yr, 11, 1)
      + CAST((4 - DAYOFWEEK(MAKE_DATE(yr, 11, 1)) + 7) % 7 + 22 AS INTEGER) AS black_friday
  FROM yrs
)
SELECT
  CAST(t.day - bf.black_friday AS INTEGER)  AS days_from_black_friday,
  t.period,
  STRFTIME(t.day, '%Y-%m-%d')               AS day,
  ROUND(SUM(t.net), 2)                      AS net_sales
FROM t JOIN bf ON bf.period = t.period
WHERE t.day BETWEEN bf.black_friday - 14 AND bf.black_friday + 10
GROUP BY 1, 2, 3
ORDER BY 1, 2 DESC
```

## 7. reversals — what came back, by reason

This year only. Shopify books returns, refunds without a return, order edits and cancellations as
reversals; the reason column says which. Read its values before naming them: stores differ.

```sql
-- query: reversals
<prelude>
SELECT
  COALESCE(NULLIF(reason, ''), '(no reason)')         AS reason,
  ROUND(ABS(SUM(reversals)), 2)                        AS reversals,
  CAST(SUM(qty_returned) AS INTEGER)                   AS units_returned,
  COUNT(DISTINCT order_id)                             AS orders
FROM t
WHERE period = 'This year' AND reversals <> 0
GROUP BY 1
ORDER BY 2 DESC
```

## 8. where — countries and sales channels

This year and last year, by shipping country and by sales channel (online store, point of sale, draft
orders, apps). Optional section: drop it when neither column exists.

```sql
-- query: where
<prelude>
SELECT 'Country' AS cut, COALESCE(NULLIF(country, ''), '(unknown)') AS name,
       ROUND(SUM(CASE WHEN period = 'This year' THEN net ELSE 0 END), 2) AS net_sales,
       ROUND(SUM(CASE WHEN period = 'Last year' THEN net ELSE 0 END), 2) AS net_sales_last_year,
       COUNT(DISTINCT CASE WHEN period = 'This year' AND gross > 0 THEN order_id END) AS orders
FROM t WHERE period IS NOT NULL GROUP BY 1, 2
UNION ALL
SELECT 'Channel', COALESCE(NULLIF(channel, ''), '(unknown)'),
       ROUND(SUM(CASE WHEN period = 'This year' THEN net ELSE 0 END), 2),
       ROUND(SUM(CASE WHEN period = 'Last year' THEN net ELSE 0 END), 2),
       COUNT(DISTINCT CASE WHEN period = 'This year' AND gross > 0 THEN order_id END)
FROM t WHERE period IS NOT NULL GROUP BY 1, 2
ORDER BY 1, 3 DESC
```
