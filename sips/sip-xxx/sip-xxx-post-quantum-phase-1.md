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
needed to secure accounts without relying solely on ECDSA. It reserves
derivation paths for post-quantum keys and introduces address hash modes
for individual and multisig accounts. Both can receive assets before
publishing their authorization policies. Clarity contracts gain the
ability to verify ML-DSA signatures, compute SHAKE hashes and perform
bitwise operations on buffers.

# Copyright

This SIP is made available under the terms of the BSD-2-Clause license,
available at https://opensource.org/licenses/BSD-2-Clause. This SIP's copyright
is held by the Stacks Open Internet Foundation.

# Introduction

Stacks transactions currently use ECDSA over secp256k1. Anyone who sees
a signed transaction can recover the signer's public key. A sufficiently
powerful quantum computer could then [recover the private key][security].

The more immediate reason to begin migrating is the risk of a [classical
attack on 256-bit elliptic curves]. In their [December 5, 2026 joint
statement], Anthropic and OpenAI reported mathematical weaknesses in
widely used cryptography and urged faster migration to post-quantum
standards. They did not name the affected algorithms or confirm a
practical attack on secp256k1.

Existing accounts keep their addresses and spending rules. To
[migrate](#backwards-compatibility), users transfer their assets to a
new post-quantum address.

An individual account can use ML-DSA-44, ML-DSA-65 or both. Users who
keep an ECDSA key on a hardware wallet can also require its signature,
even if they sign with ML-DSA on another device.

To create a multisig account, members exchange their individual addresses
and agree on a threshold. Only members who sign need to reveal their
public keys.

Clarity's signature functions (`secp256k1-verify`, `secp256r1-verify`
and `ed25519-verify`) all verify elliptic-curve signatures. This SIP adds
[ML-DSA verification and SHAKE](#clarity-functions) so a contract can
require a post-quantum signature before it acts.

Phase 1 covers account authorization and Clarity. Miners and Stacks
signers continue to use ECDSA to [sign blocks].

[classical attack on 256-bit elliptic curves]: https://words.filippo.io/nsa-advisory/
[December 5, 2026 joint statement]: https://www.anthropic.com/news/joint-statement-cryptography
[sign blocks]: https://github.com/stacks-network/stacks-core/blob/4.1.0/stackslib/src/chainstate/nakamoto/mod.rs#L709-L714

# Specification

## Post-Quantum Algorithms

We chose ML-DSA because it is standardized in [FIPS 204] and other
[blockchains](#related-work) have adopted it.

| Algorithm | Phase 1 | Classical strength (bits) | Signature size (bytes) | Reason |
| --------- | ------- | ------------------------: | ---------------------: | ------ |
| ML-DSA-44 | Included | 128 | 2,420 | Recommended default. Smallest ML-DSA keys and signatures. Matches the traditional strength estimate for secp256k1 ECDSA. |
| ML-DSA-65 | Included | 192 | 3,309 | Offers a larger security margin at the cost of larger transactions. |
| ML-DSA-87 | Deferred | 256 | 4,627 | The extra margin over ML-DSA-65 does not justify the storage and verification costs. |
| Falcon (FN-DSA) | Deferred | [128, 256][FN-DSA strength] | [666 or 1,280][Falcon sizes] | Adopting Falcon before [NIST finalizes FIPS 206][Falcon] could commit Stacks to obsolete key and signature encodings. |
| SLH-DSA | Deferred | 128, 192, 256 | [7,856–49,856][FIPS 205] | Large signatures. This hash-based alternative may be worth revisiting if concerns arise about lattice security. |
| Isogeny signatures ([SQIsign]) | Deferred | 128, 192, 256 | 200–406 | Compact keys and signatures. Still in [NIST's third round][Round 3]. |
| Multivariate signatures ([MAYO]) | Deferred | 128, 192, 256 | 239–964 | Compact signatures. Still in [NIST's third round][Round 3]. |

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

This section describes a non-consensus convention for wallets.

The [Stacks Ledger app] accepts five-component paths beginning with
`m/5757'`. This SIP reserves the subtree `m/5757'/20561'` for post-quantum
keys. All five components MUST be hardened. Wallets choose how to derive
individual `AuthPolicy` keys.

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

Scheme `0` is reserved for `pqSTX`, a Clarity token contract that uses
post-quantum signatures.

```text
m/5757'/20561'/0'/<account>'/<key_index>'
```

[Stacks Ledger app]: https://github.com/LedgerHQ/app-stacks/blob/6e32404e8ff71a4c80d226c8fb65713315aa4607/app/src/apdu_handler.c#L116-L131

## Account Authorization Policy

An `AuthPolicy` MUST contain at least one post-quantum public key and
at most one key per `SignatureAlgorithm`. In Phase 1, ML-DSA-44 and
ML-DSA-65 qualify as post-quantum. A policy that also includes a
secp256k1 ECDSA key is a *hybrid policy*.

Every transaction from an individual account MUST include exactly one
valid signature for each public key in its `AuthPolicy`.

A `MultisigAuthPolicy` lists *N* distinct individual addresses and a
threshold *M*. At least *M* members MUST sign. Each signing member MUST
satisfy its entire `AuthPolicy` and counts once toward the threshold.

```rust
struct AuthPolicy {
    keys: Vec<PublicKey>,
}

struct PublicKey {
    algorithm: SignatureAlgorithm,
    bytes: Vec<u8>,
}

// Variants MUST remain in increasing order by identifier.
// Check this at compile time or in a unit test to avoid sorting at runtime.
#[repr(u16)]
enum SignatureAlgorithm {
    MlDsa44 = 0x0001,
    MlDsa65 = 0x0002,
    Secp256k1Ecdsa = 0x0003,
}

struct MultisigAuthPolicy {
    threshold: u16,
    members: Vec<StacksAddress>,
}
```

### Key and signature encodings

Each algorithm has a permanent `u16` identifier. Identifiers MUST NOT be
renumbered or reused, even after an algorithm is retired.

| Identifier | Algorithm | Public key length (bytes) |
| ---------- | --------- | ------------------------: |
| `0x0001` | ML-DSA-44 | 1,312 |
| `0x0002` | ML-DSA-65 | 1,952 |
| `0x0003` | secp256k1 ECDSA | 33 |

All signatures cover the same 32-byte [`presign-sighash`](#signing-and-verification).

- **ML-DSA.** Keys and signatures MUST use `pkEncode` and `sigEncode` from
  [FIPS 204] for the selected parameter set. Use pure `ML-DSA.Sign` and
  `ML-DSA.Verify` with the digest bytes as the message and an empty context.
- **ECDSA.** Use the compressed secp256k1 public key and low-`s` recoverable
  signature (`V || R || S`) from [SIP-005]. Sign the digest directly.
  The signature MUST recover the ECDSA public key in the policy.

### Canonical serialization

Verifiers MUST reject noncanonical encodings. The encoding of an existing
policy MUST remain byte-for-byte identical when an implementation adds
or reorders struct fields or when Stacks adds or deprecates an algorithm.
New optional fields MUST contribute no bytes when absent. Any field
that changes what a policy authorizes MUST be reflected in its encoding.

#### Individual accounts

In Phase 1, two `AuthPolicy` values are equal if they contain the same
set of (algorithm, public key) pairs. Serialization MUST give a one-to-one
mapping between valid policies and accepted byte strings. The following
checks apply before [hashing](#policy-hash).

| Requirement | Round-trip check |
| ----------- | ---------------- |
| Distinct policies have distinct encodings. | `deserialize(serialize(p)) == p` for every valid policy `p`. |
| Each policy has exactly one valid encoding. | `serialize(deserialize(b)) == b` for every accepted byte string `b`. |

Start with the 21-byte ASCII domain separator `stacks-auth-policy-v1`.
Append one entry per key in strictly increasing numeric order by
algorithm identifier. There is no key count or delimiter.

| Field | Encoding |
| ----- | -------- |
| Algorithm identifier | `u16` |
| Public key length | `u16` counting only the key bytes |
| Public key | Raw bytes in the [algorithm's canonical encoding](#key-and-signature-encodings) |

Both integers MUST occupy exactly two bytes in big-endian order, as in
[SIP-005]. Write the most significant byte first, even when it is zero.
Copy the public key bytes unchanged.

For example, a policy requiring ML-DSA-44 and ECDSA occupies 1,374 bytes.
Each pair of hexadecimal digits below represents one byte in wire order.

```text
"stacks-auth-policy-v1"
    || 00 01 || 05 20 || ml_dsa_44_key
    || 00 03 || 00 21 || secp256k1_key
```

Strict ordering and a single encoding for each key give each policy
one representation. The lengths make the key boundaries unambiguous
even if a future algorithm uses variable-length keys. The maximum
encoded length of a single public key is 65,535 bytes.

Each Phase 1 key length MUST match the
[specified size](#key-and-signature-encodings). Verifiers MUST reject
invalid keys, truncated entries and trailing bytes.

#### Multisig accounts

Serialize the multisig policy as ASCII with no whitespace, trailing
comma or terminating byte.

```text
stacks-multisig-policy-v1,<threshold>,<address_0>,...,<address_N-1>
```

1. Encode *M* in decimal without a sign or leading zeros. It MUST
   satisfy `1 <= M <= min(N, 65535)`.
2. Each member MUST be a complete, uppercase C32Check Stacks address,
   including the leading `S`, version and checksum. Verifiers MUST check
   the checksum, the 20-byte hash length and an exact match with the
   re-encoded address.
3. Each address MUST use the [individual account version](#address-hash-modes)
   for the transaction's network. This excludes legacy accounts, nested
   multisigs and addresses from other networks.
4. Members MUST appear in strictly increasing lexicographic order by the
   ASCII bytes of the full address. This excludes duplicates. Stacks
   Core's [default address ordering] compares the decoded bytes and can
   give a [different result](#addresses).

[default address ordering]: https://github.com/stacks-network/stacks-core/blob/4.1.0/stacks-common/src/types/mod.rs#L1175-L1182

### Policy hash

Both modes reuse [SHAKE256](https://doi.org/10.6028/NIST.FIPS.202)
from ML-DSA to produce the 20-byte signer field in one step. This avoids
the two hash functions in the legacy `RIPEMD160(SHA256(x))` construction.

```text
signer = SHAKE256(serialize(policy), 160)
```

Hash the [canonical serialization](#canonical-serialization), including
each key's identifier and length. The outer policy length belongs only
to the [spending condition](#spending-condition). The output length is
in bits.

For a fixed address, a generic [quantum preimage search] would take about
2<sup>80</sup> hash queries. A 160-bit hash also offers only [80 bits of
classical collision resistance]. This matters during multisig setup,
when a malicious member can influence the policy before anyone funds it.

[quantum preimage search]: https://arxiv.org/pdf/1603.09383#page=3
[80 bits of classical collision resistance]: https://bips.dev/341/

### Address hash modes

The hash mode and transaction network determine the address version.
Prepend `S` to the [C32Check] encoding of the [policy hash](#policy-hash)
using that version.

| Hash mode | Policy | Mainnet version | Testnet version |
| --------- | ------ | --------------- | --------------- |
| `0x08` | `AuthPolicy` | 23 (`SQ`) | 27 (`SV`) |
| `0x0d` | `MultisigAuthPolicy` | 24 (`SR`) | 28 (`SW`) |
| `0x1d` | Reserved for weighted multisig | — | — |

Both multisig modes preserve the [SIP-027] bits for multisig (`0x01`)
and non-sequential signing (`0x04`). Verifiers MUST reject mode `0x1d`
until a future SIP defines and activates it. For each new address version,
verifiers MUST accept only the assigned mode.

[C32Check]: https://github.com/stacks-network/stacks-core/blob/4.1.0/stacks-common/src/address/c32.rs#L302-L377

### Spending condition

Modes `0x08` and `0x0d` retain the [SIP-005] spending condition prefix
of hash mode (1 byte), signer (20 bytes), nonce (8 bytes) and fee
(8 bytes). Append the following fields in order. All binary integers
are unsigned and big-endian.

| Field | Encoding |
| ----- | -------- |
| Policy | Canonical policy bytes prefixed with their length as a 4-byte integer |
| Signature count | 4-byte count of signature entries |
| Signature entries | One entry per signing account, encoded as described below |

Within each entry, concatenate the fixed-length signatures in the same
order as the keys, with no separators or length prefixes.

- **Individual.** The single entry consists of the concatenated signatures.
- **Multisig.** Each entry contains a 4-byte member index, the member's
  `AuthPolicy` with a 4-byte length prefix, and the signatures required
  by that policy. Indices start at zero in canonical address order. Only
  members who sign supply their individual policies.

Decoders MUST check lengths and counts against the remaining transaction
bytes before allocating memory. Each key MUST fit within its enclosing
policy, and each policy MUST consume exactly its declared length.

Verifiers MUST parse each supplied `AuthPolicy` to determine which
signatures to check. They MUST reject unknown identifiers. Skipping
one could leave a required signature unchecked.

### Signing and verification

As in [SIP-027], multisig members can sign in any order. They sign the
same digest, which commits to the threshold and the full member list.
The following steps apply to standard authorizations (`0x04`).
[Sponsored transactions](#open-questions) remain unspecified for both
new modes.

1. In a copy of the transaction, zero the nonce, fee and signature count.
   Remove all signature entries, including any member policies. Preserve
   the spending condition's policy and all other fields.
2. Compute `sighash` as the SHA-512/256 hash of the serialized copy.
3. Using the original fee and nonce, each encoded in eight bytes, compute
   `presign-sighash = SHA-512/256(sighash || 0x04 || fee || nonce)`.

SHA-512/256 provides [128 bits of classical collision resistance][security]
even when the signer uses ML-DSA-65.

The verifier MUST recompute the digest, validate the policy for the
indicated mode and check that its hash matches the signer. It MUST
verify each [signature](#key-and-signature-encodings) against that
digest and the key at the same position in the individual policy.
The verifier MUST reject the transaction if any entry has a missing,
extra or invalid signature, even if other members meet the threshold.

- **Individual.** Require exactly one entry for the account's `AuthPolicy`.
- **Multisig.**
  1. Require at least *M* and at most *N* entries. Member indices MUST
     be in range and strictly increasing.
  2. For each entry, validate the member's `AuthPolicy` and derive its
     individual address on the transaction's network. It MUST match the
     address at the indicated index.

## Clarity functions

Clarity 8 adds ML-DSA verification, SHAKE and [bitwise operations on
buffers](#bitwise-operations-on-buffers). The verification functions
use the same ML-DSA implementation as
[transaction verification](#signing-and-verification).

| Function | Input | Output |
| -------- | ----- | ------ |
| `ml-dsa-44-verify` | `(buff 1048576)`, `(buff 2420)`, `(buff 1312)`, `(buff 255)` | `bool` |
| `ml-dsa-65-verify` | `(buff 1048576)`, `(buff 3309)`, `(buff 1952)`, `(buff 255)` | `bool` |
| `ml-dsa-87-verify` | `(buff 1048576)`, `(buff 4627)`, `(buff 2592)`, `(buff 255)` | `bool` |
| `shake128` | `(buff 1048576)`, `uint` literal | `(buff output-length)` |
| `shake256` | `(buff 1048576)`, `uint` literal | `(buff output-length)` |

### ML-DSA verification

```clarity
(ml-dsa-44-verify message signature public-key context)
(ml-dsa-65-verify message signature public-key context)
(ml-dsa-87-verify message signature public-key context)
```

Each function returns `true` if pure `ML-DSA.Verify` from [FIPS 204]
accepts `signature` over `message` for `public-key` and `context`, using
the parameter set in its name. Otherwise it returns `false`.

- The function passes `message` to the scheme unchanged. It does not
  hash the message first, and HashML-DSA is not supported.
- `context` is the FIPS 204 context string. An empty buffer is valid.
- `public-key` and `signature` MUST use `pkEncode` and `sigEncode`. If
  either has the wrong length for the parameter set or fails to decode,
  the function returns `false`. A call with well-typed arguments MUST
  NOT raise a runtime error.
- Every node MUST return the same result for the same inputs, so an
  implementation MUST perform exactly the checks in FIPS 204.

These functions verify signatures inside a contract. They do not change
how the calling transaction is authorized. `ml-dsa-87-verify` is
available to contracts even though [accounts](#post-quantum-algorithms)
defer ML-DSA-87.

Contracts should include a nonce or other single-use value in the signed
message, along with the chain and contract it is meant for, as in
[SIP-018]. A contract can store a hash of the public key and take the
full key as an argument.

### SHAKE

```clarity
(shake128 data output-length)
(shake256 data output-length)
```

Each function computes the [FIPS 202] extendable-output function over
`data` and returns the first `output-length` bytes. `output-length` MUST
be a `uint` literal from `u1` to `u4096`, so the result type is known
when the contract is analyzed. The existing `keccak256` uses the original
Keccak padding and cannot substitute for either function.

A contract can compute the [policy hash](#policy-hash) of a canonical
policy as `(shake256 policy u20)` and pass it to `principal-construct?`
with the [address version](#address-hash-modes). Together with
`ml-dsa-44-verify` or `ml-dsa-65-verify`, this replaces the
`secp256k1-recover?` and `principal-of?` [pattern](#backwards-compatibility)
for the new individual addresses.

### Bitwise operations on buffers

Cryptographic algorithms often use bitwise operations on byte strings.
Clarity 8 extends the six [SIP-020] functions to accept buffers and adds
two rotation functions for buffers only. Integer calls are unchanged.

| Function | Arguments | Return type |
| -------- | --------- | ----------- |
| `bit-and`, `bit-or`, `bit-xor` | One or more buffers | `(optional (buff N))` |
| `bit-not` | One buffer | `(buff N)` |
| `bit-shift-left`, `bit-shift-right` | One buffer, then a `uint` shift count in bits | `(buff N)` |
| `bit-rotate-left`, `bit-rotate-right` | One buffer, then a `uint` rotation count in bits | `(buff N)` |

`N` is the smallest declared maximum length among the buffer arguments.
The usual Clarity value size limits apply.

- `bit-and`, `bit-or` and `bit-xor` operate on corresponding bytes and
  return `(some result)` when all buffers have the same actual length,
  including zero. If the lengths differ, they MUST return `none`.
  They MUST NOT pad or truncate inputs. Mixing buffers and integers
  in these three functions is a type error.
- `bit-not` flips every bit and preserves the buffer's length.

Shifts and rotations treat the buffer as one bit string, with the most
significant bit of the first byte on the left. Bits move across byte
boundaries. Both operations MUST preserve the buffer's length. A count
of zero leaves the buffer unchanged. An empty buffer always yields `0x`.

- **Shifts** discard bits that leave either end and fill vacated positions
  with zeros. A count greater than or equal to the buffer's actual length
  in bits MUST produce an all-zero buffer.
- **Rotations** wrap bits that leave one end back into the opposite end.
  For a nonempty buffer, the effective count is the `uint` argument modulo
  the buffer's actual length in bits.

### Runtime cost

Each operation has a linear runtime cost. Benchmarking the reference
implementation will determine the constants.

| Operation | Cost inputs |
| --------- | ----------- |
| ML-DSA verification | Length of `message` in bytes |
| SHAKE | Length of `data` in bytes plus `output-length` |
| `bit-and`, `bit-or`, `bit-xor` on buffers | Number of arguments and total input bytes, even when lengths differ |
| `bit-not`, shifts and rotations on buffers | Length of the buffer in bytes |

[FIPS 202]: https://doi.org/10.6028/NIST.FIPS.202
[SIP-020]: ../sip-020/sip-020-bitwise-ops.md

# Related Work

[SIP-027] recommends sorting hex-encoded public keys to simplify multisig
recovery. This SIP makes ordering mandatory and sorts member addresses.

[NEAR] supports ML-DSA-65 access keys on existing accounts. [Stellar]
lets contracts verify ML-DSA signatures. This proposal lets Stacks users
receive funds before registering a key or deploying a contract.

[SIP-005]: ../sip-005/sip-005-blocks-and-transactions.md
[SIP-027]: ../sip-027/sip-027-non-sequential-multisig-transactions.md
[NEAR]: https://github.com/near/NEPs/blob/master/neps/nep-0645.md
[Stellar]: https://stellar.org/blog/developers/bell-protocol-30-upgrade-guide

# Backwards Compatibility

Users should migrate while their ECDSA keys are still secure. Even a
first spend exposes the public key before confirmation. If an attacker
can recover the private key in that interval, they can sign a competing
transaction.

Adding, removing or rotating any key changes the individual address.
Replacing a member or changing the threshold changes the multisig
address. Assets and contract privileges stay with the old principal.

The 20 bytes of a new address are a [policy hash](#policy-hash), not the
HASH160 of a public key or redeem script. Neither new address type has
a Bitcoin equivalent. Wallets and libraries MUST NOT convert one to a
Bitcoin address, and contracts that derive a Bitcoin or PoX reward
address from a principal's hash bytes should check its version first.
Bitcoin sent to an address derived this way is unspendable.

Two common contract patterns complicate migration.

- A contract that hard-codes a principal may have no way to transfer
  its privileges.
- The [SIP-018] pattern of calling `secp256k1-recover?` followed by
  `principal-of?` cannot derive either new address type. ML-DSA has no
  key recovery, so a contract must take the public key as an argument
  and use the [Clarity functions](#clarity-functions) instead.

Clarity principals can already encode the proposed version bytes. At
activation, the [SIP-015] network checks in `is-standard`,
`principal-construct?` and `principal-destruct?` MUST recognize the
[new versions](#address-hash-modes) on their respective networks, even
in deployed contracts. Nodes must also recognize those versions when
[admitting transactions to the mempool].

Clarity 8 reserves the seven new [function names](#clarity-functions)
and enables [bitwise operations on buffers](#bitwise-operations-on-buffers).
Earlier Clarity versions retain their existing function signatures.

[SIP-015]: ../sip-015/sip-015-network-upgrade.md
[SIP-018]: ../sip-018/sip-018-signed-structured-data.md
[admitting transactions to the mempool]: https://github.com/stacks-network/stacks-core/blob/4.1.0/stackslib/src/chainstate/stacks/db/blocks.rs#L6464-L6474

## Wallet support

Recovering an individual account requires every key in its policy.
Wallets should record which keys belong together and document the
algorithm, derivation method and path for each key. Users should back
up the recovery information for every device involved.

A hardware wallet can co-sign with ECDSA without implementing ML-DSA.
Its app still needs to parse the spending condition and compute the
signing digest. The [Stacks Ledger app's transaction parser] does not
yet recognize either new hash mode. Check that all required devices
can sign before funding the account.

Use a fresh ECDSA key for a hybrid account. Publishing its policy also
exposes the public key of any legacy account that reuses that key.

Wallets should dedicate account keys to Stacks transactions and compute
the signing digest from the transaction they display. Signing arbitrary
32-byte messages with the same key could authorize a transaction.

For multisig accounts, wallets should take three steps before funding.

1. Have each member verify the threshold, the full set of addresses and
   the resulting multisig address.
2. Back up the threshold and member addresses. A spending transaction
   reveals the full policy, but an unused account may have no on-chain
   record of its members.
3. Check that a transaction with the multisig policy and *M* complete
   entries fits within the [transaction size limit]. If the members'
   policies are unknown, allow for all three keys and signatures per
   signing member.

Wallets should include only *M* complete member entries. Removing an
extra entry can change the transaction ID while leaving the spend valid.

[Stacks Ledger app's transaction parser]: https://github.com/LedgerHQ/app-stacks/blob/73bb336b198a9d622a761b826e2f93bfecde250d/app/rust/src/parser/parser_common.rs#L152-L176
[transaction size limit]: https://github.com/stacks-network/stacks-core/blob/4.1.0/stacks-codec/src/transaction.rs#L55-L56

# Activation

Modes `0x08` and `0x0d` require a hard fork. Before activation, nodes
MUST reject transactions using either mode and wallets should withhold
the new receiving addresses. Historical blocks retain the rules of
their epoch. The [Clarity functions](#clarity-functions) activate in
the same epoch with Clarity 8. The activation criteria and schedule are
still open.

# Reference Implementations

No reference implementation is included in this draft.

The Rust library evaluated so far, RustCrypto `ml-dsa` 0.1.2, has not
been independently audited. Whether or not its library has been audited,
an implementation accepted for this SIP MUST meet four requirements.

1. Pass the NIST ACVP `ML-DSA-sigVer-FIPS204` vectors for each included
   parameter set, for both accepted and rejected signatures.
2. Agree with at least one independent implementation over a large
   random corpus.
3. Reject malformed keys and signatures with the same result on every
   supported platform, without panicking.
4. Pin the library version. The version is part of the consensus
   definition.

# Test vectors

The following seeds and private keys are public and MUST NOT be used to
secure funds.

## Addresses

Generate each ML-DSA key with `ML-DSA.KeyGen_internal` from [FIPS 204].
Repeat the indicated seed byte 32 times.

| Member index | Algorithm | Seed byte | Signer |
| -----------: | --------- | --------- | ------ |
| 0 | ML-DSA-65 | `0x00` | `50f977780e555c6d2ccd77794630fc720f2258e5` |
| 1 | ML-DSA-44 | `0x00` | `886a85bf5398134c74e84528f87ba6ab8d2ac1b1` |
| 2 | ML-DSA-44 | `0x01` | `b316d1cfa573d585c808682af3440b21585f15b8` |

Derive the following additional accounts on each network.

- **2-of-3.** Use members 0, 1 and 2 in that order.
- **44 + ECDSA.** Pair member 1's ML-DSA-44 key with the compressed
  public key for secp256k1 private scalar 1. The resulting signer is
  `2ad870c4818794737bfeab6a9b5e947c1e60ce7c`.
- **44 + 65.** Use member 1's ML-DSA-44 key and member 0's ML-DSA-65 key
  in one `AuthPolicy`. The signer is `040c2d3210d2ae82813c5964360e82383c5dc7df`.
- **44 + 65 + ECDSA.** Append the same ECDSA key to the 44 + 65 policy.
  The signer is `e6665c43d09f8dfaf5f77a1de2f65c1474f52961`.
- **2-of-2.** Use member 0 and the 44 + ECDSA address in that order.
  The hybrid address sorts last in ASCII order even though its signer
  hash sorts first in binary.

| Account | Mainnet address | Testnet address |
| ------- | --------------- | --------------- |
| Member 0 | `SQ18FJXVR1SANRV9CSNVQJHHGZHS0Y8JRWQWFGBQR` | `SV18FJXVR1SANRV9CSNVQJHHGZHS0Y8JRWPVP30WP` |
| Member 1 | `SQ246N1DZAEC16K3MX12JHY3VMTNRTAP1P62G2A88` | `SV246N1DZAEC16K3MX12JHY3VMTNRTAP1P52HS2XE` |
| Member 2 | `SQ2SHDMEFMNSXB1E811M2NWT41CGNGQRNQ2M4F3N2` | `SV2SHDMEFMNSXB1E811M2NWT41CGNGQRNQ3KA152B` |
| 2-of-3 | `SR3PMN3X330CD46375Z1ZV4DGQ0ZNMFKBNWBRQPNM` | `SW3KYX5805E2A4Q6G4977ZA0JSEHYAPKWXTMTBRK4` |
| 44 + ECDSA | `SQNDGW64G63S8WVVZTNPN6TYJHY1WR6EFHRCBE7W` | `SVNDGW64G63S8WVVZTNPN6TYJHY1WR6EFHFFQANN` |
| 44 + 65 | `SQ20RB9J239AX0M17HCP8DGEG8W3RQE7VX5R93B5` | `SV20RB9J239AX0M17HCP8DGEG8W3RQE7VWEYAVG3` |
| 44 + 65 + ECDSA | `SQ3K6CQ23T2FRVYQNYXX1VRQPBGA79X99C5HXJ73B` | `SV3K6CQ23T2FRVYQNYXX1VRQPBGA79X99C4P6WQ25` |
| 2-of-2 | `SR36T8J9G9QK6CNPFEPD95KRVZEG8QWNJTQX598PR` | `SWSTHSH0CZ5NFP4X4VZA21RQDB1VJ1S4731F6J28` |

The network version in each member address changes the multisig policy
hash.

| Network | 2-of-3 signer | 2-of-2 signer |
| ------- | ------------- | ------------- |
| Mainnet | `ed4a8fa31818d218672fc3fd91b0b83f5a3e6baf` | `cda449304de66656cf759a92cf1bfba08bf2b2d5` |
| Testnet | `e7ee95002b84a25cd0224e7fa812cba3e55a7cee` | `33a8e62067cb57d89d26fea107176ac3b9072438` |

## Standard transactions

For each origin below, construct a standard mainnet STX transfer (chain ID
`0x00000001`) of 1 µSTX to `SP000000000000000000002Q6VF78`. Use nonce 7,
a fee of 20,000 µSTX, anchor mode `0x03`, post-condition mode `0x02`, no
post-conditions and a memo of 34 zero bytes.

| Origin | Signing member indices | `presign-sighash` | Signed transaction size (bytes) |
| ------ | ---------------------- | ----------------- | ------------------------------: |
| Member 0 | — | `d689ba478a84e83df182398cec68e73da6cddae386892fa4110019edbce718ab` | 5,408 |
| Member 1 | — | `8932b2fbb7ebd36f0e172e0711fe1c6e536298925ed841eac04634b4fb8a448f` | 3,879 |
| 2-of-3 | 0 and 2 | `4690cc1d35839c1a67a35770433e1b30c9d6f3d0913d97cd3861d2f79aca14d6` | 9,334 |
| 44 + ECDSA | — | `6844bbce2114190c4a2f4c272e19bbb89a85dbc12fa9a2d42e572534791cdc37` | 3,981 |
| 44 + 65 | — | `c53fc303da0654ad59492b5941995b5cce0045b5b161e6122e10bb63aebd34c5` | 9,144 |
| 44 + 65 + ECDSA | — | `229ef001c16169b9ad3a9bf7fd0c31977d19cca4b0926cac5dc92b19f0717112` | 9,246 |
| 2-of-2 | 0 and 1 | `114b8958c608ecb4d0b8b5e29091f5a8fefffc0537953fda4953656ae08f9364` | 9,393 |

The verifier MUST reject each of the following cases. For changes to
a policy, recompute the outer policy length, signer and signing digest
before signing the modified transaction.

- Use an empty `AuthPolicy`, an ECDSA-only policy or a policy with
  both ML-DSA-44 keys from members 1 and 2.
- In member 1's policy, replace `00 01 05 20` with `01 00 05 20`
  (reversed identifier) or `00 01 20 05` (reversed length).
- Change the length of member 1's key from `05 20` to `05 21` and
  append a zero byte to the key.
- Append `ff ff 00 01 00` to member 1's policy. The identifier
  `0xffff` is unassigned in Phase 1.
- In the 44 + 65 policy, place the `0x0002` key before the `0x0001` key,
  even if the signatures follow the same order.
- In the three-key transfer, omit a signature, duplicate a signature
  or swap two signatures.
- Omit either signature from the hybrid entry in the 2-of-2 transfer.
- Supply only the hybrid entry in the 2-of-2 transaction. Its two
  signatures satisfy just one member.
- In the 2-of-3 policy, replace member 1 with its testnet address and
  sort the addresses again. Even with valid signatures from both mainnet
  members, the policy contains an address on the wrong network.

## Clarity functions

The verification functions MUST return the expected result for every
`ML-DSA-44`, `ML-DSA-65` and `ML-DSA-87` external, pure test case in the
NIST ACVP [`ML-DSA-sigVer-FIPS204`] vectors, passing each case's context.

| Call | Result |
| ---- | ------ |
| `(shake128 0x u32)` | `0x7f9c2ba4e88f827d616045507605853ed73b8093f6efbc88eb1a6eacfa66ef26` |
| `(shake256 0x616263 u32)` | `0x483366601360a8771c6863080cc4114d8db44530f8f1e1ee4f94ea37e78b5739` |
| `(shake256 0x616263 u20)` | `0x483366601360a8771c6863080cc4114d8db44530` |
| `(bit-and 0xff00 0x0ff0)` | `(some 0x0f00)` |
| `(bit-or 0xff00 0x0ff0)` | `(some 0xfff0)` |
| `(bit-xor 0xff00 0x0ff0)` | `(some 0xf0f0)` |
| `(bit-xor 0xff 0x0f 0xf0)` | `(some 0x00)` |
| `(bit-xor 0xff 0xffff)` | `none` |
| `(bit-xor 0x 0x)` | `(some 0x)` |
| `(bit-not 0xff00)` | `0x00ff` |

### Buffer shifts and rotations

Use `0x808103` as the first argument in each row. The results MUST be
the same when the buffer and count are passed through function parameters
of types `(buff 4)` and `uint`. The buffer's actual width is 24 bits.

| Count | `bit-shift-left` | `bit-shift-right` | `bit-rotate-left` | `bit-rotate-right` |
| ----- | ---------------- | ----------------- | ----------------- | ------------------ |
| `u0` | `0x808103` | `0x808103` | `0x808103` | `0x808103` |
| `u1` | `0x010206` | `0x404081` | `0x010207` | `0xc04081` |
| `u8` | `0x810300` | `0x008081` | `0x810380` | `0x038081` |
| `u9` | `0x020600` | `0x004040` | `0x020701` | `0x81c040` |
| `u23` | `0x800000` | `0x000001` | `0xc04081` | `0x010207` |
| `u24` | `0x000000` | `0x000000` | `0x808103` | `0x808103` |
| `u25` | `0x000000` | `0x000000` | `0x010207` | `0xc04081` |
| `u129` | `0x000000` | `0x000000` | `0x020701` | `0x81c040` |
| `u18446744073709551616` | `0x000000` | `0x000000` | `0x038081` | `0x810380` |

The following columns give the buffer and count for inputs of 0, 1 and
17 bytes.

| Function | `0x u1` | `0x81 u7` | `0x0102030405060708090a0b0c0d0e0f1011 u128` |
| -------- | ------- | --------- | ------------------------------------------- |
| `bit-shift-left` | `0x` | `0x80` | `0x1100000000000000000000000000000000` |
| `bit-shift-right` | `0x` | `0x01` | `0x0000000000000000000000000000000001` |
| `bit-rotate-left` | `0x` | `0xc0` | `0x110102030405060708090a0b0c0d0e0f10` |
| `bit-rotate-right` | `0x` | `0x03` | `0x02030405060708090a0b0c0d0e0f101101` |

The type checker MUST reject `(bit-rotate-left u1 u2)` and
`(bit-rotate-right 0xff 1)`. Rotations require a buffer and a `uint`.

[`ML-DSA-sigVer-FIPS204`]: https://github.com/usnistgov/ACVP-Server/tree/master/gen-val/json-files/ML-DSA-sigVer-FIPS204

# Open questions

- **Address length.** Should new addresses use 256-bit policy hashes?
  This would increase collision resistance but require changes to the
  20-byte signer field and Clarity principals.
- **Signature algorithms.** Should hybrid policies also allow ECDSA over P-384 or P-521?
- **Account migration.** Should existing accounts be able to set or
  update their `AuthPolicy` without changing their address? How would
  an account authorize the first update if its ECDSA key is compromised?
- **Sponsorship.** Should Phase 1 support sponsored transactions with
  either new mode? How should the sponsor commit to the completed origin
  when only one party uses a new mode?
- **Verification cost.** Should consensus limit the number of multisig
  members or signatures per transaction? Stacks Core's [mempool fee check]
  accounts for transaction size but runs after signature verification.

- **Clarity parameter sets.** This draft includes `ml-dsa-87-verify`
  for contracts that want the larger margin, although
  [accounts](#post-quantum-algorithms) defer ML-DSA-87. Should Clarity
  keep it, or match the account algorithms?
- **Domain separation.** Transactions sign a 32-byte digest with an
  empty context. A contract that accepts empty-context signatures over
  32-byte messages shares that domain. Should transactions use a fixed,
  non-empty context instead?
- **SHAKE output limit.** Is 4,096 bytes the right maximum for
  `output-length`?

[mempool fee check]: https://github.com/stacks-network/stacks-core/blob/4.1.0/stackslib/src/chainstate/stacks/db/blocks.rs#L6613-L6629

# Potential Phase 2 items

A second phase could introduce weighted multisig using the reserved
hash mode and address any [open questions](#open-questions) deferred
from Phase 1.
