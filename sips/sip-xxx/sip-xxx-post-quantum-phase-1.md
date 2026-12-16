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
publishing their authorization policies. It also adds Clarity functions
that verify ML-DSA signatures and compute SHAKE hashes, so contracts can
check post-quantum signatures and derive the new addresses.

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

Each new individual account uses one ML-DSA key. To create a multisig
account, members exchange their individual addresses and agree on a
threshold. Only members who sign need to reveal their public keys.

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

An `AuthPolicy` contains one public key and requires one signature.
A `MultisigAuthPolicy` lists *N* distinct individual addresses and a
threshold *M*. At least *M* members must sign. Each address counts once.

```rust
struct AuthPolicy {
    algorithm: SignatureAlgorithm,
    public_key: Vec<u8>,
}

// Variants MUST remain in ASCII order by serialized identifier.
// Check this at compile time or in a unit test to avoid sorting at runtime.
enum SignatureAlgorithm {
    MlDsa44,
    MlDsa65,
}

struct MultisigAuthPolicy {
    threshold: u16,
    members: Vec<StacksAddress>,
}
```

### Key and signature encodings

Each algorithm has a permanent ASCII identifier.

| `SignatureAlgorithm` | Identifier |
| -------------------- | ---------- |
| `MlDsa44` | `ml-dsa-44` |
| `MlDsa65` | `ml-dsa-65` |

Public keys and signatures MUST use `pkEncode` and `sigEncode` from
[FIPS 204] for the indicated parameter set. Signers and verifiers MUST
use pure `ML-DSA.Sign` and `ML-DSA.Verify` with an empty context. The
message is the 32 raw bytes of [`presign-sighash`](#signing-and-verification).

### Canonical serialization

Both policies serialize to ASCII with no whitespace, trailing comma or
terminating byte. Adding or deprecating an algorithm MUST leave the
serialized bytes of every existing policy unchanged. Verifiers MUST
reject noncanonical encodings and unknown algorithms.

#### Individual accounts

```text
stacks-auth-policy-v1,<identifier>:<public_key>
```

Encode the public key as lowercase hexadecimal, preserving leading zero
bytes and omitting the `0x` prefix. The key MUST be valid for the named
algorithm. New identifiers MUST match `[a-z0-9-]+` and MUST never reuse
an existing or retired identifier.

#### Multisig accounts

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

The input is the [canonical serialization](#canonical-serialization)
without a length prefix. The output length is in bits.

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
| Signature entries | One entry per signer, encoded as described below |

- **Individual.** The single entry is the fixed-length signature for the
  key in the `AuthPolicy`.
- **Multisig.** Each entry contains a 4-byte member index, the member's
  `AuthPolicy` with a 4-byte length prefix, and the fixed-length signature
  for that key. Indices start at zero in canonical address order. Only
  members who sign supply their individual policies.

Decoders MUST check lengths and counts against the remaining transaction
bytes before allocating memory. Each policy MUST consume exactly its
declared length.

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
indicated mode and check that its hash matches the signer. It MUST reject
the transaction if any check fails.

- **Individual.** Require exactly one [signature](#key-and-signature-encodings)
  and verify it against the key in the policy.
- **Multisig.**
  1. Require at least *M* and at most *N* entries. Member indices MUST
     be in range and strictly increasing.
  2. For each entry, validate the member's `AuthPolicy` and derive its
     individual address on the transaction's network. It MUST match the
     address at the indicated index.
  3. Verify every signature against the key in its member's policy,
     including signatures beyond the threshold.

## Clarity functions

Clarity 8 adds five built-in functions. The verification functions use
the same ML-DSA implementation as [transaction verification](#signing-and-verification).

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

### Runtime cost

Each function has its own cost function. For the verification functions
the input is the length of `message` in bytes. For the SHAKE functions
it is the length of `data` plus `output-length`. Both costs are linear.
The constants are still open and will be set by benchmarking the
reference implementation.

[FIPS 202]: https://doi.org/10.6028/NIST.FIPS.202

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

Existing accounts keep their addresses and spending rules. To migrate,
users must move assets while their ECDSA keys are secure. A first spend
exposes the public key before confirmation. If an attacker can recover
the private key in that interval, they can sign a competing transaction.

Rotating a key changes the individual address. Replacing a member or
changing the threshold changes the multisig address. Assets and contract
privileges stay with the old principal.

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

The five [Clarity function](#clarity-functions) names are reserved in
contracts published with Clarity 8. Contracts published with earlier
versions are unaffected.

[SIP-015]: ../sip-015/sip-015-network-upgrade.md
[SIP-018]: ../sip-018/sip-018-signed-structured-data.md
[admitting transactions to the mempool]: https://github.com/stacks-network/stacks-core/blob/4.1.0/stackslib/src/chainstate/stacks/db/blocks.rs#L6464-L6474

## Wallet support

Recovery from a seed phrase depends on the wallet's key derivation
method and paths. Wallets should document both so other implementations
can try each supported algorithm at each candidate path.

Wallets should dedicate account keys to Stacks transactions and compute
the signing digest from the transaction they display. Signing arbitrary
32-byte messages with the same key could authorize a transaction.

For multisig accounts, wallets should take three steps before funding.

1. Have each member verify the threshold, the full set of addresses and
   the resulting multisig address.
2. Back up the threshold and member addresses. A spending transaction
   reveals the full policy, but an unused account may have no on-chain
   record of its members.
3. Check that a transaction with the multisig policy, *M* individual
   policies and *M* signatures fits within the [transaction size limit].
   If the members' algorithms are unknown, use the largest supported
   keys and signatures for this check.

Wallets should omit redundant signatures. Removing one can change the
transaction ID while leaving the spend valid.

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

The following seeds are public and MUST NOT be used to secure funds.

## Addresses

Generate each individual key with `ML-DSA.KeyGen_internal` from [FIPS 204].
Repeat the indicated seed byte 32 times.

| Member index | Algorithm | Seed byte | Signer |
| -----------: | --------- | --------- | ------ |
| 0 | ML-DSA-65 | `0x00` | `576feb4b0c924b79c70a9504e98a4ac8bd3884c4` |
| 1 | ML-DSA-44 | `0x00` | `f5e64206fc2988772be369340d6e1349dbf918e5` |
| 2 | ML-DSA-44 | `0x01` | `0ed985b117fcf4619b2d2a0c1fa8ef0d4447351e` |

On each network, use the three addresses in the order shown to create
a 2-of-3 multisig. Member 2 sorts last by ASCII address even though its
signer hash sorts first in binary.

| Account | Mainnet address | Testnet address |
| ------- | --------------- | --------------- |
| Member 0 | `SQ1BPZTTB1J94PYE71AAG9TCA9B4BTE44RGDDH6A6` | `SV1BPZTTB1J94PYE71AAG9TCA9B4BTE44RJS6AM5B` |
| Member 1 | `SQ3TYCGG6ZGMRGXSBWDMK83BE2D4XQY8RWPAT4ZCD` | `SV3TYCGG6ZGMRGXSBWDMK83BE2D4XQY8RWQKK5H00` |
| Member 2 | `SQ7DK1DH2ZYF8RCV5MN0R7X8XW6M8HSN3RD5X5D6` | `SV7DK1DH2ZYF8RCV5MN0R7X8XW6M8HSN3RSZ5Q0C` |
| Multisig | `SR1Z8T9M68VG05VNCX68Z1D7NW5W6059R7MR9502Y` | `SW16GM3BC7VRVX2YMXJ8TXC7JCJDXHFVK6NYS7RPZ` |

The network version in each member address changes the multisig policy
hash.

| Network | Multisig signer |
| ------- | --------------- |
| Mainnet | `7e8d268646e002eeace991f0b4f5e1786015383d` |
| Testnet | `4d0a0d6c3ef1be8bd4ec91aeb0f2649bd8bf7335` |

## Standard transactions

For each origin below, construct a standard mainnet STX transfer (chain ID
`0x00000001`) of 1 µSTX to `SP000000000000000000002Q6VF78`. Use nonce 7,
a fee of 20,000 µSTX, anchor mode `0x03`, post-condition mode `0x02`, no
post-conditions and a memo of 34 zero bytes.

| Origin | Signers | `presign-sighash` | Signed transaction size (bytes) |
| ------ | ------- | ----------------- | ------------------------------: |
| Member 0 | 0 | `b74d0c8099950905063ae16ebcad42a1a8724cb3b017b41f2215255036dadc0f` | 7,367 |
| Member 1 | 1 | `332b797e2d8ef33ce51271b2ab928d40cb2d0190c085233866f1396d0c8a7979` | 5,198 |
| Multisig | 0 and 2 | `3eabdbf99a4f260997c4fcbbfaebe41930b3574a2a6bc9555c05fe7dd2b07261` | 12,611 |

As a negative test, replace member 1 with its testnet address, sort
the addresses again and recompute the mainnet multisig address. Even
with valid signatures from both mainnet members, the verifier MUST
reject the policy because the third address is on the wrong network.

## Clarity functions

The verification functions MUST return the expected result for every
`ML-DSA-44`, `ML-DSA-65` and `ML-DSA-87` external, pure test case in the
NIST ACVP [`ML-DSA-sigVer-FIPS204`] vectors, passing each case's context.

| Call | Result |
| ---- | ------ |
| `(shake128 0x u32)` | `0x7f9c2ba4e88f827d616045507605853ed73b8093f6efbc88eb1a6eacfa66ef26` |
| `(shake256 0x616263 u32)` | `0x483366601360a8771c6863080cc4114d8db44530f8f1e1ee4f94ea37e78b5739` |
| `(shake256 0x616263 u20)` | `0x483366601360a8771c6863080cc4114d8db44530` |

[`ML-DSA-sigVer-FIPS204`]: https://github.com/usnistgov/ACVP-Server/tree/master/gen-val/json-files/ML-DSA-sigVer-FIPS204

# Open questions

- **Address length.** Should new addresses use 256-bit policy hashes?
  This would increase collision resistance but require changes to the
  20-byte signer field and Clarity principals.
- **Signature algorithms.** Should `AuthPolicy` support ECDSA over P-384 or P-521?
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
