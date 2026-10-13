# Releases

Current: **0.17.0** (13 October 2026). Changelog of record: [`CHANGELOG.md`](https://github.com/noirebox/noirebox/blob/main/CHANGELOG.md); binaries: [PyPI](https://pypi.org/project/noirebox/) · [GHCR](https://github.com/noirebox/noirebox/pkgs/container/noirebox) · [GitHub Releases](https://github.com/noirebox/noirebox/releases).

## 0.11.0 → 0.17.0 — GitHub Releases with notes

| Version | Date | Title |
|---|---|---|
| 0.17.0 | 2026-10-13 | the disclosure says what the signature rests on (receipt v0.2.8: custody mode + uid gate as disclosure fields, `NOIREBOX_HSM_PIN`) |
| 0.16.0 | 2026-10-13 | the key meets the token (PKCS#11 / `P11Signer`, `ensure_hsm_key` continuity import) |
| 0.15.0 | 2026-10-13 | the key material leaves the filesystem (the [keyholder](Key-Custody) daemon, `SocketSigner`) |
| 0.14.0 | 2026-10-13 | the registrar is pinned, out-of-band (`registrar_public_hex`, `registry_duplicate_undecidable`) |
| 0.13.0 | 2026-10-12 | the verdict reads keys, not labels (`independence_undecidable`, v0.2.5) |
| 0.12.0 | 2026-10-11 | the transport layer witnesses the labels (transport-writer invariant, `unverified_label`, v0.2.4) |
| 0.11.0 | 2026-10-11 | the version the published article describes (receipt v0.2.2: `judged_by` + `spec_hash` required for LLM seals) |
| 0.10.0 | 2026-10-04 | one integration contract (portable core ADR 013, per-project journals, VSCode extension) |

## Earlier — tags + CHANGELOG

| Version | Date | Highlights (from CHANGELOG) |
|---|---|---|
| 0.9.0 | 2026-10-04 | `NOIREBOX_KEY_PEM` (key off-disk, ADR 018) |
| 0.8.0 | 2026-10-04 | fleet hub v0 (ADR 017), tiered judge (ADR 016), receipt schema v0.2 groundwork |
| 0.7.0 | 2026-10-04 | trajectory sealing (ADR 012/013), hooks, per-project journals |
| 0.6.0 | 2026-09-26 | multi-TSA pinned roots (ADR 008), OpenTimestamps (ADR 009), ai-act events + audit-pack (ADR 010) |
| 0.5.0 | 2026-09 | (tag `v0.5.0`) OTS + ai-act vocabulary landed |
| 0.4.0 | 2026-09-24 | plugin/extension groundwork |
| 0.3.0 | 2026-09-20 | RFC 3161 anchoring (ADR 006), self-hosted TSA (ADR 007) — "insider with the key" closed |
| 0.2.0 | 2026-09-20 | OAuth2 auth + rate limiting (ADR 004), PDF attestation (ADR 005) |
| 0.1.0 | 2026-09-19 | first release: hash chain + Ed25519 journal, guardrail, export + verifier |

## Receipt schema lineage (independent of package version)

`receipt/0.2.1` TOCTOU fix → `0.2.2` `judged_by` + `spec_hash` → `0.2.3` `judged_by` required with no default → `0.2.4` transport-writer invariant → `0.2.5` `independence_undecidable` → `0.2.6` writer registry → `0.2.7` pinned registrar + disclosure → `0.2.8` custody mode + uid gate as disclosure fields. See [Receipts and Reconciliation](Receipts-and-Reconciliation) and the [Authority Ladder](Authority-Ladder).

## Release mechanics

- Tag a `v*` → CI builds the wheel (packages `noirebox` + `verifier`, ML models force-included), publishes to PyPI via **OIDC trusted publishing**, pushes Docker to GHCR (semver + `latest`, smoke-tested), creates the GitHub Release.
- Tests count is a **generated artefact**: `make sync-count` patches it in README ×2, CONTRIBUTING, and the Pages site (×4 spots) — drift between docs is treated as a bug.
