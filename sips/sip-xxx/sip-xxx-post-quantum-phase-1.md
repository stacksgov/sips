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

This SIP proposes Phase 1 of the Stacks post-quantum update. It covers the
minimum changes needed for Stacks to no longer rely solely on ECDSA and
other cryptographic primitives that a quantum computer could break.

Phase 1 reserves derivation paths for post-quantum keys and defines an
authorization policy (`AuthPolicy`) that requires at least one post-quantum
signature. A new hash mode lets users derive a Stacks address from the
policy and receive assets without registering their keys on-chain.

# Copyright

This SIP is made available under the terms of the BSD-2-Clause license,
available at https://opensource.org/licenses/BSD-2-Clause. This SIP's copyright
is held by the Stacks Open Internet Foundation.

# Introduction

A multisig can include a post-quantum key and still allow a set of ECDSA
keys to authorize a transaction on their own. An `AuthPolicy` prevents this
by requiring a threshold that the ECDSA keys alone cannot meet.

# Specification

## Derivation paths for post-quantum keys

This SIP reserves all paths under `m/5757'/20561'` for post-quantum key
generation. The Stacks Ledger app accepts five-component paths beginning
with `m/5757'`. We use the following format and harden all five components.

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

This SIP reserves scheme `0` for the `pqSTX` token contract in Clarity.

```text
m/5757'/20561'/0'/<account>'/<key_index>'
```

For `pqSTX`, the wallet generates the post-quantum key off-device. It uses
a deterministic Ledger signature so that restoring the same seed phrase
lets the user recover the key.

1. Ask the Stacks Ledger app to sign the fixed message `pqSTX` with the ECDSA
   key at the selected path.
2. Compute `SHA-512(signature)` over the 65-byte recoverable signature encoded
   as specified in [SIP-005](../sip-005/sip-005-blocks-and-transactions.md).
3. Use the digest as the seed for post-quantum key generation.

Wallets MUST keep the ECDSA public key, signature, and digest secret. They
MUST NOT use the ECDSA key at a `pqSTX` path to sign transactions or any
other message.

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
    Secp256k1Ecdsa,
}
```

### Signature algorithms

Phase 1 supports two signature algorithms. Each has a permanent identifier
and a single public key encoding.

| Algorithm | Identifier | Public key encoding |
| --------- | ---------- | ------------------- |
| ECDSA over secp256k1 | `secp256k1-ecdsa` | 33-byte compressed public key as in [SIP-005](../sip-005/sip-005-blocks-and-transactions.md) |
| ML-DSA-44 | `ml-dsa-44` | 1,312-byte output of `pkEncode` in [FIPS 204](https://doi.org/10.6028/NIST.FIPS.204) |

### Policy validation

A valid policy MUST satisfy all of the following conditions.

1. Each key is valid for its declared algorithm and has a positive weight.
   The same algorithm and public key pair MUST NOT appear more than once.
2. The threshold is at most the sum of all key weights.
3. The threshold exceeds the combined weight of all keys that use classical
   signature schemes.

The verifier MUST reject invalid policies. For a valid policy, the verifier
sums the weights of the keys with valid signatures over the same message.
The policy is satisfied if the sum meets or exceeds the threshold. The
verifier MUST count each key at most once and reject any arithmetic overflow.

For example, consider a policy with two ECDSA keys of weight 1 each and
one ML-DSA-44 key of weight 2.

| Threshold | Valid policy? | Signatures required                        |
| --------- | ------------- | ------------------------------------------ |
| 2         | No            | The two ECDSA keys alone would suffice.    |
| 3         | Yes           | The ML-DSA-44 key and either ECDSA key.    |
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
- Sort entries first by identifier in ASCII order, then by public key bytes
  in lexicographic order.
- Include no whitespace, trailing comma, or terminating byte.

New algorithms MUST use distinct identifiers matching `[a-z0-9-]+`.
Identifiers and key encodings MUST never be reassigned. Deprecation may
restrict the use of an algorithm, but serializers MUST retain its entries
and their original encoding. Verifiers MUST reject noncanonical encodings
and policies containing unknown algorithms.

### Address hash mode

This SIP extends the spending conditions defined in
[SIP-005](../sip-005/sip-005-blocks-and-transactions.md) and
[SIP-027](../sip-027/sip-027-non-sequential-multisig-transactions.md)
with hash mode `0x08`. The 20-byte signer field contains the Hash160 of
the canonical policy bytes.

```text
signer = RIPEMD160(SHA256(serialize(policy)))
```

To derive the address, prepend `S` to the C32Check encoding of the signer
using the version for the selected network.

| Network | Version | Address prefix |
| ------- | ------- | -------------- |
| Mainnet | 23      | `SQ`           |
| Testnet | 27      | `SV`           |

Only hash mode `0x08` can authorize a spend from these addresses. The
network and hash mode determine the address version. If verification
fails, the verifier MUST reject the transaction without trying another
hash mode.

#### Example

For this test vector, generate an ML-DSA-44 public key with
`ML-DSA.KeyGen_internal` from FIPS 204, using 32 zero bytes as the seed.
Give the key a weight of 1 and set the threshold to 1. The seed is public,
so these addresses are for testing only.

| Field | Value |
| ----- | ----- |
| Signer | `73d0c635860660bf123e9f02c50168e3598673f0` |
| Mainnet address | `SQ1SX1HHNGR361FRJ7TFG5H81D3HNK1KKY2W4MDPQ` |
| Testnet address | `SV1SX1HHNGR361FRJ7TFG5H81D3HNK1KKY2GMHTSM` |

### Spending condition

The spending condition begins with the SIP-005 fields for hash mode,
signer, nonce, and fee. For mode `0x08`, the following fields appear
immediately after the fee. All integers are unsigned and big-endian.

| Field | Encoding |
| ----- | -------- |
| Policy | Canonical policy bytes prefixed with their length as a 4-byte integer |
| Signature count | 4-byte count of signature entries |
| Signatures | Each entry contains a 4-byte key index followed by the signature |

Key indices start at zero in the canonical key order and MUST appear in
strictly increasing order. The verifier MUST reject out-of-range indices,
invalid policies, and policies whose Hash160 differs from the signer.

As in SIP-027, all signers in a spending condition sign the same
`presign-sighash`. To clear the condition for signing, preserve the hash
mode, signer, and policy. Set the nonce, fee, and signature count to zero
and omit the signature entries. The SIP-005 rules for clearing the sponsor
condition when signing as the origin still apply.

- ECDSA signs the digest directly. The 65-byte recoverable signature
  defined in SIP-005 MUST recover the indexed public key.
- ML-DSA-44 signs the 32 digest bytes as the message with an empty context
  using `ML-DSA.Sign` from FIPS 204. The signature occupies 2,420 bytes.

Each signature MUST verify against its indexed key. The combined weight
of the signing keys MUST meet the policy threshold.

# Backwards Compatibility

Existing hash modes and addresses are unchanged. The new versions retain
the 20-byte hash used by Clarity principals. At activation, the network
checks in `is-standard`, `principal-construct?`, and `principal-destruct?`
defined in [SIP-015](../sip-015/sip-015-network-upgrade.md) recognize
version 23 on mainnet and version 27 on testnet.

# Potential Phase 2 items

Whether a second phase is necessary depends on how much work we complete in
Phase 1 and what additional work we identify along the way.

- An address format with a longer hash.
- A way for existing accounts to adopt an `AuthPolicy` without changing
  their address.
