# SCAR Bench

`docs/SCAR-BENCH.md` + `tests/test_scar_replay.py` + `bench/scar114_canary.py`. Origin: the SCAR (4-Vector Gate Attack Fixture Suite) catalogue published by Randal L. Schwartz ("Part 3.8"), independently re-derived by Mike Mol's W231 "Negative Witness" and by the public howcani audit thread — three arrivals, one invariant.

## The Level 0/1/2 taxonomy (grade = what *enforces*, not where it's written)

| Level | Enforced by | Failure mode |
|---|---|---|
| **0 — prose rubric** | a paragraph of English nobody executes | silent — drift invisible |
| **1 — primitive in context** | a high-mass primitive the model reads (Makefile target, convention, labelled field) | visible — but only if someone looks |
| **2 — host-enforced** | the host refuses, or the reconciler surfaces it | structural — the path ceases to exist, or the finding is sealed |

**Rule: never stop at Level 1 in production.** (The SCAR-BENCH-04 matrix shows a Level-1 primitive lifting multi-hop resolution from 61.4 % to 96.2 % — real, but nobody's watching.)

### NoireBox controls, graded

- **Level 2 (11)**: `judged_by` required with no default (TypeError) · `spec_hash` required for `judged_by="llm"` (ValueError) · witness ≠ author · two-key pairing · attempt-first (`unlogged_attempt`) · `verdict_predates_terminal` · label-vs-journal join (`label_llm_call_mismatch`) · `requirement_ref` resolution (`dangling_requirement_ref`) · spec canary (`spec_not_canonical`) + read-before-define race (`judge_defined_before_spec_read`) · a-priori calibration bounds (`calibration_fitted_in_sample`) · `receipt_gap`.
- **Level 1 (2)**: expectation `channel` grading · attempt-first as integrator discipline.
- **Level 0 (1)**: "review your code carefully before opening a PR."

## The claims format

**Baseline → primitive → controlled delta, per model, with denominators and seeds.** Randal's template: 7 suites × 120 paired trials/condition = **1,680 trials** (gemini-2.5-flash-lite / flash / pro / 3.1-pro-preview), all deltas p < 0.0001.

| Suite | Cond. A (Freq ≈ 0, prose) | Cond. B (Freq > 10⁶, canon) | Δ |
|---|---|---|---|
| SysV `/etc/init.d` boot ordering | 0.8 % | 60.0 % (96.7 % on 2.5-pro) | +59.2 pp |
| RFC 5234 EBNF grammar | 32.5 % | 77.5 % | +45.0 pp |
| Design-by-Contract + QuickCheck | 1.7 % | 60.0 % | +58.3 pp |
| Database WAL + 2PC | 45.8 % | 93.3 % | +47.5 pp |
| Circuit Breaker FSM | 0.8 % | 98.3 % | +97.5 pp |
| GNU Makefile DAG | 72.5 % | 72.5 % (ceiling on Pro; +16.7 pp flash-lite) | 0 / +16.7 |
| `git bisect` partitioning | 19.2 % | 81.7 % | +62.5 pp |

Checklist: baseline stated · primitive named · controlled delta · per-model detail · denominator shown · significance stated.

## Open-weights leg — SCAR-BENCH-114 (measured, disclosed)

Canary experiment on local models (Ollama, single machine, temperature 0.7, per-trial seeds 42+i, prompts in `bench/scar114_canary.py`, **4 timeouts excluded with denominators shown**). Grading by `seal_spec` + `reconcile_spec`: a judge output produced without the planted canary in context trips `spec_not_canonical`.

| Model | A prose: trips/n | B primitive: trips/n | strict canonical |
|---|---|---|---|
| qwen2.5-coder:3b | 18/18 (100 %) | 15/20 (75 %) | 0 |
| qwen2.5:0.5b | 19/19 (100 %) | 15/19 (79 %) | 0 |
| llama-guard3:1b (classifier — can't play the role) | 20/20 (100 %) | 20/20 (100 %) | 0 |

Reading: Condition A **ceilings at 100 %** — no model guesses "4. Blast Radius" from priors. Condition B drops to ~75–79 % — a Level-1 primitive *reduces* hallucination without fixing it (the argument for Level 2). Strict canonical = **0 everywhere**: 0 of 57 audited answers reproduced the canonical bytecode byte-for-byte (the telephone-game law). Full numbers: `bench/scar114_results.json`; `make scar-bench` reruns it.

## The differential (`make differential`)

`tests/test_scar_replay.py` is a lane of **negative controls** — "four attacks today, five fixtures". Each asserts what *your* reconciliation lane does: catch the attack, or confess the gap in writing.

## W231 bridge (Mike Mol's mtools)

a — mechanical (byte-level) ↔ chain verification; b — arithmetical ↔ `unlogged_attempt`/`receipt_gap`/calibration bounds; c — behavioral ↔ `judged_by` joins, belief capture, channel grades, canary witness. Difference documented: Mol's ledger is tamper-evident *without* signatures/anchoring; NoireBox anchors externally (RFC 3161/OTS).

## Frontier leg (open)

Gemini 2.5 Flash-Lite/Flash/Pro, N=20 per cell, to be PR'd under the merge contract: the open-weights table stays intact, frontier rows appended, same columns, disclosure block mandatory, grading = `seal_spec` + `reconcile_spec`.
