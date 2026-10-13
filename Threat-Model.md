# Threat Model

Simplified STRIDE, with the rule that what is **not** covered is written down as plainly as what is. "A proof tool, not a talisman." Full document: `docs/THREAT-MODEL.md`.

## Assets

Journal integrity · Ed25519 private key · transcripts/payloads (GDPR) · third-party trust (a non-recyclable attestation).

## Catalogued threats

| # | Actor | Scenario | Coverage | Status |
|---|---|---|---|---|
| 1 | Malicious participant | transcript injection ("ignore previous instructions…") | regex + ML guardrail, incident sealed | ✅ measured (tests + `make demo-llm`) |
| 2 | Insider / rushed dev | rewrite one payload | recomputed hash ≠ stored | ✅ demonstrated (`demo_tamper.py`) |
| 3 | Methodical insider | delete/reorder events | `seq` + `prev_hash` links | ✅ tested |
| 4 | Insider **with the key** | full chain regeneration | RFC 3161 anchoring (ADR 006, closed 0.3.0); depth: [keyholder](Key-Custody) 0.15.0, PKCS#11 0.16.0 | ✅ tested (`test_insider_regeneration_is_caught_by_anchor`) |
| 5 | Network attacker | API abuse, flood, DB exfiltration | OAuth2 JWT + 60 req/min (ADR 004, closed 0.2.0); TLS at the reverse proxy | ✅ tested |
| 6 | Model attacker | paraphrase around the guardrail | probabilistic — false negatives are non-zero | ⚠️ inherent; tiering reduces cost of doubt |
| 7 | Dishonest service operator | edits ordinary app logs | exactly the use case | ✅ the project's principle |
| 8 | External auditor | verify without trusting | export + offline verifier, zero network | ✅ tested |
| 9 | Lying source (write-time misreport) | seal "approved by policy X" when the check silently no-op'd | **outside the chain's guarantees** — tamper-evidence ≠ accuracy-at-source; a sealed lie verifies clean forever | ⚠️ partial mitigation: source separation + `noirebox reconcile` (an outcome without a sealed decision surfaces as `orphan_outcome`) |

## Environment assumptions

- Reasonably controlled server (`chmod 600` on key and journal dir).
- Self-hosted TSA = **same trust boundary** as the operator (cert travels with the anchor, TOFU, pinning possible).
- `verifier.py` obtained from a trusted source (the repo/wheel).

## Out of scope in v0 (admitted gaps)

- Availability / DoS.
- Payload encryption at rest.
- Multi-tenant / sharding / HA (append is lock-serialized, single process).
- Full host compromise (OS trojan) — custody rungs [reduce the surface](Key-Custody); pinned hardware HSM remains [open](Roadmap).
- **Accuracy-at-source** — the journal proves *what was recorded, when, in what order*; never that a recorded claim was true. That line is the reason the [reconciliation](Receipts-and-Reconciliation) layer, sealed specs and negative controls exist.
