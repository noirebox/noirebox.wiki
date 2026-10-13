# ⬛ NoireBox

**The black box for AI agents — tamper-evident journal, guardrails, verifiable proof.**

NoireBox seals every agent decision in a SHA-256 hash-chained, Ed25519-signed journal, flags poisoned transcripts before they reach the agent, and exports an attestation anyone can verify **offline, without trusting you**. One RFC 3161 timestamp covers a whole fleet of journals.

- **Package**: [`noirebox` on PyPI](https://pypi.org/project/noirebox/) (v0.17.0) · Docker on GHCR (`ghcr.io/noirebox/noirebox`)
- **Python**: ≥ 3.11 · **License**: MIT · **Languages**: EN/FR engines, domain-agnostic journal
- **Tests**: 345, green on Python 3.11 & 3.12

> **Proof, not promises.** The journal proves *what happened, when, in what order*. It deliberately does not prove that a claim sealed at write time was true — that line is drawn honestly in the [Threat Model](Threat-Model) and the [Authority Ladder](Authority-Ladder).

---

## The 60-second tour

```bash
pip install noirebox
noirebox serve                       # API + dashboard on http://127.0.0.1:8768
noirebox seal decision '{"k":"v"}'   # append one sealed event to the journal
noirebox verify                      # recompute the whole chain → [VALID] / [TAMPERED]
```

Act as a third-party auditor — same machine, zero trust in the server:

```bash
curl -s http://127.0.0.1:8768/api/v1/export > export.json
python verifier/verifier.py export.json     # exit 0 intact / exit 1 tampered
```

---

## What's inside

| Capability | Where to read |
|---|---|
| Hash chain + Ed25519 signatures, canonical JSON | [Concepts](Concepts) · [Architecture](Architecture) |
| HTTP API (15 endpoints, optional OAuth2) | [HTTP API](HTTP-API) |
| CLI — 19 subcommands | [CLI Reference](CLI-Reference) |
| MCP server (`noirebox_scan`, `noirebox_log_event`, `noirebox_verify`, `noirebox_attestation`) | [MCP Server](MCP-Server) |
| Hooks for any agent (Claude Code plugin, VSCode extension) | [Hooks and Integrations](Hooks-and-Integrations) |
| Sealed receipts, reconciliation, sealed specs & writer registry | [Receipts and Reconciliation](Receipts-and-Reconciliation) |
| The authority ladder — who wrote this, rung by rung | [Authority Ladder](Authority-Ladder) |
| Key custody: keyholder daemon + PKCS#11/HSM | [Key Custody](Key-Custody) |
| RFC 3161 anchoring, multi-TSA, OpenTimestamps/Bitcoin, self-hosted TSA | [Anchoring and TSA](Anchoring-and-TSA) |
| One Merkle seal covering N journals | [Fleet Anchoring](Fleet-Anchoring) |
| Consumption edges between agents' journals | [Crosschain Reconciliation](Crosschain-Reconciliation) |
| Injection guardrail: regex → micro-ML → local LLM judge | [Guardrail](Guardrail) |
| Trajectory / transcript sealing, digests only | [Trajectory Sealing](Trajectory-Sealing) |
| Offline third-party verifier + audit-pack | [Verifier and Exports](Verifier-and-Exports) |
| Dashboard, Prometheus metrics, SIEM export | [Dashboard and Metrics](Dashboard-and-Metrics) |
| STRIDE threats + honestly-admitted gaps | [Threat Model](Threat-Model) |
| SCAR-BENCH: Level 0/1/2 enforcement taxonomy + measured results | [SCAR Bench](SCAR-Bench) |
| EU AI Act art. 12 / GDPR / eIDAS mapping | [EU Compliance](EU-Compliance) |
| Numbers (0.17 ms per sealed append, 44 ms full verify of 100 events) | [Performance](Performance) |
| Bandit baseline, CI gates, dependency audit | [Security](Security) |
| 13 runnable demos | [Demos](Demos) |
| 25 Architecture Decision Records | [ADR Index](ADR-Index) |
| Every environment variable | [Configuration](Configuration) |
| Release history 0.1.0 → 0.17.0 | [Releases](Releases) |
| What ships next | [Roadmap](Roadmap) |
| Plain-language explanations | [FAQ](FAQ) |

---

## Honest scope

NoireBox is a **building block, not a certification**. It proves the *integrity* of the record; payload minimisation is the caller's responsibility; the guardrail is probabilistic; and a sealed lie is still sealed — which is exactly why the reconciliation layer, the sealed specs and the authority ladder exist. Every claim in this wiki maps to code, a test, or a demo.

**Start here**: [Quickstart](Quickstart) → [Concepts](Concepts) → [Verifier and Exports](Verifier-and-Exports).
