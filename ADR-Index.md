# ADR Index

Architecture Decision Records live in [`docs/ADRs.md`](https://github.com/noirebox/noirebox/blob/main/docs/ADRs.md). Many were amended in public, rung by rung, from community audit threads — the record keeps the argument, not just the conclusion.

| # | Title | Status | Decision in one line |
|---|---|---|---|
| 001 | Guardrail: regex, then micro-ML, LLM judge last | decided (stages 0–1 in prod) | cheapest-to-dearest layers; the judge only sees ambiguity |
| 002 | Rejecting Meta's Llama Prompt Guard 2 | evaluated & rejected | measured: English-only, binary output vs 4 families, gated licence, torch vs sklearn |
| 003 | Third-party detectors: documented path, not bundled | decided | ~40-line adapter, isolated deps, actionable 503, skip-if-absent tests |
| 004 | Optional OAuth2 JWT + rate limiting | implemented 0.2.0 | `NOIREBOX_CLIENTS`; verification can never be locked; metadata open by default |
| 005 | PDF attestation for humans, JSON for machines | implemented 0.2.0 | ~3.6 KB A4 with verification instructions printed on it |
| 006 | RFC 3161 anchoring closes "insider with the key" | implemented 0.3.0 | only the hash leaves; token+cert sealed as an `anchor` event |
| 007 | Self-hosted TSA: root + leaf chain | implemented 0.3.0 | `make tsa` on :3318, TOFU model, honestly labelled demo-grade |
| 008 | Multi-TSA with pinned roots | implemented 0.3.x (+ egress refinement) | `NOIREBOX_TSA_PROFILES`; verifier pins roots, append-only policy; qualified+public rotation |
| 009 | OpenTimestamps witness | implemented 0.5.x | `kind: "ots"`; ~30 µs stamp; Bitcoin confirmation; no CA for 30 years |
| 010 | AI-Act events + audit-pack | implemented 0.5.x | `ai_use`/`ai_verification`/`ai_incident`, digest-only inputs; Annexe IV §2(f) generated |
| 011 | Content provenance events | accepted | `content_provenance` + `ingestion_decision`; proves declared origin, detects nothing silently |
| 012 | Model-trajectory sealing | implemented 0.7.x | digest chain `d_i = sha256(d_{i-1} + record_digest_i)`, `truncated_tail`, `verify_trajectory` |
| 013 | Transcript-agnostic sealing + per-project journals | implemented 0.7.x | formats by shape; discovery; best-effort hooks; analyzers never create journals |
| 014 | JWT secret derived from private material | implemented 0.7.x | the `sha256(public_hex)` fallback was forgeable from exports — replaced; found by review |
| 015 | The tier-2 judge: local LLM, house taxonomy | implemented 0.8.x (+amended) | JSON-pinned prompt, temp 0, 503 on unparsable; llama-guard3:1b rejected (3/4 attacks judged safe) |
| 016 | Tiered scan: the judge pays only for doubt | implemented 0.8.x | doubt band `[0.20, 0.50)`; regex > ML on the same line; `judge_skipped` counted |
| 017 | Fleet hub v0: one seal over N journals | implemented 0.8.x | Merkle over heads, one TSA token on the root, `fleet_anchor` in the hub |
| 018 | The key can live off-disk | implemented 0.9.x | `NOIREBOX_KEY_PEM` wins; mismatch = boot failure; no silent rekey |
| 019 | Receipt schema v0.2 | accepted (+ many amendments → v0.2.8) | artifact/check/evaluator binding, `state_binding`, two-key pairing, normalized witness, `judged_by` + `spec_hash`, `unverified_label`, `verdict_predates_terminal`, sealed specs & canary |
| 020 | The denominator: attempt-first, outcomes ≤ attempts | accepted (+ amendments → v0.2.8) | `unlogged_attempt`; bilateral `receipt_gap`; **keyholder** (0.15.0) + **HSM** (0.16.0); `registry-disclosure/0.2` + `NOIREBOX_HSM_PIN` (v0.2.8) |
| 021 | Flow independence is a testable invariant | accepted (+ v0.2.6/0.2.7) | zero shared store/key/clock/network/process; sealed writer registry (`writer/0.1`); pinned registrar out-of-band |
| 022 | Custody vs anchoring: disclose the evidence grade | accepted (+ #47, #51) | trust-boundary mapping; 3 grades (adverse counterparty / disinterested custodian / anchored self); anchor cadence + pre-action anchoring |
| 023 | Seal the belief, not only the action | accepted (+ #39) | `decision_belief` sealed **before** the action; `belief_grade: "self-report"`; witness ≠ author refused twice |
| 024 | Cross-chain reconciliation | accepted (+ #41) | `consumption_edge` in both journals; partial order; invariants derived from anchors; `supersede`; CLI `crosschain` |
| 025 | Toolset baseline: tool descriptions are instructions | accepted | hash the listTools at registration, `reviewed_by` (a name, not a role), `toolset_changed` diff at session start |
