# Anchoring and TSA

Anchoring closes the nastiest threat: **the insider who owns the key** simply regenerates the whole chain. Once a head hash is timestamped by an external witness, yesterday's token no longer matches a forged head. (ADR 006, closed 0.3.0, `test_insider_regeneration_is_caught_by_anchor`.)

## How it works

```bash
export NOIREBOX_TSA_URL=http://127.0.0.1:3318     # or any RFC 3161 TSA
curl -X POST http://127.0.0.1:8768/api/v1/anchors # → 201, anchor event sealed
```

- The request sends **only the SHA-256 head digest** — the TSA sees no payload, zero GDPR surface.
- The response token + certificate bundle are sealed as an `anchor` event: `head_seq`, `head_hash`, `tsr` (DER, mirror of the PRIMARY token), `tsa_cert_pem`, `tokens` (all witnesses).
- Background anchoring runs hourly when a TSA is configured (`NOIREBOX_ANCHOR_INTERVAL_MIN`, 0 = off); the cadence and pre-consequential-action anchoring are ADR 022.
- One profile → legacy flat form; several profiles → `tokens` list with the PRIMARY mirrored first.

## Multi-TSA with pinned roots (ADR 008)

`NOIREBOX_TSA_PROFILES` (JSON): `name`, `url`, `cert_url`, `kind` = `self-hosted` | `public` | `qualified`. Policy:

- The verifier **pins roots** in `verifier/tsa_roots/<name>.pem` (ships with `digicert.pem` = DigiCert Trusted Root G4 and `freetsa.pem` = FreeTSA). The policy is **append-only** — deleting a root is editing the judge. `NOIREBOX_TSA_ROOTS_DIR` overrides the directory.
- Unpinned-but-embedded certs fall back to TOFU and are reported as such.
- Rotation: keep ≥ 1 qualified TSA + rotating public witnesses.
- Egress hardening: `NOIREBOX_TSA_ALLOWED_HOSTS` allowlist, link-local refused after DNS resolution, no redirects, HTTPS pinned by resolved IP (anti DNS-rebinding window, honestly documented as reduced-not-closed).

Validated live endpoints: DigiCert `http://timestamp.digicert.com`, FreeTSA `https://freetsa.org/tsr` (valid to 2040). French qualified TSAs (QTST, ANSSI-supervised) plug in as `qualified` profiles: Universign, Certigna/Dhimyotis, CertEurope, Yousign, AR24 — roots from the [EU Trusted List](https://trustedlist.european-union.eu).

## OpenTimestamps / Bitcoin (ADR 009)

Profile `kind: "ots"` (extra `[ots]`). Stamp cost ≈ 30 µs of SHA-256; Bitcoin confirmation ≈ 10 min; no CA, 30-year horizon. Verification: pure-Python manifest check then `ots verify`; `Pending` = registered-not-yet-confirmed, **reported, never hidden**.

## Self-hosted demo TSA (`make tsa`)

`tsa/` runs an OpenSSL-backed RFC 3161 server on `127.0.0.1:3318` (`POST /tsa`, `GET /cert` → `tsa_bundle.pem`) with its own root (self-signed CA:TRUE) + leaf (CA:FALSE, critical EKU `timeStamping`). Same trust boundary as the operator — a **demo profile**, honestly labelled; pin it or use public/qualified TSAs for real audits.

## eIDAS

A qualified timestamp carries a **legal presumption** (eIDAS art. 41). NoireBox is not a QTST and claims no certification — it gives you the profiles, the token custody, and the offline verifier so a qualified seal is *usable* in an audit pack.
