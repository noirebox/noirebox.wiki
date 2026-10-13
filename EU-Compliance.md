# EU Compliance (AI Act · GDPR · eIDAS)

NoireBox is engineered for the European accountability regime: **the tamper-evident journal that closes the AI Act art. 12 / GDPR art. 5(2) proof gap.** Full dossiers: `docs/COMPLIANCE-EU.md` and `docs/ART12-MAPPING.md` (position paper contributed to CEN-CENELEC JTC 21 standardisation requests **M/593** and **M/613**).

## The clock (AI Act as amended by Reg. (EU) 2026/1744, in force 27 July 2026)

| Date | What applies |
|---|---|
| 2 Feb 2025 | prohibited practices (art. 5) + AI literacy |
| 2 Aug 2025 | GPAI systemic-risk obligations (art. 55) — **live** |
| 2 Aug 2026 | art. 50 transparency — **live** |
| 2 Dec 2026 | 2 new prohibitions |
| **2 Dec 2027** | **high-risk Annexe III — art. 12 logging, art. 19/26(6) retention ≥ 6 months ("the big wave")** |
| 2 Aug 2028 | high-risk regulated products (Annexe I) |

Fines up to **€35 M / 7 %** (art. 99). CEN-CENELEC JTC 21 has published one harmonised standard (EN 18286:2026, QMS) — **no log-integrity standard exists yet**.

## The repeated gap in the law

Art. 12 requires automatic logging (12(1)), traceability (12(2)), minimum contents (12(3)(a–d)), retention ≥ 6 months (art. 19, 26(5–6)) — **no article makes falsification detectable**. GDPR art. 5(2) demands the controller *demonstrate* compliance; eIDAS art. 41 gives a qualified timestamp a legal presumption. That intersection is the product.

## Article → mechanism → auditor check

| AI Act requirement | NoireBox mechanism | Verification |
|---|---|---|
| 12(1) automatic logging, lifetime | the journal *is* the recorder (API, MCP, CLI, hooks); append-only SQLite | `GET /api/v1/verify` |
| 12(2) traceability | free-typed events sealed in enforced order: `decision_belief`, `llm_attempt`/`llm_call`/`llm_output`, `run_witness`, `incident` | `noirebox replay <id>` |
| 12(3)(a) use period | `model_trajectory` `first_started_at`/`last_completed_at`; `ai_use` builder | in sealed payload |
| 12(3)(b) reference database | `model` field on `llm_call`; `resolved_target` in the belief | `noirebox replay` |
| 12(3)(c) matched input | inputs sealed as **SHA-256 digests by construction** (ADR 010) | `verify_trajectory` |
| 12(3)(d) human verifier identity (art. 14(5)) | `ai_verification` builders **require** `human_verifier`; writer identity is cryptographic (per-process keys) | per-event signature |
| 19 / 26(6) retention ≥ 6 months | append-only SQLite (0600); the anchored attestation outlives retention windows | offline `verifier.py`, exit 0 |
| 55(1)(c) GPAI serious incidents (live) | `ai_incident` builders (validated severity, digest-only inputs); guardrail incidents | `noirebox audit-pack` |
| Annexe IV §2(f) logging characteristics | **generated, not written**: `audit-pack` produces `ANNEXE-IV-2f.md` from the journal | regenerate & diff |
| Log integrity (the norm still being defined) | SHA-256 chain + per-event Ed25519 + **external anchoring** (multi-TSA RFC 3161, OTS/Bitcoin, pinned roots) | `verifier.py` offline |

## The 5 asks to the standardisation committee

1. Integrity must be **externally testable** (export + independent verification + pinned TSA roots — not on-box attestation alone).
2. **Minimisation and logging are not in tension** — name the digest pattern explicitly.
3. Writer identity is **cryptographic or decorative** — role labels are costumes (ADR 021).
4. Completeness needs the **denominator** — attempt-first conventions and `outcomes ≤ attempts` (ADR 020).
5. **Disclose the evidence grade** — anchoring answers *when*, custody answers *what* (ADR 022).

## Honest scope

NoireBox does not "become an obligation" — law obligates behaviours, not products. The ambition is to be the de-facto instrument cited in DPIAs, Annexe IV documentation and audit packs. No certification claims; not a QTST; self-hosted TSA = demo profile. Every claim in the mapping is a command — see the *Reproduction* section of `docs/ART12-MAPPING.md`.

GDPR touches: minimisation by digest (anchoring sends only the head hash), art. 33–34 (the journal dates the "moment of knowing"), art. 22/35 support, CNIL-aligned tracing ("Tracer les opérations" practice sheet).
