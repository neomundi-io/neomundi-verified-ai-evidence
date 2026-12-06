# Contributing, contesting, and improving

This repository documents a trust mark. Three kinds of input are welcome,
and they are handled differently.

## 1. Documentation and integration contributions

Typos, clearer wording, a missing integration example (a framework, a CMS,
a documentation generator) — open a pull request directly. Scope:
`README.md`, `README.fr.md`, and everything under `docs/`.

**Out of scope for a pull request:** the badge graphic files, the
attribution criteria, and the methodology's substance — these require a
NeoMundi decision, not just an edit (see below).

## 2. Scientific or technical contestation

This is the serious case, and it is explicitly invited —
[`docs/METHODOLOGY.md`](METHODOLOGY.md) and
[`neomundi-metrology-validation`](https://github.com/neomundi-io/neomundi-metrology-validation)
exist precisely so a third party can check NeoMundi's work.

**If you believe a specific signed record is invalid, altered, or
misrepresented:** open an issue with the `request_id`, the result of your
own verification attempt (see
[`VERIFICATION_EXAMPLES.md`](VERIFICATION_EXAMPLES.md)), and what you
expected instead. A verification claim is handled as a potential integrity
incident, not routine feedback.

**If you believe the methodology itself has a flaw** (not a single
record, but how records are produced or what a signal means): open an
issue describing the flaw and, if possible, a reproducible counter-example.
This is handled as a methodology review, which may take longer than a
documentation fix.

## 3. Reporting suspected badge misuse

If you see the badge used in a way that implies certification, regulatory
conformity, or a claim [`LIMITS.md`](LIMITS.md) rules out — or displayed
without a working, verifiable link — open an issue tagged `misuse` with a
screenshot or URL. See
[`ATTRIBUTION_CRITERIA.md`](ATTRIBUTION_CRITERIA.md) for what is and is not
permitted.

## What NOT to open an issue about

Questions already answered in [`docs/LIMITS.md`](LIMITS.md) (for example,
"is this a certification?") — read it first.

## Versioning

See [`../CHANGELOG.md`](../CHANGELOG.md). Breaking changes to the badge's
visual identity, its attribution criteria, or the verification contract
are versioned and dated — nothing changes silently.
