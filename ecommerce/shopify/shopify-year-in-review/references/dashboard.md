# The year-in-review dashboard

A live Claude dashboard (the Data artifact type) built from `assets/dashboard.html`. Every number on it
comes from a live query on the store's Coupler.io dataset, so it re-runs when someone opens it and
extends itself day by day until 31 December. Nothing is pasted in.

Build it after the chat answer, never before: the answer is what the user came for.

## 1. Create it

Create a dashboard from the Data artifact type, titled `<Store name> — <year> in review`. If no Data
type is listed in this session, say so and stop at the chat answer; don't hand-build a page instead.

## 2. Sources

One live source per query in `references/queries.md`, with these ids. Each is a call on the
Coupler.io connector, the same read you used in the chat: the workspace and dataset you picked, and the
query text with `{{YEAR}}` and `{{MIN_UNITS}}` filled in and the column map applied. They only read.

| Id | Query | Title | Description |
|---|---|---|---|
| `year` | year | This year and last year | The sales ladder, orders, AOV and new customers for both windows |
| `months` | months | Net sales by month | Net sales, orders and AOV per month, both years |
| `products` | products | Products and next-year calls | Every product's net sales, units, returns and call, both years |
| `customers` | customers | Customers this year | New, returning, came-back share and top 10% share |
| `peak` | peak | Black Friday to Cyber Monday | Peak sales, share of year and day multiple, both years |
| `peak_days` | peak_days | Days around the peak | Net sales per day around Black Friday, both years |
| `reversals` | reversals | Reversals by type | Returns, refunds and edits this year, by reason |
| `where` | where | Countries and channels | Net sales by shipping country and sales channel |

Leave out the sources for sections that are dead (step 3). The answer comes back as plain rows, so no
loader is needed. Set the page to load new data when it's viewed.

Mark the SQL as SQL so readers see it formatted.

## 3. The page

Take `assets/dashboard.html` and:

**Fill the tokens.**

| Token | Value |
|---|---|
| `{{STORE_NAME}}` | The store's name as the user calls it |
| `{{YEAR}}` | The year under review |
| `{{LAST_YEAR}}` | The year before |
| `{{MIN_UNITS}}` | The units floor for a next-year call, as agreed in section D |
| `{{CURRENCY}}` | The shop currency as a three-letter code, e.g. `USD` |
| `{{PEAK_LABEL}}` | `Black Friday to Cyber Monday`, or the store's own sale name if it ran its own dates |

**Drop dead sections.** Each optional section sits between `<!-- section:NAME -->` and
`<!-- /section:NAME -->`. Remove the whole block, markers included, when coverage killed it:

| Section | Remove when |
|---|---|
| `customers` | No customer id or no customer order index |
| `peak` | The window ends before this year's peak, or the store had no sale period |
| `reversals` | No reversal columns |
| `where` | No shipping country and no order source |
| `festive` | The review isn't made in December or January, or the user doesn't want it. It appears five times (the header and four section headings): remove every one, and take `is-festive` off the header |

The headline, months, products and next-year table always stay; without product titles the run was an
early exit and there is no dashboard.

**Leave everything else as it is.** The page follows the type's rules for who writes what, its
calculations (change on last year, best and weakest month) are declared in the page so readers can
check them, and every figure is marked to its source. Don't restyle it per store.

**The look is Coupler.io's.** Colors come from the Coupler.io Marketing design system (brand navy for
this year, grey for last year, the peach-to-blue wash, accent tints for the calls). The page keeps its
own light ground in every reader theme, because the brand palette is defined for light only. If the
user asks for their own brand, change the `--cp-*` values at the top of the styles and nothing else. In December and January the header also has snow and Fluffy, the
Coupler.io mascot, in a Santa hat, with four more Christmas Fluffys (reindeer, elf, beanie, earmuffs) beside section
headings (the `festive` section). They hide on narrow screens.

## 4. Check, then hand over

Read how the page ran. Fix what the run shows: usually a column the store labels differently. The
sources share one prelude, so a wrong label breaks all of them: fix it in `base` in every source. A source that fails because the reader lacks access isn't a fault.

Hand over in three or four short sentences: what the page shows; that the current month is partial and
the page extends itself until 31 December; that each query runs with the reader's own Coupler.io
access, so someone without access to this data flow sees no numbers; and that the data is only as
fresh as the data flow's last refresh, so a scheduled refresh keeps it current.
