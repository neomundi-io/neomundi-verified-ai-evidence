# License

🟢 **Confirmed by NeoMundi, 2026-12-06.** This repository mixes three
different kinds of material, and they do not carry the same license.

## Documentation and methodology (`docs/`, `README.md`, `README.fr.md`)

**Creative Commons Attribution 4.0 International (CC BY 4.0).**
Reasoning: this content explains a public mechanism and is meant to be
cited, translated, and reused by third parties evaluating or adopting the
badge — permissive reuse supports that goal.

## Verification code examples (the shell/curl/pip commands in `docs/VERIFICATION_EXAMPLES.md`)

**Apache License 2.0** — matching the license of the tool they demonstrate
([`neomundi-evidence-gateway`](https://github.com/neomundi-io/neomundi-evidence-gateway)'s
verifier, itself Apache-2.0). Kept distinct from the surrounding CC BY 4.0
documentation because these are runnable commands, not prose: a reader who
copies and extends them is extending Apache-2.0-licensed usage, not citing
documentation. Both licenses are permissive and compatible with each other
and with the Apache-2.0 code they invoke — confirmed, no conflict.

## Badge graphic assets (`assets/badge/`) and the "Verified AI Evidence" name

**Not covered by either license above — all rights reserved.** These
identify NeoMundi specifically and are not a generic open-source component
to fork or modify. Their use is governed by
[`docs/ATTRIBUTION_CRITERIA.md`](docs/ATTRIBUTION_CRITERIA.md): **no
redistribution or modification of the badge assets without NeoMundi's
explicit written agreement**, and display is conditioned on accepting the
usage criteria there.

## What this repository does not license

Nothing here grants any right to the private measurement engine, which is
not included in this repository — see
[`docs/LIMITS.md`](docs/LIMITS.md).
