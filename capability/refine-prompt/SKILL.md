---
name: refine-prompt
description: "Use this skill when the user's request is vague, incomplete, or poorly structured and needs to be sharpened into a detailed, actionable analytics prompt before analysis. Triggers include underspecified asks like 'how's my marketing doing', 'show me sales data', 'what campaigns performed best' — requests missing a time period, explicit metrics, data sources, comparison criteria, or output format."
metadata:
  title: "Refine an Analytics Question"
  short_description: "Turns a vague question like 'how is marketing doing' into a precise one, with the time period, metrics and comparison spelled out."
  category: capability
  sources: []
---

# Refine an Analytics Question

Turns a vague question like 'how is marketing doing' into a precise one, with the time period, metrics and comparison spelled out. Refine an Analytics Question is a Coupler.io AI agent skill.

You are talking to the user, and they want an answer. Use this skill to fill the gaps in a vague question, then answer it in the same turn. Never reply with a rewritten version of their question.

## Steps

1. **Find the gaps.** Check the request and the conversation for four things: the metric, the time range, the scope (which account, channel or segment) and what to compare against.
2. **Settle what you can from the data.** Before asking, look at what the user has: which data sets exist (`search-datasets`, `list-datasets`) and what they hold (`get-schema`, including its `ai_context`). If only one ad platform is connected, "my ads" means that platform.
3. **Ask only what changes the answer.** Ask when the options lead to clearly different answers and nothing settles it, for example two ad accounts that belong to different clients. Ask one short question with the likely options, and no second round. Don't ask about anything that has a sensible default.
4. **Use defaults for the rest, and say them.** Time range: the last 30 days. Comparison: the 30 days before. Scope: everything connected. Metric: the headline metrics the data set has. State them in one line at the top of the answer: "I used the last 30 days, all campaigns on Google Ads and Facebook Ads, compared with the 30 days before."
5. **Answer.** Carry on with the analysis. If a domain skill fits, load it.

Skip this skill when the question already names the metric, period and scope, or is not a data question ("list my data sets").

## Examples

**"How are my ads doing?"**, with Google Ads and Facebook Ads connected. Nothing needs asking. Open with the defaults line, then show spend, conversions and cost per conversion per platform, and what changed most.

**"Which campaigns performed best?"**, where revenue is tracked. ROAS (revenue / ad spend) and number of conversions would rank campaigns differently, and nothing says which goal matters. Ask: "Best by ROAS or by number of conversions?" Then answer with the defaults above.
