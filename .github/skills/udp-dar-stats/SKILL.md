---
name: udp-dar-stats
description: "Gather data access request (DAR) statistics from completed UDP PBI work items in Azure DevOps: identify data access requests, classify their completeness, compute time-to-solve, and produce monthly and overall statistics for review. Use when reporting on, analyzing, or measuring resolution metrics for completed UDP data access requests."
argument-hint: "Optionally specify a different query ID or date range"
---

# UDP PBI Work Item Data Access Request Statistics

## Objective

Retrieve all work items of type **"UDP PBI"** using the Azure DevOps MCP server from the CSOC Product Group Management project, keep only those that are data access requests and validate their completeness for review, then produce a summary table of the results including their classification and time to solve. This process is intended to gather statistics about completed tasks for review.

## Step 1 — Retrieve Work Items

Execute the following branches strictly in this numbered order:

1. **Inspect the query.** Call `ado/wit_get_query` for query ID **`eb402938-d452-4f82-9f56-e1d9bc5c3705`** to read the query metadata (including query type and WIQL). If `ado/wit_get_query` returns an error (for example, query ID not found or permission denied), stop processing and output a single error message explaining that the query could not be retrieved, including the error details. Do not produce a summary table.
2. **Paginate until complete.** Call `ado/wit_get_query_results_by_id` with the same query ID to retrieve results. If it returns a continuation token or indicates the result is truncated, repeat the call with the token until all pages are collected before proceeding. If `ado/wit_get_query_results_by_id` returns an error, stop processing and output a single error message explaining that the query could not be retrieved, including the error details. Do not produce a summary table.
3. **Extract IDs by query type.** If the query is **Flat**, collect IDs directly from the returned work items. If the query is **Tree** or **OneHop**, extract IDs from link relations (`source.id` and `target.id`) and de-duplicate.
4. **Zero-results fallback.** If no IDs are returned after pagination but the query is valid, run `ado/wit_query_by_wiql` using the WIQL from `ado/wit_get_query`, then collect IDs from the WIQL results. If the query WIQL uses dynamic identity filters (for example `@Me`) and returns zero items, note this in the output and treat it as a potential identity-context mismatch between interactive user credentials and MCP execution context.
5. **Batch-fetch fields.** Use `ado/wit_get_work_items_batch_by_ids` to retrieve `System.Title`, `System.Description`, `System.CreatedDate`, and `Microsoft.VSTS.Common.ClosedDate` for IDs in bulk. Call it in chunks of at most 200 IDs per call (API limit). Collect and merge results across all chunks before proceeding.
6. **Single-fetch fallback.** If the batch call fails for specific IDs or does not include required fields for specific IDs, fall back to `ado/wit_get_work_item` (with `expand: "fields"`) only for those IDs.
7. **Record fetch errors.** If fetching a work item fails with an error, record it in the summary table with `Status = "Error"` and `Notes =` the error message, then continue processing remaining items.

Do not filter results by work item state; include all states returned by the query.

### Date fields and Time to Solve

- **Creation Date.** Read `System.CreatedDate` for each work item. This field is always present from the query.
- **Closed Date.** Read `Microsoft.VSTS.Common.ClosedDate`. If that field is absent or null, treat the Closed Date as missing (the item is not yet resolved).
- **Time to Solve (days).** Compute the difference `Closed Date − Creation Date` expressed in days:
  - If a Closed Date is present, first normalize both datetimes to date-only (`YYYY-MM-DD`) and then compute `ClosedDateOnly - CreatedDateOnly` in days.
  - Use date-only arithmetic for both row-level `Time to Solve (days)` and all averages. Do not use timestamp fractions for averages if the table displays only dates.
  - If a Closed Date is present, compute a non-negative day delta and round to 1 decimal place. If the raw delta is negative (data anomaly), record `0` and add a note.
  - If the Closed Date is missing, set `Time to Solve (days) = N/A` and note that the item is unresolved. Rows with `N/A` are excluded from every average resolution-time calculation.
- Display both dates in the summary using `YYYY-MM-DD` format.

### Numeric formatting standard (strict)

- Use a single numeric style consistently across the full output file.
- Default style is decimal dot with one decimal place for numeric KPIs and `Time to Solve (days)` values (for example: `8.5`, `50.0`).
- Do not mix decimal dot and decimal comma in the same report.
- Render percentages as numeric values only (no `%` symbol in the value) to match the KPI table conventions.

## Step 2 — Categorize Each Work Item

Keep only items where the plain-text content of the System.Description field contains the exact phrase "Data access" (case-sensitive). Strip HTML tags before matching. If System.Description is null or not returned, treat the item as not containing "Data access" and exclude it from further processing. Record a note that the description field was absent.

## Step 3 — Validate Completeness

A complete data access request must include both fields below based on this source policy:
- User(s) or Group(s): evaluate only the extracted Request description segment, then use Title as secondary evidence if needed.
- Asset(s) or Resource(s): evaluate the extracted Request description segment first, then use Title as secondary evidence if needed.

Validation Scope (Important)
- For completeness validation, use only the text under Request description: inside System.Description.
- Ignore all other sections in System.Description, including Requestor, Request type, Approval criteria, Request priority, and Deadline.
- Title can be used for evaluation if needed.
- Extract the Request description segment as:
  - Start: text immediately after the label Request description:
  - End: the next section label (Approval criteria:, Request priority:, Deadline:, or any other known section label), or end of description if no next label exists.
- If Request description is missing, empty, or placeholder-only, evaluate completeness from Title only. Treat the segment as placeholder-only if its trimmed text, after stripping punctuation, matches one of: TBD, N/A, NA, same as before, see above, -, ?, or is fewer than 5 characters.

Wildcard notation:
- In this prompt, * is a wildcard mask meaning any sequence of characters.
- Do not require a literal * in the work item text.
- Example: the mask *@es.nestle.com matches any email ending in @es.nestle.com.

1. **User(s) or Group(s)**
- Must include at least one identifiable requester (user and/or group) in the extracted Request description segment or Title.
- Detection order:
  1. Check extracted Request description segment.
  2. If no user/group found there, check Title.
- Valid user/group mask examples:
  - *@es.nestle.com
  - *@aoa.nestle.com
  - *@internal.nestle.com
  - DBA-*
  - AAD-*
  - AD-*
  - ES:*
  - GLOBAL:*
- If no user/group is identifiable in the Request description or Title, do not assign a verdict here; record the user/group condition as not satisfied and let the decision table determine the final verdict (User missing or All missing).

2. **Asset(s) or Resource(s)**
- Must include at least one requested Databricks asset.
- Detection order:
  1. Check extracted Request description segment.
  2. If no asset found there, check Title.
- Valid asset formats:
  - Full Unity Catalog name: catalog.schema.table_or_view
  - Asset name only: table_or_view_name
- A bare asset name is valid only if it is a specific identifier (contains at least one underscore or digit) and is not one of the known generic terms: view, views, table, tables, databricks access.
- Wildcard asset pattern: catalog.schema.* or prefix_*
- Usually, views will have "view" at the end of their name, but this is not a strict requirement.
- Decision rules:
  - Complete: at least one asset is present, whether a specific asset name or a wildcard asset pattern. The asset condition is satisfied in both cases, so the verdict is Ready and Missing Information stays None. If only wildcard asset patterns are present (asset names are not specific), keep Missing Information as None and record the wildcard-only caveat solely in the Notes section.
  - Incomplete: Exact generic terms (view, views, table, tables, databricks access) unless accompanied by an identifiable asset token (for example sales_view, glbl_pr.public.orders, or prd_*).

Decision table (apply after source-order checks)
- First compute:
  - `U` = user/group found in Request description, or if absent there, in Title.
  - `A` = asset found in Request description, or if absent there, in Title.
- Then apply:

| Segment has user? | Title has user? | Segment has asset? | Title has asset? | Verdict |
|---|---|---|---|---|
| Yes | Any | Yes | Any | Ready |
| Yes | Any | No | Yes | Ready |
| No | Yes | Yes | Any | Ready |
| No | Yes | No | Yes | Ready |
| No | No | Yes | Any | User missing |
| No | No | No | Yes | User missing |
| Yes | Any | No | No | Asset missing |
| No | Yes | No | No | Asset missing |
| No | No | No | No | All missing |

The decision table above is the single authoritative source for the final verdict. The per-field detection-order sections only determine whether the user/group and asset conditions are satisfied; the table converts those conditions into the verdict (Ready, User missing, Asset missing, or All missing).

## Step 4 — Build the Triage Summary

For each work item, produce a row in a summary table using a todo list:

| Work Item ID | Title | Status | Creation Date | Closed Date | Time to Solve (days) | Missing Information | Notes |
|---|---|---|---|---|---|---|---|
| ID | Title | Ready / User missing / Asset missing / All missing / Error | YYYY-MM-DD | YYYY-MM-DD or N/A | Number rounded to 1 decimal, or N/A | None when Ready; otherwise list missing fields (User(s) or Group(s), Asset(s) or Resource(s)); for Error use None | Additional notes or context (for Error, include the error message) |

## Step 5 — Monthly Distribution

Group the Step 4 rows into month sections based on each item's **Creation Date** month. Order the month sections **oldest-to-newest**. Render one section per month that has at least one item; include only months present in the data.

For each month:

1. Render a header in `MMM YYYY` format (for example, `Mar 2026`).
2. Below the header, render a KPI block computed over the items in that month:
  - **Total issues**: count of items created in the month.
  - **% Ready**: percentage of items whose `Status` is `Ready`, over the month total, rounded to 1 decimal.
  - **% Non-ready**: percentage of items whose `Status` is not `Ready` (this includes `User missing`, `Asset missing`, `All missing`, and `Error`), over the month total, rounded to 1 decimal.
  - **Average resolution time (days)**: mean of `Time to Solve (days)` across the month's items, excluding rows where the value is `N/A`. Round to 1 decimal. If every item in the month is `N/A`, display `N/A`.
   - Render each KPI line in markdown exactly as `- **<label>**: <value>` (bold label before colon).
3. After the KPI block, render the Step 4 summary table containing only the rows for that month.

## Step 6 — Overall Summary

After all month sections, render an overall summary block computed across every included month:

- **Date range**: display the earliest and latest **Creation Date** in the report, formatted as `YYYY-MM-DD to YYYY-MM-DD`. If only one date is present, display it as `YYYY-MM-DD to YYYY-MM-DD` (same date twice).
- **Total issues (all months)**: total count of items in the report.
- **% Ready**: percentage of all items whose `Status` is `Ready`, rounded to 1 decimal.
- **% Non-ready**: percentage of all items whose `Status` is not `Ready` (including `Error`), rounded to 1 decimal.
- **Average resolution time (days)**: mean of `Time to Solve (days)` across all items, excluding `N/A` rows. Round to 1 decimal. If all rows are `N/A`, display `N/A`.

Formatting requirement for Step 6 output:
- Render each overall-summary line in markdown exactly as `- **<label>**: <value>` (bold label before colon).

## Step 7 — Save Results

- Build the full report consisting of:
    - Step 6 overall summary with Overall summary as the section header
    - Step 5 month sections (in oldest-to-newest order) with Monthly distribution as the section header
- Determine the current date and time and format a timestamp as `YYYY-MM-DD-HHmmss` (for example, `2026-06-17-143205`).
- Save the report to `results/dar-stats/<timestamp>.md`, using that timestamp as the file name.
- Create the `results/dar-stats` directory if it does not already exist.
- Always write the generated markdown output to this file, even when zero matches are found.

## Step 8 — Consistency Validation (required before save)

Run these checks before writing the file. If any check fails, recalculate and regenerate the output, then re-check.

1. **Row math check**
- Every non-`N/A` `Time to Solve (days)` equals date-only `Closed Date - Creation Date`, rounded to 1 decimal.
- No negative values are allowed.

2. **Monthly KPI reconciliation**
- For each month section:
  - `Total issues` equals the number of table rows in that month.
  - `% Ready + % Non-ready = 100.0` within ±0.1 due to rounding.
  - `Average resolution time (days)` equals the mean of non-`N/A` row values in that month, rounded to 1 decimal.

3. **Overall KPI reconciliation**
- `Total issues (all months)` equals the total number of rows across all month sections.
- Overall `% Ready + % Non-ready = 100.0` within ±0.1 due to rounding.
- Overall `Average resolution time (days)` equals the mean of all non-`N/A` row values across all months, rounded to 1 decimal.
- `Date range` bounds match min/max Creation Date found in all included rows.

4. **Formatting check**
- Exactly one decimal separator style is used across numeric values (default: decimal dot).
- No encoding artifacts are present in output text (for example mojibake sequences like `â€“`).
