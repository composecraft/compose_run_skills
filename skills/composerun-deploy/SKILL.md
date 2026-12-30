---
name: composerun-deploy
description: Deploy and expose Docker Compose applications on ComposeRun via MCP. Use when creating projects or stacks, adapting a docker-compose.yml for ComposeRun, previewing/validating compose files, managing stack secrets, deploying stacks, or attaching managed/custom HTTPS domains.
---

# ComposeRun Deploy

Use this skill to take a Docker Compose application from a local repository (or YAML) to a running, HTTPS-exposed stack on ComposeRun.

> **Docs**: ComposeRun documentation (https://composerun.eu/docs) is agent-friendly and can be queried for up-to-date details. Start from https://composerun.eu/llms.txt as the entry point.

> **Tool discovery**: Core deploy tools are exposed directly on the MCP server. Non-core tools listed below (such as `list_project_sizes`, `create_project`, `list_stack_secrets`, `get_dns_certificate_status`, and `delete_*`) must be discovered via `search_tools` (to inspect their exact parameter schema) and invoked via `call_tool`.

## 1. Compose Conventions for ComposeRun

Apply these conventions when preparing a `docker-compose.yml` for ComposeRun:

- **Build from Git instead of `build:`**: replace local `build:` blocks with a Git image reference:
  ```yaml
  image: "git@https://github.com/org/repo"
  ```
  Supported options:
  - Branch or tag: `#main`
  - Subdirectory context: `?context=apps/web`
  - Custom Dockerfile: `dockerfile=Dockerfile.prod`
  - Build args: `build_arg.NODE_ENV=production`
  - Disable auto-deploy on push: `deploy_on_push=false`
  - Full example: `image: "git@https://gitlab.com/group/repo?context=apps/web&dockerfile=Dockerfile.prod&build_arg.ENV=prod#main"`
  - Private repositories (and deploy-on-push webhooks) authenticate through the organization's connected GitHub App or Git integration (https://app.composerun.eu/settings/integrations) — never embed credentials or tokens in the URL.
- **Use named volumes instead of host bind mounts**: absolute host paths (`/etc/...`, `/var/...`, `/home/...`, etc.) are rejected. Use named volumes (e.g., `pg_data:/var/lib/postgresql/data`) and seed config files via volume tools after the first deploy.
- **Declare `ports:` for web services**: any service port you want to expose over HTTPS must be listed under `ports:` in the compose file.
- **Externalize credentials with `${VAR}`**: never hardcode passwords, API keys, or tokens in `docker-compose.yml`; interpolate `${VAR_NAME}` and store values as stack secrets.

## 2. Standard Deploy Workflow

1. **Preview before saving or deploying**:
   - Call `preview_compose` with `{ "compose": "<yaml>" }` (plus optional `projectId` and `stackId` when updating an existing stack).
   - Fix all blocking `errors` and review `warnings` (such as `build:` directives, bind mounts, or missing secrets) until `valid` is `true`.
2. **Choose or create a project (prefer reusing an existing project)**:
   - **Cost tip**: ComposeRun bills per project (size + disk), and a single project can host **multiple stacks** at no extra base cost. It is significantly more cost-effective to add a new stack to an existing project with available headroom than to create a separate project for every stack.
   - Always call `list_projects` first and propose reusing an existing project unless the user explicitly asks for a dedicated/isolated project.
   - If creating a new project is needed, call `list_project_sizes` first, confirm the chosen `name`, `size` (`xs`/`s`/`m`/`l`/`xl`), and `disk_gb` with the user, then call `create_project`.
3. **Create or update the stack**:
   - New stack: call `create_stack` with `{ "name": "<stack-name>" }` (names are slugified server-side; use the returned `id`).
   - Upload compose YAML: call `update_stack` with `{ "docker_compose": "<yaml>" }`.
4. **Configure secrets**:
   - Call `create_stack_secrets_batch` with `{ "secrets": [...] }` (up to 500 keys atomically; pass `override=true` to update existing keys).
   - Set `masked: true` for passwords, tokens, and private keys. Masked secrets cannot be read back or unmasked later.
   - Never print local `.env` secret values in chat responses.
   - **Note**: `update_stack` and secret changes do not affect running containers until `deploy_stack` is called.
5. **Deploy and wait for completion**:
   - Call `deploy_stack` (returns `202 Accepted` — deploys run asynchronously).
   - Poll `get_stack` until its status leaves `deploying` (and inspect `list_stack_activities` for the latest `deploy` activity details).
   - If it fails, call `get_stack_activity_build_logs` with that `activityId`.
   - If it succeeds, verify runtime health with `get_stack_state`.

## 3. Expose a Service Over HTTPS (Domains)

The stack must be deployed at least once before attaching a domain. Always use `create_stack_domain` (it provisions the port, DNS record, TLS certificate, and reverse proxy in one call):

- **Instant managed subdomain** (`*.composerun.live`):
  ```json
  { "managed": true, "port": 3000, "tls_enable": true, "tls_force": true }
  ```
- **Custom domain** (requires the user's DNS CNAME to point to `gateway.infra.composerun.dev`, or a verified wildcard zone):
  ```json
  { "managed": false, "dns": "app.example.com", "port": 3000, "tls_enable": true, "tls_force": true }
  ```
- Verify TLS status with `get_dns_certificate_status`.
- To remove a domain (cascades proxy + port + DNS), ask for confirmation first, then call `delete_stack_domain`.

## 4. Key Tool Reference

| Action | Tool | Scope |
| :--- | :--- | :--- |
| Preview/validate compose | `preview_compose` | `readonly` |
| List projects / sizes | `list_projects`, `list_project_sizes` | `readonly` |
| Create project | `create_project` (`name`, `size`, `disk_gb`) | `edit` |
| List / get stacks | `list_stacks`, `get_stack` | `readonly` |
| Create / update stack | `create_stack`, `update_stack` | `edit` |
| List / create / batch / update secrets | `list_stack_secrets`, `create_stack_secret`, `create_stack_secrets_batch`, `update_stack_secret` | `readonly` / `edit` |
| Delete secret | `delete_stack_secret` | `delete` |
| Deploy stack (async) | `deploy_stack` | `edit` |
| Check deploy progress / build logs | `list_stack_activities`, `get_stack_activity_build_logs` | `readonly` |
| Create / delete domain | `create_stack_domain`, `delete_stack_domain` | `edit` / `delete` |
| Check TLS certificate | `get_dns_certificate_status` | `readonly` |

## 5. Guardrails

- Always confirm with the user before creating a billable project (`create_project`) or deleting a stack, secret, or domain (`delete` scope).
- If a tool fails with `403`, do not retry; tell the user which scope (`readonly`, `edit`, or `delete`) is required so they can reauthorize their MCP connection.
