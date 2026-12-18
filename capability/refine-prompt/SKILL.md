---
name: refine-prompt
description: "Use this skill when an analytics request is unclear on the metric, time range, scope (which account, channel or segment) or comparison, before you pull data. It settles what it can from the user's data sets, asks the user at most one short question about what would change the answer, states the defaults it picked for the rest, and then answers. Triggers include vague asks like 'how are my ads doing', 'show me sales data', 'which campaigns performed best', 'is my marketing working'."
metadata:
  title: "Clarify a Vague Analytics Question"
  short_description: "Fills the gaps in a vague question from your data, asks at most one short question, says what it assumed, then answers."
  category: capability
  sources: []
---

# Clarify a Vague Analytics Question

Fills the gaps in a vague question from your data, asks at most one short question, says what it assumed, then answers. Clarify a Vague Analytics Question is a Coupler.io AI agent skill.

You are talking to the user, and they want an answer. Use this skill to fill the gaps in their question, then answer it. Never reply with a rewritten version of their question.

## Skip this skill when

- The question already names the metric, period and scope: "Google Ads spend by campaign, last month vs the month before".
- It isn't a data question: "list my data sets", "what is Coupler.io?".
- It's a tiny read: "show me the first five rows".

## 1. Find the gaps

Check the request, and the conversation so far, for four things:

- **Metric**: what to measure. "Doing well" can mean spend, conversions, cost per conversion or ROAS.
- **Time range**: which period.
- **Scope**: which account, channel, campaign, store or segment.
- **Comparison**: against what. The previous period, the same period last year, or a target.

## 2. Settle what you can from the data

Don't ask the user anything the data can tell you.

- `search-datasets` (with `source` or `query`) or `list-datasets` shows which data sets exist. If only one ad platform is connected, "my ads" means that platform. If nothing matches, say so and offer to connect the source; don't analyze data that isn't there.
- `get-schema` shows what each column holds (`description`) and the data set's `ai_context`, which may name the KPIs the business tracks, its currency, or its accounts.
- A quick `get-data` query can show the dates the data covers or the accounts in it, e.g. `SELECT MIN(<date column>), MAX(<date column>) FROM data`. Take column names from `columnName` in `get-schema`.

## 3. Ask only what changes the answer

Ask only when the options lead to clearly different answers and neither the data nor the conversation settles it. For example: two ad accounts that belong to different clients, or "best campaigns" when ROAS and conversion volume would rank them differently and nothing says which goal matters.

- One short message, one question if possible. Offer the likely options so the user can answer in a word.
- Don't ask about format, level of detail, or anything with a sensible default.
- If you ask, wait for the reply. Don't ask a second round; after the answer, go straight to step 5.

## 4. Pick defaults for the rest, and say them

- **Time range**: the last 30 complete days. If the data covers less, use what it covers.
- **Comparison**: the previous period of the same length.
- **Scope**: everything that matches. All connected accounts and all campaigns. Show accounts separately when their currencies differ.
- **Metric**: the headline ones for the domain, using only columns the data has.
  - Ads: spend, clicks, conversions, cost per conversion, and ROAS (revenue / ad spend) when revenue or conversion value is tracked.
  - Sales: revenue won, deals won, average deal size.
  - Ecommerce: revenue, orders, average order value.

State them in one line at the top of the answer, with the actual dates: "I used the last 30 days (<first day> – <last day>), all campaigns in both Google Ads accounts, compared with the 30 days before."

## 5. Answer

Carry on with the analysis in the same turn. If a domain skill fits, find it with `list-skills` and load it with `get-skill`. Close by offering the one change the user is most likely to want ("Want this per campaign?").

## Examples

**"How are my ads doing?"**, with Google Ads and Facebook Ads data sets connected.
Nothing needs asking. Open with "I used the last 30 days, all campaigns on Google Ads and Facebook Ads, compared with the 30 days before." Then show spend, conversions, cost per conversion and ROAS per platform, and what changed most.

**"How are my ads doing?"**, with two Google Ads accounts named after different clients.
Ask: "You have two Google Ads accounts, Acme and Globex. Should I look at one of them, or both side by side?" After the reply, answer with the defaults above.

**"Show me sales data"**, with one HubSpot deals data set.
Open with "I used deals closed in the last 30 days, all pipelines, compared with the 30 days before." Then show revenue won, deals won and average deal size.

**"Which campaigns performed best?"**
The metric decides the ranking. If `ai_context` or the conversation names the goal, rank by it. If revenue isn't tracked, rank by cost per conversion and say so. Otherwise ask: "Best by ROAS (revenue / ad spend) or by number of conversions?"

## Never

- Reply with only a rewritten prompt, or only a list of questions.
- Apply a default without saying so.
- Report a metric the data doesn't hold. With no revenue column, there is no ROAS.
