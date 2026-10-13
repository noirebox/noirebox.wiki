# Hooks and Integrations

The integration contract (ADR 013): **JSON on stdin, one sealed event, always exit 0.** A recorder must never block the agent.

## Generic hook CLI

```bash
echo '{"tool_name":"Bash","tool_input":{"command":"ls"},"session_id":"s1"}' | noirebox hook tool-use
echo '{"transcript_path":"/path/to/session.jsonl"}' | noirebox hook session-end
```

| Hook | Reads | Seals |
|---|---|---|
| `tool-use` | `tool_name`, `tool_input`, `session_id?`, `cwd?` | `agent_tool_use` — input preview truncated to **800 chars** (minimisation) |
| `session-end` | `transcript_path` (required — without it nothing is sealed), `cwd` | `model_trajectory` — digest chain of the transcript, format sniffed by shape |

Payloads that don't parse are reported on stderr and **not** sealed. `NOIREBOX_HOOK_DISABLE=1` pauses everything (past seals remain; there is no unseal, by design).

## Claude Code plugin (`plugins/claude/noirebox/`)

- `hooks/hooks.json`: `PostToolUse` matching `Write|Edit|Bash` → `noirebox hook tool-use`; `SessionEnd` → `noirebox hook session-end`.
- MCP server: `noirebox-mcp` (see [MCP Server](MCP-Server)).
- Slash commands: `/noirebox-seal` (`decision`/`content_provenance`/`note`), `/noirebox-verify`, `/noirebox-attest`.
- Skill: `noirebox-journal` (`skills/noirebox-journal/SKILL.md`).

## VSCode extension (`plugins/vscode/noirebox/`, published on the VS Marketplace)

Commands: `noirebox.verify`, `noirebox.sealNote`, `noirebox.auditPack`, `noirebox.locate`; setting `noirebox.db`. The extension shells out to the installed CLI (`execFile`) — no daemon, no new surface to trust. Also ships an MCP server config for Copilot agent mode.

## Any agent with JSONL logs

```bash
noirebox seal-trajectory --rollout <dir-of-*.jsonl> --interval 10
# or a single file
noirebox seal-trajectory session.jsonl --format auto
```

Formats are recognised by **shape**, not name: `model-io`, `session-transcript`, `generic-jsonl`. Digests only — the raw transcript never enters the journal. See [Trajectory Sealing](Trajectory-Sealing).

## Agents with nothing (MCP-only)

No hooks, no per-call logs → no automatic flight recording. That's a stated honesty rule: NoireBox then acts as **custody on demand** (seal/verify/attest via MCP tools) and never claims automatic coverage.

## Integration matrix (docs/ROADMAP-PLUGINS.md)

| App | Auto-sealing | Surface | Status |
|---|---|---|---|
| Claude Code | ✅ hooks + session transcripts | plugin + MCP | shipped |
| Hook-native agents | ✅ `noirebox hook` + `seal-trajectory --rollout` | plugin | shipped |
| MCP agents (Cursor, Windsurf, Gemini CLI, Cline, Continue…) | ➖ custody on demand | MCP config snippet | docs |
| VSCode + Copilot (agent mode) | ✅ Marketplace extension | MCP + VSIX | shipped (0.10.x) |
| Any other JSONL log | ✅ `seal-trajectory --format auto` | one CLI call | shipped |
