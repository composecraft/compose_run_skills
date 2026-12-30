---
name: composerun-debug
description: Diagnose failing deploys, unhealthy or crash-looping services, inspect logs and resource metrics, and restart or control services on ComposeRun via MCP. Use whenever a ComposeRun stack or service is down, erroring, restarting, or slow.
---

# ComposeRun Debug

Use this skill to quickly isolate and fix runtime or deployment issues on ComposeRun without guessing.

> **Docs**: ComposeRun documentation (https://composerun.eu/docs) is agent-friendly and can be queried for up-to-date details. Start from https://composerun.eu/llms.txt as the entry point.

> **Tool discovery**: Core tools (`get_logs_tree`, `get_stack_state`, `list_stack_activities`, `get_stack_activity_build_logs`, `get_stack_logs`, `list_projects`, `list_stacks`) are exposed directly on the MCP server. Other tools listed below (state events, log volume, metrics/stats, service/stack controls, secret listing) must be discovered via `search_tools` and invoked via `call_tool`.

## 1. Fast Triage Workflow

1. **Find `projectId`, `stackId`, and service names in one call**:
   - Call `get_logs_tree` to get the full `project -> stack -> service` tree for all deployed stacks.
   - If the stack has never deployed yet, use `list_projects` → `list_stacks`.
2. **Inspect live state, crash-loops, and recent activities in parallel**:
   - `get_stack_state` — per-service status, health, uptime, and ports.
   - `list_stack_state_events` — state-transition history and `crashLooping` services. A crash-looping service forces the stack status to `error` even when a container briefly appears `running`.
   - `list_stack_activities` — recent `deploy`, `seed`, and `service_action` runs with their status.
3. **Read the right logs**:
   - **Deploy failed**: call `get_stack_activity_build_logs` with the failing `activityId` (newest first).
   - **Runtime crash or app error**: call `get_stack_logs` (newest first; filter by service/text when possible).
   - **Spike / timeline check**: call `get_stack_logs_volume` to see when log volume spiked.
4. **Check resource pressure (OOM, CPU throttling, disk full)**:
   - `get_stack_stats` — live per-service CPU, memory, and network usage.
   - `get_project_current_metrics` — live project-level usage including disk usage.
   - `get_stack_metrics` or `get_project_metrics` — historical time series over `range`.

## 2. Targeted Remediation

- **Restart, start, or stop a single service** (leaves other services untouched; stack must be deployed):
  - Call `control_stack_service` with `{ "action": "restart" | "start" | "stop" }`.
- **Stop or resume the entire stack**:
  - Call `stop_stack` or `resume_stack`.
- **Fix compose or secret errors**:
  - Check existing secret names with `list_stack_secrets` (masked values are never returned).
  - Preview compose changes with `preview_compose` before calling `update_stack` and `deploy_stack` (compose and secret edits only take effect after `deploy_stack`).
- **Resource exhaustion**:
  - If memory, CPU, or disk is saturated, hand off to the `composerun-admin` workflow to review sizes and propose a resize.

## 3. Key Tool Reference

| Action | Tool | Scope |
| :--- | :--- | :--- |
| Org-wide project → stack → service tree | `get_logs_tree` | `readonly` |
| Live stack state | `get_stack_state` | `readonly` |
| State transitions & crash-looping services | `list_stack_state_events` | `readonly` |
| Stack activity log | `list_stack_activities` | `readonly` |
| Deploy build logs | `get_stack_activity_build_logs` | `readonly` |
| Runtime logs & log histogram | `get_stack_logs`, `get_stack_logs_volume` | `readonly` |
| Live stats & historical metrics | `get_stack_stats`, `get_stack_metrics`, `get_project_current_metrics`, `get_project_metrics` | `readonly` |
| Control a single service | `control_stack_service` | `edit` |
| Stop / resume stack | `stop_stack`, `resume_stack` | `edit` |

## 4. Guardrails

- Confirm with the user before stopping a running stack or service (`stop_stack`, `control_stack_service` with `stop`) when it could disrupt live traffic.
- Never echo sensitive secret values in chat responses.
- If a tool fails with `403`, do not retry; tell the user which scope (`readonly`, `edit`, or `delete`) is required so they can reauthorize their MCP connection.
