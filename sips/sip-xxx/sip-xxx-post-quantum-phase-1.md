# Preamble

SIP Number: XXX

Title: Stacks Post-Quantum Update, Phase 1

Author(s):

- Jeff Bencin <jeff@stackslabs.com>

Status: Draft

Consideration: Technical

Type: Consensus

Layer: Consensus (hard fork)

Created: 2026-12-11

License: BSD-2-Clause

Sign-off:

Discussions-To:

# Abstract

Phase 1 of the Stacks post-quantum update proposes the minimum changes
needed to let users secure an account without relying solely on ECDSA.
It reserves derivation paths for post-quantum keys and introduces a new
address hash mode. Users can derive an address from an authorization
policy (`AuthPolicy`) and receive assets before publishing the policy.

# Copyright

This SIP is made available under the terms of the BSD-2-Clause license,
available at https://opensource.org/licenses/BSD-2-Clause. This SIP's copyright
is held by the Stacks Open Internet Foundation.

# Introduction

Stacks transactions currently use ECDSA over secp256k1. Broadcasting a
transaction reveals the signer's public key. A sufficiently powerful
quantum computer could then [recover the private key][security].

While quantum harwware capable of these attacks may still be years away,
the primary reason to begin migrating now is the risk of a [classical attack
on 256-bit elliptic curves]. In their [December 5, 2026 joint statement],
Anthropic and OpenAI reported mathematical weaknesses in some widely used
cryptography and urged faster migration to post-quantum standards. They
did not identify the affected algorithms or confirm a practical attack
on secp256k1.

Simply adding a post-quantum key to a multisig would leave the account
vulnerable if the ECDSA keys could still meet the threshold on their own.
An `AuthPolicy` requires at least one post-quantum signature and can also
require an ECDSA signature.

[classical attack on 256-bit elliptic curves]: https://words.filippo.io/nsa-advisory/
[December 5, 2026 joint statement]: https://www.anthropic.com/news/joint-statement-cryptography

# Specification

## Post-Quantum Algorithms

We chose ML-DSA because it is standardized in [FIPS 204] and other
[blockchains](#related-work) have adopted it.

| Algorithm | Phase 1 | Classical strength (bits) | Signature size (bytes) | Reason |
| --------- | ------- | ------------------------: | ---------------------: | ------ |
| ML-DSA-44 | Included | 128 | 2,420 | Smallest keys and signatures in the family. Matches the classical security traditionally attributed to secp256k1 ECDSA. |
| ML-DSA-65 | Included | 192 | 3,309 | Offers a larger security margin at the cost of larger transactions. |
| ML-DSA-87 | Deferred | 256 | 4,627 | The extra margin over ML-DSA-65 does not justify the storage and verification costs. |
| Falcon (FN-DSA) | Deferred | [128, 256][FN-DSA strength] | [666 or 1,280][Falcon sizes] | Adopting Falcon before [NIST finalizes FIPS 206][Falcon] could commit Stacks to obsolete key and signature encodings. |
| SLH-DSA | Deferred | 128, 192, 256 | [7,856–49,856][FIPS 205] | Large signatures. This hash-based alternative may be worth revisiting if concerns arise about lattice security. |
| Isogeny signatures ([SQIsign]) | Deferred | 128, 192, 256 | 200–406 | Compact keys and signatures, still in [NIST's third round][Round 3]. |
| Multivariate signatures ([MAYO]) | Deferred | 128, 192, 256 | 239–964 | Compact signatures, still in [NIST's third round][Round 3]. |

[Classical strength][security] refers to the signature scheme. For schemes
under review, strengths are design targets and sizes may change. Falcon
sizes include padding.

[FIPS 204]: https://doi.org/10.6028/NIST.FIPS.204
[security]: https://doi.org/10.6028/NIST.IR.8547
[FN-DSA strength]: https://csrc.nist.gov/csrc/media/Presentations/2024/panel-nccoe-interoperability-and-performance/images-media/panel-nccoe-interoperability-pqc2024.pdf#page=9
[SQIsign]: https://sqisign.org/
[Falcon sizes]: https://falcon-sign.info/falcon.pdf#page=51
[MAYO]: https://pqmayo.org/params-times/
[Falcon]: https://csrc.nist.gov/projects/post-quantum-cryptography
[FIPS 205]: https://doi.org/10.6028/NIST.FIPS.205
[Round 3]: https://csrc.nist.gov/projects/pqc-dig-sig/round-3-additional-signatures

## Derivation paths for post-quantum keys

The [Stacks Ledger app] accepts five-component paths beginning with
`m/5757'`. This SIP reserves the subtree `m/5757'/20561'` for post-quantum
keys. All five components MUST be hardened.

```text
m/5757'/<tag>'/<scheme>'/<account>'/<key_index>'
```

| Component   | Purpose                                                        |
| ----------- | -------------------------------------------------------------- |
| `5757'`     | Stacks prefix.                                                 |
| `tag`       | `20561` for post-quantum keys (`0x5051`, ASCII for `PQ`).      |
| `scheme`    | Identifies the application or protocol.                        |
| `account`   | Identifies the user's account.                                 |
| `key_index` | Selects a key within the account and allows for key rotation.  |

### pqSTX

Scheme `0` is reserved exclusively for the `pqSTX` token contract in
Clarity. This SIP leaves derivation of `AuthPolicy` keys to wallets.

```text
m/5757'/20561'/0'/<account>'/<key_index>'
```

For `pqSTX`, the wallet generates keys off-device. The Ledger seed and
path determine the secret input to key generation.

1. Ask the app to [sign the message] `pqSTX` at the selected path. It uses
   [RFC 6979 with SHA-256] to sign the digest
   `SHA-256("\x17Stacks Signed Message:\n\x05pqSTX")`.
2. Compute `SHA-512(signature)` over the low-`s` recoverable signature in
   [SIP-005] order (`V || R || S`). Use the digest as input to the
   `pqSTX` key generator.

This procedure requires a trusted host. The signature alone is enough to
reproduce the key. The [app can return the ECDSA public key] without
confirmation. A future attacker who recovers the ECDSA private key from
it could reproduce the signature.

Wallets MUST keep the ECDSA public key, signature and digest secret. They
MUST reject ordinary signing requests at any `pqSTX` path, even for the
message `pqSTX`.

Wallets MUST NOT reuse a [one-time signature key], even across networks
or after restoring a seed. A dropped transaction can still expose a
signature. Retries must reuse the original signed message and signature.

[Stacks Ledger app]: https://github.com/LedgerHQ/app-stacks/blob/6e32404e8ff71a4c80d226c8fb65713315aa4607/app/src/apdu_handler.c#L116-L131
[RFC 6979 with SHA-256]: https://github.com/LedgerHQ/app-stacks/blob/6e32404e8ff71a4c80d226c8fb65713315aa4607/app/src/crypto.c#L289-L302
[sign the message]: https://github.com/LedgerHQ/app-stacks/blob/6e32404e8ff71a4c80d226c8fb65713315aa4607/tests_zemu/tests/standard.test.ts#L880-L905
[app can return the ECDSA public key]: https://github.com/LedgerHQ/app-stacks/blob/6e32404e8ff71a4c80d226c8fb65713315aa4607/app/src/apdu_handler.c#L164-L188
[one-time signature key]: https://www.rfc-editor.org/rfc/rfc8554.html#section-9

## Account Authorization Policy

An `AuthPolicy` specifies a set of public keys, a weight for each key, and
a threshold. The following Rust types illustrate the policy.

```rust
struct AuthPolicy {
    keys: Vec<WeightedKey>,
    threshold: u16,
}

struct WeightedKey {
    algorithm: SignatureAlgorithm,
    public_key: Vec<u8>,
    weight: u16,
}

// Variants MUST remain in ASCII order by serialized identifier.
// Check this at compile time or in a unit test to avoid sorting at runtime.
enum SignatureAlgorithm {
    MlDsa44,
    MlDsa65,
    Secp256k1Ecdsa,
}
```

### Key and signature encodings

Each algorithm has a permanent ASCII identifier.

| `SignatureAlgorithm` | Identifier |
| -------------------- | ---------- |
| `MlDsa44` | `ml-dsa-44` |
| `MlDsa65` | `ml-dsa-65` |
| `Secp256k1Ecdsa` | `secp256k1-ecdsa` |

- **ML-DSA** public keys and signatures MUST use `pkEncode` and `sigEncode` from
  [FIPS 204]. Use `ML-DSA.Sign` and `ML-DSA.Verify` with the indicated
  parameter set, the raw bytes of `presign-sighash` as the message and an
  empty context.
- **ECDSA** keys and signatures MUST use the compressed public key and
  low-`s` recoverable signature encodings from [SIP-005]. Sign
  `presign-sighash` directly. The signature MUST recover the indexed key.

### Policy validation

A valid policy MUST satisfy all of the following conditions.

1. Each public key is valid for its algorithm. Each (algorithm, public key)
   pair appears only once.
2. Weights and the threshold are integers from 1 to 65,535 inclusive.
3. The threshold exceeds the combined weight of all classical keys and
   is at most the total weight of all keys.

All weight sums MUST be computed exactly, including sums greater than
65,535. A 64-bit unsigned integer suffices.

Consider two classical keys of weight 1 each and one post-quantum key of
weight 2.

| Threshold | Valid policy? | Signatures required                        |
| --------- | ------------- | ------------------------------------------ |
| 2         | No            | The two classical keys alone suffice.      |
| 3         | Yes           | The post-quantum key and either other key. |
| 4         | Yes           | All three keys.                            |

### Canonical serialization

The address depends on the exact bytes of the serialized `AuthPolicy`.
Adding or deprecating an algorithm MUST leave the serialized bytes of
every existing policy unchanged.

Serialize the policy as a comma-separated ASCII string. The first two
fields are the literal `stacks-auth-policy-v1` and the threshold. Append one
field per key in the form `<identifier>:<public_key>:<weight>`.

For example, the following policy requires both signatures. The public
keys are abbreviated for readability.

```text
stacks-auth-policy-v1,2,ml-dsa-44:<ml_dsa_key>:1,secp256k1-ecdsa:<ecdsa_key>:1
```

- Encode public keys as lowercase hexadecimal, preserving leading zero
  bytes. Omit the `0x` prefix.
- Encode the threshold and weights as unsigned decimal integers without
  leading zeros.
- Entries MUST be in strictly increasing order by identifier (ASCII), then
  by public key (lexicographic byte order).
- Include no whitespace, trailing comma, or terminating byte.

New algorithms MUST use distinct identifiers matching `[a-z0-9-]+`.
Identifiers MUST never be reassigned. Verifiers MUST reject noncanonical
encodings and unknown algorithms.

### Policy hash

The new mode reuses [SHAKE256](https://doi.org/10.6028/NIST.FIPS.202)
from ML-DSA to produce the 20-byte signer field in one step. This avoids
the two hash functions in the legacy `RIPEMD160(SHA256(x))` construction.

```text
signer = SHAKE256(serialize(policy), 160)
```

The input is the [canonical serialization](#canonical-serialization)
without a length prefix. The output length is in bits.

The 160-bit output limits the security of the address regardless of the
signature scheme. For a given address, a generic [quantum preimage search]
would take about 2<sup>80</sup> hash queries.

[quantum preimage search]: https://arxiv.org/pdf/1603.09383#page=3

### Address hash mode

Hash mode `0x08` identifies an `AuthPolicy` spending condition, regardless
of the number of keys. To derive the address, prepend `S` to the C32Check
encoding of the [policy hash](#policy-hash) using the network's version.

| Network | Version | Address prefix |
| ------- | ------- | -------------- |
| Mainnet | 23      | `SQ`           |
| Testnet | 27      | `SV`           |

Only mode `0x08` can authorize a spend from these addresses. The [SIP-027]
bit tests for legacy modes do not apply. Verifiers MUST NOT try another
mode if verification fails.

### Spending condition

Mode `0x08` retains the [SIP-005] hash mode, signer, nonce and fee fields
and appends the fields below. All binary integers are unsigned and
big-endian.

| Field | Encoding |
| ----- | -------- |
| Policy | Canonical policy bytes prefixed with their length as a 4-byte integer |
| Signature count | 4-byte count of signature entries |
| Signatures | A 4-byte key index followed by the algorithm's fixed-length signature, repeated once per entry |

Indices start at zero in canonical key order. A decoder MUST reject a
signature count greater than the number of keys and check lengths against
the remaining transaction bytes before allocating memory.

### Signing and verification

As in [SIP-027], all signers in a spending condition sign the same digest.
For a standard transaction, compute the digest as follows.

1. Copy the transaction. In the copy, set the nonce, fee and signature
   count to zero and remove the signature entries. Preserve the policy
   and all other fields.
2. Compute `sighash` as the SHA-512/256 hash of the serialized copy.
3. Using the original fee and nonce, each encoded in eight bytes, compute
   `presign-sighash = SHA-512/256(sighash || 0x04 || fee || nonce)`.

The verifier MUST reject the transaction unless all of the following hold.

1. The policy is [valid](#policy-validation), canonically encoded and
   hashes to the signer.
2. All key indices are in range and strictly increasing.
3. Every [signature](#key-and-signature-encodings) verifies against its
   indexed public key, including signatures beyond the threshold.
4. The combined weight of the signing keys meets or exceeds the threshold.

### Open questions

- **Sponsorship.** Should Phase 1 support sponsored transactions involving
  mode `0x08`? The origin would use the [SIP-005] sponsor sentinel. We
  still need to define how the sponsor signs the completed origin and its
  own cleared spending condition, including when only one party uses `0x08`.
- **Verification cost.** Should consensus limit the number of keys or
  signatures per policy? Stacks Core's [mempool fee check] accounts for
  transaction size, but runs after signature verification.

[mempool fee check]: https://github.com/stacks-network/stacks-core/blob/4.1.0/stackslib/src/chainstate/stacks/db/blocks.rs#L6613-L6629

# Related Work

The multisig schemes in [SIP-005] and [SIP-027] count ECDSA signatures.
An `AuthPolicy` can assign different weights to individual keys.

[NEAR] lets users register ML-DSA-65 access keys on an account. [Stellar]
lets contracts verify ML-DSA signatures. Stacks users need a way to receive
assets at an address before registering a key or deploying a contract.

[SIP-005]: ../sip-005/sip-005-blocks-and-transactions.md
[SIP-027]: ../sip-027/sip-027-non-sequential-multisig-transactions.md
[NEAR]: https://github.com/near/NEPs/blob/master/neps/nep-0645.md
[Stellar]: https://stellar.org/blog/developers/bell-protocol-30-upgrade-guide

# Backwards Compatibility

Existing accounts keep their addresses and spending rules. To migrate,
users must transfer assets to a new address while their ECDSA keys are
still secure. Changing a policy, including rotating a key, also changes
the address. Contracts that hard-code a principal may have no way to
transfer its privileges.

Clarity principals already allow version bytes 23 and 27. At activation,
the [SIP-015] network checks in `is-standard`, `principal-construct?` and
`principal-destruct?` recognize 23 on mainnet and 27 on testnet. This
changes the results for those versions even in deployed contracts. Nodes
must also recognize the new versions when [admitting transactions to the
mempool].

[SIP-015]: ../sip-015/sip-015-network-upgrade.md
[admitting transactions to the mempool]: https://github.com/stacks-network/stacks-core/blob/4.1.0/stackslib/src/chainstate/stacks/db/blocks.rs#L6464-L6474

## Wallet support

Before displaying a receiving address, wallets should take two precautions.

1. Validate and back up the entire policy. A seed phrase alone may not
   recover other signers' public keys, the weights or the threshold.
2. Check that a spend including the policy and enough signatures to meet
   the threshold fits within the [transaction size limit]. Otherwise the
   address can receive funds that cannot be spent.

When assembling a transaction, wallets should omit redundant signatures.
Removing one can change the transaction ID while leaving the spend valid.

[transaction size limit]: https://github.com/stacks-network/stacks-core/blob/4.1.0/stacks-codec/src/transaction.rs#L55-L56

# Activation

Mode `0x08` requires a hard fork. Nodes MUST reject transactions using it
before the activation epoch. Historical blocks retain the rules of their
epoch. The activation criteria and schedule are still open.

# Reference Implementations

No reference implementation is included in this draft.

# Test vectors

## Addresses

For each parameter set, generate a single public key with
`ML-DSA.KeyGen_internal` from FIPS 204, using 32 zero bytes as the seed.
Give the key a weight of 1 and set the threshold to 1. The seed is public,
so these addresses are for testing only.

| Field | ML-DSA-44 | ML-DSA-65 |
| ----- | --------- | --------- |
| Signer | `9993fd93a2760879e87e19e0f86dc23044f8430b` | `59f70ea4584b6185ff9529e88cab4a567cbc37b7` |
| Mainnet address | `SQ2CS7ZCKM9V0GYF8FRCY1Y3DR8R49Y231CG456DG` | `SQ1CZE3N4B15P31FZJMMYH35B99B7SF1QPZJT96M2` |
| Testnet address | `SV2CS7ZCKM9V0GYF8FRCY1Y3DR8R49Y231CA55QP3` | `SV1CZE3N4B15P31FZJMMYH35B99B7SF1QPW3XPYCE` |

## Standard transactions

For each policy above, construct a standard mainnet STX transfer (chain ID
`0x00000001`) of 1 µSTX to `SP000000000000000000002Q6VF78`. Use nonce 7,
a fee of 10,000 µSTX, anchor mode `0x03`, post-condition mode `0x02`, no
post-conditions and a memo of 34 zero bytes.

| Algorithm | `presign-sighash` | Signed transaction size (bytes) |
| --------- | ----------------- | ------------------------------: |
| ML-DSA-44 | `e5532564cc75d3dd6a4809241611b380a99ad2dc373ce2609126c297c20edeb4` | 5,206 |
| ML-DSA-65 | `ebb67df6c6e41b1fcca84f9396f0a44bf3a31e094dea4bc5da99d9a31c21fe9d` | 7,375 |

# Potential Phase 2 items

Depending on what remains after Phase 1, a second phase may address
either of the following.

- An address format with a longer hash.
- A way for existing accounts to adopt an `AuthPolicy` without changing
  their address.
