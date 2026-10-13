# Receipts and Reconciliation

The journal proves **integrity**; `reconcile.py` carries the **domain semantics**: does the record make sense? Are obligations met? Who sealed what? (ADR 019, schema lineage v0.2.1 → v0.2.8.)

## The receipt

A verdict that binds together what was judged, who judged it, and the state it judged:

- `artifact_sha256` — the artefact
- `check_id` — the check itself (`predicate`, `inputs`, `version`, `spec_hash`)
- `evaluator_sha256` — the evaluating code
- `run_id`, `base_commit`
- `state_binding` — the state judged at seal time (anti-TOCTOU: expired state ⇒ `receipt_expired_by_state_change`)
- `judged_by` — **required, no default** (a missing `judged_by` is the structural twin of JWT `alg: none`); `"llm"` additionally **requires** `spec_hash`, else the seal refuses
- `witness` — normalized: exit code, byte counts of stdout/stderr, file-tree SHA-256 before/after, container image digest. No wall-clock, no volatile text; a witness carrying either is **refused at seal**
- `requirement_ref` — resolvable obligation (dangling ⇒ `dangling_requirement_ref`)
- `pairing` — `"two-key"` (reconciliation *proved* two distinct keys) vs `"single-key"`
- witness ≠ author is enforced twice: `build_receipt` refuses it, the server refuses it (`ensure_witness_distinct`, issue #39)

## Negative controls & findings

`noirebox reconcile --config invariants.json` runs invariants and **negative-control probes** over the journal and seals the report — **even when everything matches** (a clean pass is itself evidence). Finding statuses include `matched`, `late`, `pending`, `unconfirmed`; named non-silent states:

`unverified_label` · `independence_undecidable` · `label_llm_call_mismatch` · `registry_duplicate_undecidable` · `unlogged_attempt` · `receipt_gap` · `uncovered_write` · `toolset_changed` · `verdict_predates_terminal` · `calibration_fitted_in_sample` · `spec_not_canonical` · `judge_defined_before_spec_read` · `scope_check_not_run`

Rule: **undecidable is never clean**, and a skipped check is reported, never skipped silently.

## Sealed specs (SCAR-PROC-114)

`seal_spec(spec_id, text, canary, source_ref)` seals the judge's "bytecode" **with a planted canary**; `reconcile_spec(events, spec_id)` replays it. A judge output produced without the canary in context trips `spec_not_canonical` — the canary is the tripwire that catches hallucinated process. Same pattern catches read-before-define races (`judge_defined_before_spec_read`).

## The writer registry

- `seal_writer(public_hex, domain, declared_by)` → `writer/0.1`: who is allowed to write, declared **at registration**, sealed before any run (v0.2.6).
- `reconcile_receipts(..., registrar_public_hex=...)` (v0.2.7): the registrar's key is pinned **out-of-band** (the same pattern as pinned TSA roots) — never read from the artefact being audited. Only registrar-sealed entries assemble the registry; a key attested under two domains ⇒ `registry_duplicate_undecidable`, **never first-write-wins**.
- `registry_disclosure(...)` — `registry-disclosure/0.2` (v0.2.8): the disclosure line states the registrant, the evidence grade, and the custody mode (`signer_mode`, `uid_gate`: `"checked"` / `"unavailable(<platform>)"` / null). **The disclosure says what the signature rests on** — and it never touches `clean_pass`.

## Flow independence (ADR 021)

Audit flows must share **nothing** with the flow they audit: `independence.conflicts(a, b)` returns every shared store/key/clock/network endpoint/process — empty list = independent, usable in CI. Writers get keys per process; a name is not a role.

## The denominator (ADR 020)

Attempt-first: an attempt is sealed **before** the outcome; an outcome without attempt ⇒ `unlogged_attempt`. Bilateral denominator: `fetches_served` vs `receipts_held` ⇒ `receipt_gap` (issue #48). Expectation channels are graded `demonstrated`/`assumed`/`undeclared` (issue #43).

## Calibrations

`seal_calibration` seals **a-priori** bounds for a control; `record_observation` never rewrites history; an observation fitted in-sample ⇒ `calibration_fitted_in_sample` (refused).

## API sketch

```python
from noirebox import reconcile, seal_spec, seal_writer, reconcile_receipts, registry_disclosure
findings = reconcile(events, invariants, signers=signers)          # invariants
report  = journal_report(store, key, invariants, findings, ...)    # sealed report (always)
```

Replay any subject from sealed proof: `noirebox replay <meeting_id>`.
