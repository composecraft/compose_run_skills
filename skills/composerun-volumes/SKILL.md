---
name: composerun-volumes
description: Browse, edit, and seed ComposeRun stack volumes, tag database services for database backups, and trigger backups, exports, or restores via MCP. Use whenever the user needs to manage files, data, or backups in ComposeRun volumes.
---

# ComposeRun Volumes & Backups

Use this skill to inspect or modify files inside stack volumes, seed initial data/configs, tag database services, and manage backups or restores.

> **Docs**: ComposeRun documentation (https://composerun.eu/docs) is agent-friendly and can be queried for up-to-date details. Start from https://composerun.eu/llms.txt as the entry point.

> **Tool discovery**: Volume and backup tools are not exposed directly on the MCP server — discover their exact parameter schemas via `search_tools` and invoke them via `call_tool`.

> **Prerequisite**: The stack must be deployed at least once before browsing files, seeding, writing/deleting files, backing up, or restoring volumes.

## 1. Browse & Edit Volume Files

1. List the stack's volumes with `list_stack_volumes` (or list all org volumes with `list_org_volumes`) to get both identifiers:
   - Use **`volumeName`** for file browsing, editing, and seeding.
   - Use **`volumeId`** for backups, exports, and restores.
2. Inspect the directory tree with `list_volume_files`.
3. Read a file with `read_volume_file`.
4. Write or overwrite a single file with `write_volume_file` (if the service does not hot-reload config files, restart just that service via `control_stack_service` with `{ "action": "restart" }`).
5. Delete a file (confirm with user first) with `delete_volume_file` (pass file path in request body).

## 2. Seed Configs or Data Into a Volume

- **Single small file (no upload round-trip)**:
  - Call `seed_volume_inline_file` with `{ "filename": "...", "content": "...", "mode": 420 }` (`420` = `0644`, `0` defaults to `0644`).
- **Multiple files / archive (`.tar`)**:
  1. Call `create_volume_seed_upload_url` to get a presigned S3 upload URL and upload key.
  2. Upload the `.tar` archive with an HTTP `PUT` to the presigned URL.
  3. Call `apply_volume_seed` with the upload key to extract it into the volume.

## 3. Database Tagging & Backup Policies

- **Tag/untag a database service**: call `set_service_database_tag` to mark a service as a database so its mounted volumes automatically use the organization's database backup schedule.
- **View or update org backup policies**: `get_org_volume_backup_policy` / `update_org_volume_backup_policy` (admin/owner required).
- **Per-volume or bulk coverage**: `update_volume_backup_config` (`inherited`, `custom`, or `disabled`) or `bulk_update_volume_backup_coverage`.

## 4. On-Demand Backup, Export & Restore

- **Trigger a backup**:
  1. Call `create_volume_backup` → returns a backup job handle.
  2. Poll `get_volume_backup_job` (or list jobs with `list_volume_backup_jobs`) until finished.
- **Export a downloadable archive** (does not affect scheduled backup retention):
  1. Call `create_volume_export`.
  2. Poll `get_volume_export_job` until the download URL is ready.
- **Restore a volume (DESTRUCTIVE — always confirm explicitly first!)**:
  1. List stored backups with `list_volume_backups` (requires `edit` scope) to pick `backup_key` — or call `create_volume_restore_upload_url`, upload the `.tar` via HTTP `PUT` to the returned presigned URL, and use the returned key as `backup_key`.
  2. Ask the user to confirm overwriting the volume and choose `execution_mode`: `cold` (safer, stops writers) or `hot`.
  3. Call `restore_volume` (requires `delete` scope) with `{ "backup_key": "...", "execution_mode": "cold" }`.
  4. Poll `get_volume_restore_job` until complete.

## 5. Key Tool Reference

| Action | Tool | Scope |
| :--- | :--- | :--- |
| List org / stack volumes | `list_org_volumes`, `list_stack_volumes` | `readonly` |
| Get single volume metadata | `get_stack_volume` | `readonly` |
| List / read volume files | `list_volume_files`, `read_volume_file` | `readonly` |
| Write / delete volume file | `write_volume_file`, `delete_volume_file` | `edit` / `delete` |
| Seed inline file | `seed_volume_inline_file` | `edit` |
| Seed `.tar` upload URL & apply | `create_volume_seed_upload_url`, `apply_volume_seed` | `edit` |
| Tag/untag service as database | `set_service_database_tag` | `edit` |
| Backup policy & coverage | `get_org_volume_backup_policy`, `update_org_volume_backup_policy`, `update_volume_backup_config`, `bulk_update_volume_backup_coverage` | `readonly` / `edit` |
| Trigger / list / poll backups | `create_volume_backup`, `list_volume_backups`, `list_volume_backup_jobs`, `get_volume_backup_job` | `edit` / `readonly` |
| Export / poll export | `create_volume_export`, `get_volume_export_job` | `edit` |
| Upload `.tar` for restore | `create_volume_restore_upload_url` | `edit` |
| Restore volume / poll restore | `restore_volume`, `list_volume_restore_jobs`, `get_volume_restore_job` | `delete` / `readonly` |
| Delete stored backup | `delete_volume_backup` | `delete` |

## 6. Guardrails

- Always require explicit user confirmation before calling `restore_volume`, `delete_volume_backup`, or `delete_volume_file`.
- If a tool fails with `403`, do not retry; tell the user which scope (`readonly`, `edit`, or `delete`) is required so they can reauthorize their MCP connection.
