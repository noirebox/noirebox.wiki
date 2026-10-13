# MCP Server

`noirebox-mcp` (console script: `noirebox.mcp_server:main`) exposes the journal to any MCP-capable agent over **JSON-RPC, line-by-line on stdin/stdout**. Protocol: `initialize` (echoes the requested `protocolVersion`, default `2024-11-05`), `notifications/*` (no response), `tools/list`, `tools/call`.

## Tools

| Tool | Input | What it does |
|---|---|---|
| `noirebox_scan` | `text` (required), `meeting_id?` | Injection guardrail: detects injection patterns in a transcript/prompt and logs the incident into the tamper-evident chain (`incident` event, `source: "mcp"`). Returns `incident_event_seq`, `nb_incidents`, `incidents` |
| `noirebox_log_event` | `type` (required), `payload?` (object) | Append one sealed event. Returns `seq` + `event_hash` |
| `noirebox_verify` | `{}` | Full chain integrity check (order, links, signatures) via `verify_chain` |
| `noirebox_attestation` | `{}` | Signed attestation of the current journal state |

Errors: unknown tool/invalid args → `-32602`; unknown method → `-32601`; invalid JSON → `-32700`.

## Wiring

```json
{
  "mcpServers": {
    "noirebox": {
      "command": "noirebox-mcp",
      "env": { "NOIREBOX_DB": "/absolute/path/to/noirebox.db" }
    }
  }
}
```

Default journal when `NOIREBOX_DB` is unset: `data/noirebox.db` (key at `<path>.key`). Point it at the same journal as your hooks/CLI to share one chain — or a different one to keep flows [independent](Receipts-and-Reconciliation).

## Design notes

- The MCP server is a **separate process** with its own signature events — multi-writer journals are first-class (`verify_chain_multi`, ADR 021).
- Custody on demand: agents whose host offers no hooks or logs can still seal events, verify, and fetch attestations through these tools. NoireBox never claims automatic flight-recording where no hook exists (see [Roadmap](Roadmap) honesty rule).
- The [toolset baseline](CLI-Reference) (`noirebox toolset-pin`, ADR 025) exists because tool descriptions are instructions read by the model — seal them and diff at session start.

See the Claude Code plugin for a full wiring example: [Hooks and Integrations](Hooks-and-Integrations).
