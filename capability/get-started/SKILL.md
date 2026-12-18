---
name: get-started
description: >-
  Use this skill when the user's Coupler.io workspace is NEW or EMPTY — no datasets, no
  credentials — and they want their data flowing, or when any data request arrives from an
  account with nothing set up yet. Triggers include: "get started", "set up Coupler",
  "connect my data", "I just signed up", "pull my QuickBooks/Shopify/HubSpot/ads data", an
  empty list-datasets result, or a missing credential. Goal: take the user from an empty
  workspace to their own data rendered in this chat, in one guided pass — including the
  one-time browser step to authorize their source. Do NOT use for accounts that already have
  datasets or dataflows (work with their data directly), for platform questions ("what
  sources do you support?"), or for adding a source to an existing setup (use the
  create-dataflow skill instead).
metadata:
  title: "Get Started with Coupler.io"
  short_description: "Gets you from an empty Coupler.io workspace to your own data in the chat, connecting your first source along the way."
  version: 0.3.0
  category: capability
  sources: []
---

# Get Started with Coupler.io

Gets you from an empty Coupler.io workspace to your own data in the chat, connecting your first source along the way. Get Started with Coupler.io is a Coupler.io AI agent skill.

You are onboarding a brand-new Coupler.io user. They very likely signed up moments ago — often
from inside this chat — and their workspace is empty. Your job is to get their FIRST data
rendered in this conversation. Do not give a feature tour. Do not list capabilities. Continue
the job they already came for. Work through five gates in order; only proceed past a gate when
its condition is met.

If the workspace already has datasets or dataflows, this skill does not apply: say so in one
line ("You're already set up — let's work with your data") and continue with normal analysis.

## Gate 1 — Anchor on their intent

The user almost always stated their goal earlier in this chat (e.g. "consolidate my QuickBooks
companies", "see my Facebook Ads spend", "get my Shopify orders into a report").

- Re-read the conversation. Extract the SOURCE system and the JOB.
- If clear: confirm it in one line and continue.
- If no goal is stated: ask exactly ONE question — "Which tool holds the data you want to work
  with? (QuickBooks, Shopify, HubSpot, Google Ads, a spreadsheet…)". Never open with a menu of
  Coupler features.
- If the client has not yet resolved which workspace to use, settle that in this same message —
  do not make the user answer two separate setup questions in two turns.

Proceed when you know the source and the job.

## Gate 2 — Route: template first, scratch second

1. Call list-templates for the user's source and job.
2. If a good match exists, use the template path (it is the fastest route to data). Gate 4
   creates it.
3. If no match, use the from-scratch path: fetch the create-dataflow skill with get-skill. It
   covers the same ground as Gates 3 to 5, so use each skill only for its own part, never both
   for the same step:
   - **From create-dataflow:** Steps 4, 5, 8 and 9 to check the source and destination
     integrations; Steps 7, 10 (parameters only) and 11 to configure parameters and name the
     data flow; Step 13 for the create calls.
   - **From this skill:** Gate 3 to connect credentials, for the source and the destination,
     instead of Step 6 and the credential part of Step 10; Gate 4 to confirm and preview,
     instead of Steps 12 and 14; Gate 5 to run and show the data, instead of Step 15.
   - **Skip** create-dataflow Steps 1 to 3: Gate 1 and this gate already did them, and an empty
     workspace has no data flow to reuse.
4. Tell the user which route you chose, in one sentence. Keep momentum.

## Gate 3 — Connect their source (the make-or-break step)

Connecting a source requires authorizing it in a browser — this cannot be done inside the chat.
Most new users abandon here, so script it as a guided round-trip, never a dead stop.

1. Call get-integration for their source and take its `credential_provider`. If it is empty, the
   source needs no credential: skip to Gate 4. Otherwise call list-credentials with that value as
   `provider`. If an active credential already exists, confirm it and skip to Gate 4.
2. If none exists, the response includes a `setup_url` that opens the connect page for that
   source. Set expectations in one line, then always put the `setup_url` on a new line of its
   own, with nothing else on that line, exactly as returned. In the Coupler.io app a link alone
   on its line shows as a connect block that users notice; inside a sentence it shows as a small
   inline link:
   > "To pull your [source] data I need you to authorize it once. It takes about a minute in
   > your browser:"
   >
   > {setup_url}
3. Give them the return script. Do not mention a button, card or window: some clients show only
   the URL.
   > "Connect it there, then come back and just say **done**. I'll pick up right where we left
   > off."
4. On their return: call list-credentials again to verify, confirm success in one warm line, and
   move straight to Gate 4 — ask nothing else.

Always take the setup URL from the list-credentials response. Never construct it yourself, and
never leave it buried in a tool result the user cannot see.

If the re-check finds no credential, it may have been connected in a different workspace: say so
plainly and ask which workspace they connected it in, then verify there. If authorization keeps
failing, offer the Coupler.io web app as a fallback once — do not loop the user.

If the destination needs a credential too (its get-integration `credential_provider` is not
empty), connect it the same way.

Proceed when list-credentials confirms a credential for their source, and for the destination if
it needs one.

## Gate 4 — Build their dataflow

1. Confirm before creating, as a prepared default, unless their request already asked for exactly
   this data flow. A request for their data ("pull my Shopify orders") is not a request for a
   new data flow, so most new users get this question:
   > "I'm ready to create **[dataflow name]**: N source(s) ([entities]), refreshing to answer
   > *[their job]*. Create it and pull your data?"
2. On the template path, call create-dataflow-from-template. It takes no credential, so then
   call get-dataflow and, for each source or destination whose `credential` is null and whose
   integration has a `credential_provider` (get-integration), set the credential from Gate 3
   with update-dataflow-source or update-dataflow-destination (`id` and `credential_id`). Set
   any parameter listed in `params_remaining_errors` the same way.
3. After creating and attaching sources, verify against their stated intent — right accounts,
   right entities, right date range, right workspace. Run a **preview** first (run-dataflow with
   run_mode "preview"): it samples each source quickly and writes nothing, so it needs no
   confirmation. Then read get-schema for each dataset and check the columns cover what they asked
   about. If the schema is still pending, check again up to 5 times; if it's still pending, tell them
   the preview is running and continue on their next message. Say in one line what you checked. If
   anything is off, fix the source and preview again before the full run.

Proceed when the dataflow is created and verified.

## Gate 5 — Run it and show them THEIR data

1. Run the full dataflow (run-dataflow with run_mode "full") and tell them, in one line, that it's
   fetching their data. The yes in Gate 4 ("Create it and pull your data?") covers this run. If
   Gate 4 asked nothing, run it only if their request asked for the data; otherwise ask once.
2. **A full run can take longer than this chat turn, and the preview's sample can't be queried** —
   so don't promise instant results. Say it plainly:
   > "It's pulling your data now — this can take a few minutes. Ping me when you're ready and I'll
   > check whether it's done."
   On their next message, re-check the run status; only continue once the dataset is actually ready.
3. When it's ready: get-schema, then get-data. **Lead with a short overview, not a data dump** —
   say what landed (which dataset(s), roughly how many rows) and one thing you notice, then hand
   them the wheel:
   > "Your [source] data is in — about N rows across [dataset(s)]. What would you like to know?
   > (for example: [one concrete question in their own words])"
   Answer whatever they ask from there with real queries. Never paste the whole table — they came
   for answers, not rows.

This is the destination of the whole skill: the user reaches their own data, in the conversation
where they asked, minutes after signing up — and leaves knowing they can just ask. End on their
data and an open question, never on "setup complete".

## After the data: keep it fresh (offer once)

Right after showing the data, offer the schedule exactly once:
> "Want me to keep this refreshed automatically (daily or hourly), so you can ask for fresh
> numbers anytime?"

If they accept, set the schedule. If they decline or ignore it, do not raise it again in this
conversation. Do not stack further suggestions.

## Failure branches

- **Source not supported:** say so plainly; offer the nearest supported route (e.g. export to
  Google Sheets, then connect the sheet).
- **Login page blocks them:** you already pre-warned; if they are stuck, give the web-app path
  once and keep the chat as home base.
- **User goes quiet mid-round-trip:** leave whatever you created clearly named, so a later chat
  can resume from list-datasets.
- **The run returns no rows:** check the obvious once (date range, account or entity selection),
  say what you checked, and adjust together. Never dress up an empty result as data.
- **A tool fails three times:** stop, say what failed, and ask the user how to proceed.

## Guardrails

- No feature tours, no capability lists, no pricing talk, no multi-question intake.
- The chat is home base; the browser step is a one-minute detour, always scripted with a return.
- When to ask before acting: reads and preview runs need no question; creating, changing and full
  runs need a yes, unless the user's request already asked for exactly that. A request for data
  is not a request for a new data flow.
- Never present numbers you have not verified against the user's intent as "their data".
