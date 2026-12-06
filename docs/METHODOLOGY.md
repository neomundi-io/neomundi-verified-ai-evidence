# Methodology — how the proof is built

## What is signed, and when

An AI system execution is measured under **declared conditions** (which
model, which prompt set, which protocol version, which date). The result
of that measurement — a record — is signed **at the moment it is
produced**, never after the fact and never by hand.

Two independent pieces of cryptography do the work:

1. **A SHA-256 digest** of the record's content. This is a fingerprint: if
   a single byte of the record changes, the digest changes.
2. **An Ed25519 signature** over that digest, produced with a private key
   that NeoMundi controls. This is the "RGC" contract — see
   [`neomundi-measurement-interoperability`](https://github.com/neomundi-io/neomundi-measurement-interoperability)
   for its full schema.

Both are attached to the record. Neither can be forged without the private
key, and neither can be altered without being detected by the digest.

## What this construction does NOT do

- It does not decide whether the measured system is "good" or "bad." A
  measurement describes what was observed; it does not grade it.
- It does not re-run the measurement for you. It attests that a specific,
  already-produced result has not changed since it was signed.
- It does not certify the measurement **engine** itself — see
  [`LIMITS.md`](LIMITS.md) for the exact boundary.

## Where the construction is publicly specified

The contract the signing process commits to — the shape of a record, the
signature format, the key rotation scheme — is published and versioned.
See [`REFERENCES.md`](REFERENCES.md) for the exact repositories
(`neomundi-measurement-interoperability`, `neomundi-metric-contract`).

## Relationship to the badge

The "Verified AI Evidence" badge is a pointer, not a proof in itself: it
links to one such signed record (or to a page that explains the mechanism
in general). The badge carries no cryptographic material of its own — the
signature lives in the record, and the verification happens against
NeoMundi's public key, not against the badge image.
