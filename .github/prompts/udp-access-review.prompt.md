---
name: udp-access-review
description: "Triage UDP PBI data access request work items in Azure DevOps: identify data access requests and validate their status for review."
tools: [ado/wit_get_query, ado/wit_get_query_results_by_id, ado/wit_get_work_item, ado/wit_get_work_item_type, ado/wit_get_work_items_batch_by_ids, ado/wit_get_work_items_for_iteration, ado/wit_link_work_item_to_pull_request, ado/wit_list_backlog_work_items, ado/wit_list_backlogs, ado/wit_list_work_item_comments, ado/wit_list_work_item_revisions, ado/wit_query_by_wiql, create_file, read_file, apply_patch, ado/wit_update_work_item, ado/wit_add_work_item_comment, todo]
---

# UDP PBI Work Item Data Access Request Triage

## Objective

Retrieve all work items of type **"UDP PBI"** using the Azure DevOps MCP server, keep only those that are data access requests and validate their completeness for review, then produce a summary table of the results. This process is intended to help triage and prioritize data access requests for the UDP product governance board.

## Step 1 — Retrieve Work Items

Execute the following branches strictly in this numbered order:

1. **Inspect the query.** Call `ado/wit_get_query` for query ID **`ad606417-e7f3-4e1b-a791-269f5ab5f673`** to read the query metadata (including query type and WIQL). If `ado/wit_get_query` returns an error (for example, query ID not found or permission denied), stop processing and output a single error message explaining that the query could not be retrieved, including the error details. Do not produce a summary table.
2. **Paginate until complete.** Call `ado/wit_get_query_results_by_id` with the same query ID to retrieve results. If it returns a continuation token or indicates the result is truncated, repeat the call with the token until all pages are collected before proceeding. If `ado/wit_get_query_results_by_id` returns an error, stop processing and output a single error message explaining that the query could not be retrieved, including the error details. Do not produce a summary table.
3. **Extract IDs by query type.** If the query is **Flat**, collect IDs directly from the returned work items. If the query is **Tree** or **OneHop**, extract IDs from link relations (`source.id` and `target.id`) and de-duplicate.
4. **Zero-results fallback.** If no IDs are returned after pagination but the query is valid, run `ado/wit_query_by_wiql` using the WIQL from `ado/wit_get_query`, then collect IDs from the WIQL results. If the query WIQL uses dynamic identity filters (for example `@Me`) and returns zero items, note this in the output and treat it as a potential identity-context mismatch between interactive user credentials and MCP execution context.
5. **Batch-fetch fields.** Use `ado/wit_get_work_items_batch_by_ids` to retrieve title and description for IDs in bulk. Call it in chunks of at most 200 IDs per call (API limit). Collect and merge results across all chunks before proceeding.
6. **Single-fetch fallback.** If the batch call fails for specific IDs or does not include required fields for specific IDs, fall back to `ado/wit_get_work_item` (with `expand: "fields"`) only for those IDs.
7. **Record fetch errors.** If fetching a work item fails with an error, record it in the summary table with `Complete? = "Error"` and `Notes =` the error message, then continue processing remaining items.

Do not filter results by work item state; include all states returned by the query.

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

| Work Item ID | Title | Status | Missing Information | Notes |
|---|---|---|---|---|
| ID | Title | Ready / User missing / Asset missing / All missing / Error | None when Ready; otherwise list missing fields (User(s) or Group(s), Asset(s) or Resource(s)); for Error use None | Additional notes or context (for Error, include the error message) |

Always print a markdown table in chat, even when zero matches are found (in which case the table will just contain the header row with no data rows).

## Step 5 - Change Item State

For each work item, change its State property value in Azure DevOps following the Status obtained from the verdict of the previous step. 

Validation Scope (Important)
- State changes should be applied only to items that were successfully fetched and processed. If fetching a work item resulted in an error, do not attempt to change its state, as it may require manual review.
- Do not create or use new states. Only use existing states that are already defined in the work item type.

Decision & action rules:
- Ready → State: "Defined"
- User missing → State: "OnHold", also add a comment to the work item mentioning that the user/group information is missing and needs to be provided for review.
- Asset missing → State: "OnHold", also add a comment to the work item mentioning that the asset/resource information is missing and needs to be provided for review.
- All missing → State: "OnHold", also add a comment to the work item mentioning that both user/group and asset/resource information are missing and need to be provided for review.
- Error → do not change State property