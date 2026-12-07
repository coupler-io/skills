# The live dashboard

A Claude Data dashboard: one page, five live sources, two calculations. Every number on it is a live
query on the saved table from `queries.md`, so the page grows by itself until 31 December, as long
as the data flow refreshes.

## Build

1. Create a Data dashboard titled "My {{YEAR}} in calls" (the user's words win).
2. Add five sources, each a live query through the Coupler.io connector that reads the saved table
   with one section query from `queries.md` (opening block + section, tokens filled). Use the
   same read call that worked in this session, with the workspace named explicitly.

   | Source id | Section | Title |
   |---|---|---|
   | `totals` | Totals and odd facts | Year totals |
   | `months` | Hours by month | Hours by month |
   | `heat` | Weekday × hour pattern | Weekday × hour pattern |
   | `meetings` | Top meeting names | Top meetings by hours |
   | `people` | People | People you call with |
   
   The page reads these exact ids and column names. Rename a column in a query and the page
   shows a dash where it was.
3. Upload the five Christmas Fluffy pictures in `assets/fluffy/` to the dashboard as images, then
   write `assets/dashboard.html` as the page, with `{{YEAR}}` filled in and each `{{FLUFFY_*}}`
   token replaced by its picture's address: `HERO` → `fluffy-hero.svg`, `BUSY` → `fluffy-busy.svg`,
   `BFF` → `fluffy-bff.svg`, `MONTHS` → `fluffy-months.svg`, `MEETINGS` → `fluffy-meetings.svg`.
   Upload them in every month: the page hides Fluffy itself outside December. It
   declares two calculations itself: `topslot` (the always-busy slot, from `heat`) and
   `peakmonth` (the busiest month, from `months`).
4. Read the page's own check. A query waiting for the user's permission to use the connector is
   not a fault; say they'll be asked once when it opens.

## What the page shows

| Section | Sources | Notes |
|---|---|---|
| Headline sentence | `totals` | Hours, hours a week, share of the working day |
| Six tiles | `totals` | Calls, hours, average length, call-free workdays, double bookings, recurring share |
| Always busy at this time | `topslot`, `heat` | Big slot name, share of weeks, weekday × hour heatmap (Mon–Fri) |
| Favorite person to talk to | `people` | First row (most one-on-one hours), then a bar list of the eight people with most hours together |
| Month by month | `months`, `peakmonth` | Bar per month; says the current month only runs to yesterday |
| Greatest hits | `meetings` | Top ten meeting names by hours |
| Odd facts | `totals` | Longest call, busiest day, earliest and latest, one-on-one and organized shares |
| How calls are counted | — | A closed note at the foot with the call definition |

**The keep / trim / drop calls stay in the chat answer**, not on the page: the page is the fun
look back, the calls are the user's to weigh.

## Look

**The look is Coupler.io's.** Colors come from the Coupler.io Marketing design system: brand navy
(`blue-800`) for every bar and heatmap cell, `blue-900` for headings and big numbers, the
peach-to-blue wash (`sunset-light` → `blue-300`) behind the hero, white cards on a `grey-100`
ground. They sit as `--cp-*` variables at the top of the page's styles, mapped onto the dashboard's
own color tokens, so the page keeps its light, on-brand ground in every reader theme (the palette
is defined for light only). Same tokens as the other year-in-review dashboards in this library. If
the user asks for their own brand, change the `--cp-*` values and nothing else.

## Fluffy

Coupler.io's mascot in his Christmas outfits: a big one beside the title, small ones peeking over
the corners of the slot, people, months and meetings cards. A script at the top of the page hides
all five unless the reader's clock says December, so a run in March gets the plain page with no
rework. The pictures carry no data and are decoration only (empty `alt` on the corner ones).

The same December check adds light snowfall behind the hero text: white flakes with a faint
`blue-500` edge so they show on the peach-to-blue wash. It stays in the hero, never over a chart.
Readers who prefer reduced motion get still flakes.

## Tone

The fixed text carries the jokes ("'Quick sync' was never quick"). Data never does: names,
titles and numbers are shown as they are. Edit the fixed text freely; leave the drawings alone.

## Who sees what

Each live query runs with the reader's own Coupler.io access, so a colleague who opens the page
sees nothing unless they can read this workspace. The page shows other people's names and hours
together: say so before the user shares it.
