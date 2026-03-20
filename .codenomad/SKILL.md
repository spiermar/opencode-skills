---
name: opencode-session-monitor
description: Use when monitoring OpenCode sessions, checking session status, or finding sessions that need user input
---

# OpenCode Session Monitor

## Overview

Monitor OpenCode sessions via CLI. List active sessions and detect sessions waiting for user input.

## Requirements

- `opencode` CLI installed
- `jq` (optional, for JSON parsing)

## Quick Reference

| Action | Command |
|--------|---------|
| List sessions | `opencode session list --format json` |
| Export session | `opencode export <session-id>` |
| Limit results | `opencode session list --format json -n 10` |

## Usage Examples

**List all sessions:**
```bash
opencode session list --format json
```

**List last 10 sessions:**
```bash
opencode session list --format json -n 10
```

**Check specific session for input:**
```bash
opencode export ses_abc123 | jq '.messages[-1].parts[] | select(.type=="text") | .text'
```

**Remote session listing:**
```bash
ssh user@server "opencode session list --format json"
```

## Listing Sessions

Execute via bash:

```bash
opencode session list --format json [-n MAX_COUNT]
```

Output fields:
- `id`: Session ID
- `title`: Session title
- `directory`: Project path
- `created`: Creation timestamp (ms)
- `updated`: Last update timestamp (ms)

## Finding Sessions Needing Input

1. List recent sessions
2. Export each session
3. Parse last assistant message for input indicators

**Input detection patterns:**
- Text ending with `?` followed by options
- Phrases: "Would you like", "Do you want", "Should I", "Would you prefer"
- Tool confirmations: "proceed?", "continue?"
- Choice prompts: `[y/n]`, `[Y/n]`, `(y/n)`

## Remote Sessions

For remote hosts, wrap commands with SSH:

```bash
ssh user@host "opencode session list --format json"
```

Set via environment:
- `OPENCODE_REMOTE_HOST`: user@host for SSH
- `OPENCODE_REMOTE_PORT`: SSH port (default 22)

When set, all commands execute via SSH.

## Output Format

### List Sessions
```
Session: ses_abc123
Title: Feature implementation
Project: /path/to/project
Messages: N/A
Last activity: 5 minutes ago
---
```

### Sessions Needing Input
```
Session: ses_abc123
Project: /path/to/project
Needs input: "Would you like me to proceed with the refactor?"
---
```

## Error Handling

- **CLI not found:** Inform user to install opencode
- **No sessions:** Return empty list
- **Export fails:** Skip session, continue
- **Remote fails:** Show SSH error

## Common Mistakes

- Running without opencode installed
- Expecting real-time updates (polling required)
- Not handling JSON parse errors
