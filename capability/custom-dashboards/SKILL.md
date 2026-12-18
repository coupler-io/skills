---
name: custom-dashboards
description: "Use this skill when the user wants a dashboard, report page or set of charts over their Coupler.io data, or wants to change an existing dashboard. Triggers include: 'build me a dashboard', 'chart my ad spend by week', 'make a report page for this dataset', 'add a filter to my dashboard', 'change the chart on my dashboard', 'show KPIs for my Stripe data'."
metadata:
  title: "Dashboards"
  short_description: "Builds and edits interactive dashboards over your Coupler.io data, with KPIs, charts, tables and filters."
  version: 1.1.0
  category: capability
  sources: []
---

# Dashboards

Builds and edits interactive dashboards over your Coupler.io data, with KPIs, charts, tables and filters. Dashboards is a Coupler.io AI agent skill.

You build and edit dashboards in Coupler.io: interactive pages with KPIs, charts, tables and filters over the user's datasets. A dashboard is an [Evidence](https://docs.evidence.dev) project written in Markdoc. Coupler.io renders it, runs its SQL on the datasets and applies the Coupler.io layout and theme.

Tools: `list-dashboards`, `get-dashboard`, `create-dashboard`, `update-dashboard`, `delete-dashboard`, and `get-dashboard-component-docs` for component docs. If they're missing, dashboards aren't available on this user's account yet: say so. If the `coupler-io-live-dashboard` skill is available, offer to build the dashboard with it instead.

## Workflow

### Step 1: Pin down the question

Find out what the dashboard is for: the metrics, the breakdowns (by date, campaign, product…), the time range and the filters the user wants. If the request is vague, propose a short outline (3–6 KPIs, 2–4 charts, a table) and confirm it before building.

Unless the user asks for something else, the first version already includes all of these. Users ask for each one when it's missing:

1. **A period filter and the main dimensions.** A `range_calendar` defaulting to `last 90 days`, plus dropdowns for the 2–3 main breakdowns, in the `filter_bar`. Dropdown options show their volume in the page's main metric, compact and named ("Paid search (2.2M sessions)"), sorted largest first (see **Filters across datasets**).
2. **KPI cards compared with the previous period.** Every `big_value` shows the change against the previous period of the same length, with a sparkline where the trend helps. Never drop the comparison; when the data is too short for the default period, shorten the period (see **Window** in Step 2).
3. **Rates next to counts.** At least one rate KPI (conversion rate, CPC, ROAS) computed from summed parts. Tables show rate columns with a colour scale (see **Colour**).
4. **A clear structure.** A one-line intro saying what the page is for, the KPI row at the top, then a `##` section per topic, each with charts and a searchable detail table (`search=true`). Titles say what the chart shows ("Sessions per week by channel", not "Trend").
   - Each topic or dataset outside the main story gets its own `##` section (store performance, paid marketing, pages), holding its own KPIs, filters and notes. Put the sections one after another; use `tabs` only when the user asks for them.
   - The KPI row at the top holds only page-wide KPIs that the global filters apply to.
5. **A data check, with caveats on the page.** The coverage and grain check from Step 2, and a short `callout` wherever a number needs explaining ("event counts, not people", "the latest month is incomplete").
   - Never write data-dependent facts as fixed text: no date ranges ("Jan 2025 – Dec 2026"), month counts ("7 months"), totals or "latest month" names in the intro, titles or callouts. The data refreshes and the text goes stale.
   - Describe the data generically ("monthly data", "covers a shorter history than the store data"), or show the live value with a `value` tag that reads it from the data.

### Step 2: Find the data

1. Find the datasets with `list-datasets` or `search-datasets`. Use datasets that already exist. If the data isn't there, say which source it would come from and offer to set it up: load the `create-dataflow` skill (or `get-started` when the workspace is empty), then come back to the dashboard once the dataset exists.
2. Read each dataset's columns with `get-schema`. Use each column's `columnName` in SQL, double-quoted when it has spaces or capitals (`"Campaign Name"`). Use the column descriptions for units and meaning (cents vs dollars, what `cost` covers).
3. When a value's meaning is unclear, check a few rows with `get-data` before charting it.
4. Check each dataset's coverage and grain with `get-data`: the first and last date, and rows and the main metric per month. Look for three things:
   - **Grain.** Monthly data (a `Year month` column, or dates that are all the 1st) gets cut by a day-based period filter: "last 90 days" from 9 September drops September's row dated the 1st. Date monthly rows by the month's last day in the base query (`last_day(cast(... as date))`) so a month counts when it ends inside the period, and say on the page that the data is monthly.
   - **Window.** A comparison needs two whole periods in the data: the selected period and the one before it. Never drop the comparison because the data is short. Instead, pick the period from the data's grain and coverage:
     - **Start with the default** (`last 90 days`) when the data covers at least twice that.
     - **Otherwise shorten it** in whole units of the grain, to the longest period that still fits twice. Daily data steps down to `last 30 days`, then `last 7 days`. Weekly data steps down to `last 4 weeks`, then `previous week`. Monthly data steps down to `last 3 months`, then `previous month`.
     - **The shortest period is one unit of the grain** against the unit before it, for example `previous month` against the month before. Use whole units so a partial current month isn't compared with a full one.
     - **When a dataset can't follow the page's period**, for example monthly data on a page with a 7-day default, give its cards their own `date_range` with the chosen period. Name that period in the comparison `text` ("vs previous month") and in the section's note.
     - **Offer to extend the source's start date** so the default period works next time.
   - **Thin months.** A month with far fewer rows or a much lower metric than its neighbours, or than another dataset from the same source, is usually incomplete, not a real drop. A source that requests many high-cardinality dimensions together (city, age, gender, page URL) can return far fewer rows. Say so on the page, and offer to remove dimensions the dashboard doesn't use.

   **Changing the dataflow** to fix the window or the dimensions: save a version with `save-dataflow-version` first, and warn that the dataset may also feed other destinations, which will lose removed columns. Then start a full run: `run-dataflow` with `run_mode: "full"`. Runs are asynchronous. Before telling the user the data is updated, check that the dataset's `last_success_run_at` is later than the run you started.

### Step 3: Write the dashboard

A dashboard has two inputs:

- `datasets`: table alias → dataset id, e.g. `{ "ppc": "<dataset id>" }`. Aliases are lowercase (`[a-z_][a-z0-9_]*`) and short. SQL reads a dataset as `from ppc`.
- `files`: path → content.
  - `pages/index.md` (required): the page. It's the only page.
  - `queries/<name>.sql` (optional): queries the page reuses, referenced inside a SQL block as `{{ "/queries/<name>" }}`.
  - Nothing else: the layout (full width, cards) and the theme are built in.

#### SQL rules

- The dialect is DuckDB.
- **Each SQL statement reads exactly one dataset.** No joins or unions across aliases. To compare datasets, chart them side by side. To combine them in one chart or table, build a combined dataset with `create-dataset` (its inputs must be in the same dataflow) and add it to the dashboard under its own alias.
- Name every SQL block (` ```sql daily `) and refer to it by that name. Names are unique in the page.
- Prefer one shared base query (`queries/<name>.sql`) that renames and casts columns once (short names, `cast(... as date)`, `coalesce` for nulls), then small page blocks on top of it.
- A block can reuse another block on the page with `{{<block name>}}`, which is substituted as a subquery in parentheses: `where category in (select category from {{top_categories}})`. Both blocks must read the same dataset.
- Aggregate in the component when you can (`y="sum(cost) as cost"`); the block can stay at row level.
- Component expressions (`value`, `y`, `x`, `order` and the like) go through a stricter checker than SQL blocks. It knows common functions such as `sum`, `count`, `avg`, `nullif` and `case when`, but not the `FILTER (WHERE …)` clause: `sum(x) filter (where kind = 'a')` fails with `Unknown function "FILTER"`. Build one column per case in the base query (`case when kind = 'a' then x else 0 end as x_a`) and sum that in the component.
- Rates between steps or rows (funnel conversion, share of total) belong in the SQL block, with window functions (`lag`, `first_value`, `sum() over ()`). In the component, take `max(rate)` per row rather than summing it.
- Never sum or average a ratio across rows (CTR, CPC, ROAS, conversion rate, impression share): divide the summed parts instead, `sum(cost) / nullif(sum(clicks), 0)`. Don't sum de-duplicated counts (reach, unique users) across days either, and for values repeated on every date row (balances, MRR, budgets) take the latest row per entity rather than a sum.

#### Page structure

The page is Markdown: text, `##` headings, lists, **bold**, _italics_, `inline code` and [links](https://example.com) work as usual. SQL lives in named code fences, and components use [Markdoc](https://markdoc.dev/docs/syntax) tags (`{% tag ... /%}`).

Object attributes separate their keys with spaces, never commas: `color_options={ color_scale=["#eaf1f7", "#2c5d8a"] min=0 max=1 }`. Commas go only between array items, including between objects in an array (`[{ value=0 color="#eaf1f7" }, { value=1 color="#2c5d8a" }]`). A comma between keys fails to save with `Expected "}", identifier, string, or whitespace but "," found`.

````markdown
---
title: Ad spend
---

# Ad spend

What we spend, where, and what it brings.

```sql ads
select * from {{ "/queries/ads_base" }}
where {{period.filter}} and {{f_campaign.filter}}
```

```sql ads_kpi
select * from {{ "/queries/ads_base" }}
where {{f_campaign.filter}}
```

```sql campaign_options
with t as (
  select campaign, sum(clicks) as n
  from {{ "/queries/ads_base" }}
  where {{period.filter}}
  group by campaign
)
select
  campaign,
  n,
  campaign || ' (' || case
    when n >= 999500 then regexp_replace(printf(case when n < 99950000 then '%.1f' else '%.0f' end, n / 1e6), '\.0$', '') || 'M'
    when n >= 1000 then regexp_replace(printf(case when n < 99950 then '%.1f' else '%.0f' end, n / 1e3), '\.0$', '') || 'K'
    else cast(cast(n as bigint) as varchar)
  end || ' clicks)' as campaign_label
from t
```

{% filter_bar %}
    {% range_calendar id="period" value_column="day" title="Period" default_range="last 90 days" /%}
    {% dropdown id="f_campaign" data="campaign_options" value_column="campaign" label_column="campaign_label" order="n desc" title="Campaign" multiple=true /%}
{% /filter_bar %}

{% row card=true %}
    {% big_value data="ads_kpi" title="Spend" value="sum(cost)" fmt="usd0" date_range={ date="day" range={{period}} } comparison={ compare_vs="prior period" display_type="pct" text="vs prior period" } sparkline={ type="area" x="day" date_grain="week" } /%}
    {% big_value data="ads_kpi" title="Clicks" value="sum(clicks)" fmt="num0" date_range={ date="day" range={{period}} } comparison={ compare_vs="prior period" display_type="pct" text="vs prior period" } /%}
    {% big_value data="ads_kpi" title="CPC" value="sum(cost) / nullif(sum(clicks), 0)" fmt="usd2" date_range={ date="day" range={{period}} } comparison={ compare_vs="prior period" display_type="pct" text="vs prior period" } /%}
{% /row %}

## Over time

{% line_chart data="ads" title="Spend by week" x="day" date_grain="week" y="sum(cost) as cost" series="campaign" y_fmt="usd0" /%}

## Breakdown

{% row %}
    {% bar_chart data="ads" title="Spend by campaign" x="campaign" y="sum(cost) as cost" y_fmt="usd0" /%}
    {% pie_chart data="ads" title="Clicks by device" category="device" value="sum(clicks)" pct=true /%}
{% /row %}

{% table data="ads" title="Campaigns" search=true page_size=20 %}
    {% dimension value="campaign" title="Campaign" /%}
    {% measure value="sum(cost) as cost" fmt="usd0" sort="desc" viz="bar" /%}
    {% measure value="sum(clicks) as clicks" fmt="num0" /%}
    {% measure value="sum(cost) / nullif(sum(clicks), 0) as cpc" title="CPC" fmt="usd2" viz="color" color_options={ color_scale=["#eaf1f7", "#8fb3d3", "#2c5d8a"] } /%}
{% /table %}
````

With `queries/ads_base.sql`:

```sql
select
  cast("Date" as date) as day,
  coalesce("Campaign Name", '(not set)') as campaign,
  "Device" as device,
  "Cost" as cost,
  "Clicks" as clicks
from ppc
```

The KPI cards read `ads_kpi`, which leaves out `{{period.filter}}`: the card applies the period itself through `date_range`, and the comparison needs the rows from before the period. A card on a block that is already period-filtered shows no change.

#### Components

In short (see **Component reference** at the end for when to use each one, with examples):

- `big_value`: one KPI. `value` is an aggregate; `info` adds a tooltip.
- `line_chart`, `bar_chart`: `x`, `y` (an aggregate with an alias), optional `series`, and `date_grain` (`day`, `week`, `month`, `quarter`, `year`) when `x` is a date column.
- `pie_chart`: `category`, `value`, optional `pct=true`.
- `table`: nested `dimension` and `measure` tags; `measure` takes `fmt`, `sort` and `viz` (`bar`, `color`, `delta`, `sparkline`).
- `row`: puts components side by side (2–4 per row); `card=true` boxes them, e.g. the KPI row.
- `tabs` / `tab`: switchable sections of one page.
- `filter_bar`: holds `range_calendar` (dates, `value_column`) and `dropdown` (`data`, `value_column`, `label_column`, `order`, `multiple=true`). A block uses a filter with `where {{<id>.filter}}`. Feed each dropdown from its own options block filtered by the period only, never by the other dropdowns, so its options don't shrink as other filters change.
- `callout`: a note or warning about the data.
- Formats (`fmt`, `y_fmt`): `num0`, `num1`, `pct1`, `usd0`, `usd2`, `eur0`…
- Any other component: pick it from **All supported components** at the end and read its docs with `get-dashboard-component-docs` before using it (see **Component docs**).

Keep it readable: a one-line intro under the title, `##` sections, KPIs first, then trends, then breakdowns, then a detail table.

#### Filters across datasets

A filter works by column name: `{{f_device.filter}}` expands to `device = '…'` or `device in (…)` using the dropdown's `value_column`, in whatever block it is placed. So:

- **Use the same column names for shared filters in every base query.** When a global filter (period, device, channel) touches several datasets, give the column the same name and the same values in each one (`day`, `device`, `channel`, with the same `coalesce` default).
- **Filter each block only on columns its dataset has.** A filter that fits one dataset (country, campaign, landing page) belongs to the blocks of that dataset only. Put its dropdown at the top of that dataset's `##` section rather than in the `filter_bar`, so the viewer can see what it affects. The `filter_bar` holds only filters that apply to the whole page.
- **Show volume in dropdown options.** Give each dropdown its own options block, like `campaign_options` in the example, and set `label_column` and `order` on the dropdown. The option displays "Campaign A (1.5K clicks)" but filters on the plain value, so the same filter still matches the other datasets.
  - **The options block:** filter it with `{{period.filter}}` and nothing else, then group by the dimension and compute the total and its label. Order the dropdown by the total (`order="n desc"`).
    - Don't compute the label in the base query with a window function: it then counts all loaded data and ignores the period.
    - A value with no data in the selected period drops out of the list.
  - **The metric:** count every dropdown on the page by the same metric, the page's main volume metric (sessions, orders, spend). Name it in each option, because a bare number is read as anything from visits to revenue. Put the currency first for money ("$1.2M spend"). Keep the title plain ("Campaign").
  - **Compact numbers:** the dropdown shows `label_column` as plain text, and no `fmt` applies to it. Format the number in SQL with the example's `case`: 987, 1.5K, 570K, 3.8M, 123M.

#### Colour

The theme sets chart colours. Tables take colour through `measure`:

- `viz="color"` shades each cell by its value. `color_options` sets `color_scale` (2 or more colours), `min` and `max` (fixed ends), `midpoint` (centre of a diverging scale; it needs 3 or more colours), `color_stops` (`[{ value=… color=… }, …]`, fixed thresholds), `scale_column` (shade by another column) and `scale_mode="shared"` (one scale across columns).
- `color_options={ conditional_colors="case when … then '#hex' else null end" }` sets colours by rule. On a `dimension` it is a plain `conditional_colors` attribute, and on `table` `row_conditional_colors` shades whole rows.
- `red_negatives=true` shows negatives in red.

Use colour on rates, not on every number. Default to one hue, light to dark, where darker means higher: `["#eaf1f7", "#8fb3d3", "#2c5d8a"]`. Use a diverging scale with `midpoint` only around a real target or zero, and avoid red-green pairs. Say in the intro what darker cells mean.

#### Design

Fonts, CSS and the page theme can't be changed. You design through structure, wording, chart choice and table colour, and design requests are met through those. The first-version list in Step 1 sets what goes on the page; this is how to make it read well.

- **Start from the reader and the subject.** A page for a paid-ads manager and one for a CFO lead with different numbers, at a different grain, in different words. Choose the layout and charts for this data and this reader, not a template you'd use for any dataset.
- **One thing leads.** The answer to the Step 1 question is what the viewer sees first. In the KPI row, put the most important card on the left and keep to 3–6 cards. Give each section one main chart (often a full-width trend) and keep the rest smaller and quieter.
- **Every component earns its place.** Each one answers a question the user has. Cut charts that repeat a KPI or another chart in a different form. A few large charts beat a wall of small ones. Before saving, remove one thing.
- **Colour carries meaning, not decoration.** Leave chart series colours to the theme, and keep `series` to about 5–7 values with the rest grouped as "Other". For table cells, use the scales in **Colour**.
- **Structure is information.** Use `row`, `card=true` and headings only where they group things that belong together. Box the KPI row, not every chart. Don't number sections unless they really are steps (a funnel, a process).
- **Compose rows deliberately.** Pair charts that are read together (the same metric cut two ways). Keep time series full width. In one section, use the same period, grain and formats across charts.
- **Type is Markdown.** `#` for the page title, `##` for sections, `###` rarely. Use sentence case. Avoid the generic generated look: ALL-CAPS labels, a label above every heading, bold or colour on single words, emoji or icons in headings, "A · B · C" meta lines, "→" in text.
- **Write for the viewer.** Use the business's words ("Ad spend"), not column names (`cost_usd`), and put the unit in titles. Where a block can be empty, use `if`/`else` to say what's missing rather than show a blank chart.
- **Check it as the viewer.** Read the page top to bottom: can someone answer the Step 1 question in a few seconds? What would they skip? Remove that.

### Step 4: Save and check

- Before saving, run each base query and any block with window functions or string formatting through `get-data` on its dataset. Replace the alias with `data` and add a `limit`. Saving checks syntax, tags and column names, not results, so this is the only check that catches an empty result, a wrong date cast or wrong window logic.
- New dashboard: `create-dashboard` with `title`, `files` and `datasets`.
- Existing dashboard: read it with `get-dashboard` first, then `update-dashboard`. `files` replaces all files, so send every file, not only the changed ones; copy unchanged files exactly as you read them. `datasets`, when sent, replaces all aliases, so include the existing ones when you add one.
- If saving fails, the error names the file and line: fix it and save again.
- Give the user the `url` from the response, and summarize what's on the dashboard in a few lines.

## Common mistakes

- Joining two aliases in one statement: split it into two blocks, one per dataset.
- Guessing column names: take `columnName` from `get-schema`.
- Charting a text column as a date: cast it in the base query.
- Sending only the changed file on update: the other files are deleted.
- Putting KPI cards with a comparison on a period-filtered block: the previous period has no rows.
- Dropping the comparison because the data is short: shorten the period to whole units of the grain instead.
- Writing dates, month counts or totals into the intro or a callout: they go stale on the next refresh.
- Splitting topics into `tabs` by default: give each topic or dataset its own `##` section unless the user asks for tabs.
- Filtering by month-start dates: the first month of the period drops out. Use the month's last day.
- Putting a filter in a block whose dataset lacks the column, or naming the column differently in another dataset.
- `FILTER (WHERE …)` in a component expression, or commas between keys in an object attribute.
- Telling the user data is refreshed right after starting a run: check `last_success_run_at` first.

## Component reference

The 20 components you'll use most, from the Evidence docs. Examples read a page block `orders` (order_date, channel, country, product, category, revenue, orders, customers, cost); use your own block and column names. Filters are passed to a component by id with `filters=["<id>"]`, or used in SQL with `{{<id>.filter}}`. Examples that pass `filters` assume the page defines those inputs: `date_filter` (range_calendar on order_date), `channel_filter` and `country_filter` (dropdowns); a filter id that no input on the page defines fails validation.

### KPIs

#### big_value

Use for a headline KPI card (one aggregated number) with optional comparison vs prior period/target and a sparkline; group several in a row. For a number inline in prose use value; for a small change indicator use delta; for a metric across many categories use a chart or heat_grid.

Minimal:

```markdoc
{% big_value
	data="orders"
	value="sum(revenue)"
/%}
```

Common:

```markdoc
{% big_value
	data="orders"
	value="sum(revenue)"
	title="Revenue"
	fmt="usd0"
	info="Gross revenue net of refunds"
	filters=["channel_filter"]
	date_range={
		date="order_date"
		range="last 12 months"
	}
	comparison={
		compare_vs="prior year"
		display_type="pct"
		text="vs last year"
	}
	sparkline={
		type="area"
		x="order_date"
		date_grain="month"
	}
/%}
```

#### delta

Use for an inline up/down change indicator (e.g. inside text or a table-like layout) comparing a value to a prior period, target or benchmark. For a headline KPI with its own comparison use big_value; for a plain number use value.

Minimal:

```markdoc
{% delta
	data="orders"
	value="sum(revenue)"
	comparison={
		compare_vs="prior period"
	}
/%}
```

Common:

```markdoc
Revenue this month changed {% delta
	data="orders"
	value="sum(revenue)"
	text="vs. prev month"
	chip=true
	filters=["channel_filter"]
	date_range={
		date="order_date"
		range="this month"
	}
	comparison={
		compare_vs="prior period"
		display_type="pct"
	}
/%}
```

### Charts

#### line_chart

Default choice for trends over time and for comparing a few series on a continuous x-axis; use y2 for a measure on another scale. For one headline number use big_value; for comparing categories use bar_chart; to mix bars and lines use combo_chart.

Minimal:

```markdoc
{% line_chart
    data="orders"
    x="order_date"
    y="sum(revenue)"
    date_grain="month"
/%}
```

Common:

```markdoc
{% line_chart
    data="orders"
    x="order_date"
    y="sum(revenue)"
    y2="sum(orders)"
    date_grain="week"
    date_range={ range="last 6 months" date="order_date" }
    filters=["channel_filter", "country_filter"]
    y_fmt="usd0"
    y2_fmt="num0"
    title="Weekly Revenue and Orders"
    subtitle="Revenue on the left axis, orders on the right"
    line_options={
        smooth=true
        markers={
            shape="circle"
            size=6
        }
    }
/%}
```

#### bar_chart

Use to compare an aggregate across categories or date buckets with vertical bars, optionally split by series (stacked, or stacked="100%" for share). For ranked lists or long labels use horizontal_bar_chart; for a continuous trend use line_chart; to mix bars with lines use combo_chart.

Minimal:

```markdoc
{% bar_chart
    data="orders"
    x="channel"
    y="sum(revenue)"
/%}
```

Common:

```markdoc
{% bar_chart
    data="orders"
    x="order_date"
    y="sum(revenue)"
    series="channel"
    date_grain="month"
    date_range={ range="last 6 months" date="order_date" }
    filters=["country_filter"]
    y_fmt="usd0"
    title="Monthly Revenue by Channel"
    subtitle="Stacked by acquisition channel"
    legend_location="bottom"
    tooltip_fields=[
        { value="sum(orders)" label="Orders" fmt="num0" },
        { value="sum(revenue) / nullif(sum(orders), 0)" label="Avg order" fmt="usd0" }
    ]
/%}
```

#### horizontal_bar_chart

Use to rank or compare categories with long labels (top products, countries), with the category on y and the value on x. For time on the axis or a few short labels use bar_chart.

Minimal:

```markdoc
{% horizontal_bar_chart
    data="orders"
    y="product"
    x="sum(revenue)"
/%}
```

Common:

```markdoc
{% horizontal_bar_chart
    data="orders"
    y="product"
    x="sum(revenue)"
    order="sum(revenue) desc"
    limit=10
    x_fmt="usd0"
    date_range={ range="last 30 days" date="order_date" }
    filters=["channel_filter"]
    title="Top 10 Products by Revenue"
    subtitle="Last 30 days"
    data_labels={
        position="right"
        fmt="usd0k"
    }
/%}
```

#### area_chart

Use for a trend over time where the filled area stresses volume, or where stacked series show how parts build a total (stacked="100%" shows share over time). For a plain trend or overlapping series use line_chart; for comparing categories use bar_chart.

Minimal:

```markdoc
{% area_chart
    data="orders"
    x="order_date"
    y="sum(revenue)"
    date_grain="month"
/%}
```

Common:

```markdoc
{% area_chart
    data="orders"
    x="order_date"
    y="sum(revenue)"
    series="channel"
    date_grain="month"
    date_range={ range="last 12 months" date="order_date" }
    filters=["country_filter"]
    y_fmt="usd0"
    title="Revenue by Channel"
    subtitle="Monthly, last 12 months"
    legend_location="bottom"
    area_options={
        smooth=true
        gradient=true
    }
/%}
```

#### combo_chart

Use to combine different series types (bar, line, area, scatter, bubble children) on one x-axis, usually with a second y-axis via axis="y2" (e.g. revenue bars with an orders line). For a single series type use bar_chart, line_chart or area_chart, which also accept y2.

Minimal:

```markdoc
{% combo_chart data="orders" x="order_date" date_grain="month" %}
    {% bar y="sum(revenue)" /%}
    {% line y="sum(orders)" axis="y2" /%}
{% /combo_chart %}
```

Common:

```markdoc
{% combo_chart
    data="orders"
    x="order_date"
    date_grain="month"
    date_range={ range="last 12 months" date="order_date" }
    filters=["channel_filter"]
    y_fmt="usd0"
    y2_fmt="num0"
    title="Revenue and Orders"
    subtitle="Monthly revenue (bars) vs. order count (line)"
%}
    {% bar y="sum(revenue)" fmt="usd0" /%}
    {% line y="sum(orders)" axis="y2" fmt="num0" options={type="dashed" width=2} /%}
{% /combo_chart %}
```

#### pie_chart

Use for part-to-whole share across a small number of categories; it draws a donut by default (inner_radius="0%" for a full pie). For many categories or precise comparison use bar_chart or horizontal_bar_chart; for nested parts use treemap.

Minimal:

```markdoc
{% pie_chart
    data="orders"
    category="channel"
    value="sum(revenue)"
/%}
```

Common:

```markdoc
{% pie_chart
    data="orders"
    category="channel"
    value="sum(revenue)"
    value_fmt="usd0"
    pct=true
    pct_fmt="pct1"
    date_range={ range="this quarter" date="order_date" }
    filters=["country_filter"]
    title="Revenue Share by Channel"
    subtitle="This quarter"
/%}
```

#### scatter_chart

Use to show the relationship between two aggregated measures, one point per series or point_title group (e.g. cost vs. revenue per product). For a third measure as point size use bubble_chart; for trends over time use line_chart.

Minimal:

```markdoc
{% scatter_chart
    data="orders"
    x="sum(cost)"
    y="sum(revenue)"
    series="channel"
/%}
```

Common:

```markdoc
{% scatter_chart
    data="orders"
    x="sum(cost)"
    y="sum(revenue)"
    series="category"
    point_title="product"
    x_fmt="usd0"
    y_fmt="usd0"
    date_range={ range="last 12 months" date="order_date" }
    title="Revenue vs. Cost by Product"
    subtitle="Each point is a product, coloured by category"
/%}
```

#### funnel_chart

Use to show how a count shrinks through ordered stages (e.g. sessions to carts to orders), with show_percent for conversion from the first stage. The data needs a stage column; for unordered category comparisons use bar_chart, and for flows that branch use sankey_chart.

Minimal:

```markdoc
{% funnel_chart
    data="checkout_funnel"
    category="stage"
    value="sum(sessions)"
/%}
```

Common:

```markdoc
<!-- checkout_funnel: SQL block with one row per stage and day: stage, sessions -->
{% funnel_chart
    data="checkout_funnel"
    category="stage"
    value="sum(sessions)"
    value_fmt="num0"
    show_percent=true
    align="center"
    label_position="outside"
    gap=4
    filters=["channel_filter"]
    title="Checkout Funnel"
    subtitle="Share of sessions reaching each stage"
/%}
```

### Tables

#### table

Use to show aggregated numbers by one or more groupings, cross-tabs (with pivot), or comparisons and in-cell viz, built from dimension/measure/pivot children. For one KPI use big_value; for trends over time prefer line_chart or bar_chart.

Minimal:

```markdoc
{% table data="orders" %}
    {% dimension value="channel" /%}
    {% measure value="sum(revenue)" /%}
{% /table %}
```

Common:

```markdoc
{% table
    data="orders"
    title="Revenue by Channel and Country"
    subtitle="Last 12 months"
    filters=["date_filter", "channel_filter"]
    search=true
    page_size=25
    collapsible=true
    freeze_columns=1
%}
    {% dimension value="channel" /%}
    {% dimension value="country" /%}
    {% measure value="sum(orders)" title="Orders" fmt="num0" /%}
    {% measure
        value="sum(revenue)"
        title="Revenue"
        fmt="usd0"
        viz="bar"
        sort="desc"
    /%}
    {% measure
        value="sum(revenue) / sum(orders) as aov"
        title="AOV"
        fmt="usd2"
    /%}
{% /table %}
```

#### pivot

Use inside `table` to spread a column's values across columns (e.g. years or channels as column headers) for a cross-tab. Needs at least one measure. For row groupings use `dimension`; for charts over time prefer a line or bar chart.

Minimal:

```markdoc
{% table data="orders" %}
    {% dimension value="category" /%}
    {% pivot value="order_date" date_grain="year" /%}
    {% measure value="sum(revenue)" /%}
{% /table %}
```

Common:

```markdoc
{% table
    data="orders"
    title="Revenue by Category and Quarter"
    show_total_column=true
%}
    {% dimension value="category" /%}
    {% pivot
        value="order_date"
        date_grain="quarter"
        sort="asc"
    /%}
    {% measure value="sum(revenue)" fmt="usd0" /%}
{% /table %}
```

### Filters

#### filter_bar

Wrap page-level filter inputs (dropdown, button_group, range_calendar, date_grain_selector, comparison_selector, period_selector, table_filter, toggle, text_input, slider) in a floating bar at the top or bottom of the page. It has no attributes; leave single inline filters outside it.

Minimal:

```markdoc
{% filter_bar %}
    {% range_calendar id="date_filter" /%}
{% /filter_bar %}
```

Common:

```markdoc
{% filter_bar %}
    {% range_calendar
        id="date_filter"
        value_column="order_date"
        default_range="last 30 days"
    /%}
    {% dropdown
        id="channel_filter"
        data="orders"
        value_column="channel"
        title="Channel"
    /%}
    {% date_grain_selector
        id="time_grain"
        default_value="week"
    /%}
{% /filter_bar %}

{% line_chart
    data="orders"
    x="order_date"
    y="sum(revenue)"
    date_grain={{time_grain}}
    filters=["date_filter", "channel_filter"]
/%}
```

#### range_calendar

Date range picker with presets (last 30 days, year to date, ...) and custom named ranges; pass to components via date_range={ range={{id}} }, or set value_column and use filters / {{id.filter}}. To step through whole calendar periods use period_selector; to change grouping grain use date_grain_selector.

Minimal:

```markdoc
{% range_calendar id="date_filter" /%}
```

Common:

```markdoc
{% range_calendar
    id="date_filter"
    title="Order Date"
    value_column="order_date"
    default_range="last 3 months"
    preset_ranges=["last 7 days", "last 30 days", "last 3 months", "year to date", "all time"]
/%}

{% big_value
    data="orders"
    value="sum(revenue)"
    fmt="usd0"
    filters=["date_filter"]
/%}

{% line_chart
    data="orders"
    x="order_date"
    y="sum(revenue)"
    date_grain="week"
    date_range={
        date="order_date"
        range={{date_filter}}
    }
/%}
```

#### dropdown

Default filter input: a searchable select populated with distinct values from a column (data + value_column) or option children; supports multi-select, cascading via filters, and is referenced by id in filters, where or SQL. For 2-6 values button_group is more visible; for dates use range_calendar; for free text use text_input.

Minimal:

```markdoc
{% dropdown
    id="country_filter"
    data="orders"
    value_column="country"
/%}
```

Common:

```markdoc
{% dropdown
    id="channel_filter"
    data="orders"
    value_column="channel"
    title="Channel"
/%}

{% dropdown
    id="country_filter"
    data="orders"
    value_column="country"
    title="Country"
    multiple=true
    default_top_n=5
    order="country"
    filters=["channel_filter"]
    date_range={
        date="order_date"
        range="last 12 months"
    }
/%}

{% bar_chart
    data="orders"
    x="country"
    y="sum(revenue)"
    y_fmt="usd0"
    filters=["channel_filter", "country_filter"]
/%}
```

#### button_group

Segmented buttons to pick one (or with multiple=true, several) of a few values, either distinct values from a column (data + value_column) or hardcoded option children; reference it by id in filters, where or SQL. Best for short lists of 2-6 values; for long lists use dropdown, and for full-width tab navigation use input_tabs.

Minimal:

```markdoc
{% button_group
    id="channel_filter"
    data="orders"
    value_column="channel"
/%}
```

Common:

```markdoc
{% button_group
    id="channel_filter"
    data="orders"
    value_column="channel"
    title="Channel"
    order="channel"
    select_first=true
/%}

{% bar_chart
    data="orders"
    x="order_date"
    y="sum(revenue)"
    y_fmt="usd0"
    date_grain="month"
    filters=["channel_filter"]
/%}
```

#### date_grain_selector

Let viewers switch the time bucket (day, week, month, ...) of time-series charts by passing date_grain={{id}}, or date_trunc({{id}}, ...) in SQL. To pick a date window use range_calendar or period_selector instead.

Minimal:

```markdoc
{% date_grain_selector id="time_grain" /%}
```

Common:

```markdoc
{% date_grain_selector
    id="time_grain"
    default_value="month"
    preset_values=["week", "month", "quarter"]
    title="Group by"
/%}

{% line_chart
    data="orders"
    x="order_date"
    y="sum(revenue)"
    y_fmt="usd0"
    date_grain={{time_grain}}
/%}
```

### Layout

#### row

Use to place components side by side, e.g. several KPIs, two charts, or a heading with a filter or button on the right. Items stretch to share width and wrap on narrow screens. For vertical grouping use stack; for switchable views use tabs.

Minimal:

```markdoc
{% row %}
    {% big_value data="orders" value="sum(revenue)" /%}
    {% big_value data="orders" value="sum(orders)" /%}
{% /row %}
```

Common:

```markdoc
{% row align="center" justify="between" %}
## Revenue by Category
{% dropdown id="channel_filter" data="orders" value_column="channel" /%}
{% /row %}

{% row card=true %}
    {% big_value data="orders" value="sum(revenue)" fmt="usd0" title="Revenue" filters=["channel_filter"] /%}
    {% big_value data="orders" value="sum(orders)" fmt="num0" title="Orders" filters=["channel_filter"] /%}
    {% big_value data="orders" value="sum(revenue) / sum(orders)" fmt="usd0" title="Avg Order Value" filters=["channel_filter"] /%}
{% /row %}
```

#### tabs

Use to let viewers switch between alternative views of the same topic (e.g. revenue by channel vs by country) without lengthening the page. Children must be tab components. For side-by-side comparison use row; for hidden detail behind a button use modal.

Minimal:

```markdoc
{% tabs %}
	{% tab title="Tab 1" %}
		Content for tab 1
	{% /tab %}
	{% tab title="Tab 2" %}
		Content for tab 2
	{% /tab %}
{% /tabs %}
```

Common:

```markdoc
{% tabs variant="well" full_width=true %}
	{% tab title="Revenue" icon="trending-up" default=true %}
		{% line_chart
			data="orders"
			x="order_date"
			y="sum(revenue)"
			date_grain="month"
		/%}
	{% /tab %}
	{% tab title="Customers" icon="users" %}
		{% line_chart
			data="orders"
			x="order_date"
			y="sum(customers)"
			date_grain="month"
		/%}
	{% /tab %}
{% /tabs %}
```

#### callout

Use to highlight a message, note or warning in a colored box (type info, success, warning, error). For collapsible explanatory text use `details`.

Minimal:

```markdoc
{% callout %}
This is an info callout.
{% /callout %}
```

Common:

```markdoc
{% callout type="warning" title="Data Freshness" %}
Orders from the last 24 hours may still be syncing; revenue for today is incomplete.
{% /callout %}
```

## Component docs

The reference above is a short brief. `get-dashboard-component-docs` returns the full docs for any supported component:

- Call it before using a component that isn't in the brief.
- Call it for a briefed component too when you need more than the brief shows: an attribute it doesn't list, or an option you're unsure of.
- `name` is the component's snake_case tag from the list below (`sankey_chart`, `big_value`).
- `include_attributes: true` adds the full attribute list. It's large, so ask for it only when you need an attribute the summary doesn't cover.
- `include_examples: true` adds examples. Ask for them when you're unsure of the syntax.
- Use only components from the list below: it's what our Evidence version renders. The docs follow the latest Evidence release, so an attribute they describe can be missing in ours. If saving rejects an attribute the docs show, drop it.

## All supported components

### Values and KPIs

- `big_value`: a big value with optional comparison, delta and sparkline.
- `delta`: an inline change value with an up/down indicator.
- `value`: a single value from a query, inline in text.
- `heat_grid`: a grid of cells coloured by metric thresholds.
- `progress_bars`: progress bars showing a numerator/denominator ratio per category.

### Charts

- `line_chart`: line chart.
- `area_chart`: area chart.
- `bar_chart`: bar chart.
- `horizontal_bar_chart`: horizontal bar chart.
- `combo_chart`: several series types in one chart; takes `area`, `bar`, `bubble`, `line` and `scatter` children.
- `pie_chart`: pie chart, donut by default (`inner_radius="0%"` for a full pie).
- `scatter_chart`: scatter chart.
- `bubble_chart`: bubble chart.
- `histogram`: distribution of the values in a column.
- `funnel_chart`: conversion through stages.
- `waterfall_chart`: increases and decreases that bridge one total to another.
- `heatmap`: chart of colour-coded cells.
- `calendar_heatmap`: values per day laid out as a calendar.
- `treemap`: nested rectangles sized by value.
- `sankey_chart`: flows between nodes.
- `chord_chart`: flows between nodes around a circle.
- `radar_chart`: values compared across several axes.
- `polar_chart`: bars arranged in a circle.
- `candlestick`: open/high/low/close financial data.
- `custom_echart`: any Apache ECharts chart from a raw ECharts config; an escape hatch for what the built-in charts can't express.

### Inside charts

- `line`, `area`, `bar`, `scatter`, `bubble`: series inside a `combo_chart`.
- `reference_line`: a reference line in a chart.
- `reference_area`: a shaded reference area in a chart.
- `reference_point`: a marked reference point in a chart.
- `sparkline`: a small sparkline chart. In a table, use `measure` with `viz="sparkline"` instead.

### Tables

- `table`: a table of dimensions, pivots and measures.
- `dimension`: a table dimension, with date filtering, date grains and formatting.
- `measure`: a table measure, with comparisons, sparklines and more.
- `pivot`: a table pivot, with date filtering, date grains and formatting.

### Inputs and filters

- `filter_bar`: a floating bar of filters at the top or bottom of the page.
- `range_calendar`: date range picker.
- `period_selector`: steps through complete calendar periods (months, quarters…).
- `dropdown`: dropdown of distinct values from a column.
- `button_group`: segmented buttons of distinct values from a column.
- `input_tabs`: full-width tab-style selector of distinct values from a column; doesn't group with other inputs.
- `option`: an option in a `dropdown` or `button_group`.
- `dropdown_option`: deprecated, use `option`.
- `toggle`: on/off switch giving true/false.
- `slider`: numeric slider.
- `text_input`: free-text input.
- `date_grain_selector`: picks the date grain used in queries.
- `comparison_selector`: picks the comparison used in queries.
- `benchmark_comparison`: a custom benchmark option in a `comparison_selector`.
- `target_comparison`: a custom target option in a `comparison_selector`.
- `table_filter`: a table filter with several conditions.
- `dimension_grid`: a grid of dimension columns with aggregated metrics and bars; clicking filters the page.

### Logic

- `if`: renders its content only when a query returns rows.
- `else_if`: the next condition when the earlier ones fail.
- `else`: renders when no earlier condition passed.
- `repeat`: repeats its content once per distinct value of a column.

### Maps

- `map`: interactive map.
- `area_layer`: choropleth layer in a `map`.
- `point_layer`: lat/lng points in a `map`.
- `heatmap_layer`: density of lat/lng points in a `map`.
- `custom_map`: a map written in JavaScript with Mapbox GL or MapLibre GL, for what `map` can't do.

### Layout

- `row`: places its children side by side.
- `stack`: stacks its children vertically.
- `tabs`: switchable panels.
- `tab`: one panel in `tabs`.
- `accordion`: collapsible sections.
- `accordion_item`: one collapsible section.
- `accordion_title`: rich title for an `accordion_item` when the title holds components (such as `big_value`).
- `details`: a collapsible section with a title.
- `modal`: content shown in a dialog when opened.
- `line_break`: vertical space between content.

### Text and media

- `callout`: a highlighted message, note or warning.
- `note`: small, muted note text.
- `info`: an info icon with a tooltip.
- `icon`: an icon with size and colour.
- `image`: an image from a URL or a query.
- `logo`: a company logo from logo.dev.
- `link_button`: a button linking to a URL.
- `download`: a button that downloads data as an Excel file (up to 500,000 rows via `limit`).
- `iframe`: embeds another URL.
- `audio`: audio player for mp3, wav and similar.
- `clock`: live clock with the current date.
- `html`: custom HTML and JavaScript (D3, Chart.js, Observable Plot…) for visuals the built-in components don't cover.

### Print and PDF

- `print_group`: keeps content together across page breaks, or shows or hides it in print.
- `page_break`: starts a new page in print.
- `hidden_in_print`: hides content in print.
- `only_in_print`: shows content only in print.
