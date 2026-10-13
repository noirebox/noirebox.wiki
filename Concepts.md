# Concepts

## The journal

An **append-only SQLite** store of events. Nothing is updated or deleted; the schema has no UPDATE/DELETE path in the product. Each event:

| Field | Constraint |
|---|---|
| `seq` | int ≥ 1, no gaps, UNIQUE |
| `ts` | ISO 8601 UTC, millisecond precision |
| `type` | 1–64 chars: `llm_call`, `llm_output`, `incident`, `eval`, or any custom type |
| `payload` | arbitrary JSON (minimisation is the caller's responsibility in v0) |
| `prev_hash` | 64 hex = SHA-256 of event `seq-1` (64 zeros = genesis) |
| `event_hash` | 64 hex = SHA-256 of the canonical serialisation of `{seq, ts, type, payload, prev_hash}` |
| `signature` | 128 hex = Ed25519 over `bytes.fromhex(event_hash)` |

**Canonical serialisation** (same bytes on every machine): `json.dumps(obj, sort_keys=True, separators=(",", ":"), ensure_ascii=False).encode("utf-8")`.

**Key**: Ed25519, PEM PKCS#8 at `chmod 600`, created at DB init (`<db>.key`). Can be injected via `NOIREBOX_KEY_PEM` (ADR 018) or held by the [keyholder](Key-Custody).

## What the chain proves — and what it doesn't

Proven: **order** (`seq`, `prev_hash` links), **integrity** (hash recomputation), **authorship of the seal** (Ed25519), **existence by time T** (RFC 3161 anchors).

Not proven: that a payload sealed at write time was *true* ("accuracy-at-source" is out of scope, by design — a sealed lie verifies clean forever; that's what [reconciliation](Receipts-and-Reconciliation) and negative controls are for).

## Attestation

A signed statement over the current head: `head_seq`, `head_hash`, signature. Served as JSON (`GET /api/v1/attestation`), PDF (`/api/v1/attestation.pdf`, extra `[pdf]`), and embedded in every export. Pinning one attestation makes the whole past verifiable: the only open window is the un-anchored tail.

## Anchoring (RFC 3161)

`POST /api/v1/anchors` sends **only the head hash** to one or more Timestamp Authorities. The token(s) come back and are sealed as an `anchor` event. A regenerated chain (same key, forged history) no longer verifies: yesterday's token covers yesterday's hash, not the forged head. See [Anchoring and TSA](Anchoring-and-TSA).

## Custody vs anchoring — evidence grades

Two independent trust boundaries, both disclosed (ADR 022, issue #51):

- **Grade 1 — adverse counterparty**: the party being audited cannot produce the proof themselves (receipts judged under a witness distinct from the author).
- **Grade 2 — disinterested custodian**: a keyholder/HSM holds what the agent cannot (custody).
- **Grade 3 — anchored self**: RFC 3161/OTS timestamps — voluntarily disclosed unless a regime imposes it.

Rule: **disclosure is not violation** — a `clean_pass` means "no findings", never "no premises".

## Guardrail layers (ADR 001)

`regex` (free, bilingual) → micro-ML classifier (~250 KB per language, seed-42 reproducible dataset) → local LLM judge for the doubt band only (ADR 015/016). See [Guardrail](Guardrail).

## Events as a vocabulary, not just a log

Beyond free-typed events, NoireBox defines families: `anchor`, `fleet_anchor`, `model_trajectory`, `agent_tool_use`, `ai_use`/`ai_verification`/`ai_incident` (AI Act, ADR 010), `decision_belief` (ADR 023), `consumption_edge`/`produced_edge`/`supersede` (ADR 024), `policy_decision`/`provider_response`, `llm_attempt`/`llm_call`/`llm_output`, receipts and reconciliation reports. The [replay](CLI-Reference) command turns them back into a decision timeline, in the order the chain imposes.

## The three honesty rules

1. **undecidable is never clean** — `independence_undecidable`, `registry_duplicate_undecidable`, `unverified_label` are findings, not silence.
2. **a skipped check is reported** — `scope_check_not_run`.
3. **the denominator is sacred** — attempt-first, `outcomes ≤ attempts` (ADR 020); exclusions are disclosed with denominators shown (SCAR-BENCH).
