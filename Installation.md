# Installation

Requires **Python ≥ 3.11**. The wheel ships the package, the third-party verifier, and the three ML detectors (~250 KB each) — no training step needed after `pip install`.

## PyPI

```bash
pip install noirebox
```

## Extras

| Extra | Installs | Unlocks |
|---|---|---|
| `pdf` | `reportlab>=4.0` | `GET /api/v1/attestation.pdf` (A4 attestation for humans) |
| `ots` | `opentimestamps-client>=0.7` | OpenTimestamps/Bitcoin anchoring profile (ADR 009; shells out to the `ots` CLI) |
| `hsm` | `python-pkcs11==0.7.0` (pinned) | `P11Signer` — signing on a PKCS#11 token (ADR 020). Pinned because 0.10 leaves `SignMixin` unwired, i.e. no signature |
| `dev` | `pytest`, `ruff`, `pytest-cov` | test/lint tooling |

```bash
pip install "noirebox[pdf,ots,hsm]"
```

## Docker / GHCR

```bash
docker run -p 8768:8768 -v ./data:/srv/data \
  -e NOIREBOX_DB=/srv/data/noirebox.db ghcr.io/noirebox/noirebox:latest
```

The image is `python:3.12-slim`, includes `noirebox/`, `corpus/`, `models/` and `verifier/`, exposes **8768**, and has a `HEALTHCHECK` on `GET /api/v1/verify`. Images are published per `v*` tag plus `latest`, with a weekly Monday rebuild (Debian/pip patches) and a smoke test of the pushed image in CI. `docker-compose.yml` in the repo is the same thing as a compose service.

## From source

```bash
git clone https://github.com/noirebox/noirebox && cd noirebox
./start.sh        # venv + deps + tests + API on http://127.0.0.1:8768/docs
# or
make install      # venv + editable install
make test         # pytest -q
```

## Console scripts

| Script | Target |
|---|---|
| `noirebox` | `noirebox.cli:main` |
| `noirebox-mcp` | `noirebox.mcp_server:main` |

There is no `noirebox-hook` script: hooks are dispatched as `noirebox hook {tool-use|session-end}`.

## Where the journal lives

Default discovery (ADR 013): `NOIREBOX_DB` wins → first ancestor directory containing `.noirebox/` → `./.noirebox/journal.db` (created `0700`, key file `0600`). See [Configuration](Configuration).

## Core dependencies

`fastapi`, `uvicorn`, `pydantic`, `cryptography`, `PyJWT`, `httpx`, `scikit-learn`, `joblib`. No telemetry, no network calls at rest.
