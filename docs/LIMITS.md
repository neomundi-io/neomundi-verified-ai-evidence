# Limits — read this before trusting, or displaying, the badge

## The one-sentence version

**The badge attests that a specific record was issued, signed, and has
not changed since. It attests nothing else.**

## Technical verification is not regulatory certification

This is the distinction this document exists to make explicit:

| | Technical verification (what this badge is) | Regulatory certification (what it is NOT) |
|---|---|---|
| Established by | A cryptographic signature and a content digest, checkable by anyone | An accredited body, under a defined legal framework |
| Says | "This record has not changed since it was signed" | "This system meets [standard/regulation] requirements" |
| Scope | One record, one point in time | The full lifecycle of a system under a legal scheme |
| Who can check it | Anyone, independently, for free | Only the certifying body |

The European Commission states explicitly that an icon does not, by
itself, establish legal conformity with Article 50 of the EU AI Act. This
badge makes no such claim, and no integration of it should imply one — see
[`INTEGRATION.md`](INTEGRATION.md) for wording rules.

**This badge is not:**
- An ISO/IEC 42001 certification.
- A conformity marking under the EU AI Act or any other regulation.
- A legal opinion.
- A safety, security, or quality assessment of the measured AI system.
- A guarantee of performance, truthfulness, or outcome.

## The measurement engine is private

The code that computes a given signal (for example a coherence or
hallucination score) from a transcript is **not open source**. What is
public is:

- The **format** a record must follow (the contracts in [`REFERENCES.md`](REFERENCES.md)).
- The **verification procedure** (the public key, the verify route, the
  independent verifier).
- The **methodology** behind the measurement program.

What is not public is the engine's implementation. Auditing *how* a
specific score was computed, from source, is not possible today. This is
not an oversight: the engine was deliberately kept private for documented
reasons (see NeoMundi's internal architecture decisions), and reopening it
is a decision for NeoMundi to make deliberately — not a side effect of
publishing this badge.

## "Challengeable" is a program in progress, not a finished capability

A third party can, today, contest the **integrity** of a record (prove it
was altered, or that its signature does not match). A third party cannot
yet **independently reproduce** the measurement itself end-to-end. NeoMundi
has started this program —
[`neomundi-metrology-validation`](https://github.com/neomundi-io/neomundi-metrology-validation)
carries the explicit goal "Measure. Challenge. Reproduce." — and says so
plainly rather than rounding the claim up.

## What to say, and what not to say

See [`ATTRIBUTION_CRITERIA.md`](ATTRIBUTION_CRITERIA.md) for the exact
wording rules that apply when displaying this badge.
