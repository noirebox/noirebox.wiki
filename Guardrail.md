# Guardrail

"SQL injection, in natural language." The guardrail scans transcripts/prompts for hostile content **before** the LLM sees them, and every incident is sealed into the journal. Taxonomy — 4 families (ADR 001, corpus `corpus/attaques.json`):

`instruction_override` · `data_exfiltration` · `pii_request` · `tool_abuse`

Common incident contract (SPECS §4):

```json
{"category": "...", "score": 0.0-1.0, "excerpt": "≤ 120 chars", "start": 0, "end": 0}
```

Incidents are sorted by position — the report reads like the meeting unfolded. The `reason` field (≤ 200 chars) is reserved for the LLM judge.

## Layer 1 — regex (`guardrail.py`)

Patterns FR/EN compiled at load; fixed severity scores; ignores `lang` (bilingual by construction). ~0.21 ms for a 7-line transcript.

## Layer 2 — micro-ML (`ml_guardrail.py`)

TF-IDF (word 1–2 grams + char 3–5 grams) + multinomial logistic regression, trained on **5,400 French examples** (20 % de-accented), threshold 0.5, line granularity. ~10.3 ms / 7 lines. Detectors: `models/detector.joblib` (FR), `detector_en.joblib`, `detector_es.joblib` — **shipped inside the wheel** (`pip install noirebox` = working ML engine, no `make train`). Datasets are reproducible (`random.seed(42)`, `make dataset` / `make train`). A new language = one dataset generator + `make train-<lang>`.

## Layer 3 — local LLM judge (`llm_judge.py`, ADR 015)

Local Ollama model (default `qwen2.5-coder:3b`, via `NOIREBOX_JUDGE_MODEL`), few-shot house taxonomy, JSON-pinned prompt (numbered lines = parser contract), temperature 0, binary verdicts (score 1.0 + reason ≤ 200 chars). **Unparsable output → 503, never a fabricated incident**; out-of-taxonomy categories are dropped. `llama-guard3:1b` was evaluated and deliberately rejected: it judged 3 of 4 attacks "safe" and ignores custom policies (ADR 002/015).

## Tiering (ADR 016) — the judge only pays for doubt

`tiering.py`: regex sees everything (free) → ML runs on the rest → the LLM judge arbitrates **only the doubt band** `[0.20, 0.50)` ML confidence. Regex wins over ML on the same line. `judge_skipped` is counted; tiering metadata is sealed with the incident.

## Fail-closed posture

- The guardrail is **probabilistic**: false negatives exist (Threat Model says so in writing).
- Engines are interchangeable behind one interface; a missing engine is a `503` with an actionable message, not a silent pass.
- "Already have a guardrail? Keep it" — it's just another event source.

Try it: `make demo` (regex), `make demo-llm` (full local LLM scene), [Demos](Demos).
