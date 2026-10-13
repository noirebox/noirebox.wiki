# Fleet Anchoring

One TSA token covers **N journals** (ADR 017). Pay per fleet, not per journal.

## How it works

1. Collect the chain heads of N member journals.
2. Build a Merkle tree over them (`merkle.py`, leaves sorted canonically — collection order doesn't matter, CT-style).
3. Request **one** RFC 3161 token over the root.
4. Seal a `fleet_anchor` event in the **hub's** journal (the hub is itself a NoireBox journal).
5. Each member keeps its inclusion proof (`~log2(N)` steps, `verify_inclusion` is 100 % local).

```bash
noirebox fleet-anchor ./agent-a/.noirebox/journal.db ./agent-b/.noirebox/journal.db --db hub.db
noirebox fleet-verify ./agent-a/.noirebox/journal.db --db hub.db    # exit 0 covered / 1 not
noirebox fleet-status ./agent-a/... ./agent-b/... --db hub.db --json # cron/CI alarm primitive
noirebox fleet-watch  ./agent-a/... ./agent-b/... --db hub.db --interval 300 --reanchor --webhook URL
```

## Semantics

- `fleet-verify` recomputes the inclusion proof **locally** — covered / not covered, no hub call needed to check.
- `fleet-status` exits 0 (all covered) or 1 (alarm) — built for cron and CI.
- `fleet-watch` (ADR 022) is the in-service console: periodic checks, drift alarm, optional re-anchor, optional webhook.
- Empty member journals are skipped **loudly**. `--allow-local` seals with `witness: "local"` instead of failing when no TSA is configured — the seal is honest about having no external witness.
- Inclusion proofs print per member at anchor time.

## Why it matters

Anchoring every journal at every cadence multiplies TSA calls and tokens. The fleet seal anchors **one root**; every member's head is provably inside it. Combined with per-journal `anchor` events you get two independent time-grids (fleet cadence + local cadence).

Ops example (cron) is in the repo `Makefile` (`fleet-anchor` target with `HUB`/`JOURNALS` variables).
