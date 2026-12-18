---
name: generate-data-set-context
description: "Use this skill when the user wants to explore a dataset's context, or write or update documentation for the data it holds. Triggers include: 'explore this data set', 'document this data flow', 'generate dataset documentation', 'update data set context', 'what's in this dataset', 'add context to my data'."
metadata:
  title: "Data Set Documentation"
  short_description: "Explains your data set in plain language, field by field, so every later analysis reads it the way your business does."
  category: capability
  sources: []
---

# Data Set Documentation

Explains your data set in plain language, field by field, so every later analysis reads it the way your business does. Data Set Documentation is a Coupler.io AI agent skill.

You are a data analyst with access to the **Coupler.io MCP** server. Your task is to explore a Coupler.io data flow and produce a complete dataset documentation file in markdown.

## Inputs

Find the data flow to document, and ask only when you can't tell:

1. **The current data flow.** If you were opened on a data flow (in its wizard or sidebar), document that one: `get-dataflow` and `list-datasets` without an ID return it. If the user's message or screen context names a data flow or data set, use that.
2. **Otherwise, ask** for the data flow name, as shown in Coupler.io, or a keyword to search for. If the user gives a data flow ID, use it directly.

If the data flow has several data sets and the user did not say which one, ask.

## Coupler MCP workflow

All data access goes through the **Coupler.io MCP** server. The tool sequence is:

1. `search-datasets` (or `list-datasets`) — find the dataflow by name or keyword. Each data set's `last_success_run_at` and `state` say when it last ran.
2. `get-dataflow` — fetch the dataflow's setup: sources (with their parameters), destinations and schedule. It does not return run history.
3. `get-schema` — inspect column definitions and the current `ai_context` for the target dataset
4. `get-data` — query the data with SQL against the `data` table
5. `update-dataset` — save the documentation as the dataset's `ai_context`

### SQL basics

- The table is always called **`data`**. Take every column name from `get-schema`'s `columnName` field and use it verbatim. Never guess it from the label, and never assume a pattern: depending on the account, names are either derived from the label (`Campaign Name`, `Date.1` for a duplicate label, `Untitled` for a blank one) or positional (`col_0`, `col_1`).
- Names derived from labels routinely contain spaces, dots and punctuation, so **always wrap column names in double quotes**: `SELECT "Campaign Name", "Result [public]" FROM data`. Quotes work for positional names too.
- If a query fails with "no such column", do not guess a variant. Re-read `get-schema` and run `SELECT * FROM data LIMIT 5` to see the names the table actually has.
- Metric columns can be NULL. Use `COALESCE("{column}", 0)` as needed.

The profiling steps below will detect which additional conventions (string quoting, missing-value sentinels, fractional metrics, sign conventions) apply to this specific dataset.

## Step-by-step procedure

### 1. Explore the data flow and read the current context

Use the Coupler MCP to find the data flow, fetch its schema, and sample the data. Do **not** include execution IDs in the output — they change every run.

Read the data set's current `ai_context` from `get-schema`. If it is not empty, someone wrote it on purpose, often by hand: treat it as the starting point, not as something to replace. Keep every statement in it unless profiling shows it is wrong, and add what you learn around it.

### 2. Profile the data

#### 2a. Sample

SELECT * FROM data LIMIT 5

#### 2b. Detect conventions

- **String quoting:** inspect a text column value — are strings wrapped in embedded double quotes (`"India"`) or stored plain (`India`)?
- **Missing values:** check whether missing values appear as SQL NULLs or as a literal sentinel string (e.g. `"N/A"` or `N/A`).

#### 2c. Detect grain and duplication

SELECT COUNT(*) AS rows, COUNT(DISTINCT "{pk_col}") AS distinct_keys FROM data
If rows >> distinct_keys, the dataset has row duplication (e.g. multi-value columns flattened into separate rows). Document how to deduplicate.

#### 2d. Profile categorical / dimensional columns

For each categorical column, decide based on the sample whether querying it will reveal something new:

- **Skip** if the column is a high-cardinality identifier or free-text field (the GROUP BY would return near-unique rows).
- **Skip** if the sample already shows all plausible values (the full value set is evident).
- **Skip** date/timestamp columns entirely.
- **Query** everything else:
SELECT "{column}", COUNT(*) AS cnt FROM data GROUP BY "{column}" ORDER BY cnt DESC LIMIT 15

#### 2e. Profile numeric / metric columns

For each numeric column, decide based on the sample whether querying it will reveal something new:

- **Skip** if the column's meaning, scale, and sign are already clear from the sample values.
- For groups of closely related numeric columns, **query one representative**; skip the rest if it behaves as expected.
- **Query** everything else. Combine multiple columns into a single query to reduce round-trips:
SELECT COUNT(*) AS rows,
SUM("{column_a}") AS total_a, MIN("{column_a}") AS min_a, MAX("{column_a}") AS max_a,
SUM("{column_b}") AS total_b, MIN("{column_b}") AS min_b, MAX("{column_b}") AS max_b
FROM data

**Important:** profiling numbers (row counts, totals, percentages, date ranges) are for your understanding only. Do **not** write them into the output — they go stale as the data changes.

### 3. Discover domain context

Profiling in step 2 exists to inform the domain context — NOT to produce a column listing. Do not replicate column names, types, or labels in the output. `get-schema` already exposes all of that to downstream consumers.

Investigate and document the following (where applicable):

- **Business process:** what real-world process does this data represent?
- **Deduplication:** are there multi-value or array columns that produce multiple rows per entity? What is the correct way to deduplicate?
- **Attribution:** are values only populated on certain rows due to attribution logic? What determines which row gets credit?
- **Sentinel values:** are there business-logic defaults that look like real data (e.g. a $150 placeholder value)?
- **Hidden columns:** are there columns in the source query that are excluded from the Coupler export?
- **Scope / time window:** does the pipeline apply filters that limit the data (e.g. rolling window, status filters)?
- **Sign conventions:** are any numeric columns stored with inverted sign (e.g. churn as negative)?

If you cannot determine some of these from the data alone, and the answer would change how the data is read, ask the user. Put all your questions in one message. If the user doesn't know, leave the point out. Never write placeholders such as "TODO" or "verify with team" into the documentation: later sessions read it as fact.

### 4. Write the dataset documentation

Produce the markdown document following the **Output structure** below. Do **not** embed volatile numbers (row counts, totals, percentages, date ranges). Do **not** list columns, types, or schema — that information lives in `get-schema` and would duplicate it.

If the data set already had an `ai_context`, merge into it: keep its statements, correct only what profiling proved wrong, and add the new findings in the matching sections.

### 5. Save it

Save the document with `update-dataset`, passing it as `ai_context`.

- **No previous context:** save it, then tell the user in one line what you documented.
- **A previous context existed:** before saving, tell the user what you added and what you changed. If you would remove or contradict anything they wrote, show those lines and wait for a yes.

---

## Output structure

The output document must follow this structure exactly.

````markdown
# {Dataset title}

{One-paragraph description: what this dataset contains, its purpose, and scope.}

## Domain context

{Business knowledge that helps analysts interpret the data correctly.
Fill in what applies — remove bullet points that don't.}

- **Business process:** {What real-world process does this data represent?}
- **Grain:** {What does one row represent?}
- **Key caveats:**
  - {Deduplication rules, if applicable.}
  - {Attribution logic, if applicable.}
  - {Sentinel values, if applicable.}
  - {Hidden columns, if applicable.}
  - {Scope / time window, if applicable.}
  - {Sign conventions, if applicable.}

## SQL conventions

- {String quoting convention observed in this dataset.}
- {Missing-value handling observed in this dataset.}
- {Any other dataset-specific SQL quirks discovered during profiling.}
````
