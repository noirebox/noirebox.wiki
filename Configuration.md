# Configuration

NoireBox is configured through environment variables. No config file, no telemetry, no callbacks home.

## Complete inventory (read from code)

| Variable | Read by | Effect |
|---|---|---|
| `NOIREBOX_DB` | locate, main, cli, mcp, hookcli, auth | Journal path. Wins over all discovery. Server/MCP default: `data/noirebox.db` |
| `NOIREBOX_KEY_PEM` | chain, keyholder | Private key injected by a secret manager — wins over the file; mismatch at boot = `RuntimeError` (ADR 018) |
| `NOIREBOX_TSA_URL` | anchors, main, fleet | One RFC 3161 TSA endpoint (e.g. `http://127.0.0.1:3318` after `make tsa`). Presence activates auto-anchor |
| `NOIREBOX_TSA_PROFILES` | anchors, main, fleet | Multi-TSA profiles JSON (ADR 008): `name/url/cert_url/kind` = `self-hosted` \| `public` \| `qualified` |
| `NOIREBOX_TSA_ALLOWED_HOSTS` | anchors | Egress allowlist for TSA calls; link-local refused post-DNS; no redirects |
| `NOIREBOX_TSA_ROOTS_DIR` | verifier | Override the pinned TSA roots directory (policy is append-only) |
| `NOIREBOX_CLIENTS` | auth, main | `id:secret,id2:secret2` — presence activates OAuth2 client-credentials + rate limiting (ADR 004) |
| `NOIREBOX_JWT_SECRET` | auth | JWT signing secret (falls back to material derived from the private key — ADR 014) |
| `NOIREBOX_METADATA_AUTH` | main | `1`/`true`/`yes`: lock metadata routes (`/activity`, `/attestation*`, `/metrics`) behind the bearer. Verify routes stay open **always** |
| `NOIREBOX_ANCHOR_INTERVAL_MIN` | main | Auto-anchor cadence in minutes (float). Default 60 if a TSA is configured, else 0 (off); `0` = off |
| `NOIREBOX_JUDGE_MODEL` | llm_judge | Ollama judge model (default `qwen2.5-coder:3b`; SPECS documents `llama-guard3:1b` as evaluated-then-rejected for policy-following) |
| `NOIREBOX_OLLAMA_URL` | llm_judge, llm_agent | Ollama base URL for the judge and the guarded agent |
| `NOIREBOX_PKCS11_MODULE` | hsm | PKCS#11 shared library (e.g. SoftHSM2 in CI) |
| `NOIREBOX_HSM_PIN` | cli | Token PIN for `noirebox keyholder` — preferred over `--pkcs11-pin` because argv is visible in `ps` (v0.2.8/0.17.0) |
| `NOIREBOX_HOOK_DISABLE` | hookcli | `1`: hooks do nothing (stderr notice, exit 0). Past seals remain; **no unseal, by design** |

## Filesystem conventions

| Path | Mode | Role |
|---|---|---|
| `<dir>/.noirebox/journal.db` | dir `0700` | Per-project journal (discovery walks ancestors) |
| `<journal>.key` | `0600` | Ed25519 private key, created at DB init |
| `<journal>.key.sock` | `0600` | Default keyholder socket |
| `data/noirebox.db` | — | Repo/server default layout |

## Auth defaults (ADR 004)

Auth is **off by default** (local-first tool). With `NOIREBOX_CLIENTS` set: JWT (HS256, 1 h TTL), 60 req/min/client sliding window (429 + `Retry-After`), constant-time secret comparison. Verification routes (`/api/v1/verify`, `POST /api/v1/attestation/verify`) can never be locked — verification is the point. Metadata routes are open by default, opt-in locked.

## Verification never requires trust in env

The offline verifier needs only `export.json` (+ optionally the pinned TSA roots directory, which ships in the wheel). It never contacts the server.
