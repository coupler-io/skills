# Building the dashboard

The review is delivered as a live Claude dashboard (the Data artifact type): every number re-runs
against the user's combined table when the page opens, and each one shows the query behind it.
[../assets/dashboard.html](../assets/dashboard.html) is the page, already laid out and tested. Fill
it in; don't redesign it unless the user asks.

Follow the dashboard type's own instructions for how to save the page and its sources and how to
check it after saving. This file covers only what is specific to the year in review.

## 1. Sources

Seven live sources, one per query in [queries.md](queries.md), with these exact IDs (the page reads
them by name):

| Source ID | Query | Title on the dashboard |
|---|---|---|
| `channels` | channels | {{YEAR}} totals by channel |
| `monthly` | monthly | Spend and {{RESULTS}} by month and channel |
| `campaigns` | campaigns | {{YEAR}} campaigns |
| `yoy` | yoy | {{YEAR}} vs {{PREV}}, same dates |
| `bestworst` | bestworst | Best and worst month per channel |
| `brand_split` | brand_split | Brand search vs the rest of search |
| `peak` | peak | {{PEAK_NAME}} vs a usual week |

Each one is the Coupler.io call you used to run that SQL in this session: same connector, same
workspace, the combined dataset's ID and the filled-in SQL. Leave out the sources of sections you
removed. If the run had to query each platform on its own (no combined table), the dashboard needs
one source per platform per query instead; say so and keep the page to the sections the user asked
for.

The page also declares three calculations itself (`summary`, `verdict`, `spend_by_month`). Keep them.

## 2. Sections

Every section in the page sits between `<!-- section:NAME -->` and `<!-- /section:NAME -->`. Remove a
section by deleting everything between and including its two markers. Some markers appear more than
once: `brand` also wraps a headline sentence and a tile, and `yoy` also wraps the line under the spend
tile. Remove every one.

| Marker | Remove when |
|---|---|
| `brand` | No search channel, or no campaign matches the brand terms |
| `onoff` | Only one channel |
| `months` | No result column |
| `campaigns` | No campaign names |
| `yoy` | No data from last year at all |
| `peak` | No peak period set, or its dates are outside the data |
| `value` | No conversion value on any platform |
| `festive` | The review isn't made in December or January, or the user doesn't want it. It appears in the header and beside four section headings: remove every one, and take `is-festive` off the header |

`header`, `tiles`, `mix`, `efficiency` and `notes` always stay. Without a result column, also remove
the cost-per-result columns, the halves chart and the call column from `efficiency`, and say on the
page that the review shows delivery only.

A section the user asks for that isn't here is built the same way: a query over the combined table,
a source with its own ID, and a block in the page whose numbers carry their source.

## 3. Placeholders

Replace every `{{…}}` in the page. None may remain.

| Placeholder | What to put |
|---|---|
| `{{YEAR}}`, `{{PREV}}` | The year under review and the year before |
| `{{NEXT}}` | The year after, for the call column ("2027 call") |
| `{{KICKER}}` | Company or client name |
| `{{RESULT}}`, `{{RESULTS}}`, `{{RESULTS_CAP}}` | The key result, singular, plural and capitalised plural: "signup", "signups", "Signups" |
| `{{CUR}}` | Currency symbol of the accounts, e.g. `$`. With several currencies, stop: see SKILL.md, Rules |
| `{{TARGET_OR_NULL}}` | The user's target cost per result as a number, e.g. `80`, or `null` for the median of the channels |
| `{{MIN_RESULTS}}` | The results floor for a call as a number, e.g. `10` (SKILL.md, C, question 3) |
| `{{T_TEXT}}` | The same in words: "the 80 target you set" or "the median of the channels' own cost per signup" |
| `{{ZERO_SPEND}}`, `{{ZERO_SPEND_TEXT}}` | Spend at which a campaign with no results is worth listing: twice the reference, rounded; as a number and as text with the currency |
| `{{MIN_MONTH_SPEND_TEXT}}` | The `{{MIN_MONTH_SPEND}}` value from queries.md, as text with the currency |
| `{{BRAND_DEF}}` | One sentence: which channels and which campaign names count as brand search |
| `{{PEAK_NAME}}`, `{{PEAK_DEF}}` | The peak's name ("Black Friday") and one sentence with both years' dates |
| `{{PARTIAL_MONTH_NOTE}}` | " December holds only the days synced so far." when the year isn't over; otherwise empty |
| `{{RESULT_MAPPING_NOTE}}` | Empty when every platform counts the same thing. Otherwise one sentence per difference, e.g. " TikTok Ads counts complete registrations as signups." (start with a space) |
| `{{YOY_COVERAGE_NOTE}}` | One sentence naming the platforms whose last-year data starts late, and when. Empty when all start on 1 January (start with a space) |
| `{{DATA_DESC}}` | Which platforms and accounts, the combined dataset's name, and that rows with no spend, clicks or impressions are left out |

Words the data decides (who leads, what rose) are drawn by the page from its sources. Never type a
number into the page's text.

**The look is Coupler.io's.** Colors come from the Coupler.io Marketing design system: brand navy for
this year, grey for last year, the peach-to-blue wash behind the header, a brand palette for the
channels and accent tints for the calls. The page keeps its own light ground in every reader theme,
because the brand palette is defined for light only. If the user asks for their own brand, change
the `--cp-*` values at the top of the styles and nothing else. In December and January the header also has snow and Fluffy, the
Coupler.io mascot, in a Santa hat, with four more Christmas Fluffys (reindeer, elf, beanie,
earmuffs) beside section headings (the `festive` section). They hide on narrow screens.

## 4. Check, then hand over

After saving, check the page with the dashboard type's own check and fix what it reports. Then
compare three figures on the page with your own query results: total spend, the top channel's cost
per result, and one channel's call. If they differ, the page is wrong, not the data.

Hand over in chat as SKILL.md, G says. Say that the numbers run with each reader's own access to the
Coupler.io workspace, so a reader without access sees no numbers.

## Without the dashboard type

Build one self-contained HTML page with the same sections in the same order, the numbers from the
query results written in, and simple inline SVG charts. Say that it shows the numbers as of today
and won't update by itself.
