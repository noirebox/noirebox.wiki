# Roadmap

Status as of 0.17.0 (October 2026). Sources: `docs/ROADMAP-PLUGINS.md`, ADR statuses, the [Authority Ladder](Authority-Ladder) open rungs.

## Just shipped (so you don't read stale lists)

- **Keyholder** (0.15.0) and **PKCS#11/HSM interface** (0.16.0) — the two custody rungs under the pinned registrar.
- **Receipt v0.2.8** (0.17.0) — custody mode + uid gate disclosed per platform.
- Fleet watch console, crosschain reconciliation, sealed specs & canary, toolset baseline, coverage/receipt-gap invariants.

## Open

| Item | What it is | Where it stands |
|---|---|---|
| **Pinned hardware root** | a real HSM (not SoftHSM2) under the signing key: `CKA_NEVER_EXTRACTABLE`, hardware attestations folded into disclosure | interface shipped (0.16.0); the silicon must still close the rung — standing premise #4 of the [ladder](Authority-Ladder) |
| **Fleet hub beyond v0** | multi-operator hubs, hub rotation policy, fleet-level disclosure | `fleet_watch`/`--webhook` shipped; hub governance is design-open (ADR 017) |
| **SCAR frontier leg** | Gemini 2.5 family cells (N=20) appended to the SCAR-BENCH tables under the merge contract | open; open-weights table frozen and intact |
| **Plugin matrix P3** | one README section per MCP client + `noirebox-verify` GitHub Action as the universal CI attestation | docs-multiplier phase, near-zero code |
| **Upstream native integrations** | propose sealing conventions to agent vendors; CI-runner-scoped journals | evaluated on demand |

## The standing honesty rule for integrations

An agent without hooks, MCP, or per-call logs **cannot be flight-recorded** — NoireBox then acts as custody on demand and never claims automatic coverage. The core stays the single implementation ("N manifests will drift; the core must not"): a plugin is glue (manifest, hook JSON, docs), never a fork of semantics.

## Non-goals (restated)

Availability/HA clustering, payload encryption at rest, and multi-tenancy are admitted gaps ([Threat Model](Threat-Model)), not roadmap promises — they get designed openly in ADRs before any "roadmap" claim.
