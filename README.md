# ComposeRun Skills

Official Agent Skills for [ComposeRun](https://composerun.eu) — designed to help AI agents accurately deploy, debug, and operate Docker Compose stacks through the ComposeRun MCP server.

## Installation

Install all skills with the `skills` CLI (compatible with Claude Code, Cursor, Antigravity, Codex, Windsurf, and other Agent Skills clients):

```bash
npx skills add composecraft/compose_run_skills
```

Or install a single skill:

```bash
npx skills add composecraft/compose_run_skills --skill composerun-deploy
npx skills add composecraft/compose_run_skills --skill composerun-debug
npx skills add composecraft/compose_run_skills --skill composerun-volumes
npx skills add composecraft/compose_run_skills --skill composerun-admin
```

## Available Skills

| Skill | When to use |
| :--- | :--- |
| [`composerun-deploy`](./skills/composerun-deploy/SKILL.md) | Prepare `docker-compose.yml` for ComposeRun, preview/validate changes, configure secrets, deploy stacks, and expose HTTPS domains. |
| [`composerun-debug`](./skills/composerun-debug/SKILL.md) | Diagnose failed deploys, crash-looping services, inspect logs and resource metrics, and control individual services. |
| [`composerun-volumes`](./skills/composerun-volumes/SKILL.md) | Browse, edit, and seed volume files, tag database services, and run backups, exports, or restores. |
| [`composerun-admin`](./skills/composerun-admin/SKILL.md) | Scale project capacity (CPU/RAM/disk), manage wildcard domain zones, and inspect billing, credits, and usage. |

## Prerequisites: Connect the ComposeRun MCP Server

Add the ComposeRun remote Streamable HTTP MCP server to your AI client:

- **MCP URL**: `https://mcp.composerun.eu/mcp`
- **Auth**: OAuth 2.1 (Authorization Code + PKCE). Choose the minimum scope needed (`readonly`, `edit`, or `delete`).
- **Token management**: Manage or revoke active MCP connections at https://app.composerun.eu/settings/integrations?tab=mcp.

## Agent-Friendly Documentation

ComposeRun's documentation at https://composerun.eu/docs is agent-friendly and queryable. Start from the index entry point at https://composerun.eu/llms.txt.
