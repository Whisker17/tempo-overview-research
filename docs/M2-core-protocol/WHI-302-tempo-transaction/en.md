# [Section] Tempo Transaction Type & Native Account Abstraction

## Executive Summary

Tempo Transactions are a protocol-native account abstraction design: Tempo makes fee sponsorship, batch calls, WebAuthn/P256 signatures, scheduled validity windows, access keys, and parallelizable/expiring nonces part of an EIP-2718 transaction type rather than layering them behind an ERC-4337 EntryPoint, bundlers, Paymasters, or application-specific smart accounts.

The highest-value correction for this research scope is that current Tempo docs and source identify Tempo Transactions as type `0x76`; Ethereum transaction type `0x04` is standard EIP-7702, while Tempo carries 7702-style authorization as one field inside its own transaction format.

## Key Findings

* Tempo Transactions are currently specified and implemented as an EIP-2718 transaction type with type byte `0x76`, not Ethereum type `0x04`; type `0x04` is relevant because Tempo also supports an EIP-7702-style authorization list. \[Source: [https://docs.tempo.xyz/protocol/transactions/spec-tempo-transaction.md](https://docs.tempo.xyz/protocol/transactions/spec-tempo-transaction.md); [https://raw.githubusercontent.com/tempoxyz/tempo/main/crates/primitives/src/transaction/tempo_transaction.rs](https://raw.githubusercontent.com/tempoxyz/tempo/main/crates/primitives/src/transaction/tempo_transaction.rs)\]
* The core transaction fields include EIP-1559 fee fields plus Tempo-specific fields: `fee_token`, `calls`, `nonce_key`, `nonce`, `valid_before`, `valid_after`, `fee_payer_signature`, `key_authorization`, and `tempo_authorization_list`/`aaAuthorizationList`. \[Source: [https://docs.tempo.xyz/protocol/transactions/spec-tempo-transaction.md](https://docs.tempo.xyz/protocol/transactions/spec-tempo-transaction.md); [https://raw.githubusercontent.com/tempoxyz/tempo/main/crates/primitives/src/transaction/tempo_transaction.rs](https://raw.githubusercontent.com/tempoxyz/tempo/main/crates/primitives/src/transaction/tempo_transaction.rs)\]
* Fee sponsorship is represented by a sponsor signature (`fee_payer_signature`) that the protocol validates; Tempo's own comparison states this removes the need for ERC-4337 Paymaster contracts, EntryPoint flow, or bundler infrastructure for native Tempo Transactions. \[Source: [https://docs.tempo.xyz/protocol/transactions/eip-4337.md](https://docs.tempo.xyz/protocol/transactions/eip-4337.md)\]
* Tempo natively supports secp256k1, P256, and WebAuthn signatures, and P256/WebAuthn addresses derive from `keccak256(pub_key_x || pub_key_y)[12:32]`, enabling passkey-style accounts without custom validation contracts. \[Source: [https://docs.tempo.xyz/guide/use-accounts/webauthn-p256-signatures.md](https://docs.tempo.xyz/guide/use-accounts/webauthn-p256-signatures.md); [https://docs.tempo.xyz/protocol/transactions/spec-tempo-transaction.md](https://docs.tempo.xyz/protocol/transactions/spec-tempo-transaction.md)\]
* Native batch execution is a `calls` array in the transaction; multiple calls execute atomically, with source-level validation that the call list is non-empty, contract creation is constrained, and EIP-7702 authorization lists cannot be combined with `CREATE` calls. \[Source: [https://docs.tempo.xyz/protocol/transactions/spec-tempo-transaction.md](https://docs.tempo.xyz/protocol/transactions/spec-tempo-transaction.md); [https://raw.githubusercontent.com/tempoxyz/tempo/main/crates/primitives/src/transaction/tempo_transaction.rs](https://raw.githubusercontent.com/tempoxyz/tempo/main/crates/primitives/src/transaction/tempo_transaction.rs)\]
* TIP-1009 expiring nonces use `nonceKey = uint256.max`, `nonce = 0`, and a required `validBefore` within a 30-second maximum window; replay protection is based on transaction hash plus expiry, which allows concurrent transactions from the same sender without mutating sequential nonce state. \[Source: [https://tips.sh/1009](https://tips.sh/1009); [https://docs.tempo.xyz/protocol/tips/tip-1009.md](https://docs.tempo.xyz/protocol/tips/tip-1009.md)\]
* Tempo's EIP-4337 compatibility is separate from native Tempo Transactions: the docs say an ERC-4337 EntryPoint is deployed for tooling compatibility, but recommend native Tempo Transactions for simpler integration and lower gas costs. \[Source: [https://docs.tempo.xyz/protocol/transactions/eip-4337.md](https://docs.tempo.xyz/protocol/transactions/eip-4337.md)\]
* The Linear issue references a blog titled "Account Abstraction on Tempo" dated 2026-03-12, but the current official blog index did not expose that article during this pass; treat that source as `[NEEDS VERIFICATION]` rather than evidence. \[Source: [https://tempo.xyz/blog](https://tempo.xyz/blog)\]

## Technical Deep Dive

### Tempo Transaction Architecture

```mermaid
flowchart TD
  App["Application / Wallet / SDK"] --> Build["Build Tempo Transaction"]
  Build --> Fields["EIP-1559 fees + fee_token + calls + nonce_key/nonce + validity window"]
  Build --> Sig["Sender signature: secp256k1 / P256 / WebAuthn / Keychain"]
  Build --> Sponsor{"Fee sponsor?"}
  Sponsor -- yes --> FeeSig["fee_payer_signature over sponsor hash"]
  Sponsor -- no --> SenderPays["Sender pays fee"]
  Sig --> Pool["Tempo tx pool validation"]
  FeeSig --> Pool
  SenderPays --> Pool
  Pool --> Validate["Protocol validation: signature, nonce mode, validity window, fee payer balance"]
  Validate --> Keychain{"key_authorization / access key?"}
  Keychain -- yes --> AK["AccountKeychain precompile validates key, expiry, scopes, limits"]
  Keychain -- no --> Execute
  AK --> Execute["Execute calls array atomically"]
  Execute --> Fee["Deduct fees in selected TIP-20 / stablecoin fee path"]
  Fee --> Receipt["Receipt / state transition"]
```

### Field-Level Comparison: Tempo Tx vs Standard EVM Tx

| Field / Capability | Tempo Transaction | Standard EVM Transaction |
| -- | -- | -- |
| EIP-2718 type | `0x76` in current Tempo source | Legacy `0x00`, EIP-2930 `0x01`, EIP-1559 `0x02`, EIP-7702 `0x04` |
| Fee model | EIP-1559 fee fields plus optional `fee_token` preference | Native gas token fee model; no transaction-level stablecoin fee token preference |
| Calls | `calls: Vec<Call>`; multiple operations in one transaction | Single `to`/`value`/`data` operation per transaction |
| Batch atomicity | Native: calls in the transaction execute as one atomic batch | Requires contract-level batching or smart account logic |
| Signature schemes | secp256k1, P256, WebAuthn, Keychain wrapper | secp256k1 for ordinary Ethereum transactions |
| Fee sponsorship | `fee_payer_signature`; sponsor recovered and charged by protocol | Not native; normally implemented through ERC-4337 Paymasters or relayers |
| Nonce model | `nonce_key` + `nonce` for 2D nonces; TIP-1009 expiring nonce mode via `nonceKey = uint256.max` | One sequential account nonce, except EIP-4337's separate account-level nonce mechanisms outside base txs |
| Scheduled validity | `valid_before` and `valid_after` fields | Not native for ordinary transactions |
| Access keys | Optional `key_authorization` and AccountKeychain precompile | Requires smart account/session-key contracts or wallet-specific infrastructure |
| EIP-7702 compatibility | `tempo_authorization_list`/`aaAuthorizationList` with Tempo signature support | Type `0x04` set-code transaction with standard Ethereum signature assumptions |

### Feature Comparison: Tempo Tx vs ERC-4337 vs EIP-7702

| Feature | Tempo Transactions | ERC-4337 | EIP-7702 |
| -- | -- | -- | -- |
| Where AA lives | Protocol transaction type | Higher-layer system using UserOperations, bundlers, EntryPoint, smart accounts, optional Paymasters | Protocol-level EOA delegation to contract code |
| Requires bundler | No for native Tempo Tx | Yes | No dedicated 4337 bundler, but apps still need delegated contract logic |
| Requires EntryPoint | No for native Tempo Tx | Yes | No |
| Fee sponsorship | Native sponsor signature and protocol fee deduction | Paymaster contract + bundler/EntryPoint flow | Possible through delegated contract/application logic, not native in EIP-7702 itself |
| Batch calls | Native `calls` array | Smart account calldata / account implementation | Via delegated contract logic |
| Alternative signatures | secp256k1, P256, WebAuthn natively | Account contract defines validation; passkeys require smart account support | Ethereum authorization is secp256k1; Tempo extends authorization signatures inside its own tx format |
| Scheduled validity | Native `validAfter`/`validBefore` | Validation data can include validity windows at account/paymaster level | Not a native feature of EIP-7702 |
| Parallel submission | 2D nonces and TIP-1009 expiring nonces | Smart account nonce design; UserOperation mempool rules | Not a native feature |
| Compatibility role on Tempo | Preferred native path | Supported for existing tooling per Tempo docs | Supported as `aa_authorization_list` semantics inside Tempo Tx |

### Encoding And Validation Notes

The current Rust source defines `TEMPO_TX_TYPE_ID: u8 = 0x76`, `FEE_PAYER_SIGNATURE_MAGIC_BYTE: u8 = 0x78`, signature type constants, `TEMPO_EXPIRING_NONCE_KEY = U256::MAX`, and `TEMPO_EXPIRING_NONCE_MAX_EXPIRY_SECS = 30`. The `TempoTransaction` struct aligns with the spec: EIP-1559 fields, `fee_token`, `calls`, `access_list`, `nonce_key`, `nonce`, `fee_payer_signature`, `valid_before`, `valid_after`, `key_authorization`, and `tempo_authorization_list`.

The source validation path makes one detail concrete beyond the docs: the calls list cannot be empty; only the first call can be `CREATE`; subsequent calls must be normal calls; and when a Tempo 7702-style authorization list is present, `CREATE` is rejected. This makes native batching expressive but still bounded for EIP-7702 semantics.

### Signature Schemes And Onboarding

Tempo's signature model gives EOAs multiple native authentication paths. secp256k1 preserves ordinary Ethereum wallet compatibility. P256 and WebAuthn let accounts authenticate with platform passkeys, Face ID, Touch ID, hardware security keys, or WebCrypto-style keys. P256 and WebAuthn share the same address derivation from public-key coordinates, so the same key pair maps to the same account address across both signature forms.

The onboarding implication is substantial but should be phrased carefully: Tempo can make passkey-first onboarding a protocol-supported EOA flow, while ERC-4337 generally achieves passkeys through smart account validation contracts and supporting infrastructure. That is a verified architectural difference; product conversion impact is an inference and should be measured separately.

### Fee Sponsorship

Tempo's fee sponsorship does not look like ERC-4337 Paymasters. The transaction carries a fee payer signature; the protocol validates the sender signature and sponsor signature, recovers the fee payer, checks fee payment, and charges the sponsor. In ERC-4337, sponsorship typically means a Paymaster contract participates in `validatePaymasterUserOp`/`postOp` through EntryPoint, and UserOperations must be collected and submitted by bundlers.

One naming point for WHI-315/316: the WHI-302 prompt mentions `fee_payer`, but current source/spec evidence points to `fee_payer_signature` as the transaction field; the fee payer address is recovered from the sponsor signature. Treat any explicit `fee_payer` address field claim as `[NEEDS VERIFICATION]` unless another canonical spec revision says otherwise.

### Batch Calls

Tempo embeds batching directly in the transaction as `calls`. The docs describe this as atomic execution: if one operation fails, the batch reverts as a whole. Compared with ERC-4337 and EIP-7702, Tempo's distinctive move is not merely that batching is possible; it is that batching is a first-class transaction payload rather than a convention in smart account calldata or delegated contract code.

### Parallel Execution And Expiring Nonces

Tempo has two relevant nonce ideas:

* 2D nonces: `nonce_key` plus `nonce`, where key `0` is the protocol nonce and user keys can represent independent nonce streams.
* TIP-1009 expiring nonces: `nonceKey = uint256.max`, `nonce = 0`, and `validBefore` required. These transactions use transaction-hash replay protection and a circular buffer of seen hashes rather than incrementing ordinary nonce state.

TIP-1009 caps the validity window at 30 seconds and sizes the replay buffer at 300,000 entries, documented as 10,000 TPS times 30 seconds. The TIP also states invariant E7: multiple concurrent transactions from the same sender can execute in the same block. This is the cleanest protocol-level answer to "parallel submission from one account" in the WHI-302 scope.

### Assessment Of Reference Value For Mantle

Tempo is valuable to Mantle research less as a drop-in implementation and more as a reference architecture for native AA primitives. It shows what account abstraction looks like when the chain changes the transaction type, tx pool validation, signature verification, nonce handling, fee sponsorship, and account-key authorization directly.

For Mantle, the reference value depends on whether the goal is compatibility or product-level UX. If the goal is compatibility with the existing Ethereum AA ecosystem, ERC-4337 and EIP-7702 remain natural. If the goal is Stripe/fintech-style payment UX with minimal middleware, Tempo demonstrates a more integrated design. Exact feasibility for Mantle is `[NEEDS VERIFICATION]` because this pass did not verify Mantle's current AA deployment surface, EntryPoint version, supported bundlers, Paymasters, or sequencer/client modification roadmap.

## Mantle Relevance Notes

### Tempo Native AA vs Mantle EIP-4337 Support

\[NEEDS VERIFICATION\] Mantle-specific EIP-4337 support was not directly verified from an official Mantle page in this pass. The official Mantle docs reviewed here establish Mantle as an EVM-compatible scaling solution, but they did not expose a directly citable Mantle EIP-4337 page during search.

Assuming Mantle's AA surface follows standard ERC-4337, the contrast is:

| Topic | Tempo Native AA | Mantle via standard ERC-4337 assumption |
| -- | -- | -- |
| User object | Real protocol transaction | UserOperation submitted to alt mempool/bundler |
| Execution coordinator | Protocol validation/execution | EntryPoint contract |
| Sponsorship | Native sponsor signature | Paymaster contract and deposits/stake flow |
| Batching | Transaction `calls` array | Smart account execution calldata |
| Passkeys | Native P256/WebAuthn signature support | Smart account validation logic or wallet provider support |
| Nonce concurrency | 2D nonces and TIP-1009 expiring nonces | Smart account nonce design and bundler policy |
| Operational layer | Fewer mandatory moving parts for native AA | Bundler, EntryPoint, account factory, paymaster stack |

### What Would It Take For Mantle To Adopt Similar Native AA?

At a minimum, Mantle would need to evaluate changes across these layers:

* Transaction format: add or adopt a new typed transaction carrying batch calls, alternative signatures, sponsor signature, validity windows, key authorization, and nonce mode.
* Sequencer / tx pool: validate P256/WebAuthn signatures, sponsor signatures, expiring nonces, validity windows, balance checks, and replay state before inclusion.
* Execution engine: implement atomic call-array execution semantics and integrate access-key/keychain enforcement.
* Fee system: support transaction-level fee-token preference or sponsor fee charging if the product goal includes stablecoin fee UX.
* Precompiles / system contracts: implement AccountKeychain-like storage and checks, expiring nonce replay storage, and potentially signature verification precompiles.
* RPC / wallets / SDKs: expose builders, signers, account derivation, fee-payer signing, batch-call UX, and error semantics.
* Indexers / explorers / audits: parse new transaction envelopes and expose sponsor, calls, key authorization, and nonce mode.
* Governance and compatibility: decide whether to preserve Ethereum compatibility as the primary constraint or prioritize native UX over exact L1 transaction equivalence.

\[NEEDS VERIFICATION\] The exact Mantle engineering path depends on Mantle's current client stack, v2 roadmap, and any active account-abstraction infrastructure already deployed.

### Notes For WHI-315 / WHI-316

* WHI-315 should not compare "Tempo Type 4" against "Mantle EIP-4337" without correcting the type label: Tempo Tx is `0x76`; Ethereum `0x04` is EIP-7702.
* WHI-315 should separate "native protocol AA" from "ERC-4337 compatibility." Tempo supports ERC-4337 compatibility, but WHI-302's important finding is that Tempo's primary AA path bypasses 4337 infrastructure.
* WHI-316 should verify Mantle's actual AA stack before writing claims: EntryPoint address/version, bundlers, paymasters, account factories, wallet providers, and production status.
* WHI-316 should treat Mantle adoption of Tempo-like AA as a protocol/client change, not just a smart-contract integration.

## Source Registry

| \# | URL | Description | Key Data Extracted |
| -- | -- | -- | -- |
| 1 | [https://docs.tempo.xyz/llms.txt](https://docs.tempo.xyz/llms.txt) | Official Tempo docs index | Confirmed relevant docs pages and canonical `.md` paths for Tempo Transactions, TIPs, AccountKeychain, EIP-4337, EIP-7702, WebAuthn/P256 |
| 2 | [https://docs.tempo.xyz/protocol/transactions/spec-tempo-transaction.md](https://docs.tempo.xyz/protocol/transactions/spec-tempo-transaction.md) | Official Tempo Transaction spec | EIP-2718 transaction type, field set, signature schemes, gas costs, nonce model, fee sponsorship, batching, validity windows |
| 3 | [https://raw.githubusercontent.com/tempoxyz/tempo/main/crates/primitives/src/transaction/tempo_transaction.rs](https://raw.githubusercontent.com/tempoxyz/tempo/main/crates/primitives/src/transaction/tempo_transaction.rs) | Tempo node source | Verified `TEMPO_TX_TYPE_ID = 0x76`, signature constants, `TempoTransaction` struct, field names/order, validation rules |
| 4 | [https://docs.tempo.xyz/protocol/transactions/eip-4337.md](https://docs.tempo.xyz/protocol/transactions/eip-4337.md) | Official Tempo comparison with ERC-4337 | Native Tempo features vs bundler/EntryPoint/Paymaster architecture; note that ERC-4337 EntryPoint exists for compatibility |
| 5 | [https://docs.tempo.xyz/protocol/transactions/eip-7702.md](https://docs.tempo.xyz/protocol/transactions/eip-7702.md) | Official Tempo comparison with EIP-7702 | `aa_authorization_list` semantics; Tempo extends 7702-style delegation with P256/WebAuthn and native sponsorship/batching/scheduling |
| 6 | [https://docs.tempo.xyz/protocol/transactions/AccountKeychain.md](https://docs.tempo.xyz/protocol/transactions/AccountKeychain.md) | Official AccountKeychain precompile spec | Root key/access key hierarchy, expiry, spending limits, call scopes, key authorization behavior |
| 7 | [https://docs.tempo.xyz/guide/use-accounts/webauthn-p256-signatures.md](https://docs.tempo.xyz/guide/use-accounts/webauthn-p256-signatures.md) | Official WebAuthn/P256 guide | Supported signature types, P256/WebAuthn address derivation, passkey onboarding implications |
| 8 | [https://tips.sh/1009](https://tips.sh/1009) | TIP-1009 canonical TIP page | Expiring nonce abstract/spec, `uint256.max` nonce key, 30-second expiry window, replay protection, gas cost, invariants |
| 9 | [https://docs.tempo.xyz/protocol/tips/tip-1009.md](https://docs.tempo.xyz/protocol/tips/tip-1009.md) | Official docs mirror for TIP-1009 | Same as TIP registry, used as docs citation and cross-check |
| 10 | [https://docs.tempo.xyz/guide/tempo-transaction.md](https://docs.tempo.xyz/guide/tempo-transaction.md) | Official integration guide | Recommended use of Tempo Transactions and supported SDK surfaces |
| 11 | [https://docs.tempo.xyz/learn/tempo/modern-transactions](https://docs.tempo.xyz/learn/tempo/modern-transactions) | Official learn page | High-level AA framing: smart accounts/account abstraction, passkeys, batching, sponsorship, scheduling |
| 12 | [https://tempo.xyz/blog/tempo-transactions](https://tempo.xyz/blog/tempo-transactions) | Official blog: Introducing Tempo Transactions | Product context: stablecoin fees, concurrent transactions, fee sponsorship, scheduled payments, passkeys, payroll/payout/subscription use cases |
| 13 | [https://tempo.xyz/blog](https://tempo.xyz/blog) | Official blog index | Verified current blog list; did not find "Account Abstraction on Tempo" dated 2026-03-12 in this pass |
| 14 | [https://eips.ethereum.org/EIPS/eip-4337](https://eips.ethereum.org/EIPS/eip-4337) | Official ERC-4337 EIP | UserOperation, EntryPoint, Bundler, Paymaster baseline for comparison |
| 15 | [https://eips.ethereum.org/EIPS/eip-7702](https://eips.ethereum.org/EIPS/eip-7702) | Official EIP-7702 | Standard EOA delegation baseline for comparison |
| 16 | [https://docs.mantle.xyz/network](https://docs.mantle.xyz/network) | Official Mantle overview | Verified only general Mantle EVM-compatible scaling architecture in this pass; no official Mantle EIP-4337 detail found here |

## Confidence Assessment

* Verified — Tempo Transaction type is `0x76`, based on official spec/source.
* Verified — Current source field names include `fee_payer_signature` rather than an explicit `fee_payer` address field.
* Verified — Tempo supports secp256k1, P256, and WebAuthn signatures, with P256/WebAuthn address derivation from public key coordinates.
* Verified — Tempo native fee sponsorship avoids ERC-4337 Paymaster/EntryPoint/bundler requirements for native Tempo Transactions.
* Verified — Tempo native batching uses a `calls` array with atomic execution semantics and source-level validation constraints.
* Verified — TIP-1009 expiring nonces use `nonceKey = uint256.max`, `nonce = 0`, required `validBefore`, maximum 30-second window, and tx-hash replay protection.
* Verified — Tempo docs state ERC-4337 EntryPoint compatibility exists, while native Tempo Transactions are recommended for simpler/lower-cost integration.
* Inferred — Passkey support should reduce onboarding friction versus seed-phrase or contract-wallet flows; the architecture supports this, but conversion/user-success impact needs product data.
* Inferred — Mantle adopting Tempo-like native AA would require protocol/client/tx-pool/RPC/indexer changes, not only smart contracts.
* Uncertain — Mantle's current ERC-4337 production surface, EntryPoint version/address, bundler/paymaster providers, and wallet ecosystem support were not verified from official Mantle sources in this WHI-302 pass.
* Uncertain — The issue-listed "Account Abstraction on Tempo" blog dated 2026-03-12 was not found in the current official blog index/search and should be treated as `[NEEDS VERIFICATION]`.

## Open Questions

* \[NEEDS VERIFICATION\] Is there an official "Account Abstraction on Tempo" blog post dated 2026-03-12, and if so is it unpublished, moved, renamed, or omitted from the public blog index?
* \[NEEDS VERIFICATION\] What is Mantle's current official ERC-4337 support surface: EntryPoint version/address, bundlers, paymasters, account factories, wallet providers, and production status?
* \[NEEDS VERIFICATION\] Does Mantle have a native AA or EIP-7702 roadmap that would change the comparison from "standard ERC-4337 assumption" to a protocol/client-level plan?
* \[NEEDS VERIFICATION\] For fee sponsorship, should downstream comparison use the term `fee_payer_signature` only, or is there a newer spec/version that reintroduces an explicit `fee_payer` field?
* \[NEEDS VERIFICATION\] TIP-1009 has open questions around replay-buffer eviction charging, capacity sizing, and tx-hash computation specificity; WHI-317 should decide whether to surface these as protocol maturity risks or low-level implementation details.
* \[NEEDS VERIFICATION\] Whether Tempo's 30-second expiring nonce window is appropriate for cross-region, mobile, or congested payment flows needs operational validation beyond the protocol spec.
