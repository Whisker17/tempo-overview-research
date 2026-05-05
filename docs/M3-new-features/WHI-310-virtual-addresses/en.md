# [Section] Virtual Addresses, Subscription Pattern & Enhanced Access Keys

## Executive Summary

Tempo's virtual-address feature is a protocol/TIP-1022 deposit-forwarding primitive for TIP-20 tokens, while the subscription story is best understood as an application or wallet pattern built from enhanced access keys, periodic spending limits, scoped calls, expiry, and optional scheduled transaction windows. Official sources call access keys a native primitive and market subscriptions as an enabled billing flow, but they do not define "Subscriptions" as a standalone protocol primitive; activation status also needs review because the Apr 27 enterprise blog says the capabilities are live on mainnet while [tips.sh](http://tips.sh) lists TIP-1011 and TIP-1022 as Testnet. \[Sources: [TIP-1022](https://docs.tempo.xyz/protocol/tips/tip-1022.md), [TIP-1011](https://docs.tempo.xyz/protocol/tips/tip-1011.md), [Subscriptions blog](https://tempo.xyz/blog/subscriptions-on-tempo), [Enterprise payments blog](https://tempo.xyz/blog/new-features-for-enterprise-payments), [tips.sh/1011](https://tips.sh/1011), [tips.sh/1022](https://tips.sh/1022)\]

## Source Map

| \# | Source | Description | Key Data Extracted | Confidence |
| -- | -- | -- | -- | -- |
| 1 | [docs llms.txt](https://docs.tempo.xyz/llms.txt) | Official docs index | Confirms relevant docs/TIP pages exist in official Tempo docs. | Verified |
| 2 | [Virtual addresses docs](https://docs.tempo.xyz/protocol/tip20/virtual-addresses.md) | Conceptual and operator guide | Virtual addresses are deposit aliases; master wallet receives balance; no sweep transaction; single SLOAD lookup; events preserve attribution. | Verified |
| 3 | [TIP-1022 docs](https://docs.tempo.xyz/protocol/tips/tip-1022.md) and [tips.sh/1022](https://tips.sh/1022) | Protocol specification and TIP registry status | Reserved address layout, registration PoW, transfer/mint path resolution, event invariants, non-TIP-20 limitations; status listed as Testnet. | Verified, with activation-status risk |
| 4 | [Virtual addresses guide](https://docs.tempo.xyz/guide/payments/virtual-addresses.md) | Developer walkthrough | Register master, derive virtual addresses offchain, transfer path, balance/event checks, production notes. | Verified |
| 5 | [Virtual addresses blog](https://tempo.xyz/blog/virtual-addresses) | Product positioning | Exchanges, ramps, neobanks, and financial institutions can issue unique deposit addresses without sweep transactions. | Verified for Tempo's claim |
| 6 | [TIP-1011 docs](https://docs.tempo.xyz/protocol/tips/tip-1011.md) and [tips.sh/1011](https://tips.sh/1011) | Enhanced access key spec and registry status | Periodic limits, call scoping, recipient scoping, reset behavior, contract-creation ban; status listed as Testnet. | Verified, with activation-status risk |
| 7 | [Account Keychain docs](https://docs.tempo.xyz/protocol/transactions/AccountKeychain.md) | Precompile specification | Access keys have expiry, spending limits, call scopes, revocation, and protocol-side enforcement. | Verified |
| 8 | [Authorize access keys guide](https://docs.tempo.xyz/guide/use-accounts/authorize-access-keys.md) | Developer guide | `period` in spending limits resets automatically and is used for subscriptions/recurring billing examples; best practices recommend scopes, expiry, and limits. | Verified |
| 9 | [Scheduled transactions guide](https://docs.tempo.xyz/guide/use-accounts/scheduled-transactions.md) | Transaction time-window guide | `validAfter` and `validBefore` are protocol-validated; signed scheduled transactions must still be stored and submitted offchain. | Verified |
| 10 | [Modern transactions docs](https://docs.tempo.xyz/learn/tempo/modern-transactions.md) | Product overview | Tempo Transactions group batching, fee sponsorship, configurable fee tokens, scheduled payments, and passkey auth as protocol-level transaction features. | Verified, with wording caveat |
| 11 | [Subscriptions blog](https://tempo.xyz/blog/subscriptions-on-tempo) | Product claim | Access keys support periodic spending limits; subscriptions are possible without repeated prompts or handing over full account control; fixed-period only, calendar periods future. | Verified for product claim |
| 12 | [Enterprise payments blog](https://tempo.xyz/blog/new-features-for-enterprise-payments) | Enterprise positioning | Subscription billing/auto-pay through enhanced access keys and deposit attribution/invoice reconciliation/multi-tenant wallet structures through virtual addresses. | Verified for product claim |
| 13 | [EIP-1337](https://eips.ethereum.org/EIPS/eip-1337) | Ethereum subscription proposal | EIP-1337 is a stagnant ERC proposal using signed subscription data and smart-contract execution rather than Tempo-native account authorization. | Verified |
| 14 | [Local code: primitives address.rs](https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/primitives/src/address.rs#L61-L94) | Tempo source, address helpers | `VIRTUAL_MAGIC = [0xFD; 10]`, bytes `[4:14]`, and `new_virtual(masterId,userTag)` layout. | Verified at commit `496fbbd` |
| 15 | [Local code: address_registry/mod.rs](https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/precompiles/src/address_registry/mod.rs#L76-L157) | Tempo source, registry precompile | Registration validates PoW/collisions and recipient resolution returns registered master or reverts. | Verified at commit `496fbbd` |
| 16 | [Local code: account_keychain/mod.rs](https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/precompiles/src/account_keychain/mod.rs#L136-L158) and [rollover code](https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/precompiles/src/account_keychain/mod.rs#L1086-L1166) | Tempo source, access-key limit state | Periodic state stores `remaining`, `max`, `period`, `period_end`; verification rolls over and decrements remaining limit. | Verified at commit `496fbbd` |

## Detailed Findings

### Key Findings

* Virtual addresses are a protocol/TIP-1022 primitive: a reserved 20-byte EVM address format that causes covered TIP-20 recipient paths to credit a registered master wallet rather than the literal virtual address. \[Sources: [TIP-1022](https://docs.tempo.xyz/protocol/tips/tip-1022.md), [Virtual addresses docs](https://docs.tempo.xyz/protocol/tip20/virtual-addresses.md)\]
* The address format is `masterId(4 bytes) | 0xFD...0xFD(10 bytes) | userTag(6 bytes)`, with the 48-bit `userTag` left to the operator for attribution. \[Sources: [TIP-1022](https://docs.tempo.xyz/protocol/tips/tip-1022.md), [local address.rs](https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/primitives/src/address.rs#L61-L94)\]
* Virtual-address forwarding removes sweep jobs for supported TIP-20 deposits: one master wallet is registered once, deposit addresses are derived offchain, and the TIP-20 precompile resolves the virtual recipient during the transfer/mint path. \[Sources: [Virtual addresses docs](https://docs.tempo.xyz/protocol/tip20/virtual-addresses.md), [TIP-1022](https://docs.tempo.xyz/protocol/tips/tip-1022.md), [address registry source](https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/precompiles/src/address_registry/mod.rs#L76-L157)\]
* Deposit attribution is event-based: the virtual address remains visible in two-hop `Transfer` events and its trailing `userTag` can be mapped to a customer, invoice, or internal routing record. \[Sources: [Virtual addresses docs](https://docs.tempo.xyz/protocol/tip20/virtual-addresses.md), [TIP-1022](https://docs.tempo.xyz/protocol/tips/tip-1022.md)\]
* Virtual addresses are deliberately narrow: forwarding applies only to TIP-20 transfer and mint paths, and non-TIP-20 tokens or non-aware protocol positions sent/minted to a virtual address may be stranded or irrecoverable. \[Sources: [TIP-1022](https://docs.tempo.xyz/protocol/tips/tip-1022.md), [Virtual addresses guide](https://docs.tempo.xyz/guide/payments/virtual-addresses.md)\]
* Enhanced access keys are the protocol/account primitive behind Tempo's subscription story: TIP-1011 adds periodic spending limits, target/function call scoping, and limited recipient scoping. \[Sources: [TIP-1011](https://docs.tempo.xyz/protocol/tips/tip-1011.md), [AccountKeychain docs](https://docs.tempo.xyz/protocol/transactions/AccountKeychain.md)\]
* The official subscription material describes a recurring-billing product flow enabled by access keys with periodic limits; it does not define "Subscriptions" as an independent protocol primitive. \[Sources: [Subscriptions blog](https://tempo.xyz/blog/subscriptions-on-tempo), [TIP-1011](https://docs.tempo.xyz/protocol/tips/tip-1011.md), [Authorize access keys guide](https://docs.tempo.xyz/guide/use-accounts/authorize-access-keys.md)\]
* Recurring limits currently support fixed time periods such as days or weeks, while calendar periods such as months are stated as future support in the official blog. \[Source: [Subscriptions blog](https://tempo.xyz/blog/subscriptions-on-tempo)\]
* Scheduled transactions provide protocol-validated time bounds via `validAfter` and `validBefore`, but the detailed guide says signed scheduled transactions must still be stored and submitted by the user, a service, or a contract. \[Source: [Scheduled transactions guide](https://docs.tempo.xyz/guide/use-accounts/scheduled-transactions.md)\]
* The Apr 27 enterprise blog says enhanced access keys and virtual addresses are live on mainnet, while [tips.sh](http://tips.sh) lists TIP-1011 and TIP-1022 as Testnet; activation status is therefore \[NEEDS VERIFICATION\]. \[Sources: [Enterprise payments blog](https://tempo.xyz/blog/new-features-for-enterprise-payments), [tips.sh/1011](https://tips.sh/1011), [tips.sh/1022](https://tips.sh/1022)\]

### Virtual Address Workflow

```mermaid
sequenceDiagram
  participant Operator
  participant Registry as Address Registry Precompile
  participant Sender
  participant TIP20 as TIP-20 Precompile
  participant Master as Registered Master Wallet
  participant Backend as Operator Ledger/Indexer

  Operator->>Registry: registerVirtualMaster(salt)
  Registry-->>Operator: masterId
  Operator->>Operator: derive virtualAddress = masterId + magic + userTag
  Sender->>TIP20: transfer(virtualAddress, amount)
  TIP20->>Registry: resolveRecipient(virtualAddress)
  Registry-->>TIP20: master wallet
  TIP20->>Master: credit balance
  TIP20-->>Backend: Transfer(sender -> virtual), Transfer(virtual -> master)
  Backend->>Backend: map userTag to customer/invoice
```

This workflow is verified by both docs and source: master registration is one onchain call, address derivation is offchain, the precompile resolves registered virtual recipients, and the operator maps event-visible `userTag` values for reconciliation. \[Sources: [Virtual addresses guide](https://docs.tempo.xyz/guide/payments/virtual-addresses.md), [TIP-1022](https://docs.tempo.xyz/protocol/tips/tip-1022.md), [address registry source](https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/precompiles/src/address_registry/mod.rs#L76-L157)\]

### Efficiency and Cost Compared With Traditional Deposit Addresses

| Dimension | Traditional per-customer address | Tempo virtual address |
| -- | -- | -- |
| Balance location | Funds first land in each customer deposit address and then need consolidation. \[Source: [Virtual addresses docs](https://docs.tempo.xyz/protocol/tip20/virtual-addresses.md)\] | Funds are credited directly to the registered master wallet during the TIP-20 transfer path. \[Source: [TIP-1022](https://docs.tempo.xyz/protocol/tips/tip-1022.md)\] |
| Sweep operations | Requires a separate sweep workflow and transactions for consolidation. \[Source: [Virtual addresses blog](https://tempo.xyz/blog/virtual-addresses)\] | No sweep transaction or second token movement is needed. \[Source: [Virtual addresses docs](https://docs.tempo.xyz/protocol/tip20/virtual-addresses.md)\] |
| State creation | Each real onchain deposit account can create persistent state and operational overhead. \[Source: [TIP-1022](https://docs.tempo.xyz/protocol/tips/tip-1022.md)\] | TIP-1022 says deposit addresses never create onchain state and avoid Tempo's 250,000 gas new-account cost. \[Source: [TIP-1022](https://docs.tempo.xyz/protocol/tips/tip-1022.md)\] |
| Attribution | Requires mapping many actual balances and sweep flows back to customer records. \[Source: [Virtual addresses blog](https://tempo.xyz/blog/virtual-addresses)\] | Attribution comes from the virtual address and `userTag` in events while the balance remains on the master wallet. \[Source: [Virtual addresses docs](https://docs.tempo.xyz/protocol/tip20/virtual-addresses.md)\] |
| Risk surface | Many live accounts or wallet endpoints need monitoring and operational controls. \[Source: [Virtual addresses blog](https://tempo.xyz/blog/virtual-addresses)\] | Fewer balance-holding accounts, but new UI/indexer risks exist because virtual aliases should not be treated as canonical holders. \[Source: [TIP-1022](https://docs.tempo.xyz/protocol/tips/tip-1022.md)\] |

### Subscription Mechanism: Primitive vs UX vs Application Pattern

| Layer | What is verified | Source |
| -- | -- | -- |
| Protocol/account primitive | Access keys and AccountKeychain enforce expiry, spending limits, periodic resets, call scopes, and recipient scopes. | [TIP-1011](https://docs.tempo.xyz/protocol/tips/tip-1011.md), [AccountKeychain docs](https://docs.tempo.xyz/protocol/transactions/AccountKeychain.md), [account_keychain source](https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/precompiles/src/account_keychain/mod.rs#L1086-L1166) |
| Wallet/account UX pattern | A user authorizes an access key once with limits, scopes, and expiry so subsequent charges can be signed without repeated passkey prompts. | [Authorize access keys guide](https://docs.tempo.xyz/guide/use-accounts/authorize-access-keys.md), [Subscriptions blog](https://tempo.xyz/blog/subscriptions-on-tempo) |
| Application billing pattern | A service uses the authorized key to pull funds on schedule within the per-period allowance, which enables SaaS, auto-pay, and metered billing flows. | [Subscriptions blog](https://tempo.xyz/blog/subscriptions-on-tempo), [Enterprise payments blog](https://tempo.xyz/blog/new-features-for-enterprise-payments) |
| Time-window primitive | `validAfter` and `validBefore` constrain when a signed transaction can execute, but the detailed guide says storage/submission remains offchain today. | [Scheduled transactions guide](https://docs.tempo.xyz/guide/use-accounts/scheduled-transactions.md) |
| Not verified as a standalone primitive | No official source read here defines a protocol object named `Subscription`; official language points to access keys and periodic limits as the primitives. | [TIP-1011](https://docs.tempo.xyz/protocol/tips/tip-1011.md), [Subscriptions blog](https://tempo.xyz/blog/subscriptions-on-tempo) |

Compared with credit-card subscriptions, Tempo's model is closer to revocable, scoped account authorization than card credential-on-file billing: the spending ceiling, period, token, expiry, target contract, selector, and recipient restrictions are protocol-enforced access-key constraints. \[Sources: [TIP-1011](https://docs.tempo.xyz/protocol/tips/tip-1011.md), [Subscriptions blog](https://tempo.xyz/blog/subscriptions-on-tempo)\]

Compared with EIP-1337, Tempo does not depend on a subscription-contract standard as the primary primitive. EIP-1337 is a stagnant ERC proposal where users sign subscription data that a recipient later submits to a customer smart contract; Tempo's documented pattern centers on native account authorization and AccountKeychain enforcement. \[Sources: [EIP-1337](https://eips.ethereum.org/EIPS/eip-1337), [TIP-1011](https://docs.tempo.xyz/protocol/tips/tip-1011.md), [AccountKeychain docs](https://docs.tempo.xyz/protocol/transactions/AccountKeychain.md)\]

### Enhanced Access Key Permission Model

```mermaid
graph TD
  Root[Root account key / passkey] --> Authorize[Authorize access key]
  Authorize --> Expiry[Expiry]
  Authorize --> Limits[Token spending limits]
  Limits --> OneTime[One-time limit]
  Limits --> Periodic[Periodic limit: max + period + period_end]
  Authorize --> Scopes[Allowed calls]
  Scopes --> Target[Target address]
  Target --> Selector[Function selector]
  Selector --> Recipient[Optional recipient/spender allowlist]
  Authorize --> Revocation[Root revokes or updates]
  Periodic --> Validation[Protocol validates each spend]
  Scopes --> PreExec[Pre-execution call-scope validation]
```

The model has two independent gates: spending limits must pass and call scopes must pass. TIP-1011 explicitly says both checks are independent and both must pass; the source code stores periodic state and rolls over the period before decrementing remaining allowance. \[Sources: [TIP-1011](https://docs.tempo.xyz/protocol/tips/tip-1011.md), [account_keychain source](https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/precompiles/src/account_keychain/mod.rs#L1086-L1166)\]

TIP-1011 also bans contract creation for transactions signed with access keys, regardless of whether the key is unrestricted or scoped, reducing privilege-escalation surface for delegated keys. \[Source: [TIP-1011](https://docs.tempo.xyz/protocol/tips/tip-1011.md)\]

### Security and Limitations

* Virtual address registrations are immutable at the protocol layer, and TIP-1022 recommends proxy/multisig patterns for operators who need key rotation without letting a blacklisted master rotate out of policy. \[Source: [TIP-1022](https://docs.tempo.xyz/protocol/tips/tip-1022.md)\]
* Unregistered virtual-format recipients make covered TIP-20 calls revert, so batch senders need pre-validation or per-transfer error isolation if they accept untrusted recipients. \[Source: [TIP-1022](https://docs.tempo.xyz/protocol/tips/tip-1022.md)\]
* Virtual addresses should be configured at the resolved master level for TIP-403 policy, because policy operations reject virtual aliases and transfer/mint authorization checks use the master wallet. \[Sources: [TIP-1022](https://docs.tempo.xyz/protocol/tips/tip-1022.md), [TIP-403 spec](https://docs.tempo.xyz/protocol/tip403/spec.md)\]
* Periodic limits are fixed-duration windows, not calendar-month subscriptions, per the official subscription blog footnote. \[Source: [Subscriptions blog](https://tempo.xyz/blog/subscriptions-on-tempo)\]
* Scheduled transaction execution windows are protocol-validated, but durable storage and eventual submission are not fully protocol-owned in the detailed guide; this matters for recurring payment reliability. \[Source: [Scheduled transactions guide](https://docs.tempo.xyz/guide/use-accounts/scheduled-transactions.md)\]

## Tempo Design Essence

Tempo pushes payments-specific workflow state into protocol-adjacent primitives instead of leaving every app to rebuild the same control plane. Virtual addresses turn deposit attribution into a token-precompile resolution rule, avoiding sweep operations while preserving per-customer address UX. Enhanced access keys turn recurring payment authorization into account-level capability delegation with spend, time, target, selector, and recipient constraints. \[Sources: [TIP-1022](https://docs.tempo.xyz/protocol/tips/tip-1022.md), [TIP-1011](https://docs.tempo.xyz/protocol/tips/tip-1011.md), [Modern transactions docs](https://docs.tempo.xyz/learn/tempo/modern-transactions.md)\]

The core design tradeoff is narrowness: Tempo achieves strong guarantees by making the primitives specific to TIP-20 and Tempo Transactions. Virtual addresses do not generalize to all EVM token contracts, and subscriptions are not a universal protocol scheduler; they are a billing pattern assembled from account authorization, spend windows, and transaction submission. \[Sources: [TIP-1022](https://docs.tempo.xyz/protocol/tips/tip-1022.md), [Scheduled transactions guide](https://docs.tempo.xyz/guide/use-accounts/scheduled-transactions.md), [Subscriptions blog](https://tempo.xyz/blog/subscriptions-on-tempo)\]

## EVM / Mantle Implications

* A generic EVM chain cannot implement Tempo-style virtual addresses as an application contract that intercepts arbitrary ERC-20 `transfer(to,amount)` calls, because TIP-1022 works by changing the native TIP-20 precompile recipient resolution path. A Mantle equivalent would need protocol/precompile support, a native token path, or explicit support from each token/protocol. \[Source: [TIP-1022](https://docs.tempo.xyz/protocol/tips/tip-1022.md)\]
* A wallet/paymaster or smart-account layer can approximate recurring payment UX with session keys, allowances, paymasters, or helper contracts, but TIP-1011's own motivation says proxy-contract workarounds add gas overhead and complexity versus native call scoping. Mantle's actual current capabilities were not reverified here and are \[NEEDS VERIFICATION\]. \[Sources: [TIP-1011](https://docs.tempo.xyz/protocol/tips/tip-1011.md), [AccountKeychain docs](https://docs.tempo.xyz/protocol/transactions/AccountKeychain.md)\]
* For Mantle, the architectural split should be evaluated as three buckets: wallet-level UX for consent and revocation, contract-level billing for service-specific logic, and protocol-level enforcement for spend limits, call scopes, and virtual deposit routing. This is an inference from Tempo's design, not a verified Mantle roadmap. \[Sources: [TIP-1011](https://docs.tempo.xyz/protocol/tips/tip-1011.md), [TIP-1022](https://docs.tempo.xyz/protocol/tips/tip-1022.md)\]
* If Mantle wants CEX/neobank-style deposit attribution without sweep operations, the key question is whether it wants a native stablecoin/token standard with recipient resolution, because Tempo's cost benefit depends on precompile-level forwarding and no per-deposit-account state creation. \[Source: [TIP-1022](https://docs.tempo.xyz/protocol/tips/tip-1022.md)\]
* If Mantle wants subscription-like stablecoin billing, the key question is whether protocol-enforced periodic spend limits are worth the consensus/precompile surface compared with smart-account/session-key implementations. Mantle demand and ecosystem fit are \[NEEDS VERIFICATION\]. \[Sources: [TIP-1011](https://docs.tempo.xyz/protocol/tips/tip-1011.md), [Subscriptions blog](https://tempo.xyz/blog/subscriptions-on-tempo)\]

## Open Questions / Needs Verification

| Claim / Question | Status | Why it matters | Sources |
| -- | -- | -- | -- |
| Are TIP-1011 and TIP-1022 live on Tempo mainnet as of Apr 27, 2026? | \[NEEDS VERIFICATION\] | The enterprise blog says the features are live on mainnet, while [tips.sh](http://tips.sh) lists both as Testnet. | [Enterprise payments blog](https://tempo.xyz/blog/new-features-for-enterprise-payments), [tips.sh/1011](https://tips.sh/1011), [tips.sh/1022](https://tips.sh/1022) |
| Does Tempo have a protocol-level scheduler that stores and submits recurring transactions? | \[NEEDS VERIFICATION\] | The detailed scheduled transaction guide says storage/submission is the user's responsibility; modern transaction docs use broader protocol-feature language. | [Scheduled transactions guide](https://docs.tempo.xyz/guide/use-accounts/scheduled-transactions.md), [Modern transactions docs](https://docs.tempo.xyz/learn/tempo/modern-transactions.md) |
| Calendar-month subscription windows | \[NEEDS VERIFICATION\] | Blog says fixed periods only today, with calendar support after a future upgrade. | [Subscriptions blog](https://tempo.xyz/blog/subscriptions-on-tempo) |
| Mantle wallet/paymaster/session-key parity | \[NEEDS VERIFICATION\] | Mantle-side facts were not reverified in this issue; do not claim existing Mantle support without a separate source pass. | N/A for Mantle in this issue |
| Operational support for non-TIP-20 tokens sent to virtual addresses | Verified limitation | TIP-1022 says non-TIP-20 transfers are not forwarded and may be irrecoverable. | [TIP-1022](https://docs.tempo.xyz/protocol/tips/tip-1022.md) |

Confidence assessment:

| Major claim | Rating | Basis |
| -- | -- | -- |
| Virtual addresses are a protocol/TIP-1022 primitive for TIP-20 deposit forwarding. | Verified | Official docs, TIP spec, [tips.sh](http://tips.sh), local code. |
| Virtual addresses eliminate TIP-20 sweep transactions by crediting master directly. | Verified | Official docs, TIP spec, blog, source code. |
| Enhanced access keys provide periodic limits, call scopes, and recipient scopes. | Verified | TIP-1011, AccountKeychain docs, local source. |
| "Subscriptions" are a product/application pattern, not a standalone protocol primitive. | Inferred but high confidence | Official sources identify access keys/periodic limits as primitives; no standalone `Subscription` primitive found. |
| Exact mainnet activation state for TIP-1011/TIP-1022. | Uncertain | Official sources conflict. |
| Mantle implementation feasibility. | Inferred / Uncertain | Based on Tempo architecture only; Mantle-side verification pending. |

## Inputs for WHI-315 / WHI-316

| Input | Why it matters for downstream work | Source |
| -- | -- | -- |
| Compare Tempo's virtual addresses against Mantle's current deposit-address, CEX onboarding, and wallet/account abstraction story. | This is a high-signal differentiation point if Mantle lacks precompile-level deposit routing. | [TIP-1022](https://docs.tempo.xyz/protocol/tips/tip-1022.md) |
| Separate "subscription" into primitives and UX: AccountKeychain, periodic spend limits, call scopes, expiry, scheduled transaction windows, offchain scheduler/service. | Prevents final report from overstating "Subscriptions" as a protocol primitive. | [TIP-1011](https://docs.tempo.xyz/protocol/tips/tip-1011.md), [Scheduled transactions guide](https://docs.tempo.xyz/guide/use-accounts/scheduled-transactions.md) |
| In comparison matrix, mark activation status conflict for TIP-1011 and TIP-1022. | WHI-315 should not rate production readiness until coordinator verifies mainnet/testnet status. | [Enterprise payments blog](https://tempo.xyz/blog/new-features-for-enterprise-payments), [tips.sh/1011](https://tips.sh/1011), [tips.sh/1022](https://tips.sh/1022) |
| For WHI-316 narrative, frame Tempo's advantage as protocol-embedded payment operations, not generic EVM programmability. | This captures the design essence without treating every product blog pattern as protocol. | [Virtual addresses docs](https://docs.tempo.xyz/protocol/tip20/virtual-addresses.md), [Modern transactions docs](https://docs.tempo.xyz/learn/tempo/modern-transactions.md) |
| Mantle-side claims must stay conditional until separately verified. | User explicitly required Mantle facts to be reverified. | This issue did not perform Mantle source verification. |
