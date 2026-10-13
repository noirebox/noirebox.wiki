# Verifier and Exports

The core promise: **a third party can verify without trusting you.** The verifier is a standalone script (`verifier/verifier.py`, shipped inside the wheel) that touches nothing but the export file and `openssl` — no server calls, no network, no Python deps beyond the stdlib.

## The audit loop

```bash
curl -s http://127.0.0.1:8768/api/v1/export > export.json
python verifier/verifier.py export.json
# [✓] INTACT → exit 0   /   [✗] TAMPERED (with the exact seq) → exit 1
```

## What the verifier recomputes (strict order, first failure wins — SPECS §3)

1. `seq` continuity (n = n−1 + 1)
2. `prev_hash` linkage
3. `event_hash` recomputation (canonical JSON)
4. Ed25519 signature against the exported public key
5. Attestation: `head_seq` = count, `head_hash` = last hash, signature valid
6. Every `anchor` event: head consistency + RFC 3161 token verified via `openssl ts -verify` against **pinned roots** (`anchors_checked` / `anchors_unverifiable` counted) — plus OTS tokens and `fleet_anchor` shims

Multi-writer journals are covered by the same path (`verify_chain_multi` server-side). The verifier warns loudly when **no witness token was cryptographically checked** — a chain without external anchoring is valid but time-unwitnessed.

## TSA root pinning

`verifier/tsa_roots/` ships with `digicert.pem` (DigiCert Trusted Root G4) and `freetsa.pem`. Policy: **append-only** (removing a root = editing the judge). `NOIREBOX_TSA_ROOTS_DIR` overrides the directory; embedded certs fall back to TOFU, reported as such. See [Anchoring and TSA](Anchoring-and-TSA).

## Export format (v1)

`GET /api/v1/export` (bearer; `noirebox audit-pack` does the same offline) returns: all events, the signed attestation, the public key. That single file is sufficient for full verification.

## audit-pack (ADR 010)

```bash
noirebox audit-pack ./audit
# audit/export.json
# audit/verifier_report.json
# audit/ANNEXE-IV-2f.md   ← generated from the journal, not hand-written
```

The AI Act Annexe IV §2(f) "logging characteristics" description is **generated from the real journal** (histogram, witnesses, public key, verification instructions) — regenerate and diff is the audit method. Vocabulary builders feed it: `use_event`, `verification_event` (requires a non-empty `human_verifier`), `incident_event` (validated severity, digest-only inputs). See [EU Compliance](EU-Compliance).

## SIEM export

```bash
noirebox export-siem --format cef > events.cef      # ArcSight CEF, escaped
noirebox export-siem --format otlp > logs.json      # POSTable to an OTel collector /v1/logs
noirebox export-siem --since 42                     # strictly newer than seq 42 (tail)
```

## Attestation formats

- JSON: `GET /api/v1/attestation` / `POST /api/v1/attestation/verify` (always open).
- PDF: `GET /api/v1/attestation.pdf?lang=en|fr` (extra `[pdf]`, 501 with a hint if missing) — A4, ~3.6 KB, verification instructions printed on the page for humans.

Note: the verifier consumes the **full export**, not the bare attestation JSON — the attestation pins the head, the export carries the chain.
