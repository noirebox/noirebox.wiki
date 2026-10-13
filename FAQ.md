# FAQ

Plain-language answers. The long version of most of these lives in `docs/VULGARISATION.md` (from zero, no prerequisites).

## Why not just… logs?

Because a log is *a notebook anyone can rewrite*. NoireBox is a notebook where **every page seals the previous one** (SHA-256), every page is signed (Ed25519 — "the notary"), and a timestamp authority countersigns the head periodically (RFC 3161 — "the paint is dry"). Rewrite page 12 and every seal from 12 onward breaks; regenerate everything and yesterday's timestamp no longer matches your new head.

## What exactly does the TSA see?

A 32-byte hash. No transcript, no payload, no metadata — that's also the GDPR answer (minimisation by construction, not by policy).

## If the TSA disappears?

The certificate and token are archived in the `anchor` event; verification only needs the pinned root + `openssl`. If a TSA turns hostile: rotation policy = ≥ 1 qualified + rotating public witnesses ([Anchoring and TSA](Anchoring-and-TSA)).

## Can the operator fake everything? They have the key.

Regeneration is caught by **anchoring** (threat #4, closed 0.3.0). What anchoring can't catch is a **lie sealed at write time** — and the docs say so in one line: *tamper-evidence ≠ accuracy-at-source*. That gap is why receipts, sealed specs with planted canaries, negative controls, and the attempt-first denominator exist ([Receipts and Reconciliation](Receipts-and-Reconciliation)).

## Who wrote an event — can you prove it?

One rung at a time: labels → signature → sealed registry → pinned registrar → custody. Each rung either answers or emits a named `undecidable`/`unverified` state — **undecidable is never clean**. See the [Authority Ladder](Authority-Ladder).

## Is the guardrail an LLM?

No — regex (0.21 ms) and a ~250 KB ML classifier per language do the volume; a **local** LLM judge arbitrates only the doubt band. `llama-guard3:1b` was evaluated and rejected on measurements (it judged 3 of 4 attacks "safe"). Nothing leaves your machine ([Guardrail](Guardrail)).

## Why is everything digests?

Three reasons: GDPR (the journal can be exported/anchored/pinned without carrying personal data), integrity (any byte change breaks the chain), and trust decentralisation (the file stays put; the journal proves which file, when, in what order).

## Does it work in French?

Yes — bilingual regex by construction, FR/EN/ES detectors shipped, PDF attestation in EN/FR. A new language = one dataset generator + `make train` (seed 42, byte-reproducible).

## Is this an official certification?

No, and no claim is made. It's a building block designed so that *you* can demonstrate compliance (AI Act art. 12/19/26(6), GDPR art. 5(2)) — generated Annexe IV §2(f), offline verifier, evidence-grade disclosure ([EU Compliance](EU-Compliance)).

## Will it slow my agent down?

Append = 0.17 ms; hooks are best-effort (always exit 0); the judge only pays for doubt. Numbers: [Performance](Performance).

## How do I verify what an agent did last Tuesday?

```bash
noirebox replay <meeting-or-run-id>     # the timeline, in chain-imposed order
```

Refuses to replay over a tampered chain — a replay on invalid proof is theatre.

## Five-sentence summary (from the vulgarisation doc)

1. An AI agent's actions deserve a flight recorder.
2. A hash chain + signatures make the record unrewriteable.
3. An external timestamp makes the record unregenerateable.
4. An offline verifier lets any third party check all of it without trusting the operator.
5. What the system can't prove, it says so — in named states, not silence.
