# Key Custody

One signer interface, three implementations — all duck-type `.sign()` + `.public_hex()`, drop-in everywhere (ADR 020):

| Signer | Where the key lives | Trust boundary |
|---|---|---|
| `KeyPair` | PEM file `0600` / `NOIREBOX_KEY_PEM` | filesystem |
| `SocketSigner` | a dedicated daemon's memory ([keyholder](#the-keyholder-v0150), 0.15.0) | process boundary |
| `P11Signer` | a PKCS#11 token ([HSM](#pkcs11--hsm-v0160), 0.16.0) | hardware token |

Ed25519 is deterministic: signatures are byte-identical whichever implementation signs — the journal can't tell them apart, and that's the point.

## The keyholder (0.15.0)

```bash
noirebox keyholder --key ./noirebox.db.key --socket /tmp/journal.sock --allow-uid 1000
noirebox keyholder-status --socket /tmp/journal.sock   # public key (pin out-of-band) + peer check state
```

- The material loads **once**; it never leaves the process. Protocol `noirebox-keyholder/0.1` answers exactly `sign` and `describe` — **there is no export verb**; an oversized line drops the connection.
- Socket created `0600`; `--allow-uid` filters the peer by uid, **fail-closed** (unusable rather than unsafe).
- Platform honesty: `SO_PEERCRED` is Linux-only — on macOS the uid gate refuses rather than pretends; the custody mode is disclosed (`uid_gate: "unavailable(darwin)"`), and the standing premise becomes *the agent does not run under the operator's uid*.
- A key still on disk can be **imported without rotation** — continuity, not rekey (the key *is* the identity; there is no silent rekey anywhere).

## PKCS#11 / HSM (0.16.0)

```bash
pip install "noirebox[hsm]"          # python-pkcs11==0.7.0 (pinned — 0.10 doesn't sign)
export NOIREBOX_PKCS11_MODULE=/usr/lib/softhsm/libsofthsm2.so
export NOIREBOX_HSM_PIN=...          # never in argv: ps sees argv
noirebox keyholder --pkcs11-module ... --pkcs11-token ... --pkcs11-key-label ...
```

- `P11Signer` signs **on the token**; `ensure_hsm_key(..., pem=...)` imports an existing PEM into the token idempotently (`--ensure-key`).
- CI proves the **interface** with SoftHSM2 (`test-hsm` job) — honestly documented: SoftHSM cannot prove non-extractability (`CKA_NEVER_EXTRACTABLE` is a real-HSM property).
- The HSM does not change *who can ask for a signature* — the keyholder socket premise still stands (that's the [authority ladder](Authority-Ladder), not a bug).

## What custody does and doesn't buy

- **Custody answers *what signed*. Anchoring answers *when*.** They are different grades of evidence (ADR 022, issue #51) and both are disclosed (`registry_disclosure(signer_mode=..., uid_gate=...)`, v0.2.8).
- Custody removes the "read the key bytes" attack; it does not remove "ask the signer to sign a lie" — that's the shared-uid/socket premise and the reconciliation layer.
