---
type: Note
status: Active
---
# Tolaria + Claude Code Integration

Connect Tolaria vaults to Claude Code so Claude can read and write notes as a project knowledge base.

## Architecture

```text
Claude Code session
    ↕ MCP (stdio)
tolaria-mcp.sh (wrapper)      ← reads $TOLARIA_VAULT from env (set by settings.local.json)
    ↕ spawns
Tolaria MCP server             ← file I/O + WS bridge to Tolaria UI
    ↕ WebSocket (port 9711)
Tolaria.app                    ← renders notes, handles open_note/refresh
```

**Key constraint:** Tolaria MCP server connects to exactly one vault at startup — it cannot switch vaults at runtime. The wrapper script solves this by reading `TOLARIA_VAULT` from the environment at session start.

***

## Global Setup (once)

### 1. Wrapper script

Create `~/.claude/tolaria-mcp.sh`:

```bash
#!/bin/bash

# TOLARIA_VAULT is set via env in each project's .claude/settings.local.json
# Fall back to General vault when no project config found
export VAULT_PATH="${TOLARIA_VAULT:-/path/to/Tolaria/General}"
export WS_UI_PORT=9711

exec ~/.nvm/versions/node/v22.20.0/bin/node \
  /Applications/Tolaria.app/Contents/Resources/mcp-server/index.js
```

```bash
chmod +x ~/.claude/tolaria-mcp.sh
```

### 2. MCP config in `~/.claude.json`

```json
"mcpServers": {
  "tolaria": {
      "command": "~/.claude/tolaria-mcp.sh",
      "args": [],
      "type": "stdio",
      "env": {}
  }
}
```

### 3. Global Claude instructions

`~/.claude/CLAUDE.md` — kept minimal, just imports:

```text
@instructions/tolaria.md
```

`~/.claude/instructions/tolaria.md` — instructs Claude how to behave with Tolaria:

```markdown
# Tolaria Knowledge Base

## Vault

Each project configures its own vault via `TOLARIA_VAULT` in `.claude/settings.local.json`. If not set, the default is `General`.

## Saving Notes

After completing any research, analysis, debugging, or investigation task, proactively offer to save the findings to Tolaria at the end of your response.

Always confirm with the user before saving.

Use the `saving-to-tolaria` skill for structure and conventions.
```

> **Why split into two files?** `CLAUDE.md` stays short and easy to extend — new instruction sets are added as new files under `instructions/` and imported with `@`. Each concern lives in its own file.

***

## Per-Project Setup (each new project)

### `<project>/.claude/settings.local.json`

Add `TOLARIA_VAULT` to the `env` section — the wrapper script reads it at session start:

```json
{
  "env": {
    "TOLARIA_VAULT": "/path/to/<VaultName>"
  }
}
```

`settings.local.json` is gitignored by default — correct, this is personal/local config, not a secret.

**Restart Claude Code** after adding so the wrapper picks up `$TOLARIA_VAULT`.

***

## Verify Active Vault

Ask Claude: *"Which vault is Tolaria currently connected to?"*

Claude calls `get_vault_context` and reports the `vaultPath` field.

***

## Available MCP Tools

| Tool                | Purpose                               |
| ------------------- | ------------------------------------- |
| `search_notes`      | Full-text search across vault         |
| `get_note`          | Read a specific note by path          |
| `get_vault_context` | Show active vault path + recent notes |
| `open_note`         | Open a note in Tolaria UI             |
| `refresh_vault`     | Force Tolaria to rescan for new files |
| `highlight_editor`  | Highlight a UI element in Tolaria     |

`open_note` and `refresh_vault` only work for the **currently active vault**. For other vaults, Claude writes files directly — Tolaria detects them via filesystem watch.

***

## How Claude Uses the Vault

- Searches project notes at task start for relevant context
- Offers to save research/findings after completing a task
- Always asks before writing — never saves silently
- Follows note conventions defined in `tolaria.md`
