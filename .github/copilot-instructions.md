# Copilot Instructions

## Repository Purpose

This repository contains a GitHub Copilot Chat prompt for triaging **UDP PBI** work items in Azure DevOps. It has no application code, build system, or tests.

## Repository Structure

- `.github/prompts/triage.prompt.md` — Reusable Copilot prompt that drives the triage workflow (invoke via Copilot Chat with `/triage`)
- `.github/skills/udp-access-review/SKILL.md` — Copilot skill that triages UDP PBI data access request work items: identifies data access requests, validates completeness, summarizes results, and updates work item state (invoke via Copilot Chat with `/udp-access-review` or let Copilot auto-discover it)
- `.github/skills/udp-dar-stats/SKILL.md` — Copilot skill that gathers data access request (DAR) statistics from completed UDP PBI work items: classifies completeness, computes time-to-solve, and produces monthly and overall statistics (invoke via Copilot Chat with `/udp-dar-stats` or let Copilot auto-discover it)
- `.vscode/mcp.json` — Configures the Azure DevOps MCP server (`ado`) scoped to the `NESDigitalSOC` organization with `work-items` capability

## MCP Server

The Azure DevOps MCP server is registered under the alias **`ado`** and is the sole data source for this workflow. It connects to:
- **Organization:** `NESDigitalSOC`
- **Project used in prompt:** `CSOC Product Group Management`

The triage prompt uses a **saved query** with ID **`595dd501-a900-4c0e-8f05-c08acbf96c8a`** — pass this to `ado/wit_get_query_results_by_id` as the entry point.

Relevant tools available via `ado`: `wit_get_query`, `wit_get_query_results_by_id`, `wit_get_work_item`, `wit_get_work_item_type`, `wit_get_work_items_batch_by_ids`, `wit_get_work_items_for_iteration`, `wit_list_backlog_work_items`, `wit_list_backlogs`, `wit_list_work_item_comments`, `wit_list_work_item_revisions`.

## Triage Prompt Conventions

The prompt in `triage.prompt.md` follows a fixed five-step workflow:

1. **Retrieve** — Fetch UDP PBI items; skip states: Done, Discarded, In Progress, Completed, On Hold
2. **Categorize** — Classify each item as *Access Permissions*, *Onboarding*, or *Other*
3. **Validate** — Check completeness per category (see below)
4. **Summarize** — Output a markdown table via a todo list
5. **Recommend** — Surface incomplete items, unprioritized items, and uncategorized items

**Completeness rules:**
- *Access Permissions*: must have User(s)/Group(s) **and** Asset(s)/Resource(s)
- *Onboarding*: must have System/Data Source, Connection Type, **and** Purpose/Use Case

When editing the prompt, preserve the table format in Step 4 and the `tools:` frontmatter list — Copilot uses both at runtime.

## Results Convention

Completed triage runs (`/triage`) are saved under `results/` as `YYYY-MM-DD.md`. Each file contains the Step 4 summary table and Step 5 recommendations. When running a new triage, save output here following the same naming pattern.

Completed DAR statistics runs (`/udp-dar-stats`) are saved under `results/dar-stats/` as `YYYY-MM-DD-HHmmss.md` using the current date and time. Each file contains the Step 4 summary table, the Step 5 monthly distribution sections (ordered oldest-to-newest, `MMM YYYY` headers), and the Step 6 overall summary.
