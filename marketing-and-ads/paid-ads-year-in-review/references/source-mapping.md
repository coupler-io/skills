# Source mapping: from each ad platform to one combined table

Every section of the review reads one table with this shape. Build it once per user and save it
(SKILL.md, E).

| Shared column | Type | What goes in it |
|---|---|---|
| `day` | date | The report date. The source must be split by day |
| `channel` | text | The platform's name as the user knows it: "Google Ads", "Meta Ads", "LinkedIn Ads"… |
| `account` | text | Ad account name or ID, so two accounts on one platform stay apart |
| `campaign` | text | Campaign name |
| `spend` | number | Amount spent, in the account's currency |
| `currency` | text | The account's currency code. Read it from the column's format in the schema, or ask |
| `impressions` | number | Impressions |
| `clicks` | number | Clicks. Use link or outbound clicks where the platform separates them and the user prefers it; say which |
| `results` | number | The user's key result (SKILL.md, C, question 1) |
| `result_value` | number | Conversion value or revenue, where the platform reports one; otherwise NULL |

## Reading a platform's dataset

**Never take a column name from this file or from a sibling skill.** Labels change when a user or a
template renames them: in one test account, Google Ads had its date as "Report: Date" and LinkedIn
Ads as "Dimension: Report date" inside the same data flow (checked 2026-12-07). Read the schema of
each dataset and match by meaning, then check the values with a small query before mapping.

What to check in each dataset:

1. **Daily.** One row per day. A dataset split by month or with no date column can't feed the
   review. Offer to set the source to split by day.
2. **Campaign level.** One row per campaign per day, or finer (ad set, ad), which the table sums up.
   An account-level dataset still gives monthly spend and the channel table, without campaigns.
3. **How far back it goes.** Query the earliest and latest date. A new source starts 60 days back by
   default, TikTok Ads 30 (the start date is a source setting). Offer to move it to 1 January last
   year.
4. **Spend and its unit.** Read the column's format. A spend column far larger than the platform's
   UI would show is a unit problem; stop and check before mapping.
5. **The result column.** Pick the column that matches the user's key result. If there are several
   (all conversions and conversions, or one per action type), show the candidates and ask once.
6. **Duplicated rows.** Breakdowns (placement, device, ad type) multiply rows. Sum within day,
   channel and campaign; never pick one breakdown row.

## Where results usually sit

Checked against Coupler.io's own data flows on 2026-12-07. Treat as where to look first, then
confirm in the schema.

| Platform | Notes |
|---|---|
| Google Ads | The campaign performance report split by date carries conversions and view-through conversions side by side. Use conversions unless the user counts view-through |
| Facebook Ads (Meta Ads) | The Reports and insights entity, split daily. The PPC multi-channel template's column set has spend, impressions and clicks but no conversion column; add the action that is the key result to the source's columns |
| LinkedIn Ads | The "Ad analytics by single dimension" report split daily. Cost comes in USD and in the account's currency as two separate metrics; pick one and keep it. Conversions are the external website conversions metric. Metrics are chosen in the wizard by the user, not by you (SKILL.md, C) |
| TikTok Ads | The basic campaign report in the template carries spend, impressions and clicks only. Conversion metrics are separate choices on the source; ask the user to select the one that is the key result in the wizard (SKILL.md, C) |
| Instagram Ads | Can read the same Meta ad account as Facebook Ads. Compare account IDs; if they match, use one |
| Microsoft Ads (Bing Ads), Amazon Ads, Apple Search Ads, Pinterest Ads, Snapchat Ads, X (Twitter) Ads, Reddit ads, Quora Ads, Spotify Ads, StackAdapt, Taboola, Outbrain Amplify, ChatGPT Ads | Not checked against a live dataset for this skill. Read the schema; if no conversion column exists, check the source's metric options before calling results absent |

A missing conversion column is almost never a dead end. It is one more column, or one more metric
choice, on the source, made by you or by the user depending on the connector (SKILL.md, C).

## The PPC multi-channel template

Coupler.io's "PPC multi-channel dashboard" template brings several ad platforms into one data flow
and adds an Append table. That Append table is **not** the combined table: it stacks the platforms
but keeps each one's own column names, so the same measure sits in different columns per platform
(checked 2026-12-07: TikTok spend landed in its own column, apart from the others' spend). Use the
template to get the sources into one data flow, then build the combined table on top.

## Building the combined table

A saved SQL dataset in the data flow that holds all the ad sources. One SELECT per platform, joined
with UNION ALL, each one mapping that platform's columns onto the shared shape and summing to day ×
campaign. Shape of one branch (column names are placeholders; take the real ones from the schema):

```sql
SELECT
  CAST(<date column> AS DATE)          AS day,
  'Google Ads'                         AS channel,
  CAST(<account column> AS VARCHAR)    AS account,
  <campaign name column>               AS campaign,
  SUM(COALESCE(<spend column>, 0))     AS spend,
  '<currency code>'                    AS currency,
  SUM(COALESCE(<impressions>, 0))      AS impressions,
  SUM(COALESCE(<clicks>, 0))           AS clicks,
  SUM(COALESCE(<conversions>, 0))      AS results,
  SUM(<conversion value>)              AS result_value   -- NULL where the platform has none
FROM <that platform's dataset table name>
GROUP BY 1, 2, 3, 4
```

Then:

- **Text values may carry embedded quotes** in some datasets. Look at a few values; if they do,
  strip them in the branch (`replace(col, '"', '')`) so channel and campaign names match.
- **Cast every branch to the same types** so the UNION doesn't fail on one platform's text numbers.
- **Run a preview**, read the new dataset's schema, and compare each platform's yearly spend with
  the same sum on the platform's own dataset. They should match to the cent; if not, a breakdown is
  duplicating rows or a filter dropped some.
- **Write the mapping into the dataset's AI context** (SKILL.md, E).
