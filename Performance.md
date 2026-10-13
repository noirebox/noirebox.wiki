# Performance

Measured on a MacBook M-series, local venv (2026-10-04), reproducible via `make bench` (`demo/bench.py`). "Compare orders of magnitude, not decimals."

| Operation | Measured |
|---|---|
| Regex scan (7 lines) | **0.21 ms** |
| ML scan (7 lines, TF-IDF + logistic regression) | **10.3 ms** (~1.5 ms/line) |
| Sealed append (SHA-256 + Ed25519 + SQLite commit) | **0.17 ms** |
| Full verification (100 events) | **44 ms** |

## Scaling notes

- The append cost is dominated by one SQLite commit — the hash + signature are microseconds. The journal is single-writer-lock (append serialization), by design in v0 (see [Threat Model](Threat-Model) gaps: no sharding/HA).
- Full verify is linear in event count; ~0.44 ms/event means a 100k-event journal fully re-verifies in under a minute — and you rarely need to: [fleet](Fleet-Anchoring) and per-head [attestations](Concepts) pin the past, so routine checks touch the tail.
- Fleet inclusion proofs are `~log2(N)` steps, verified 100 % locally.
- OpenTimestamps stamping adds ~30 µs of hashing at write time; Bitcoin confirmation lands ~10 min later without blocking anything.

## Benchmarks of models (not infra)

`make bench` measures the guardrail engines side by side — regex is ~50× cheaper than ML; the tiered dispatcher ([Guardrail](Guardrail)) sends only the doubt band to the LLM judge, so cost tracks uncertainty, not volume.
