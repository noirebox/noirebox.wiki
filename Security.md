# Security

## Reporting

See [SECURITY.md](https://github.com/noirebox/noirebox/blob/main/SECURITY.md) in the repo for the private disclosure channel.

## CI gates (5 workflows)

| Workflow | Triggers | What it enforces |
|---|---|---|
| `ci.yml` | push main, PRs | Python **3.11 + 3.12**, `ruff check .`, **models retrained in CI** (seed-42 datasets, EN + FR), `pytest -q --cov` (coverage reported, not gated), `test-hsm` job with SoftHSM2 proving the PKCS#11 interface |
| `security.yml` | push main, PRs | `bandit -r noirebox verifier tsa ml -ll` — **fails on MEDIUM+**; full report non-blocking; `pip-audit --strict` — fails on any published CVE |
| `docker-publish.yml` | `v*` tags, weekly cron | GHCR push (semver + latest) + **smoke test of the pushed image** (`/health` must answer `status: ok`) |
| `pypi.yml` | `v*` tags | PyPI via **trusted publishing (OIDC)** — no token secrets |
| `pages.yml` | push main | GitHub Pages (docs/) |

Branch protection on `main`: PRs + required checks.

## Bandit baseline (`docs/SECURITY-BASELINE.md`)

Honest registry of everything **below** the CI gate (316 findings at last count — 0 MEDIUM, 0 HIGH, all LOW), each with a disposition:

| Class | Count | Where | Why accepted |
|---|---|---|---|
| B101 `assert` | 220 | `tests/` | assert *is* the pytest mechanism; CI doesn't scan tests |
| B311 pseudo-random | 71 | `ml/gen_dataset*.py` | `random.seed(42)` is a **reproducibility requirement** (byte-identical datasets) |
| B603/B607/B404 subprocess | 13 | `anchors.py`, `verifier.py` | calling `openssl` *is* the product mechanism; list args, no shell; the only network target is the operator's allowlisted TSA endpoint |
| B105 "hardcoded password" | 4 | `main.py`, `test_auth_pdf.py` | the string `"bearer"` (RFC 6750 token type) and deliberate test fixtures (`"wrong"`, `"s3cret"`) |

Rule: **every newly accepted finding gets a line here, in the same PR, with the why.**

## Hardening already in the code

- Key file `0600`, journal dir `0700`, created via `os.open` (no TOCTOU window on creation).
- No silent rekey: key mismatch = boot failure (ADR 018).
- JWT secret derived from private material, not from public material (ADR 014 — found by adversarial review).
- Constant-time secret comparison; in-memory rate limiter (kept out of the append-only journal).
- TSA egress: host allowlist, link-local refused after DNS resolution, no redirects, pinned HTTPS by resolved IP (ADR 008).
- HSM PIN via env (`NOIREBOX_HSM_PIN`), never argv (visible in `ps`).
- Uid gate on the keyholder socket, fail-closed; custody mode disclosed per platform ([Key Custody](Key-Custody)).
- The verifier trusts pinned roots only (append-only policy); TOFU fallbacks are reported as such.

## What we don't claim

No certification, no formal verification, no "unhackable". The [threat model](Threat-Model) lists the gaps in plain text — including availability, payload encryption, and full-host compromise.
