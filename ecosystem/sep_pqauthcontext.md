## Preamble

```
SEP: To Be Assigned
Title: Context Strings for Post-Quantum Soroban Authorization Signatures
Author: Lucky Nweke (@kingfavourjudah)
Status: Draft
Created: 2026-12-29
Updated: 2026-12-30
Version: 0.1.0
Discussion: https://github.com/orgs/stellar/discussions/2091
```

## Simple Summary

This SEP defines which FIPS 204 context string a signer and a contract use for
ML-DSA signatures in Soroban authorization, and how contracts choose and
migrate the context for each key. The same rules apply to SLH-DSA, which also
takes a context string.

## Dependencies

- CAP-0087, which adds ML-DSA signature verification host functions.
- CAP-0046-02, for the definition of contract IDs.
- CAP-0071-02, which adds the address-bound credential type
  `SOROBAN_CREDENTIALS_ADDRESS_V2`.
- SEP-0053, for off-chain message signing.

## Motivation

Since Protocol 30, account contracts can verify ML-DSA signatures in
`__check_auth`. Every verification takes a context string: a domain separator
chosen by the signer, which the verifier must pass identically. There is no
convention for which context a Soroban authorization signature uses, and the
deployed contracts have diverged:

- Of the 20 Mainnet Wasms that import the ML-DSA verification host functions
  (as indexed in stellar-experimental/contract-wasms), 13 pass an empty
  context. These include the most widely deployed one.
- The other 7 pass a fixed tag. The tags that could be read are all different
  (`manatee-wallet/v1`, `nido-mldsa-v1`, `steq/v1`), and further tags are in
  use on Testnet (for example `flint-orbit-v1`).

This causes two problems.

1. **Domain separation.** With an empty context, a signature from the same key
   over the same 32 bytes in any other application is also a valid Soroban
   authorization. Post-quantum keys are large and slow to generate and
   register, which makes reuse of one key across applications likely.
2. **Interoperability.** A wallet or hardware signer cannot sign for an account
   contract without knowing that contract's private convention. Each account is
   tied to its own signing software, and a hardware signer cannot offer generic
   post-quantum support for Soroban authorization.

## Abstract

This SEP:

- defines a standard context string for signatures over the unmodified
  `signature_payload` that the host passes to `__check_auth`;
- ties every other context string to a signed format and its version, not to
  the project that deploys the contract, and lists known formats;
- gives rules for messages that contracts verify outside `__check_auth`;
- requires that a key's context be fixed by the contract, never by the
  submitter, and that a contract accept only one context for a key in
  `__check_auth`;
- defines how existing keys migrate from the empty context or a private tag.

## Specification

The key words "MUST", "MUST NOT", "SHOULD", "SHOULD NOT" and "MAY" are to be
interpreted as described in RFC 2119.

### Scope

This SEP applies to signature schemes whose verification takes a context
string: ML-DSA (FIPS 204) and SLH-DSA (FIPS 205). A context string is encoded
as ASCII bytes. Context strings do not name the signature scheme, because the
key and the host function already determine it.

### Context strings are tied to the signed format

A context string identifies what was signed and in which version of that
format. It MUST NOT identify the project, wallet or contract that uses the
format. Every contract that verifies signatures over the same format MUST use
the same context string. A change to the format MUST change the version in the
context string.

### Raw authorization payload

A signature over the unmodified 32-byte `signature_payload` that the host
passes to `__check_auth` MUST use the context:

```
stellar-soroban-auth/v1
```

The payload already commits to the network ID, the invocation tree, a nonce and
an expiration ledger, so the context does not repeat them.

The payload includes the account's address only with the address-bound
credential type `SOROBAN_CREDENTIALS_ADDRESS_V2` (CAP-0071-02). Wallets SHOULD
use that credential type when signing for an account contract that verifies a
post-quantum key. See
[Shared keys and older credentials](#shared-keys-and-older-credentials).

### Derived authorization formats

Some account contracts have signers sign a value derived from
`signature_payload` instead of the payload itself, for example a hash that also
covers the account address and the IDs of the rules being applied. Each such
format:

- MUST have its own context string, different from the raw payload context;
- MUST be defined once and shared by every contract that verifies the same
  format;
- MUST name the version of the format, so that a change to the signed bytes
  changes the context;
- SHOULD be listed in the [Format Registry](#format-registry).

A signature over a derived format can then never be accepted as one over the
raw payload, and the reverse.

### Messages verified outside `__check_auth`

A contract that verifies a signature over its own message in a regular
function, not in `__check_auth`, MUST use a context string for that message
format. It MUST NOT use any of the authorization contexts defined or listed in
this SEP.

The message MUST cover the contract's own address. It SHOULD also cover:

- the action and its arguments;
- a nonce or another replay guard.

A contract ID is derived from a preimage that includes the network ID
(CAP-0046-02), so a message that covers the contract's own address does not
need to include the network ID. Including the network ID instead of the address
is not sufficient: another contract on the same network that uses the same key
and message format could accept the message.

Where possible, such a function SHOULD instead call `require_auth` on an
account contract that verifies the key in `__check_auth`. The signer then signs
the standard `signature_payload` with the raw payload context, and any wallet
that implements this SEP can sign it. That account contract SHOULD be dedicated
to this purpose, so that its key cannot authorize anything else.

### Off-chain messages

This section covers only messages that a key signs directly, as in SEP-0053. A
message signed directly with a post-quantum key MUST use a context string
different from every authorization context. This SEP reserves:

```
stellar-signed-message/v1
```

A scheme in which a contract account signs a message through `require_auth` (as
proposed in discussion #2045) produces an authorization signature. That
signature follows the authorization rules of this SEP, not this section.

### Choosing the context for a key

A contract MUST fix the context for a key in one of these ways:

- as a constant in the contract's own code;
- stored with the key in the contract's state;
- fixed by the verifier contract registered for the key.

A contract MUST NOT read the context from the signature data, from function
arguments or from any other value the submitter controls.

### One context per key

In `__check_auth`, a contract MUST NOT accept more than one context for the
same key. This applies across all of the contract's authorization paths,
including:

- trying a second context in the same call;
- calling a separate verifier contract with `try_call` and, after a failure,
  trying another context or another verifier;
- registering the same key under two verifiers that fix different contexts.

The host does not enforce this rule, so contracts MUST.

A contract that also verifies messages outside `__check_auth` with the same key
uses one context for `__check_auth` and one context for each other message
format it verifies, as required by
[Messages verified outside `__check_auth`](#messages-verified-outside-__check_auth).
Each of those contexts MUST be distinct, and for each message format the
contract MUST NOT accept more than one context for the same key.

The rule applies to the key, not to the signer entry. In accounts that identify
a signer by the pair (verifier, key), the same key registered under two
verifiers counts as one key for this rule.

### New signers

A contract that implements this SEP MUST accept only the context listed for its
format when it adds a key: the raw payload context for contracts that verify
the raw payload, or the listed context for a derived format.

Until a derived format is listed in the [Format Registry](#format-registry), a
contract that verifies it MUST use a context string that names the format and
its version, and SHOULD propose that string for the registry.

### Migrating existing keys

Keys already registered with the empty context or with a private context MAY
keep working until they are migrated.

To migrate a key, a contract adds the entry with the new context and removes
the entry with the old one. A contract that is new or upgraded to implement
this SEP MUST support doing both in a single transaction. An existing contract
that cannot do both in one transaction MAY do them in two. In that case both
contexts are accepted between the two transactions, so the old entry SHOULD be
removed as soon as possible.

### SDK and documentation

SDK documentation SHOULD recommend the contexts in this SEP instead of
describing the empty context as the default. SDKs SHOULD expose them as named
constants.

### Format Registry

| Format                                                                  | Context string              | Defined by                     |
| ----------------------------------------------------------------------- | --------------------------- | ------------------------------ |
| Raw `signature_payload` passed to `__check_auth`                        | `stellar-soroban-auth/v1`   | This SEP                       |
| Off-chain message signed directly with a key (SEP-0053 style)           | `stellar-signed-message/v1` | This SEP                       |
| OpenZeppelin smart account `AuthDigestPreimage` digest (version T.B.D.) | To be assigned              | OpenZeppelin stellar-contracts |

Further formats are added by amending this table. A format entry names the
exact bytes signed, the version of the format and a context string versioned
with the format.

The OpenZeppelin digest entry is a placeholder. Its context string and the
version of the preimage it covers are to be confirmed with the maintainers of
that format, because the preimage has changed between releases.

## Design Rationale

### Tie the context to the format, not the project

If each project chose its own context, every contract built on the same derived
format would use a different string, even though the signed bytes are the same.
Signers would again need per-project knowledge. Naming the format gives one
string per format, however many projects use it.

### Scheme-neutral strings

The key and the host function already fix the algorithm. A scheme-neutral
string lets SLH-DSA, or a later scheme that takes a context, reuse the same
convention without a new SEP.

### No dual acceptance during migration

Accepting both the empty context and the standard context for the same key
leaves the gap open: an empty-context signature over the same 32 bytes, made
elsewhere with the same key, still passes. Because verification traps on a
failure, the only ways to accept both are to let the signature data choose the
context, or to retry through `try_call`. Either way the submitter can pick the
empty context. Fixing the context for each key in the contract and migrating
one key at a time lets accounts close the gap on their own schedule. Requiring
new contracts to support the swap in one transaction means the old and new
contexts are never both accepted.

### The contract's address instead of the network ID

A contract's address already commits to the network, and it also separates the
contract from every other contract on the same network. The network ID alone
does not separate contracts on the same network, so this SEP requires the
address.

### The registry stays in this SEP

While the list of formats is short, keeping it in this SEP gives wallet and
hardware signer implementers one document to follow. It can move to a separate
registry if it grows.

### No dependency on network-level signature tags

Discussion #2057 proposes domain-separated tags for transaction signatures. The
current draft of the resulting CAP-0091 signs the existing transaction hash and
defines no new tag, so there is no network-level naming convention to align
with yet. If one is defined later, a later version of this SEP can align with
it.

### A SEP instead of SDK guidance alone

Wallets and hardware signers need one fixed string to build against. SDK
guidance would change the default for new contracts, but would not give signers
a reference for formats and versions.

### Open questions

- Which other derived formats in use today should be added to the registry, and
  under what names?

## Security Concerns

### Empty-context keys stay exposed until migrated

A key on the empty context remains usable for any application that signs the
same 32 bytes with that key. Accounts SHOULD migrate such keys and SHOULD NOT
reuse post-quantum keys across applications.

### Fallback through other contracts

A contract that accepts more than one context for a key, through any path,
undoes the protection this SEP provides. Implementations SHOULD test that a
signature made with any context other than the key's fixed context is rejected
on every verification path.

### Duplicate entries for one key

If migration adds the new entry but fails to remove the old one, the key stays
exposed through the old context. Contracts that are new or upgraded MUST
support the addition and removal in one transaction, as described in
[Migrating existing keys](#migrating-existing-keys).

### Shared keys and older credentials

With the older credential type `SOROBAN_CREDENTIALS_ADDRESS`, the
`signature_payload` does not include the account's address. If two accounts
share a key and the invocation does not otherwise name the account, a signature
for one account can be replayed on the other. The context string does not
prevent this. Wallets SHOULD use `SOROBAN_CREDENTIALS_ADDRESS_V2`, and keys
SHOULD NOT be shared across accounts.

## Changelog

- `v0.1.0`: Allow a constant in the contract's code as the context source.
  Scope the one-context rule to `__check_auth` plus one context per other
  message format. Require new contracts to support migration in one
  transaction. Require the contract's address in messages verified outside
  `__check_auth`. Recommend address-bound credentials (CAP-0071-02). Limit the
  off-chain section to messages signed directly with a key. Keep the registry
  in this SEP and add a placeholder for the OpenZeppelin digest. Drop the
  dependency on #2057 naming.
- `v0.0.1`: Initial draft.
  [#2099](https://github.com/stellar/stellar-protocol/pull/2099)
