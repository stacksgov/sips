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
It reserves derivation paths for post-quantum keys and introduces two
address hash modes, one for individual accounts and one for multisig.
Both allow users to receive assets before publishing their authorization
policy.

# Copyright

This SIP is made available under the terms of the BSD-2-Clause license,
available at https://opensource.org/licenses/BSD-2-Clause. This SIP's copyright
is held by the Stacks Open Internet Foundation.

# Introduction

Stacks transactions currently use ECDSA over secp256k1. Broadcasting a
transaction reveals the signer's public key. A sufficiently powerful
quantum computer could then [recover the private key][security].

While quantum hardware capable of these attacks may still be years away,
the primary reason to begin migrating now is the risk of a [classical attack
on 256-bit elliptic curves]. In their [December 5, 2026 joint statement],
Anthropic and OpenAI reported mathematical weaknesses in some widely used
cryptography and urged faster migration to post-quantum standards. They
did not identify the affected algorithms or confirm a practical attack
on secp256k1.

An individual account uses one post-quantum key. To create a multisig
account, members need only agree on a threshold and exchange their
individual addresses. Each member can then derive the same multisig
address without collecting the others' public keys.

[classical attack on 256-bit elliptic curves]: https://words.filippo.io/nsa-advisory/
[December 5, 2026 joint statement]: https://www.anthropic.com/news/joint-statement-cryptography

# Specification

## Post-Quantum Algorithms

We chose ML-DSA because it is standardized in [FIPS 204] and other
[blockchains](#related-work) have adopted it.

| Algorithm | Phase 1 | Classical strength (bits) | Signature size (bytes) | Reason |
| --------- | ------- | ------------------------: | ---------------------: | ------ |
| ML-DSA-44 | Included | 128 | 2,420 | Recommended default. The smallest keys and signatures in the family offer the classical security traditionally attributed to secp256k1 ECDSA. |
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
[FIPS 204] for the indicated parameter set. Use `ML-DSA.Sign` and
`ML-DSA.Verify` with the raw bytes of `presign-sighash` as the message
and an empty context.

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

1. Encode the threshold as an unsigned decimal integer without leading
   zeros. It MUST be between 1 and the number of members, inclusive, and
   fit in a `u16`.
2. Each member MUST be a complete, uppercase C32Check Stacks address,
   including the leading `S`, version and checksum. Verifiers MUST check
   the checksum, the 20-byte hash length and an exact match with the
   re-encoded address.
3. Each address MUST use the [individual account version](#address-hash-modes)
   for the transaction's network. This excludes legacy accounts, nested
   multisigs and addresses from other networks.
4. Members MUST appear in strictly increasing lexicographic order by the
   ASCII bytes of the full address. This excludes duplicates and gives
   each set of members and threshold a unique serialization.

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

Prepend `S` to the C32Check encoding of the [policy hash](#policy-hash)
using the version for the account type and network.

| Hash mode | Policy | Mainnet version | Testnet version |
| --------- | ------ | --------------- | --------------- |
| `0x08` | `AuthPolicy` | 23 (`SQ`) | 27 (`SV`) |
| `0x0d` | `MultisigAuthPolicy` | 24 (`SR`) | 28 (`SW`) |
| `0x1d` | Reserved for weighted multisig | — | — |

Both multisig modes preserve the [SIP-027] bits for multisig (`0x01`)
and non-sequential signing (`0x04`). Verifiers MUST reject mode `0x1d`
until a future SIP defines and activates it. For each new address version,
verifiers MUST accept only the assigned mode.

### Spending condition

Modes `0x08` and `0x0d` retain the [SIP-005] hash mode, signer, nonce
and fee fields. Append the following fields in order. All binary
integers are unsigned and big-endian.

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
bytes before allocating memory.

### Signing and verification

As in [SIP-027], members can sign in any order. Each signs the same
digest, which commits to the threshold and the full list of addresses
for a multisig spend.

For a standard transaction, compute the digest as follows.

1. Copy the transaction. In the copy, set the nonce, fee and signature
   count to zero and remove all signature entries. Preserve the policy
   and all other fields.
2. Compute `sighash` as the SHA-512/256 hash of the serialized copy.
3. Using the original fee and nonce, each encoded in eight bytes, compute
   `presign-sighash = SHA-512/256(sighash || 0x04 || fee || nonce)`.

The verifier MUST validate the policy for the indicated hash mode and
check that its hash matches the signer. It MUST then apply the following
rules and reject the transaction if any check fails.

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

# Related Work

[SIP-027] recommends sorting hex-encoded public keys so wallets can
reconstruct a multisig address without remembering key order. This SIP
requires a canonical order for member addresses for the same reason.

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
still secure. Contracts that hard-code a principal may have no way to
transfer its privileges.

Rotating an individual key changes the address. Replacing that address
in a multisig policy also changes the multisig address.

Clarity principals can already encode the proposed version bytes. At
activation, the [SIP-015] network checks in `is-standard`,
`principal-construct?` and `principal-destruct?` recognize 23 and 24 on
mainnet and 27 and 28 on testnet. This changes the results for those
versions even in deployed contracts. Nodes must also recognize the new
versions when [admitting transactions to the mempool].

[SIP-015]: ../sip-015/sip-015-network-upgrade.md
[admitting transactions to the mempool]: https://github.com/stacks-network/stacks-core/blob/4.1.0/stackslib/src/chainstate/stacks/db/blocks.rs#L6464-L6474

## Wallet support

To recover an individual address from a seed phrase, a wallet needs the
key derivation method, path and algorithm. It can try both supported
algorithms at each candidate path.

For multisig accounts, wallets should take three steps before funding.

1. Have each member verify the threshold, the full set of addresses and
   the resulting multisig address.
2. Back up the threshold and member addresses. The order can be
   reconstructed. A member's seed phrase alone cannot recover the other
   addresses. Once the account has spent funds, the policy is also
   available in the spending transaction.
3. Check that a transaction with the multisig policy, *M* individual
   policies and *M* signatures fits within the [transaction size limit].
   If the members' algorithms are unknown, use the largest supported
   keys and signatures for this check.

Wallets should omit redundant signatures. Removing one can change the
transaction ID while leaving the spend valid.

[transaction size limit]: https://github.com/stacks-network/stacks-core/blob/4.1.0/stacks-codec/src/transaction.rs#L55-L56

# Activation

Modes `0x08` and `0x0d` require a hard fork. Nodes MUST reject transactions
using either mode before the activation epoch. Historical blocks retain
the rules of their epoch. The activation criteria and schedule are still
open.

# Reference Implementations

No reference implementation is included in this draft.

# Test vectors

## Addresses

Generate each individual key with `ML-DSA.KeyGen_internal` from [FIPS 204].
Repeat the indicated seed byte 32 times. These seeds are public and MUST
NOT be used to secure funds.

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

# Open questions

- **Address length.** Should new addresses use 256-bit policy hashes?
  This would increase collision resistance but require changes to the
  20-byte signer field and Clarity principals.
- **Account migration.** Should existing accounts be able to set or
  update their `AuthPolicy` without changing their address? How would
  an account authorize the first update if its ECDSA key is compromised?
- **Sponsorship.** Should Phase 1 support sponsored transactions with
  either new mode? How should the sponsor commit to the completed origin
  when only one party uses a new mode?
- **Verification cost.** Should consensus limit the number of multisig
  members or signatures per transaction? Stacks Core's [mempool fee check]
  accounts for transaction size but runs after signature verification.

[mempool fee check]: https://github.com/stacks-network/stacks-core/blob/4.1.0/stackslib/src/chainstate/stacks/db/blocks.rs#L6613-L6629

# Potential Phase 2 items

A second phase could introduce weighted multisig using the reserved
hash mode and address any [open questions](#open-questions) deferred
from Phase 1.
