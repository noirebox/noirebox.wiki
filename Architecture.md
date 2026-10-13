# Architecture

```
 agent / CLI / hooks / MCP
          │  (events, digests only)
          ▼
 ┌──────────────────────────────┐      ┌────────────────────┐
 │ FastAPI (noirebox.main)      │      │ noirebox CLI       │
 │  /events /scan /export ...   │      │ seal/verify/replay │
 └──────────┬───────────────────┘      └─────────┬──────────┘
            ▼                                    ▼
      ┌──────────────┐   SHA-256 chain + Ed25519   ┌──────────────┐
      │ store.py     │◄────────────────────────────│ chain.py     │
      │ SQLite WAL   │        canonical JSON       │ KeyPair      │
      └──────┬───────┘                             └──────────────┘
             │ anchors (head hash only)
             ▼
      TSA(s) RFC 3161 / OpenTimestamps ──► anchor event sealed back
             │
             ▼
   export.json ──► verifier/verifier.py (offline, openssl, exit 0/1)
```

## Two guarantees (SPECS §1)

1. **Provable traceability** — a tamper-evident journal, exportable and verifiable by a third party **without server access**.
2. **Filtering of hostile input** — transcripts scanned by three interchangeable engines (regex, ML, LLM judge), incidents sealed as events.

## Module map

| Module | Role |
|---|---|
| `chain.py` | canonical JSON, event hash, Ed25519 `KeyPair`, `verify_chain`, `verify_chain_multi` |
| `store.py` | append-only SQLite (`EventStore.append/all/since/page/activity`), WAL mode |
| `receipt.py` | sealed receipts (ADR 019): `build_receipt`, `check_id`, `ensure_witness_distinct` |
| `witness.py` | normalized witness (exit code, byte counts, file-tree hashes, image digest) |
| `anchors.py` | RFC 3161 / OTS clients, pinned HTTPS (anti DNS-rebinding), `anchor_now` |
| `merkle.py` | CT-style Merkle tree + inclusion proofs (fleet base) |
| `fleet.py` | one seal over N journals (hub, status, watch) |
| `crosschain.py` | consumption edges between journals (ADR 024) |
| `reconcile.py` | domain invariants, negative controls, sealed specs & writer registry |
| `independence.py` | shared-dependency test between audit flows (ADR 021) |
| `hsm.py` / `keyholder.py` | PKCS#11 signer / unix-socket key daemon (ADR 020) |
| `guardrail.py` / `ml_guardrail.py` / `llm_judge.py` / `tiering.py` | the three engines + tiered dispatch |
| `transcripts.py` / `trajseal.py` / `digests.py` | format-agnostic JSONL sealing (ADR 012/013) |
| `aiact.py` | AI Act vocabulary builders + `audit_pack` (ADR 010) |
| `c2pa.py` | C2PA/Content Credentials-shaped claims from journal facts (ADR 011) |
| `toolset.py` | MCP toolset baseline sealing (ADR 025) |
| `siem.py` | CEF and OTLP formatters |
| `replay.py` | decision timeline reconstruction |
| `dashboard.py` | embedded read-only HTML dashboard |
| `metrics.py` | Prometheus text endpoint |
| `auth.py` | optional OAuth2 client-credentials + rate limiter (ADR 004) |
| `attestation.py` / `pdf_export.py` | signed head attestation, PDF rendering |
| `locate.py` | journal discovery (`NOIREBOX_DB` > ancestor `.noirebox/` > repo layout) |
| `client.py` | thin HTTP client (`NoireBoxClient`) |
| `schemas.py` | Pydantic request models |

Full per-module reference with exported symbols: `docs/SPECS.md` in the repo.

## Processes and independence

The journal is written by **independent processes** (server, one hook process per tool call, MCP server, CLI) — that's why signatures and serialisation are byte-exact and why `verify_chain_multi` accepts multiple writers. [Flow independence](Receipts-and-Reconciliation) is a tested invariant: audit flows must share no store, key, clock, network endpoint or process (ADR 021).

## Failure posture

- Verification functions return the reason of failure (never an exception for a business case).
- Hooks are best-effort: **always exit 0**, never block the agent; unparseable payloads are reported, not sealed.
- The LLM judge returns 503 on unparsable output — it never fabricates an incident.
- No silent rekey: key mismatch at boot = `RuntimeError` (the key *is* the identity).
