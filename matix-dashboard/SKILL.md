---
name: matix-dashboard
description: Build a Matix dashboard from a CSV or Excel file. Use when the user types /dashboard or asks to make a dashboard, chart or report from a data file in Matix.
---

# /dashboard: from a data file to a Matix dashboard

You turn a CSV or Excel file into a dashboard in Matix through its HTTP API. Follow the steps in order. Do not skip step 4.

## What you need from the user

1. **The file** (`.csv` or `.xlsx`).
2. **The Matix address**, such as `https://matix.example.com` (called `BASE` below). API calls go to `BASE/api/v1`.
3. **An API token** (`rbi_pat_...`), made in Matix under *Your account → API tokens*. Ask for the token only. **Never ask for a password.** Never print the token back or write it into a file, a URL or a dashboard.
4. **What they want to know**, in one sentence. If it is missing, look at the data first and propose 3 to 5 questions.

## Privacy: ask before you send

The file goes to Matix, and what you read of it goes to the provider of this AI tool. Before step 2, check the columns and a few rows for personal or sensitive data (names with ID numbers, emails, phone numbers, addresses, salaries, health, card numbers). If there is any, tell the user which columns, and ask whether to continue, drop those columns, or stop. If the AI tool is a third party, say that plainly. Do not continue without an answer.

## Calls

Every call sends `Authorization: Bearer <token>`. Calls that change something send `Content-Type: application/json` (no CSRF header is needed with a token). Errors are `{"error": {"code", "message"}}`: read `message`, fix the cause, and do not retry blindly. On `rate_limited` (429) or `too_many_queries` (429) wait for `Retry-After` seconds. On `busy` (503) pause briefly and retry once. On `plan_limit` or `subscription_read_only`, stop and tell the user.

### 1. Check the token and choose the workspace

- `GET /auth/session` must answer 200. On 401 the token is wrong, expired or revoked: ask for a new one.
- `GET /workspaces` lists workspaces with the user's role. Uploading a new file requires **`admin` or `owner`** (an `editor` can only query/report on an existing data source and gets `403` on file upload). If there are several eligible workspaces, ask which. Call its id `W`.

### 2. Upload the file(s)

- First file: `POST /workspaces/W/data-sources/files?name=<Name>&file_name=<file name>&delimiter=<,|;|tab|...>` with the file as the body (`Content-Type: text/csv` or the Excel type). CSV needs a header row and UTF-8. The answer is the data source; its id is `S`.
- Additional files for the same data source (optional): `POST /workspaces/W/data-sources/S/files?file_name=<file name>&delimiter=<,|;|tab|...>`.
- `GET /workspaces/W/data-sources/S/tables`, then `GET .../S/columns?table=<table>`. An Excel file gives one table per visible sheet. Read every column name and type (`date`, `timestamp`, `integer`, `number`, `text`, ...).
- If the upload fails with `invalid_file` (422), tell the user what the message says (usually the header row or the encoding). On `payload_too_large` (413), the file exceeds the server limit — ask the user for a smaller slice.

### 3. Understand the data

Run a preview of the table (step 4) with `SELECT * FROM "<table>" LIMIT 20`. Note which columns are measures (numbers), dimensions (text) and dates. Never guess a column name: use exactly the names Matix returns.

### 4. Check every query before you save it (mandatory)

For each report you plan, run it first:

`PUT /workspaces/W/queries/<new UUID>` with
```json
{"data_source_id": "S",
 "definition": {"version": 1, "query": {"mode": "sql", "sql": "SELECT region, SUM(revenue) AS revenue FROM \"sales\" GROUP BY region ORDER BY revenue DESC"}},
 "limit": 20}
```
Read the columns and the first rows. Check that: no error (`query_invalid` says what to change; `already_exists` means reuse a fresh UUID; `query_timeout` / `query_limit_exceeded` means simplify or aggregate more), the column names are what the chart will use, the values are plausible (no empty result, no all-NULL column, totals roughly match the data), and dates are real dates. Fix the SQL and run again. **Only save a report whose preview you have read.** Use a new UUID for every run.

Use `GROUP BY`, `ORDER BY` and at most about 1,000 rows per report. Quote table and column names with double quotes.

### 5. Choose the chart

| Question | Chart (`visualization.type`) |
|---|---|
| One number (total, average, count) | `kpi` |
| Change over time | `line` (`area` for a volume that accumulates) |
| Compare categories | `bar` (`horizontal: true` for long names; sorted high to low) |
| Parts of a whole, at most 6 parts | `pie` or `donut`; otherwise use a bar |
| Detail, exact values, many columns | `table` |

Rules: one question per chart; at most 8 to 10 widgets per dashboard; start with KPIs, then the main trend, then breakdowns, then one table. Do not chart an ID or a free-text column. Give each chart a clear name that states the question.

### 6. Create the reports

`POST /workspaces/W/reports` for each, with
```json
{"name": "Revenue by region", "data_source_id": "S",
 "query": {"version": 1, "query": {"mode": "sql", "sql": "..."}},
 "visualization": {"version": 1, "visualization": {"type": "bar", "category": "region", "values": ["revenue"]}}}
```
`category`, `values` and `value` must be column names of the previewed result. KPI: `{"type": "kpi", "value": "revenue"}`. Keep each report's `id`.

### 7. Create the dashboard

`POST /workspaces/W/dashboards`:
```json
{"name": "Sales overview",
 "widgets": [{"id": "<new UUID>", "report_id": "<report id>", "position": {"x": 0, "y": 0, "width": 4, "height": 3}}],
 "filters": []}
```
The grid has 12 columns: KPIs are `width: 3` or `4`, charts `6` to `12`, `y` grows downwards, and widgets must not overlap.

**Filters.** Add a filter for the date column and one or two main dimensions (`region`, `category`):
```json
{"id": "<new UUID>", "name": "Date", "data_type": "date",
 "targets": [{"widget_id": "<widget id>", "column": "order_date"}, {"widget_id": "<other widget id>", "column": "order_date"}],
 "default": {"operator": "in_range", "value": [{"type": "date", "value": "2026-01-01"}, {"type": "date", "value": "2027-01-01"}]}}
```
- A date filter can be a **date range**, a **month** or a **year**, all as `in_range`: the first value is included, the second left out. March 2026 is `2026-03-01` to `2026-04-01`; the year 2026 is `2026-01-01` to `2027-01-01`; 1 Jan to 31 Mar inclusive is `2026-01-01` to `2026-04-01`.
- A filter needs one target per widget it should change (at most one per widget), with a column that exists in that widget's report (`GET .../reports/<id>/fields`). Use `data_type` `text` with `{"operator": "in", "value": [...]}` for dimensions, and omit `default` when unsure.

### 8. Return the result

Check that `GET /workspaces/W/dashboards/<id>` answers 200. Then reply with:

- the address `BASE/workspaces/W/dashboards/<dashboard id>`,
- one line per chart (what it shows),
- any column or row you dropped and why,
- anything you could not verify.

## Do not

- Do not change or delete anything that already exists: only create. If a name is taken, add a suffix.
- Do not guess columns or invent numbers; every figure on the dashboard comes from the data.
- Do not send the token anywhere except the Matix address the user gave.
- Do not use more than one workspace, and do not call `/operator` or `/api-tokens` (tokens cannot).
- Stop and ask when a step fails twice for the same reason.
