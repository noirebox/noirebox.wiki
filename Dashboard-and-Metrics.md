# Dashboard and Metrics

## Dashboard — "Flight Deck"

`GET /dashboard` serves a single embedded read-only HTML page (`DASHBOARD_HTML`, no external assets). Three views:

| View | Metaphor | Shows |
|---|---|---|
| **DECK** | the chain as a column | each event as a block: `prev_hash → event_hash → signature` |
| **VAULT** | sealed envelopes | sealed payloads, signatures as wax seals |
| **TAPE** | the journal as a tape | the chronological feed |

It reads the same journal (`NOIREBOX_DB`) and shows an auth badge when `NOIREBOX_CLIENTS` is set. Read-only by construction — the dashboard never writes.

## Heatmap

`GET /api/v1/activity` returns sealed event counts per UTC day — rendered as a journal-activity heatmap (contribution-graph style) in the dashboard and the VSCode extension sidebar.

## Prometheus metrics

`GET /metrics` exposes text-format 0.0.4 metrics with **zero dependencies**:

- `noirebox_head_intact` — recomputes only the **last** event's hash/signature (liveness of custody, deliberately *not* a full chain verify: doing that per scrape would misrepresent what the gauge means). Carries the last event + signature.
- Auth: metadata-route rules apply (`NOIREBOX_METADATA_AUTH=1` locks it).

## LLM call record

Every scan through the API can seal the `llm_call`/`llm_output` pair and incidents; `judged_by` + `spec_hash` tie an LLM's verdict to the sealed spec it claims to enforce (see [Receipts and Reconciliation](Receipts-and-Reconciliation)).

## Operations quick view

```bash
noirebox verify                  # full chain, exit code for cron
curl -s :8768/api/v1/verify     # same, from anywhere (always open)
noirebox fleet-status ... --json # fleet coverage alarm (exit 0/1)
noirebox replay <meeting_id>     # decision timeline from sealed proof
```
