---
type: Note
status: Active
---
# Claude Security Hooks — Block .env & Gitignored Files

Prevent Claude from reading, writing, or editing sensitive files across all projects via a global `PreToolUse` hook.

## What It Blocks

- `.env`, `.env.local`, `.env.production`, `.env.*`, `*.env`
- Any file matched by the project's `.gitignore` (checked via `git check-ignore`)

Tools covered: `Read`, `Write`, `Edit` — Bash is not covered.

## Setup

Add to `~/.claude/settings.json`:

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Read|Write|Edit",
        "hooks": [
          {
            "type": "command",
            "command": "fp=$(jq -r '.tool_input.file_path // empty'); [ -z \"$fp\" ] && exit 0; [[ \"$fp\" == */.claude/* || \"$fp\" == */.claude ]] && exit 0; bn=$(basename \"$fp\"); if [[ \"$bn\" == \".env\" || \"$bn\" == .env.* || \"$bn\" == *.env ]]; then printf '{\"hookSpecificOutput\":{\"hookEventName\":\"PreToolUse\",\"permissionDecision\":\"deny\",\"permissionDecisionReason\":\"Blocked: .env file may contain secrets\"}}'; exit 0; fi; git check-ignore -q \"$fp\" 2>/dev/null && printf '{\"hookSpecificOutput\":{\"hookEventName\":\"PreToolUse\",\"permissionDecision\":\"deny\",\"permissionDecisionReason\":\"Blocked: file is listed in .gitignore\"}}' || true",
            "statusMessage": "Checking file against security rules..."
          }
        ]
      }
    ]
  }
}
```

This is a **global** hook — applies to every project automatically.

## How It Works

The hook receives tool input as JSON on stdin. It runs three checks in sequence:

1. `.claude/` **exception** — if the path is inside a `.claude/` directory, skip all checks and allow. See below.
2. `.env` **pattern** — if filename matches `.env`, `.env.*`, or `*.env`, deny immediately.
3. **gitignore check** — run `git check-ignore -q` on the file path. If git considers it ignored, deny.

If no check triggers, the hook exits silently and Claude proceeds normally.

## `.claude/` Exception

```bash
[[ "$fp" == */.claude/* || "$fp" == */.claude ]] && exit 0
```

Files inside `.claude/` (e.g. `settings.local.json`, `CLAUDE.md`) are gitignored as a personal-preference convention — not because they contain secrets. Without this exception, Claude would be blocked from reading its own config files.

**Is it safe?** Mostly yes. The exception bypasses both the gitignore and `.env` checks. If someone placed a `.env` file inside `.claude/`, it would be allowed through — but this never happens in practice. The tradeoff (simplicity vs. that edge case) is acceptable.

## Manual Test

```bash
# Create a reusable test script
cat > /tmp/claude-security-hook.sh << 'EOF'
fp=$(jq -r '.tool_input.file_path // empty')
[ -z "$fp" ] && exit 0
[[ "$fp" == */.claude/* || "$fp" == */.claude ]] && exit 0
bn=$(basename "$fp")
if [[ "$bn" == ".env" || "$bn" == .env.* || "$bn" == *.env ]]; then
  printf '{"hookSpecificOutput":{"hookEventName":"PreToolUse","permissionDecision":"deny","permissionDecisionReason":"Blocked: .env file may contain secrets"}}'
  exit 0
fi
git check-ignore -q "$fp" 2>/dev/null && \
  printf '{"hookSpecificOutput":{"hookEventName":"PreToolUse","permissionDecision":"deny","permissionDecisionReason":"Blocked: file is listed in .gitignore"}}' || true
EOF
chmod +x /tmp/claude-security-hook.sh

# .env → blocked
echo '{"tool_input":{"file_path":"/path/to/.env"}}' | /tmp/claude-security-hook.sh

# gitignored (node_modules) → blocked
echo '{"tool_input":{"file_path":"/path/to/node_modules/index.js"}}' | /tmp/claude-security-hook.sh

# .claude/ file → allowed (exception)
echo '{"tool_input":{"file_path":"/path/to/.claude/settings.local.json"}}' | /tmp/claude-security-hook.sh

# normal file → allowed (no output)
echo '{"tool_input":{"file_path":"/path/to/src/index.ts"}}' | /tmp/claude-security-hook.sh
```

## Troubleshooting

The hook command contains single-quoted JSON strings. If you ever need to edit it, **do not use the** `Edit` **tool directly on** `settings.json` — the nested quote escaping is fragile. Use Python instead:

```bash
python3 -c "
import json
with open('~/.claude/settings.json') as f:
    data = json.load(f)
# modify data['hooks']...
with open('~/.claude/settings.json', 'w') as f:
    json.dump(data, f, indent=2)
"
```

## Known Limitations

- `git check-ignore` only works inside a git repo. Outside git, only the `.env` pattern check applies.
- Bash tool (`cat .env`, `rm .env`) is not covered.
