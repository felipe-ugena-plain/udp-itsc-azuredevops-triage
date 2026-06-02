---
name: triage
description: "Triage UDP PBI work items in Azure DevOps: categorize as Access Permissions or Onboarding, validate completeness, and flag items missing required information."
tools: [ado/wit_get_query, ado/wit_get_query_results_by_id, ado/wit_get_work_item, ado/wit_get_work_item_type, ado/wit_get_work_items_batch_by_ids, ado/wit_get_work_items_for_iteration, ado/wit_link_work_item_to_pull_request, ado/wit_list_backlog_work_items, ado/wit_list_backlogs, ado/wit_list_work_item_comments, ado/wit_list_work_item_revisions, create_file, read_file, apply_patch, todo]
---

# UDP PBI Work Item Triage

## Objective

Retrieve all work items of type **"UDP PBI"** using the Azure DevOps MCP server and triage them by categorizing each item, evaluating completeness, and flagging those that are missing required information.

## Step 1 — Retrieve Work Items

- First call `ado/wit_get_query` for query ID **`595dd501-a900-4c0e-8f05-c08acbf96c8a`** to inspect the query metadata (including query type and WIQL).
- Then call `ado/wit_get_query_results_by_id` with the same query ID to retrieve results.
- If the query is **Flat**, collect IDs directly from the returned work items.
- If the query is **Tree** or **OneHop**, extract IDs from link relations (`source.id` and `target.id`) and de-duplicate.
- If no IDs are returned but the query is valid, run `ado/wit_query_by_wiql` using the WIQL from `ado/wit_get_query`, then collect IDs from the WIQL results.
- For each work item returned, use `ado/wit_get_work_item` (with `expand: "fields"`) to retrieve the full details including title, description, and **Request Priority**.
- For bulk retrieval, prefer `ado/wit_get_work_items_batch_by_ids` to fetch multiple items at once.
- If the query WIQL uses dynamic identity filters (for example `@Me`) and returns zero items, note this in the output and treat it as a potential identity-context mismatch between interactive user credentials and MCP execution context.
- For items that do **not** have a **Request Priority** set, note they belong to the project **"CSOC Product Group Management"**.
- **Filter out** any work items whose state is **Done**, **Discarded**, **In Progress**, **Completed**, or **On Hold**. Only triage items in actionable states (e.g., **New**, **Ready**).

## Step 2 — Categorize Each Work Item

Read the title and description of each work item and classify it into one of these categories:

| Category | Description |
|---|---|
| **Access Permissions** | Requests to grant, modify, or revoke access for users or groups to specific assets or resources. |
| **Onboarding** | Requests to onboard a new system or data source for consumption by the platform. |
| **Other** | Does not fit the above categories. Flag for manual review. |

## Step 3 — Validate Completeness

### Access Permissions Requests

A complete access-permission request **must** contain:

1. **User(s) or Group(s)** — Who needs access (individual user names, email addresses, or AD/AAD group names).
2. **Asset(s) / Resource(s)** — What they need access to (server, database, repository, environment, etc.).

Mark as **Incomplete** if either field is missing or unclear.

### Onboarding Requests

A complete onboarding request **must** contain:

1. **System / Data Source** — The name or identifier of the system to be consumed.
2. **Connection Type** — How the system will be accessed. Look for mentions of:
   - SQL Server connection (server name, database, authentication method)
   - API integration (endpoint URL, authentication type, API version)
   - File-based ingestion (file share path, format, schedule)
   - Other connectivity details
3. **Purpose / Use Case** — Why the onboarding is needed.

Mark as **Incomplete** if the system name or connection details are missing or vague.

## Step 4 — Build the Triage Summary

For each work item, produce a row in a summary table using a todo list:

| Work Item ID | Title | Category | Complete? | Missing Information |
|---|---|---|---|---|
| _ID_ | _Title_ | Access Permissions / Onboarding / Other | Yes / No | List of missing fields |


## Step 5 — Recommendations

After building the summary:

1. **Incomplete items** — List the specific information that needs to be requested from the submitter.
2. **Items without Request Priority** (from CSOC Product Group Management) — Highlight these separately so the team can assign a priority.
3. **Other / Uncategorized items** — Flag for manual review with a brief note on why they could not be categorized.

## Step 6 — Save Results

- Save the triage output to `results/YYYY-MM-DD.md` using the current date.
- If the file does not exist, create it.
- If the file already exists, update it with the latest Step 4 summary table and Step 5 recommendations.