# Queries

Tokens: `{{SOURCE_TABLE}}` is the events dataset's table name in the data flow, `{{TZ}}` the user's IANA timezone (for example `Europe/Kyiv`), `{{YEAR}}` the review year.

## 1. The saved table: one row per occurrence

Saved once as a SQL dataset in the Google Calendar data flow. It is the only place that names the source's columns (in `base`): the labels below are the connector's defaults for the events entity, checked against a live data flow on 2026-12-07. Check them against the schema before saving.

What it does, in order:

- **base** reads the events and works out whether each has a video link.
- **masters → occurrences** expands every recurring series day by day, in the event's own timezone so a 10:00 meeting stays at 10:00 after a clock change, up to its end date, its count, or 31 December of the current year.
- **kept** drops occurrences that were moved or cancelled: Google returns those as their own rows, linked by series id and original start.
- **singles** are one-off events plus those moved occurrences.
- The final select keeps calls (default events with a video link, up to 8 hours) and out-of-office events, in the user's timezone, with the user's answer, whether they organized it, and the invitee count (rooms excluded).

Output columns: `kind` (`call` or `out_of_office`), `occurrence_id`, `series_id` (empty for one-offs), `title`, `local_start`, `local_end`, `minutes`, `my_answer` (`accepted`, `tentative`, `declined`, `needsAction`), `you_organized`, `invitees`, `attendees` (the raw attendee list).

```sql
WITH
params AS (
  SELECT
    '{{TZ}}' AS tz,
    make_date(year(CAST(timezone('{{TZ}}', now()) AS DATE)), 12, 31) AS horizon
),
-- The only block that names source columns. A relabel is fixed here.
base AS (
  SELECT
    "id"                                              AS id,
    "status"                                          AS status,
    coalesce("eventType", 'default')                  AS event_type,
    coalesce(nullif(trim("summary"), ''), '(no title)') AS title,
    CAST("start.dateTime" AS TIMESTAMPTZ)             AS start_ts,
    CAST("end.dateTime" AS TIMESTAMPTZ)               AS end_ts,
    coalesce("start.timeZone", (SELECT tz FROM params)) AS event_tz,
    "recurrence"                                      AS rrule,
    "recurringEventId"                                AS series_id,
    CAST("originalStartTime.dateTime" AS TIMESTAMPTZ) AS original_ts,
    "attendees"                                       AS attendees_json,
    coalesce("organizer.self", false)                 AS i_organized,
    coalesce(
      nullif("hangoutLink", ''),
      nullif("conferenceData.conferenceSolution.name", ''),
      nullif(regexp_extract(coalesce("location", '') || ' ' || coalesce("description", ''),
        '(zoom\.us/j|teams\.microsoft\.com/l/meetup|meet\.google\.com/[a-z]|whereby\.com/|webex\.com/meet)', 1), '')
    )                                                 AS call_link
  FROM {{SOURCE_TABLE}}
),
masters AS (
  SELECT *,
    regexp_extract(rrule, 'FREQ=([A-Z]+)', 1)                                  AS freq,
    coalesce(TRY_CAST(nullif(regexp_extract(rrule, 'INTERVAL=([0-9]+)', 1), '') AS INT), 1) AS intv,
    TRY_CAST(strptime(nullif(regexp_extract(rrule, 'UNTIL=([0-9]{8})', 1), ''), '%Y%m%d') AS DATE) AS until_d,
    TRY_CAST(nullif(regexp_extract(rrule, 'COUNT=([0-9]+)', 1), '') AS INT)    AS cnt,
    nullif(regexp_extract(rrule, 'BYDAY=([^;]+)', 1), '')                      AS byday,
    timezone(event_tz, start_ts)                                               AS local_start
  FROM base
  WHERE rrule IS NOT NULL AND status = 'confirmed' AND start_ts IS NOT NULL
),
candidates AS (
  SELECT m.*,
    UNNEST(generate_series(CAST(m.local_start AS DATE),
                           least(coalesce(m.until_d, p.horizon), p.horizon),
                           INTERVAL 1 DAY)) AS day_ts
  FROM masters m, params p
),
matched AS (
  SELECT *, CAST(day_ts AS DATE) AS d,
    ['SU','MO','TU','WE','TH','FR','SA'][dayofweek(day_ts) + 1] AS dcode
  FROM candidates
),
occurrences AS (
  SELECT *, row_number() OVER (PARTITION BY id ORDER BY d) AS n_occ
  FROM matched
  WHERE CASE freq
    WHEN 'DAILY' THEN datediff('day', CAST(local_start AS DATE), d) % intv = 0
         AND (byday IS NULL OR list_contains(string_split(byday, ','), dcode))
    WHEN 'WEEKLY' THEN datediff('week', date_trunc('week', CAST(local_start AS DATE)), date_trunc('week', d)) % intv = 0
         AND CASE WHEN byday IS NULL THEN dayofweek(d) = dayofweek(local_start)
                  ELSE list_contains(string_split(byday, ','), dcode) END
    WHEN 'MONTHLY' THEN datediff('month', CAST(local_start AS DATE), d) % intv = 0
         AND CASE
               WHEN byday IS NULL THEN day(d) = day(local_start)
               WHEN right(byday, 2) <> dcode THEN false
               WHEN TRY_CAST(regexp_extract(byday, '^([+-]?[0-9])', 1) AS INT) > 0
                 THEN (day(d) - 1) // 7 + 1 = TRY_CAST(regexp_extract(byday, '^([+-]?[0-9])', 1) AS INT)
               WHEN TRY_CAST(regexp_extract(byday, '^([+-]?[0-9])', 1) AS INT) < 0
                 THEN day(d) > day(last_day(d)) + 7 * TRY_CAST(regexp_extract(byday, '^([+-]?[0-9])', 1) AS INT)
               ELSE false END
    WHEN 'YEARLY' THEN month(d) = month(local_start) AND day(d) = day(local_start)
         AND datediff('year', CAST(local_start AS DATE), d) % intv = 0
    ELSE false END
),
expanded AS (
  SELECT
    o.id || '_' || strftime(o.d, '%Y%m%d') AS occ_id,
    o.id AS master_id,
    o.title, o.attendees_json, o.i_organized, o.call_link, o.event_type,
    timezone(o.event_tz, o.d + CAST(o.local_start AS TIME)) AS start_ts,
    timezone(o.event_tz, o.d + CAST(o.local_start AS TIME)) + (o.end_ts - o.start_ts) AS end_ts
  FROM occurrences o
  WHERE o.cnt IS NULL OR o.n_occ <= o.cnt
),
-- Drop occurrences that were moved or cancelled: those come back as their own rows.
kept AS (
  SELECT e.* FROM expanded e
  WHERE NOT EXISTS (
    SELECT 1 FROM base x
    WHERE x.series_id = e.master_id AND x.original_ts = e.start_ts
  )
),
singles AS (
  SELECT id AS occ_id, series_id AS master_id, title, attendees_json, i_organized, call_link, event_type, start_ts, end_ts
  FROM base
  WHERE status = 'confirmed' AND rrule IS NULL AND start_ts IS NOT NULL

)
SELECT
  CASE WHEN e.event_type = 'outOfOffice' THEN 'out_of_office' ELSE 'call' END AS kind,
  e.occ_id                                   AS occurrence_id,
  e.master_id                                AS series_id,
  e.title                                    AS title,
  timezone(p.tz, e.start_ts)                 AS local_start,
  timezone(p.tz, e.end_ts)                   AS local_end,
  date_diff('minute', e.start_ts, e.end_ts)  AS minutes,
  coalesce(nullif(regexp_extract(
    regexp_extract(e.attendees_json, '\{[^{}]*"self": ?true[^{}]*\}', 0),
    '"responseStatus": ?"([A-Za-z]+)"', 1), ''), 'accepted') AS my_answer,
  e.i_organized                              AS you_organized,
  len(regexp_extract_all(coalesce(e.attendees_json, ''), '"email"'))
    - len(regexp_extract_all(coalesce(e.attendees_json, ''), '"resource": ?true')) AS invitees,
  e.attendees_json                           AS attendees
FROM (SELECT * FROM kept UNION ALL SELECT * FROM singles) e, params p
WHERE (e.event_type = 'outOfOffice')
   OR (e.event_type = 'default' AND e.call_link IS NOT NULL
       AND e.end_ts > e.start_ts AND date_diff('minute', e.start_ts, e.end_ts) <= 480)
```

## 2. Section queries

Run against the saved table (it is `data` in a query). Each is self-contained: the same opening block, then the section. The opening block casts every column, because the saved table returns times and numbers as text.

Opening block, shared by every section:

```sql
WITH
w AS (
  SELECT make_date({{YEAR}}, 1, 1) AS win_start,
         least(CAST(timezone('{{TZ}}', now()) AS DATE) - 1, make_date({{YEAR}}, 12, 31)) AS win_end
),
cal AS (
  SELECT
    "kind"                              AS kind,
    "occurrence_id"                     AS occurrence_id,
    "series_id"                         AS series_id,
    "title"                             AS title,
    CAST("local_start" AS TIMESTAMP)    AS local_start,
    CAST("local_end" AS TIMESTAMP)      AS local_end,
    CAST("minutes" AS INTEGER)          AS minutes,
    "my_answer"                         AS my_answer,
    CAST("you_organized" AS BOOLEAN)    AS you_organized,
    CAST("invitees" AS INTEGER)         AS invitees,
    "attendees"                         AS attendees
  FROM data
),
invites AS (
  SELECT c.* FROM cal c, w
  WHERE c.kind = 'call' AND CAST(c.local_start AS DATE) BETWEEN w.win_start AND w.win_end
),
calls AS (SELECT * FROM invites WHERE my_answer <> 'declined')
```

### Totals and odd facts

One row: calls, hours, hours a week, share of the working day, call-free workdays, days off, busiest day, longest call, double bookings, earliest start, latest end, and the recurring, organized and one-on-one shares.

```sql
-- opening block here
,
days AS (
  SELECT CAST(t.d AS DATE) AS d FROM w, UNNEST(generate_series(w.win_start, w.win_end, INTERVAL 1 DAY)) AS t(d)
),
days_off AS (
  SELECT DISTINCT dd.d FROM days dd JOIN cal o
    ON o.kind = 'out_of_office'
   AND o.local_start < dd.d + INTERVAL 1 DAY AND o.local_end > CAST(dd.d AS TIMESTAMP)
),
workdays AS (SELECT d FROM days WHERE isodow(d) <= 5 AND d NOT IN (SELECT d FROM days_off)),
call_days AS (SELECT DISTINCT CAST(local_start AS DATE) AS d FROM calls),
busiest AS (
  SELECT CAST(local_start AS DATE) AS d, SUM(minutes) AS m, COUNT(*) AS n
  FROM calls GROUP BY 1 ORDER BY m DESC, d LIMIT 1
),
longest AS (
  SELECT title AS t, minutes AS m, CAST(local_start AS DATE) AS d
  FROM calls ORDER BY minutes DESC, local_start LIMIT 1
),
clashes AS (
  SELECT COUNT(DISTINCT a.occurrence_id) AS n FROM calls a JOIN calls b
    ON a.occurrence_id <> b.occurrence_id
   AND a.local_start < b.local_end AND b.local_start < a.local_end
)
SELECT
  (SELECT win_start FROM w) AS window_start,
  (SELECT win_end FROM w)   AS window_end,
  COUNT(*)                                                           AS calls,
  round(SUM(minutes) / 60.0, 1)                                    AS call_hours,
  round(SUM(minutes) / 60.0 / nullif((SELECT COUNT(*) FROM workdays) / 5.0, 0), 1) AS hours_per_week,
  round(100.0 * SUM(minutes) / 60.0 / nullif((SELECT COUNT(*) FROM workdays) * 8, 0), 0) AS pct_of_workday,
  round(avg(minutes), 0)                                           AS avg_minutes,
  (SELECT COUNT(*) FROM workdays)                                    AS workdays,
  (SELECT COUNT(*) FROM days_off WHERE isodow(d) <= 5)              AS days_off,
  (SELECT COUNT(*) FROM workdays WHERE d NOT IN (SELECT d FROM call_days)) AS call_free_workdays,
  (SELECT d FROM busiest)                                            AS busiest_day,
  (SELECT n FROM busiest)                                            AS busiest_day_calls,
  (SELECT round(m / 60.0, 1) FROM busiest)                           AS busiest_day_hours,
  (SELECT t FROM longest)                                            AS longest_call,
  (SELECT m FROM longest)                                            AS longest_minutes,
  (SELECT d FROM longest)                                            AS longest_day,
  (SELECT n FROM clashes)                                            AS double_booked_calls,
  left(CAST(min(CAST(local_start AS TIME)) AS VARCHAR), 5)         AS earliest_start,
  left(CAST(max(CAST(local_end AS TIME)) AS VARCHAR), 5)           AS latest_end,
  round(100.0 * SUM(CASE WHEN series_id IS NOT NULL THEN minutes END) / nullif(SUM(minutes), 0), 0) AS pct_hours_recurring,
  round(100.0 * SUM(CASE WHEN you_organized THEN minutes END) / nullif(SUM(minutes), 0), 0)   AS pct_hours_you_organized,
  round(100.0 * SUM(CASE WHEN invitees = 2 THEN minutes END) / nullif(SUM(minutes), 0), 0)    AS pct_hours_one_on_one
FROM calls
```

### Hours by month

One row per month: calls, hours, days with calls.

```sql
-- opening block here
SELECT
  strftime(local_start, '%Y-%m')          AS month,
  COUNT(*)                                  AS calls,
  round(SUM(minutes) / 60.0, 1)           AS call_hours,
  COUNT(DISTINCT CAST(local_start AS DATE)) AS days_with_calls
FROM calls
GROUP BY 1
ORDER BY 1
```

### Weekday × hour pattern

One row per weekday and hour with a call: minutes, weeks with a call in that slot, weeks with any call, and the share. The always-busy slot is the row with the highest share (ties: more minutes).

```sql
-- opening block here
,
slots AS (
  SELECT c.local_start AS s, c.local_end AS e, t.h AS slot
  FROM calls c,
       UNNEST(generate_series(date_trunc('hour', c.local_start), c.local_end - INTERVAL 1 MINUTE, INTERVAL 1 HOUR)) AS t(h)
),
active_weeks AS (SELECT COUNT(DISTINCT date_trunc('week', local_start)) AS n FROM calls)
SELECT
  isodow(slot)                                             AS weekday,
  ['Mon','Tue','Wed','Thu','Fri','Sat','Sun'][isodow(slot)] AS weekday_name,
  hour(slot)                                               AS hour,
  SUM(date_diff('minute', greatest(s, slot), least(e, slot + INTERVAL 1 HOUR))) AS call_minutes,
  COUNT(DISTINCT date_trunc('week', slot))                 AS weeks_with_a_call,
  (SELECT n FROM active_weeks)                             AS active_weeks,
  round(100.0 * COUNT(DISTINCT date_trunc('week', slot)) / (SELECT n FROM active_weeks), 0) AS pct_of_weeks
FROM slots
GROUP BY 1, 2, 3
ORDER BY 1, 3
```

### Top meeting names

Top 15 names by hours, grouped ignoring case and extra spaces.

```sql
-- opening block here
SELECT
  any_value(title)                       AS meeting,
  COUNT(*)                                 AS calls,
  round(SUM(minutes) / 60.0, 1)          AS call_hours,
  round(avg(minutes), 0)                 AS avg_minutes,
  bool_or(series_id IS NOT NULL)         AS recurring,
  min(CAST(local_start AS DATE))         AS first_call,
  max(CAST(local_start AS DATE))         AS last_call
FROM calls
GROUP BY lower(regexp_replace(trim(title), '\s+', ' ', 'g'))
ORDER BY call_hours DESC, calls DESC
LIMIT 15
```

### People

Top 15 people by one-on-one hours, then hours together. Only people who accepted or said maybe.

```sql
-- opening block here
,
seats AS (
  SELECT c.occurrence_id AS occ, c.minutes AS m, c.invitees AS n, c.local_start AS ts,
    unnest(from_json(c.attendees,
      '[{"email":"VARCHAR","displayName":"VARCHAR","self":"BOOLEAN","responseStatus":"VARCHAR","resource":"BOOLEAN"}]')) AS a
  FROM calls c
),
me AS (SELECT any_value(lower(a.email)) AS email FROM seats WHERE a.self)
SELECT
  coalesce(any_value(a.displayName), replace(split_part(lower(a.email), '@', 1), '.', ' ')) AS person,
  lower(a.email)                                                    AS email,
  split_part(lower(a.email), '@', 2) <> split_part((SELECT email FROM me), '@', 2) AS outside_your_company,
  COUNT(DISTINCT occ)                                               AS calls_together,
  round(SUM(m) / 60.0, 1)                                           AS hours_together,
  round(SUM(CASE WHEN n = 2 THEN m ELSE 0 END) / 60.0, 1)           AS one_on_one_hours,
  COUNT(DISTINCT CASE WHEN n = 2 THEN occ END)                      AS one_on_ones,
  max(CAST(ts AS DATE))                                             AS last_call
FROM seats
WHERE NOT coalesce(a.self, false)
  AND NOT coalesce(a.resource, false)
  AND a.responseStatus IN ('accepted', 'tentative')
GROUP BY lower(a.email)
ORDER BY one_on_one_hours DESC, hours_together DESC
LIMIT 15
```

### Recurring meetings and the next-year call

Every invite in the window, declined ones included, grouped by meeting name for series only. The call follows section F of SKILL.md.

```sql
-- opening block here
,
series AS (
  SELECT
    lower(regexp_replace(trim(title), '\s+', ' ', 'g'))      AS k,
    any_value(title)                                         AS meeting,
    COUNT(*)                                                   AS invites,
    SUM(CASE WHEN my_answer = 'declined' THEN 1 ELSE 0 END)  AS declined,
    SUM(CASE WHEN my_answer <> 'declined' THEN minutes ELSE 0 END) AS attended_minutes,
    median(minutes)                                          AS typical_minutes,
    max(invitees)                                            AS invitees,
    bool_or(you_organized)                                   AS you_organize,
    max(CAST(local_start AS DATE))                           AS last_invite,
    COUNT(*) / (datediff('day', min(local_start), max(local_start)) / 7.0 + 1) AS per_week
  FROM invites
  WHERE series_id IS NOT NULL
  GROUP BY 1
)
SELECT
  meeting, invites, declined,
  round(100.0 * declined / invites, 0) AS pct_declined,
  round(attended_minutes / 60.0, 1)    AS hours_attended,
  typical_minutes, invitees, you_organize, last_invite,
  CASE
    WHEN invites < 4                                         THEN 'Too new to call'
    WHEN last_invite < (SELECT win_end FROM w) - 30          THEN 'Already ended'
    WHEN declined * 2 >= invites                             THEN 'Drop it'
    WHEN invitees >= 8 AND NOT you_organize                  THEN 'Ask for notes instead'
    WHEN typical_minutes >= 50 AND per_week >= 0.75           THEN 'Trim to 45 min'
    ELSE 'Keep'
  END AS call_for_next_year
FROM series
ORDER BY hours_attended DESC
LIMIT 20
```

## 3. Checks before trusting the numbers

- **Expansion worked:** the saved table has more call rows than the events dataset has rows with a video link. If it has about the same, series were not expanded: check the repeat rule column is present.
- **Window is whole:** the earliest call is in early January. A first call in the last few weeks means the "updated since" filter is still set (section B, step 2).
- **Timezone:** the earliest start and latest end look like the user's working hours. A 05:00 start usually means the wrong timezone.
