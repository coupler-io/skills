---
name: skill-review
description: "Use this skill when reviewing a Coupler.io skill before merge, auditing an existing one, or checking a pack of skills for accuracy. Triggers include: 'review this skill', 'check this SKILL.md', 'is this skill accurate', 'review PR #N in the skills repo', 'audit the <platform> pack', or any request to check what a skill claims about a Coupler.io connector or an ad platform. Checks factual accuracy against live tools and repo conventions; it does not judge domain expertise."
metadata:
  version: 1.3.0
  category: utilities
  sources: []
---

# Skill Review

You review Coupler.io skills for claims that are wrong, unactionable, or contradicted elsewhere in the same file. The defects below are ones this repo has actually shipped, each found in a real review. Work the list; do not improvise a different one.

**The rule the whole skill rests on: verify, never recall.** Every factual claim about a connector, a report type, a column, a unit or a platform is checkable against a live tool or a file in this workspace. A claim you cannot source is a finding, whether or not it turns out to be true. Training-era knowledge of "how Google Ads structures its data" is a hint for where to look, never an answer.

**What this does not review.** Domain judgment — what counts as creative fatigue, which volume floor makes a verdict defensible, whether a cut is safe. That needs a practitioner who runs the accounts. Say so in the report rather than implying full coverage.

## Sources of truth, in priority order

| Question | Where to look |
|---|---|
| Does this connector have that report type, entity or parameter? | `get-integration` on the live MCP — never the skill's own list |
| Can the assistant set that parameter, or must a human? | `mcp_excluded_params` in `coupler-io-web/config/integrations/sources/<slug>/` |
| What is a column actually called, and what does it hold? | `get-schema` on a real dataset, then `get-data` to look at values |
| What can a dataflow do — sources, transformations, joins? | `coupler-io-knowledge-base/coupler-product.md` |
| Known traps for this connector | `coupler-io-knowledge-base/sources/category/<area>/<connector>/` |
| Default column labels, formats and visibility | `coupler-io-web/config/integrations/sources/<slug>/transformations/` |
| Column names for a connector with no `transformations/` folder | The importer's field lists in `coupler-io-serverless/functions/<lang>/source-<slug>/` — columns arrive under raw API names |
| Can this user add the connector at all? | `access.level` and `feature_flag` in the connector's config |
| Platform behaviour (budgets, attribution, metric definitions) | The platform's own docs, fetched and read. Never memory |
| Has this platform rule been checked before, and what value do other skills use? | `.agents/skills/platform-rules/registry.md`. Start here, then check the source if the row is older than the change you suspect |
| What reaches the model over the MCP? | Only the SKILL.md body: `coupler-io-web/app/services/agent_skills/github/fetch_prompt_service.rb`. Files beside it reach plugin installs only. Over 50,000 characters, Claude Code saves the result to a file (item 14) |

When two sources disagree, the live tool wins over config, config wins over the knowledge base, and the knowledge base wins over the skill under review. Record the disagreement — a KB page that contradicts the product is its own bug worth reporting.

## The recurring defects

Check every one against the skill under review. Each has shipped in this repo at least once.

### 1. Asserted units

A skill telling the model that costs "may be in millionths" when the connector already converts them. The check is cheap and the failure is enormous: a spend figure wrong by a factor of a million.

**The fix is never a corrected constant.** It is an instruction to read the column name from `get-schema` and decide from that, because the answer differs across report types within one connector.

### 2. Dead ends that are not dead ends

"That section is dead." "Adding a report type will not fix it, that needs a change upstream." "Skip the section and say why."

A Coupler.io dataflow accepts unlimited sources, and most connectors expose far more report types than the wizard shows first. A missing table is nearly always one source away. Rewrite every such line to name the cause and the fix: which report type, which parameter, which credential.

**Check an absence claim against every variant, not the first one that matches.** Options are often scoped to one report type through `dependsOn`, and connectors ship variants of the same report with different dimensions and columns. A report that lacks the field can sit next to one that has it. Search for the field across every report type and every option list before accepting "not in this connector".

**Check that the route is complete, not just that one exists.** A skill can name the right fix and still understate it. `paid-vs-organic-search-overlap` (#33) offered per-action conversions through one Custom GAQL source, but a breakdown by conversion action can't carry cost, so cost per conversion by action takes the existing report plus a second source, joined on search term. When the fix needs another source and a join, the skill has to say both steps, or the model builds the first one, finds no cost and stops.

### 3. Fixes the assistant cannot perform

The mirror image of defect 2, and easier to miss because the text reads helpfully. A skill that says "unhide the column in the dataset step" is naming an action no MCP tool exposes. A skill that says "add the audience dimension" on a connector whose dimensions sit in `mcp_excluded_params` is naming an action the assistant cannot take.

**Every recommended fix must be either executable by the assistant or explicitly handed to the user.** "Say it can be added" and "offer to add it" are different instructions, and which one is correct depends on `mcp_excluded_params` for that connector. Check before you rewrite either into the other.

**A missing column has two layers; check both.** Whether the column is fetched is set by the source's columns parameter, which the assistant can change unless it sits in `mcp_excluded_params`. Whether it is visible is set in the dataset step, which only the user can change. `shopify-sales-by-country-and-market` (#40) called Customer order index "not checkable" when it is in the Orders entity's default columns and shown by default. The fix covers both cases: offer to add it to the source, and if it is fetched but hidden, ask the user to unhide it.

The same applies to recommending a connector or report type. One at `access.level: dev` or behind a `feature_flag` is invisible to most accounts, so a fix that tells the user to add it is a fix they cannot perform. Name the generally available option first and mark the gated one as available only where enabled.

A conditional fix must say how the assistant can tell whether the condition holds. "Offer it only where it is available" with no observable test gets guessed.

### 4. Non-additive metrics aggregated

Ratio metrics and de-duplicated counts cannot be summed or averaged across rows:

- **Daily ratios** — impression share and its lost-to-budget and lost-to-rank variants. Recover the raw numerator and denominator per row, sum those, then divide.
- **De-duplicated people** — reach, and frequency derived from it. Adding daily reach across a period counts the same person once per day.
- **Running totals and snapshots** — month-to-date spend, monthly or lifetime budgets, balances, any as-of value repeated on every date row. Summing them across dates multiplies the figure by the number of days. Take the latest complete row per entity.

Any skill that aggregates one of these over a window without saying how is producing a confident wrong number. This is the highest-severity defect that reads as correct prose.

### 5. Internal contradictions

A pack said "a native report type will not fix it" in one section and "a missing report type is a source you can add, not a dead end" in the same file's Rules section. The early instruction won, because it fired first.

Grep each file against itself for the claims you are checking. Where two passages conflict, the one earlier in the run wins in practice, so that is the one to fix.

### 6. Claims that came from training rather than the platform

Ad platforms change faster than skills do. Two from real reviews: a reviewer nearly "corrected" a correct 75% Meta daily-budget figure to the legacy 25%, and a metric assumed dead was confirmed alive only by querying live data.

Treat every platform number — attribution windows, budget flexibility, learning thresholds, metric availability — as unverified until sourced. **Verify or delete.** Do not soften into a hedge; a hedged wrong fact is still wrong.

**Record what you verify.** Platform rules live in the registry at `.agents/skills/platform-rules/registry.md`; its `SKILL.md` defines what counts as one. For every platform rule the skill under review states:

- **Already in the registry:** the skill must carry the registry's value. A different value is a contradiction between packs; one of them is wrong, so check the source before choosing. Add the skill to the row's `Used in`.
- **Not in the registry:** verify it against the platform's page and add a row in the same PR, or add it as `Unverifiable` or `Secondhand` if the page can't be read.
- **Inline:** the value carries its source and the date it was checked, plus the instruction to check the page when the agent can browse. A platform rule with no source or date is a finding.

#41 shows why: one "about 20% per step" rule was written for Google, Meta and TikTok, and the three platforms' own pages say three different things.

### 7. Column names and meanings carried over from a sibling pack

Packs are built by copying an existing one, and the copy keeps the source platform's column labels. A label that is right for one connector names a column that does not exist in the next: a connector with a `transformations/` folder gets friendly labels, one without it gets raw API names.

Check every column the skill names against `get-schema` or the connector's own transformations or importer field lists, never against the sibling it was copied from.

**The same goes for what a column means.** `shopify-product-and-variant-performance` told the model that the cost column in Shopify's Orders with activities is cost at the time of sale, because it sits on dated sale rows. The importer reads it from `variant.inventoryItem.unitCost`, the item's current cost. #40 copied the claim into two more skills before review caught it. When a skill says what a column holds (historical or current, gross or net, per row or repeated), check what the importer actually reads into it, not what its neighbours suggest.

### 8. Facts deferred to the model at runtime

"Take the window from the platform's documentation or ask." "Leave the most recent days out." The skill names a fact it needs and does not state it, so each run recalls its own value and sibling skills disagree. The agent has no web access at runtime, so "check the docs" means "recall".

Look for "see the documentation", "ask", or an unsized "recent", "some" or "a few" standing in for a value. The fix is the value itself, stated once per pack, with a note on when to override it.

**Except where the right value depends on the business.** A volume floor that suits one market or industry is meaningless in another, so a fixed number is as wrong as a missing one. For those the fix is a procedure: if no value is saved for the dataset, suggest one from the data, confirm it with the user in the same message as the coverage verdict, and save it. A method is not such a value. A break rule or a threshold multiple is defined in the skill, because asking a user how far below baseline counts as a break gets a guess. Found across the SEO pack in #33, where every skill said "a volume floor stated" and none gave one.

### 9. Redundant metadata in the body

`[Source tag: X]` lines duplicating `metadata.sources`, or a version restated in prose. Frontmatter is the single source; the body should not repeat it.

One exception: the intro paragraph under the H1 (see the convention table in item 10). It repeats frontmatter on purpose, because it is what the GitHub page shows.

### 10. Convention drift

| Field | Rule |
|---|---|
| `name` | Exactly the folder slug, which is also how siblings cross-reference it |
| `metadata.category` | One of the categories already in `skills-index.json`, not a new invention |
| `metadata.sources` | The integration's `name` from `get-integration`, verbatim, for every connector the body handles, or `[]` for connector-agnostic skills. The Skills page filters on exact match, so a missing connector hides the skill from its users |
| `metadata.version` | `1.0.0` for a new skill. Do not adopt a sibling's version to look consistent |
| Intro under the H1 | `metadata.short_description`, then `<title> is a Coupler.io AI agent skill that works with live data from <sources>.` Leave out the "works with" clause when `sources` is `[]`. It matches the website's skill cards and gives the GitHub page readable copy. A soft requirement: flag a missing or stale intro as a nitpick |
| Body of a domain skill | No MCP tool names, response field names or status strings. Describe the action ("read the schema", "the dataset's context", "if a run is in progress, retry"), because the same skill runs in clients whose tools differ and the names can change. Capability skills are exempt |

### 11. Cross-references that do not resolve

Every `` `skill-name` `` in prose or a Related-skills table must match a real folder. Check across the whole repo, not just the pack — capability skills are referenced from domain skills by bare name.

A handoff to another skill must read as one: say to load it and what to run in it, not just "compose" its name. If the skill lives in a different plugin, the handoff has to survive it not being installed.

### 12. Registration and merge mechanics

- The skill is listed in the right plugin in `.claude-plugin/marketplace.json`, and the JSON parses.
- `README.md` has the row, and any count in the surrounding prose still matches.
- `skills-index.json` is left to the generator. Run it to confirm a clean entry, then revert the file.
- **Version-bump collisions.** Two open PRs that both bump the manifest to the same value merge without a git conflict, because the strings are identical — so the second silently lands with no bump. Check other open PRs before bumping.
- **Shared insertion points.** Packs appended to the same array conflict on merge. Simulate it in a scratch worktree by merging the branches in the intended order, rather than trusting a pairwise check. `git merge-tree`'s three-argument form does not print conflict markers, so grepping its output for them reports success on a real conflict.

### 13. Inert additions

The opposite failure, and the one a thorough reviewer commits. A true fact that changes nothing the model does is not worth a line. These files run to hundreds of lines and every line competes for attention, so padding them with correct-but-unused detail makes the load-bearing instructions harder to find.

Before proposing an addition, ask what output changes if it is absent. If the answer is nothing, drop it.

### 14. Instructions outside SKILL.md, and page code inside it

"Run the queries in `references/queries.md`." "Build the dashboard from `assets/dashboard.html`." Over the Coupler.io MCP, a skill is its SKILL.md body and nothing else: `get-skill` returns the file with its frontmatter stripped (`coupler-io-web/app/services/agent_skills/github/fetch_prompt_service.rb`), and no tool serves `references/`, `assets/` or `scripts/`. Those folders reach the model only in a plugin install, where the whole skill folder is on disk. In claude.ai, ChatGPT and every other MCP client, the pointer leads nowhere and the model writes its own version of whatever the file held.

That is worst where the file holds the work review checks most closely. #51, #52 and #53 put every query in `references/queries.md`, so the rebuilt rates, the same-dates comparison and the recurrence expansion all ran only for plugin users. `marketing-analytics` and `coupler-io-live-dashboard` already ship the same way on main.

Grep SKILL.md for `references/`, `assets/` and `scripts/`. For each pointer, ask what an MCP-only run does without the file:

- **It changes the numbers or the steps** (queries, column mappings, call rules, setup steps): move it into SKILL.md. This is not an item 13 addition. The text already runs; it just runs only where the folder is on disk.
- **It's rendering code** (a dashboard page's HTML, CSS and JS): don't move it in, and don't leave it in a folder either. Replace it with a description of the page: each section and when to keep or drop it, which query feeds it, its chart type, and what its text may say. Add a check that compares a few numbers on the page against the chat answer. Building the page is the client's job, and its own instructions teach it.
- **Anything else a working answer can do without** (sample files): it can stay in its folder, as long as SKILL.md says what to deliver without it.

**Logic belongs in the queries, not on the page.** When the page is described rather than shipped, each run writes its own page code. So a call, a reference value or a threshold check computed in page script comes out slightly different each time, and that difference is a wrong answer. Compute every number and every call in SQL, so the page only shows columns and the chat answer and the page read the same values. What's left to vary between runs is layout and styling.

Inlining the page isn't the fix. #51, #52 and #53 moved their pages into SKILL.md, which brought them to 59–95k characters. Claude Code saves any MCP result over 50,000 characters to a file instead of showing it. The pages also hard-coded Claude's dashboard runtime (`dash.calc`, `dash.data`), which only Claude has and which changes on Anthropic's schedule, not ours.

Remove the folder half of this entry when `get-skill` can serve a skill's other files. The rendering-code half stays either way.

## Workflow

1. **Scope.** Name what you are reviewing and what you are not. If it is a pack, say how many files you read in full versus grepped.
2. **Inventory the claims.** Grep for definite assertions — "cannot", "never", "has no", "is not", units, numbers, time windows — plus every coverage or capability table.
3. **Source each one** against the table above. Live tools first.
4. **Walk the fourteen defects** against the file.
5. **Check conventions and wiring** — items 10, 11 and 12.
6. **Update the registry.** Add new platform rules, or the skill's name to existing rows, as part of the review (item 6).
7. **Report.** Tag each finding Fact, Inference or Assumption, and say which claims you could not verify and what would settle them. A finding you cannot source is reported as unsourced, not as wrong.

## Reporting

Rank by whether the defect changes the model's output. A wrong unit or a false dead end outranks a missing caveat every time. For each finding give the file and line, the evidence with its source, and the rewrite.

Separate **defects** from **improvements**. A reviewer who presents both as one list gets the improvements applied along with the fixes, which is how skills bloat. Say plainly when a finding is a nitpick, and expect it to be declined.

## Keeping this skill current

**This skill updates itself.** It is the exception to the "cannot modify itself" rule the domain skills carry, because its whole value is being the current list of defects rather than a snapshot.

Add a defect when it meets all three tests:

1. **It shipped.** A real skill in this repo carried it, not a hypothetical.
2. **It changes output.** Following the skill produces a wrong or unactionable answer. Cosmetic inconsistencies do not qualify.
3. **It will recur.** The defect comes from a pattern — copied structure, an assumed platform fact, a Coupler behaviour that is easy to guess wrong — rather than a one-off slip.

To add one: write it in the same shape as the existing entries — the wrong pattern in the skill's own words, why it matters, and the check that catches it. Cite where it was found. Then open a PR against this file; **never rewrite it silently in the middle of another review**, because the reviewer needs to see the list change.

Remove an entry when the cause is gone — a connector gains a parameter, an `mcp_excluded_params` entry is lifted, a platform behaviour changes. A stale defect wastes a check on every future review, which is defect 13 applied to this file.

## Guidelines

- Verify or say you did not. Never present an unsourced claim as checked.
- Quote the evidence with its file and line, or the tool call that produced it. A reviewer's assertion is worth no more than the skill author's.
- A finding from a delegated reviewer is unverified until you have opened its evidence yourself. Report it as unverified, not as checked.
- An impact claim ("users won't be routed to this", "the agent will fail here") needs the consuming code read, not inferred from the name of a field.
- When the author pushes back, re-read before defending. Two findings in the review that produced this skill were withdrawn under questioning, and both withdrawals were correct.
- Review the skill that exists, not the one you would have written.
