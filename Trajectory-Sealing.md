# Trajectory Sealing

What the model actually saw and produced — sealed as **digests only** (ADR 012/013). Raw transcripts never enter the journal; minimisation is structural, not a policy.

## The digest chain (`digests.py`)

One construction for every format:

```
d₀ = GENESIS
dᵢ = sha256(dᵢ₋₁ + sha256(canonical(recordᵢ)))
```

An **ordered** chain — not a Merkle root — because the order *is* the semantics (what came before what). Each record is committed by digest; the chain lives in a `model_trajectory` event payload with `source: {tool, version}`, `truncated_tail`, and format metadata.

## Formats, recognised by shape (`transcripts.py`)

| Format | Shape |
|---|---|
| `model-io` | per-request model input/output records (rollout JSONL) |
| `session-transcript` | session logs |
| `generic-jsonl` | any other JSONL |
| `auto` | sniffed from the records themselves |

A trailing unparsable line ⇒ `truncated_tail: true` (sealed honestly, the next scan seals the completed file); a mid-file unparsable line ⇒ rejected.

## CLI

```bash
noirebox seal-trajectory session.jsonl --format auto
noirebox seal-trajectory --rollout ~/.zcode/cli/rollout --interval 10   # loop mode, throttle 10 min
```

The rollout loop seals every new/modified `model-io-*.jsonl`; state is cached **next to the resolved journal** (path-derived, anti `..`/symlink); idempotent and throttled. The chain is re-verified after sealing (exit 1 on invalid).

## Hooks feed the same pipeline

`noirebox hook session-end` → reads `transcript_path` → seals the same `model_trajectory` payload (see [Hooks and Integrations](Hooks-and-Integrations)). `noirebox hook tool-use` seals per-call `agent_tool_use` events (preview ≤ 800 chars).

## Verification

```python
from noirebox.transcripts import verify_transcript
verify_transcript(payload, path)   # None = intact, else the reason
```

The verifier replays the digest chain from the file; a rewritten record or a reordered line accuses itself. Combined with [replay](CLI-Reference) (BELIEF → ATTEMPT → INCIDENT → …, in chain-imposed order) you get the full decision timeline of a run.

## Why digests

- GDPR: the journal can be exported, anchored and pinned without carrying personal data.
- Integrity: any byte change in any record breaks the chain.
- Decentralisation of trust: the *file* stays where it is; the journal proves which file, when, in what order.
