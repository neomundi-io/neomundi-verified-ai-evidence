# Verification examples — reproducible, by anyone

Every command below needs no account, no API key, and no call to NeoMundi
support. That is the point: verification does not depend on trusting
NeoMundi's word.

## 1. Fetch the public signing key

```sh
curl https://api.neomundi.io/v1/rgc/jwks
```

Expected shape (abridged):

```json
{"keys":[{"kty":"OKP","crv":"Ed25519","x":"...","kid":"neomundi-rgc-2026-01","use":"sig","alg":"EdDSA"}]}
```

## 2. Check a specific record

```sh
curl https://api.neomundi.io/v1/rgc/verify/<request_id>
```

A valid, unaltered record returns:

```json
{"valid":true,"request_id":"<request_id>","payload_hash_match":true,"signature_valid":true,"key_id":"neomundi-rgc-2026-01","verified_at":"..."}
```

`payload_hash_match: true` means the content has not changed since it was
signed. `signature_valid: true` means the signature matches the public key
above. A record that does not exist (or whose `request_id` is wrong)
returns `404`, not a false `valid: true` — a negative result is as
meaningful as a positive one.

## 3. A full, real example with a browser-based verifier

No installation, no command line:

<https://neomundi-io.github.io/neomundi-evidence-gateway/demo/>

This demonstration holds 248 real, published observations and lets you
recompute the SHA-256 digest of any one of them **inside your own
browser**, using the Web Crypto API — not a server NeoMundi controls.

## 4. Offline, installable verifier

```sh
pip install neomundi-evidence-verify
```

See the package page for its command-line interface:
<https://pypi.org/project/neomundi-evidence-verify/>

## 5. Reading the conformance corpus yourself

The specification the verifier implements, and a corpus of test cases
against it, are both public and reviewable — see
[`neomundi-evidence-gateway`](https://github.com/neomundi-io/neomundi-evidence-gateway)
in [`REFERENCES.md`](REFERENCES.md). You do not have to trust NeoMundi's
implementation: you can read the specification and write your own
verifier against it.

## What these examples do not establish

They establish that a record was signed and has not changed. They do not
establish that the underlying measurement is accurate, complete, or that
the measured AI system is safe — see [`LIMITS.md`](LIMITS.md).
