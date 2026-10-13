# Authority Ladder

*"Who wrote this?" — answered one rung at a time.* The journal proves **order** and **integrity**; it deliberately does not prove *who wrote*. The ladder is the honest descent toward that answer. Full document: `docs/AUTHORITY-LADDER.md` in the repo.

## The rungs

### Rung 0 — the caller's argument
Labels supplied at check time (`signers=[(k1,"agent"),(k2,"hook")]`, domains, event types). Vocabulary, not proof. **Closed in v0.2.5**: the verdict reads keys, not labels (`test_attacker_row_labels_never_move_the_verdict`).

### Rung 1 — the signature (store writer)
An Ed25519 signature per event. v0.2.4 added the **transport-writer invariant**: a `deterministic` label is only verified through an attempt sealed by a writer the agent does not control — otherwise `unverified_label`. v0.2.5: an unresolved receipt signer is `independence_undecidable` — undecidable is never clean. Residue: two distinct keys, one owner; the key was still a file on disk.

### Rung 2 — the sealed registry
v0.2.6 — `seal_writer` → `writer/0.1`: the domain is declared at **registration**, sealed before any run; in registry mode the caller supplies nothing. Residue (found by the public audit thread): a `setdefault` assembly meant first-write-wins — an agent could seal its own registry entry and win the vote.

### Rung 3 — the pinned registrar (the floor of the evidence)
v0.2.7 — `registrar_public_hex` on `reconcile_receipts`, supplied **out-of-band** (the pinned-TSA-root pattern, ADR 008). Registry assembly counts registrar-sealed entries only; a key attested under two domains emits `registry_duplicate_undecidable` at assembly, never first-wins. From this rung on, the artefact stops being *proof about the agent* and becomes *trust in the operator* — said out loud, via `registry_disclosure()` (grade 3, "anchored self", voluntary unless a regime imposes it; never touches `clean_pass`).

### Rung 4 — the keyholder (custody, not evidence)
v0.15.0 — the key material loads **once** into a dedicated daemon (`noirebox keyholder`) and never leaves it. Unix socket protocol `noirebox-keyholder/0.1` answers `sign` and `describe`, nothing else — no export verb, an oversized line is dropped. `SocketSigner` duck-types `.sign()`/`.public_hex()`, drop-in with byte-identical signatures (Ed25519 is deterministic). `--allow-uid` filters the peer by uid, **fail-closed**. Closed: `cat journal.key` stops being an attack. Re-priced premise: **socket-path reachability replaces key-byte readability** — and a `0600` socket separates *users*, not processes.

v0.2.8 (0.17.0) — the custody mode became a **disclosure field**: `registry_disclosure(signer_mode=..., uid_gate=...)` reports `"checked"` / `"unavailable(<platform>)"` / null, and `SocketSigner.describe()` reports `peer_uid_checked`. On macOS no peer check is possible (`SO_PEERCRED` is Linux-only), so the gate is *unusable rather than unsafe* — it refuses — and the residue becomes a deployment property: **the agent does not run under the operator's uid**. The token PIN travels via `NOIREBOX_HSM_PIN`, never argv (argv is visible in `ps`).

Still open below: **material custody** — HSM/PKCS#11 ([shipped as an interface in 0.16.0](Key-Custody)); the hardware root (pinned HSM) remains on the [roadmap](Roadmap).

## The five standing premises

1. The registrar pin is provided out-of-band by the deployment (ADR 021 §17).
2. Socket reachability is a platform-bound gate — Linux checks the peer, macOS checks nothing (ADR 020 as amended; the public 3hkpp probe).
3. Agent and operator do not share uid **and** socket (ADR 020 as amended).
4. No material root under the signing key — the interface shipped, the silicon still has to close it.
5. The custody **mode** is a disclosure field, not a proof (v0.2.8).

## Rules of the ladder

- **undecidable is never clean** · **a skipped check is reported** (`scope_check_not_run`) · **disclosure is not violation** — `clean_pass` = "no findings", never "no premises" · **the premises stay on the table**.

Provenance: rung by rung, each one opened by an external audit comment and closed by a named test — the descent *is* the audit (ADRs 019–022).
