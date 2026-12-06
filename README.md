<div align="center">

<img src="assets/badge/verified-ai-evidence-dark.svg" width="320" alt="Verified AI Evidence — by NeoMundi">

# Verified AI Evidence

**A badge that links to a proof, not to a label.**

[English](README.md) · [Français](README.fr.md)

</div>

---

🟢 **Public since 2026-12-06.** Licensing and attribution are confirmed —
see [Licensing and attribution](#licensing-and-attribution) below.

## What this is

"Verified AI Evidence — by NeoMundi" is a clickable badge. Wherever it
appears, it points to a technical record that was **cryptographically
signed at the moment it was produced**, and that anyone — no account, no
key, no call to NeoMundi — can verify for themselves.

It is **not** a certification. See [`docs/LIMITS.md`](docs/LIMITS.md) for
the full, explicit distinction between technical verification and
regulatory certification.

It is already live: the hero of NeoMundi's home, product and use-cases
pages, a dedicated explanatory page
([EN](https://neomundi.io/verified-ai-evidence/) ·
[FR](https://neomundi.io/fr/verified-ai-evidence-preuve/)), and the site
footer. This repository is the **official, auditable reference** for that
badge — not a duplicate of the live site, but the source other people and
systems can point to.

## Read this first, by role

| You are... | Start here |
|---|---|
| Deciding whether to trust a badge you saw | [`docs/LIMITS.md`](docs/LIMITS.md) — what it does and does not establish |
| Verifying a specific record | [`docs/VERIFICATION_EXAMPLES.md`](docs/VERIFICATION_EXAMPLES.md) — copy-paste commands |
| Integrating the badge somewhere | [`docs/INTEGRATION.md`](docs/INTEGRATION.md) — README, website, email signature, documents |
| Asking whether you may display it | [`docs/ATTRIBUTION_CRITERIA.md`](docs/ATTRIBUTION_CRITERIA.md) |
| Auditing how the proof is constructed | [`docs/METHODOLOGY.md`](docs/METHODOLOGY.md) |
| Contesting a record or the methodology | [`docs/CONTRIBUTING.md`](docs/CONTRIBUTING.md) |
| Looking for the canonical list of related repos | [`docs/REFERENCES.md`](docs/REFERENCES.md) |

## The short version of how it works

1. A result is measured under declared conditions.
2. It is signed with an Ed25519 key at the moment it is produced (the
   "RGC" contract), and a SHA-256 digest is computed over its content.
3. **You verify, not us** — your browser or your own script recomputes the
   digest and checks the signature against NeoMundi's public key. The
   result does not depend on anything NeoMundi says.

Full detail: [`docs/METHODOLOGY.md`](docs/METHODOLOGY.md).

## Four founding principles — read honestly, not rounded up

| Principle | Status today |
|---|---|
| **Verifiable** | Achieved. The public key, verification route, and a browser-based verifier are in production today — see [`docs/VERIFICATION_EXAMPLES.md`](docs/VERIFICATION_EXAMPLES.md). |
| **Open Source** | Partial. The verifier, the signing specification, and the measurement contracts are public (Apache-2.0). The measurement **engine** is not — see [`docs/LIMITS.md`](docs/LIMITS.md). |
| **Auditable** | Partial. The format and methodology are public and reviewable. Auditing how a specific score was computed requires the private engine's source, which is not available. |
| **Challengeable** | In progress. A third party can contest a record's integrity today. Independently reproducing the measurement itself is a program under way, not finished — NeoMundi says so in its own words: [`neomundi-metrology-validation`](https://github.com/neomundi-io/neomundi-metrology-validation). |

## Repository layout

```
.
├── README.md                      this file
├── README.fr.md                   French version
├── LICENSE.md                     what is reusable, and what is not
├── CHANGELOG.md                   version history of the badge and its docs
├── assets/
│   └── badge/
│       ├── verified-ai-evidence-dark.svg    official vector asset
│       └── verified-ai-evidence-dark.png    official raster asset
└── docs/
    ├── METHODOLOGY.md              how the proof is built
    ├── VERIFICATION_EXAMPLES.md    reproducible verification, step by step
    ├── ATTRIBUTION_CRITERIA.md     who may display the badge, and how
    ├── INTEGRATION.md              README / website / email / document snippets
    ├── LIMITS.md                   what this badge does not establish
    ├── CONTRIBUTING.md             contribution, contestation, misuse reports
    └── REFERENCES.md               single source of truth for every external link
```

## Licensing and attribution

Confirmed by NeoMundi, 2026-12-06:

- Documentation and methodology: **CC BY 4.0**.
- Verification code examples (`docs/VERIFICATION_EXAMPLES.md`): **Apache
  License 2.0**, matching the verifier they demonstrate.
- Badge name and graphic assets: **all rights reserved** — see
  [`docs/ATTRIBUTION_CRITERIA.md`](docs/ATTRIBUTION_CRITERIA.md) for who
  may display the badge and under what conditions (a simple written
  acceptance, the badge never implying regulatory certification, and
  revocation handled case by case).
- Suspected misuse: reported via a GitHub issue tagged `misuse` — see
  [`docs/CONTRIBUTING.md`](docs/CONTRIBUTING.md#3-reporting-suspected-badge-misuse).

Full detail and reasoning: [`LICENSE.md`](LICENSE.md).
