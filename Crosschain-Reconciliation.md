# Crosschain Reconciliation

When agent A consumes agent B's work, the proof should live in **both** journals (ADR 024, issue #41). Crosschain is the reconciliation of consumption edges across journals.

## The edges

- `consumption_edge` — sealed in the **consumer's** journal: `edge_id`, `producer`, `consumed_head`, `consumed_seq?`.
- `produced_edge` — the matching half, sealed in the **producer's** journal. A missing half = `unrecorded_edge`.
- `supersede` — proof of staleness (`superseded_head`, `reason`).

Order is **partial** (a DAG of edges), not a global timeline — the design rejected a self-declared `epoch` field in favour of invariants **derived from anchors**.

## Findings

| Finding | Meaning |
|---|---|
| `unrecorded_edge` | an edge half exists without its counterpart |
| `stale_consumed_head` | consumed head is behind the producer's current head (staleness, possibly legitimate — sealed `supersede` is the alibi) |
| `temporal_inversion` | timestamps contradict the edge order |

## CLI

```bash
noirebox crosschain --journal producer=/path/a.db --journal consumer=/path/b.db \
                    --journal-report --fail-on-findings
```

The report is sealed as a `crosschain_reconciliation` event in the caller's journal — **always**, clean pass included (a clean pass is evidence; silence is not).

## API sketch

```python
from noirebox.crosschain import seal_consumption_edge, seal_produced_edge, seal_supersede, reconcile_crosschain
seal_produced_edge(store, key, edge_id="e1", consumer="agent-b")
seal_consumption_edge(store_b, key_b, edge_id="e1", producer="agent-a", consumed_head="…", consumed_seq=42)
findings = reconcile_crosschain({"a": events_a, "b": events_b})
```

## Positioning

Together with [fleet anchoring](Fleet-Anchoring) (one time-grid over N journals) and `independence` (no shared store/key/clock/network/process between audit flows), crosschain is how a **multi-agent system** stays auditable without collapsing every journal into one — fan-in of findings flows along the edge graph.
