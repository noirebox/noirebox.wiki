# HTTP API

Base URL: `http://127.0.0.1:8768` (uvicorn via `noirebox serve`). Machine-readable contract: `docs/openapi.json` in the repo; Swagger UI at `/docs`.

## Endpoints

| Method | Path | Auth | Description |
|---|---|---|---|
| GET | `/health` | none | `{"status","service","version"}` |
| POST | `/api/v1/token` | — | Exchange `client_id`/`client_secret` for a 1 h JWT (401 if invalid) |
| POST | `/api/v1/events` | bearer | Append a sealed event (`{"type","payload"}`) → 201 + event |
| GET | `/api/v1/events` | bearer | Paged list (`limit` ≤ 1000, `offset`); `since_seq` switches to tail mode (strictly newer events, oldest-first — live cursor) |
| GET | `/api/v1/verify` | **always open** | On-demand chain verification (ADR 004: never lockable) |
| GET | `/api/v1/activity` | metadata | Sealed event counts per UTC day — heatmap source |
| GET | `/dashboard` | none | Read-only HTML dashboard |
| POST | `/api/v1/transcripts/scan` | bearer | Guardrail scan + incident sealed in one call → 201. `ScanIn`: `text`, `meeting_id`, `engine` (regex\|ml\|tiered\|llm), `lang` |
| GET | `/api/v1/attestation` | metadata | Signed attestation of the current state (digest only) |
| GET | `/api/v1/attestation.pdf` | metadata | PDF attestation (`?lang=en|fr`); **501** with hint if the `[pdf]` extra is missing |
| GET | `/api/v1/export` | bearer | Full audit export: events + attestation + public key (format v1) — the input of `verifier/verifier.py` |
| POST | `/api/v1/anchors` | bearer | Seal the head at one or more TSAs (RFC 3161) as an `anchor` event; **503** if none configured/reachable |
| GET | `/metrics` | metadata | Prometheus text 0.0.4 (no dependency) |
| POST | `/api/v1/attestation/verify` | **always open** | Verify a submitted attestation → `{"valid": bool}`; 422 if empty |

## Auth model (ADR 004)

- Activated **only** when `NOIREBOX_CLIENTS=id:secret,...` is set. Off by default (local-first).
- JWT HS256, 1 h TTL, constant-time secret comparison, 60 req/min/client sliding window → 429 + `Retry-After`.
- Metadata routes (`/activity`, `/attestation*`, `/metrics`) are open by default; `NOIREBOX_METADATA_AUTH=1` locks them.
- **Verification can never be locked** — a service that hides its own verdicts defeats its purpose.

## Errors

| Status | Meaning |
|---|---|
| 401 | Missing/invalid bearer (`WWW-Authenticate: Bearer`) |
| 422 | Pydantic validation |
| 429 | Rate limit exceeded |
| 501 | PDF requested without `[reportlab]` extra |
| 503 | Engine unavailable (ML model missing; LLM judge unavailable or returned unparsable output — never a fabricated incident) |

Verification failures come back with the exact `seq` of the offending event.

## Background anchoring

If a TSA is configured, a daemon thread anchors periodically (`NOIREBOX_ANCHOR_INTERVAL_MIN`, default 60 min, `0` = off). The API stays append-only; anchoring only adds `anchor` events.
