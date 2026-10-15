## Preamble

```
SEP: To Be Assigned
Title: Preferred Wallet Resolution
Author: Pamphile Roy <@tupui>
Status: Draft
Created: 2026-10-13
Updated: 2026-12-15
Version: 0.0.1
Discussion: https://github.com/orgs/stellar/discussions/2017
```

## Simple Summary

A standard for an account to indicate which wallet is used to sign for it, so
that an application given the address of the account can use this wallet
without presenting a wallet picker.

## Dependencies

- [SEP-18]
- [SEP-43]
- [SEP-60]
- [SEP-47] (optional)

## Motivation

[SEP-43] defines the methods an application can call on a wallet. [SEP-60]
defines how an application discovers the wallets which are present in the page.
In both cases, the user still has to select a wallet in a list, in every
application.

Card payments work differently. The user is sent to the application of their
bank without selecting it, because the card number identifies the bank.

An account can record which wallet is used to sign for it. An application which
is given the address of the account can then select this wallet directly.

## Abstract

This SEP defines how an account stores the URL of its wallet page, and how an
application uses it. `G` accounts use a data entry and `C` accounts expose a
contract function. The application opens the page and calls the methods of
[SEP-43] with `postMessage`. A wallet announced with [SEP-60] is used directly.

## Specification

### Wallet Record

The wallet record is the URL of the [wallet page](#wallet-page), e.g.
`https://wallet.example.com/connect`. It must use the `https` scheme and is at
most 64 bytes long, which is the maximum size of a data entry value. A value
which does not respect this format must be treated as if no record was set.

Wallets should publish this URL in their developer documentation.

### Wallet Label

The wallet label is an optional free-form text of at most 64 bytes, which users
can use to annotate their accounts. It has no meaning for applications, which
must display it as plain text.

### Data Entries

A `G` account stores the wallet record in a data entry named `config.wallet`,
following [SEP-18]. The wallet label is stored in a second data entry named
`config.wallet_label`. Both values are encoded in UTF-8.

The entries are set and removed with `ManageData` operations.

### Contract Interface

A `C` account implements the following interface. The storage layout is left to
the contract.

```rust
#[contracttype]
pub struct WalletInfo {
    pub wallet: Option<String>,
    pub label: Option<String>,
}

fn get_wallet(env: Env) -> WalletInfo;

fn set_wallet(env: Env, info: WalletInfo);
```

`get_wallet` must not require authorization, so that it can be read with a
simulation. Both fields are `None` when nothing is set.

`set_wallet` replaces both fields. It must require the authorization of the
account, and must fail if `wallet` is not a valid record or if `label` is
longer than 64 bytes.

The contract should emit an event when the record changes. It should also list
this SEP in its contract meta as defined in [SEP-47].

### Resolution

An application resolves an address to its wallet record using Stellar RPC only:

- for a `G` address, the two data entries are read with `getLedgerEntries`,
- for a `C` address, a call to `get_wallet` is simulated.

If there is no valid record, the application uses its usual wallet selection.

### Wallet Page

The application opens the wallet page in a new window. Browsers only allow this
as the direct result of a user action. The page must not be embedded in a
frame.

The application and the page communicate with `postMessage`:

```
page to application:  { channel, type: "ready" }
application to page:  { channel, type: "request", id, address, network, method, params }
page to application:  { channel, type: "submitted", id, txHash }
                      { channel, type: "response", id, result }
                      { channel, type: "response", id, error }
```

- `channel` is always `"stellar:connect:v1"`. Other messages are ignored.
- `ready` is sent by the page to its opener once it can receive requests.
- `id` is chosen by the application and is copied in the replies.
- `address` is the address of the account the application wants to use.
- `network` is the passphrase of the network on which the record was resolved.
- `method` is a method of [SEP-43], and `params` is the list of its arguments.
- `submitted` is sent before the page submits a transaction. If the page closes
  without a response, the application looks up `txHash` before sending the
  request again.
- `result` and `error` are the return value and the error of this method, as
  defined in [SEP-43].

The application must only send requests to the origin of the wallet record, and
must only accept messages which come from the window it opened and from this
origin. The page must only answer its opener, and must refuse requests from
another origin than the first request. It must display the origin of the
application to the user before any approval.

The page must refuse with error code `-3` a request whose `address` or
`network` differs from the first request, or from the `address` and
`networkPassphrase` options of the method.

`getAddress` returns the address of the request, or an error if the wallet
holds no signer for this account.

### Connection

Once the record is resolved, the application uses the first of the following
which is available:

1. a [SEP-60] provider announced in the page, whose `rdns` is the host of the
   wallet record in reverse order, e.g. `com.example.wallet` for
   `https://wallet.example.com/connect`,
2. the wallet page, if it sends `ready` within 10 seconds,
3. its usual wallet picker.

The record is a default choice. The application must display the host of the
wallet record before connecting, and must allow the user to select another
wallet, in which case the usual wallet picker is displayed.

The application must check that `getAddress` returns the address of the
account. Wallets commonly let the user select the account, so the two can
differ. If they do, the application must not use the wallet for this account.
The signer address returned by the signing methods of [SEP-43] is not checked,
as it can be a signer of a `G` account rather than the account itself.

### Setting the Record

Wallets should offer to set the record when an account is created, and should
allow users to change or remove it.

## Limitations

### Native Wallets

A wallet which only exists as a native application cannot answer from a web
page. It can be used through [SEP-60], in its in-app browser.

### Several Signers

An account can have several signers, held by different wallets or by different
people. The record names a single wallet. Collecting the signatures of the
other signers is out of scope. A service which coordinates such signatures can
resolve the record of each signer which is itself an account, and select its
wallet the same way.

### Muxed Addresses

`M` and `W` addresses identify payment destinations within an account. They are
not used to connect to a wallet and are out of scope.

## Design Rationale

### Storage on the Account

Stored on the account, the record can only be changed with the authorization of
the account, and anyone can read it without relying on a third party. `G`
accounts already have data entries and the `config` namespace of [SEP-18] is
meant for this. `C` accounts have no equivalent, which is why a contract
function is used.

The `home_domain` of the account was not used. It points to the [SEP-1]
`stellar.toml` of the account, is limited to 32 bytes and does not exist for
`C` accounts.

### URL of the Wallet Page

The record is the page the application opens. Applications do not need to keep
a list of wallets, and wallets keep the page they already have. A domain with a
fixed path would require wallets to serve a page at that path.

### Methods of SEP-43

Web wallets such as xBull, Albedo or GHOSTSIG already open a page and use
`postMessage`, each with its own messages. The messages of this proposal only
carry the methods of [SEP-43], so that a single integration works with all
wallets. Changes to [SEP-43], e.g. the support of `C` accounts, apply to the
wallet page without changing this proposal.

### Single Record

An account has a single record. The user can always select another wallet in
the application, so a list of wallets in order of preference is not needed.

### Relation with SEP-60

[SEP-60] states that an application must not select a provider based on the
information it announces, as any script in the page can announce anything.
Here, the record is read from the ledger, so a script in the page cannot change
it. The announced `rdns` is only used to find the provider of the recorded
wallet.

## Security Concerns

The record does not give any authority to an application or to a wallet. All
requests are still approved by the user in the wallet.

An attacker who is able to change the record can already act for the account. A
user could still be tricked into signing a transaction which sets the record to
another page. Displaying the host of the record before connecting lets the user
notice it.

The application opens a page whose URL is read from the ledger, only after a
user action and in its own window. Both the application and the page check the
origin of each message.

A provider announced with [SEP-60] can claim any `rdns`, so a script in the
page can announce the `rdns` of the record. This is not specific to this
proposal, and the same protections apply as in [SEP-60].

The record is public. Anyone can know which wallet is used by an account.
Wallets should inform users about this before setting the record.

## Changelog

- `v0.0.1`: Initial draft.

[SEP-1]: ./sep-0001.md
[SEP-18]: ./sep-0018.md
[SEP-43]: ./sep-0043.md
[SEP-47]: ./sep-0047.md
[SEP-60]: ./sep-0060.md
