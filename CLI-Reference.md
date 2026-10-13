# CLI Reference

Entry points: `noirebox` (`noirebox.cli:main`) and `noirebox-mcp` (`noirebox.mcp_server:main`). Global: `--version`.

## Commands

| Command | Key flags | What it does |
|---|---|---|
| `serve` | `--host` (127.0.0.1), `--port` (8768) | Run the HTTP API (uvicorn, `noirebox.main:app`) |
| `seal` | `type` + JSON `payload`, `--db` | Seal one free-typed event (digests/short facts, never raw content); non-object JSON → exit 1 |
| `verify` | `--db` | Recompute the chain in place → `[VALID]`/`[TAMPERED]`, exit 0/1 |
| `locate` | — | Print the resolved journal path (`locate.resolve_journal()`) |
| `reconcile` | `--config` (required, JSON invariants), `--db`, `--journal-report`, `--fail-on-findings` (exit 2) | Run invariants + negative-control probes over journal events; report sealed as a `reconciliation` event (ADR 019) |
| `crosschain` | `--journal NAME=PATH` (repeatable), `--db`, `--journal-report`, `--fail-on-findings` | Cross-chain reconciliation: consumption edges between journals (ADR 024); sealed `crosschain_reconciliation` |
| `toolset-pin` | `--server`, `--tools` (listTools JSON), `--reviewed-by`, `--check`, `--fail-on-drift` | Seal a MCP toolset baseline (ADR 025); `--check` diffs served toolset vs last sealed baseline |
| `audit-pack` | `outdir`, `--db` | Auditor pack (ADR 010): `export.json`, `verifier_report.json`, generated `ANNEXE-IV-2f.md` |
| `seal-trajectory` | `file` or `--rollout DIR`, `--interval` (min, 10), `--format {model-io,session-transcript,generic-jsonl,auto}`, `--db` | Seal a model trajectory as digests only (`model_trajectory`, ADR 012/013); verifies chain after sealing |
| `hook` | `tool-use` \| `session-end` | Read hook JSON on stdin, seal one event, **always exit 0** (best-effort) |
| `fleet-anchor` | `journals...`, `--db` (hub), `--allow-local` | One Merkle seal over N journals, TSA witness on the root (ADR 017) |
| `fleet-verify` | `journal`, `--db` (hub) | Is this journal covered by the latest fleet seal? exit 0 covered / 1 not |
| `fleet-status` | `members...`, `--db`, `--json` | Verify each member vs latest fleet seal — cron/CI friendly alarm primitive |
| `fleet-watch` | `members...`, `--db`, `--interval` (s, 300), `--reanchor`, `--webhook URL` | Long-running fleet console (ADR 022): periodic checks, drift alarm, optional re-seal |
| `replay` | `subject` (meeting_id/run_id), `--db` | Rebuild the decision timeline from sealed proof; refuses on an invalid chain |
| `export-siem` | `--format {cef,otlp}` (cef), `--since` (int seq), `--db` | Export events for a SIEM (ArcSight CEF or OpenTelemetry OTLP/JSON) |
| `keyholder` | `--key` PEM, `--socket`, `--allow-uid`, `--pkcs11-module/-token/-pin/-key-label`, `--ensure-key` | Key daemon: serves signatures over a unix socket, never the key. PKCS#11 mode: key lives in the token |
| `keyholder-status` | `--socket` | Describe a running keyholder: public key (to pin out-of-band) + peer check state |
| `wisdom` | *(hidden — absent from `--help`)* | Easter egg: the Level 0 → 1 → 2 frame (`make wisdom`) |

## Journal discovery (locate.py)

- `resolve_journal()`: `NOIREBOX_DB` → first ancestor with `.noirebox/` → `<cwd>/.noirebox/journal.db`.
- `ensure_journal_dir()`: same, creates the directory `0700` (used by `seal` and hooks).
- `resolve_existing_journal()`: same but **never creates silently** — used by every analysis command (`reconcile`, `crosschain`, `toolset-pin`, `audit-pack`, `seal-trajectory`, `fleet-*`, `replay`, `export-siem`).

## Hook contract (hookcli.py)

`noirebox hook tool-use` reads `{tool_name, tool_input, session_id?, cwd?}` → seals `agent_tool_use` (input preview truncated to 800 chars). `noirebox hook session-end` reads `{transcript_path, cwd}` → seals `model_trajectory` digests (format sniffed by shape). Result goes to stderr; **exit 0 always**; unparseable payloads are reported, not sealed. `NOIREBOX_HOOK_DISABLE=1` pauses sealing entirely.

## Exit codes

| Code | Meaning |
|---|---|
| 0 | success / valid / all fleet members covered |
| 1 | tampered chain, invalid report, uncovered member, sealing refused |
| 2 | findings present (`--fail-on-findings`), toolset drift (`--fail-on-drift`) |
