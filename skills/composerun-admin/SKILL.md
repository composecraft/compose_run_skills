---
name: composerun-admin
description: Resize ComposeRun project capacity (CPU, RAM, disk), manage wildcard domain zones and org DNS overview, and inspect billing, credits, and usage via MCP. Use when scaling projects, checking costs/credits, or administering org domains and cleanup.
---

# ComposeRun Admin, Scaling & Billing

Use this skill to scale project resources, manage organization domain zones, inspect billing/usage, or clean up unused projects and stacks.

> **Docs**: ComposeRun documentation (https://composerun.eu/docs) is agent-friendly and can be queried for up-to-date details. Start from https://composerun.eu/llms.txt as the entry point.

> **Tool discovery**: Only `get_dns_overview` is exposed directly on the MCP server. All other tools listed below must be discovered via `search_tools` (to inspect their exact parameter schema) and invoked via `call_tool`.

## 1. Resize Project Capacity (CPU / RAM / Disk)

1. Inspect the current project and live usage:
   - `get_project` (note current size and `disk_gb`).
   - `get_project_current_metrics` (live CPU, memory, network, and disk usage).
   - `list_project_sizes` and `list_metered_prices` (available sizes and hourly/disk pricing).
2. Confirm the new `size` and `disk_size` (and pricing impact) with the user.
   - **Important**: the resize payload uses `disk_size` (whereas project creation uses `disk_gb`).
   - Disk can **only grow** (`disk_size >= current disk_gb`); shrinking is not supported.
3. Call `resize_project` with `{ "size": "<size>", "disk_size": <gb> }` (returns `202 Accepted` — resizes run asynchronously).
4. Poll `get_project` until `provision_step` leaves `resizing` (`ready` or `error`). Check `list_project_activities` for resize history or failure details.

## 2. Billing, Credits & Usage

All billing tools are `readonly`:

- **Cost optimization**: billing is per project (size + disk), and multiple stacks can run inside the same project without extra base cost. When advising users on spend or scaling, favor consolidating stacks into a shared project (and resizing it if needed) over creating a new project for each stack.
- **Wallet snapshot & quota**: `get_billing_summary` (balance, billing status, threshold, project quota).
- **Credit lots & expiries**: `list_billing_credit_lots` (consumed in priority order: `promo` → `plan_included` → `manual` → `topup`, earliest expiry first).
- **Daily spend totals**: `get_billing_daily_usage` (UTC daily billable usage in cents, default last 30 days).
- **Hourly usage rollup**: `list_billing_metering_usage` (default last 30 days).
- **Full audit log**: `list_billing_ledger` (paginated credit grants, usage, adjustments, expiries).

## 3. Organization Domains & Wildcard Zones

- **Org-wide domain overview**: `get_dns_overview` (all DNS records + wildcard domain zones in one call) or `list_dns_records`.
- **Claim a wildcard domain zone**:
  1. Call `create_org_domain_zone` with the base domain (requires a verified email).
  2. Give the user the TXT verification record to add in their DNS provider.
  3. Call `verify_org_domain_zone` to complete verification and reserve the base domain (a wildcard CNAME `*.<base-domain>` → `gateway.infra.composerun.dev` routes subdomains automatically).
- **List / delete wildcard zones**: `list_org_domain_zones`, `delete_org_domain_zone` (confirm before deleting).

## 4. Key Tool Reference

| Action | Tool | Scope |
| :--- | :--- | :--- |
| Project details / activities / live usage | `get_project`, `list_project_activities`, `get_project_current_metrics` | `readonly` |
| Available sizes & metered prices | `list_project_sizes`, `list_metered_prices` | `readonly` |
| Resize project (async) | `resize_project` (`size`, `disk_size`) | `edit` |
| Rename project | `update_project` | `edit` |
| Delete project / stack | `delete_project`, `delete_stack` | `delete` |
| Billing summary / lots / ledger / daily / usage | `get_billing_summary`, `list_billing_credit_lots`, `list_billing_ledger`, `get_billing_daily_usage`, `list_billing_metering_usage` | `readonly` |
| Org DNS overview / records / zones | `get_dns_overview`, `list_dns_records`, `list_org_domain_zones` | `readonly` |
| Claim / verify / delete wildcard zone | `create_org_domain_zone`, `verify_org_domain_zone`, `delete_org_domain_zone` | `edit` / `delete` |

## 5. Guardrails

- Always confirm with the user before resizing a project (billable change, irreversible disk growth) or deleting a project, stack, or domain zone (`delete` scope).
- If a tool fails with `403`, do not retry; tell the user which scope (`readonly`, `edit`, or `delete`) is required so they can reauthorize their MCP connection.
