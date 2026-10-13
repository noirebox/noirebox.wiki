# Demos

Thirteen runnable scripts in `demo/`. Nothing is simulated: a demo that can't run tells you what to install and stops (`demo_judge.py` without Ollama does exactly that).

| Script | Make target | Shows |
|---|---|---|
| `demo_live.py` | `make demo` | End-to-end: journal + attestation + `verify_chain` |
| `demo_tamper.py` | — | Falsify the journal → detection by recomputation (threat #2 caught on camera) |
| `demo_scan.py` | — | Regex guardrail over a transcript |
| `demo_ollama.py` | `make demo-llm` | Local LLM agent behind the guarded pipeline (`GuardedAgent`) |
| `demo_judge.py` | `make demo-judge` | Tier-2 LLM judge (ADR 015); installs nothing silently |
| `demo_mcp.py` | `make demo-mcp` | The MCP server talking JSON-RPC |
| `demo_mcp_toolset.py` | — | Toolset baseline (issue #50): review → clean → drift → named diff |
| `demo_fleet.py` | `make demo-fleet` | Fleet anchor + Merkle inclusion proof (ADR 017) |
| `demo_payout.py` | `make demo-payout` | Agent payments: `policy_decision`/`provider_response` + reconciliation (issue #3), zero network |
| `demo_provenance.py` | — | Content provenance / model-collapse counter-evidence (ADR 011) |
| `demo_trajectory.py` | — | Trajectory sealing, then a rewrite that accuses itself (ADR 012) |
| `demo_install_gate.py` | `make demo-install-gate` | Install gate vs slopsquatting: CLAIM → VERIFY (normalized witness) → DECISION |
| `bench.py` | `make bench` | Performance numbers ([Performance](Performance)) |

Also:

```bash
make differential   # the SCAR negative-control lane (test_scar_replay.py)
make scar-bench     # the SCAR-BENCH-114 open-weights canary experiment
make wisdom         # the Level 0→1→2 frame (hidden CLI command)
```

Local LLM prerequisites: `make ollama-pull` (qwen2.5:0.5b), `make judge-pull` (qwen2.5-coder:3b) — requires [Ollama](https://ollama.com).
