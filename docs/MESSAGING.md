# Messaging crypto layer

Besides file encryption, this repository contains a post-quantum messaging layer
built on the same primitives. It is a set of C modules for building a messenger
on; the `qsafe` command does not use or expose it.

> **Experimental, not independently reviewed.** Don't rely on it to protect real
> conversations yet. The PQXDH opening message changed in 8.0.1 and is not
> compatible with 8.0.0, so both peers must upgrade together.

## Modules

- **Double Ratchet** ([`ratchet.h`](../include/ratchet.h)): Signal's Double
  Ratchet with an X25519 DH ratchet, HKDF root and chain keys, and AES-256-GCM
  per message with the header authenticated as AAD. Skipped-message keys are
  bounded. Decryption is *transactional*: state is committed only after the tag
  verifies, so one forged packet can't desync a session. Sessions serialize
  encrypted at rest (Argon2id + AES-256-GCM).

- **Post-quantum ratchet** (same module, opt-in): mixes an ML-KEM-1024 secret
  into the root KDF at ratchet steps, so re-keying after a compromise also
  resists a quantum adversary, not just the initial handshake. The *periodic*
  variant rotates that secret every K steps and marks each message as `0x03`
  full (about 3.1 KB of KEM material) or `0x04` lite (42-byte header).

- **PQXDH handshake** ([`pqxdh.h`](../include/pqxdh.h)): four X25519 DH legs plus
  an independent ML-KEM-1024 leg, combined through HKDF to seed the ratchet.
  Prekey bundles are signed with ML-DSA-87, one-time prekeys have durable replay
  rejection, and a signed PQ-intent flag stops a relay from downgrading the
  ratchet.

- **Group messaging** ([`group.h`](../include/group.h)): a sender-key ratchet.
  Each message is signed, so one member can't forge another's.

- **PQ-TreeKEM** ([`treekem.h`](../include/treekem.h)): the ratchet tree behind an
  MLS-style group, with O(log N) re-keying. Only the tree/KEM core is here;
  proposals, framing and the epoch key schedule are separate layers. The caller
  must authenticate commits.

- **Transparency log** ([`merkle.h`](../include/merkle.h),
  [`translog.h`](../include/translog.h)): an RFC 6962 Merkle tree with ML-DSA
  signed tree heads, inclusion and consistency proofs, and split-view detection.

## Build and test

```sh
make test-ratchet    # known-answer, behavioural and soak tests for every module above
```

Requires OpenSSL 3.2+ (for Argon2id). CI also runs these tests under
AddressSanitizer and UndefinedBehaviorSanitizer.
