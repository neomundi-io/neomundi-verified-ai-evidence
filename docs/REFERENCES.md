# References — single source of truth

🔴 **Every other document in this repository links here instead of
repeating a URL.** If a reference changes, it changes in exactly one
place.

## Live production surface

| What | Where |
|---|---|
| Proof page (EN) | <https://neomundi.io/verified-ai-evidence/> |
| Proof page (FR) | <https://neomundi.io/fr/verified-ai-evidence-preuve/> |
| Public key (JWKS), no auth | `GET https://api.neomundi.io/v1/rgc/jwks` |
| Record verification, no auth | `GET https://api.neomundi.io/v1/rgc/verify/{request_id}` |
| Contract schema, no auth | `GET https://api.neomundi.io/v1/rgc/schema` |
| EU AI Act Evidence Pack | <https://neomundi.io/eu-ai-act/> |

## Public, open-source repositories (`neomundi-io` organization)

| Repository | Covers | License |
|---|---|---|
| [`neomundi-evidence-gateway`](https://github.com/neomundi-io/neomundi-evidence-gateway) | Independent verifier, signing specification, conformance corpus, interactive demo | Apache-2.0 |
| [`neomundi-metric-contract`](https://github.com/neomundi-io/neomundi-metric-contract) | JSON contract for measurement signals, observations and evidence | — |
| [`neomundi-measurement-interoperability`](https://github.com/neomundi-io/neomundi-measurement-interoperability) | Versioned, signed "RGC" contract: schemas, examples, independent verification | — |
| [`neomundi-metrology-validation`](https://github.com/neomundi-io/neomundi-metrology-validation) | Methodological validation and reproducibility framework ("Measure. Challenge. Reproduce.") | — |
| [`runtime-telemetry-signals`](https://github.com/neomundi-io/runtime-telemetry-signals) | Public signal definitions and methodological notes | Apache-2.0 |
| [`neomundi-gov`](https://github.com/neomundi-io/neomundi-gov) | Runtime governance orchestration concepts | Apache-2.0 |

| Package | What |
|---|---|
| [`neomundi-evidence-verify`](https://pypi.org/project/neomundi-evidence-verify/) (PyPI) | Installable, offline verifier |

## Live demonstrations

- Interactive Evidence Pack demo: <https://neomundi-io.github.io/neomundi-evidence-gateway/demo/>
- Live interoperability demo: <https://interop.neomundi.org/>

## 🔴 What is intentionally NOT referenced here

**The measurement engine** — the code that computes a signal (for example a
coherence or hallucination score) from a transcript — is **not public**.
No reference in this repository links to it, and none should be added
without a deliberate, documented decision at NeoMundi. See
[`LIMITS.md`](LIMITS.md).
