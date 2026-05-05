## Executive Summary

This document is a horizontal comparison input for WHI-315, WHI-316, and WHI-317. It supplements the Tempo-vs-Mantle deep comparison and does not pre-decide WHI-316 strategy. Source snapshot date: 2026-05-04.

Tempo is the most payment-specialized design in the set: an EVM-compatible but materially modified L1 whose protocol surface is organized around stablecoin fees, TIP-20 token behavior, native account UX, payment-lane blockspace, compliance hooks, and enshrined stablecoin exchange. Base is the strongest EVM/general-purpose and GTM benchmark: it preserves OP Stack/Ethereum compatibility while narrowing user-perceived latency through 200ms Flashblocks and account-layer USDC payment flows. Mantle is best understood as an Ethereum-aligned MNT-gas L2 moving through OP Stack alignment, Ethereum blob DA, and ZK validity proof architecture; current official docs do not show Tempo-equivalent protocol-native payment primitives. Solana is the strongest non-EVM high-performance reference: its account model, sBPF/SVM execution, commitment semantics, SPL/Token-2022 features, and mature token-program ecosystem make it a relevant performance and asset-programming comparator, but SOL fees and non-EVM DX are material differences.

The practical Mantle takeaway is not “copy Tempo.” Mantle can borrow Base-style account/paymaster UX fastest, borrow Solana-style contention-isolation concepts carefully, and selectively borrow Tempo-style payment primitives where they fit the MNT-gas L2 economic model. Protocol-native stablecoin gas and deterministic L1 BFT finality are the hardest pieces for Mantle to borrow without changing the chain’s identity.

## Source Map / Source Registry

This section is the source map and source registry. Sources are official or authoritative unless noted. “Local code” refers to `/Users/whisker/Work/src/networks/tempo/tempo`, used to verify implementation-level Tempo claims.

| \# | URL | Chain | Description | Key Data Extracted |
| -- | -- | -- | -- | -- |
| 1 | [https://docs.tempo.xyz/llms.txt](<https://docs.tempo.xyz/llms.txt>) | Tempo | Current Tempo documentation index. | Docs map for protocol, transactions, fees, TIP-20, TIP-403, blockspace, DEX, zones, payments, and SDK pages. |
| 2 | [https://docs.tempo.xyz/protocol/blockspace/consensus](<https://docs.tempo.xyz/protocol/blockspace/consensus>) | Tempo | Consensus and finality docs. | Simplex BFT/Commonware framing and deterministic sub-second finality claim. |
| 3 | [https://docs.tempo.xyz/protocol/blockspace/payment-lane-specification](<https://docs.tempo.xyz/protocol/blockspace/payment-lane-specification>) | Tempo | Payment Lane specification. | Dedicated/payment-prioritized blockspace and non-payment gas constraints. |
| 4 | [https://docs.tempo.xyz/protocol/transactions/spec-tempo-transaction](<https://docs.tempo.xyz/protocol/transactions/spec-tempo-transaction>) | Tempo | Tempo Transaction spec. | EIP-2718 Tempo Tx, WebAuthn/P256, sponsorship, batching, parallelizable nonces. |
| 5 | Local code: `crates/primitives/src/transaction/tempo_transaction.rs` | Tempo | Tempo transaction implementation. | `TEMPO_TX_TYPE_ID = 0x76`, expiring nonce key, fee-payer signature, valid-before/valid-after fields. |
| 6 | [https://docs.tempo.xyz/protocol/fees/spec-fee](<https://docs.tempo.xyz/protocol/fees/spec-fee>) and [https://docs.tempo.xyz/protocol/fees/spec-fee-amm](<https://docs.tempo.xyz/protocol/fees/spec-fee-amm>) | Tempo | Fee system and Fee AMM specs. | Stablecoin fee payment, FeeManager/Fee AMM conversion, validator payout preferences, sponsorship. |
| 7 | Local code: `crates/chainspec/src/constants.rs`, `crates/chainspec/src/spec.rs` | Tempo | Base fee implementation. | Hardfork-fixed base fee constants; `next_block_base_fee` uses hardfork base fee rather than EIP-1559 parent adjustment. |
| 8 | [https://docs.tempo.xyz/protocol/tip20/spec](<https://docs.tempo.xyz/protocol/tip20/spec>) and [https://docs.tempo.xyz/protocol/tip20/overview](<https://docs.tempo.xyz/protocol/tip20/overview>) | Tempo | TIP-20 docs. | Native stablecoin token standard, memos, rewards, policy integration, fee compatibility. |
| 9 | [https://docs.tempo.xyz/protocol/tip403/overview](<https://docs.tempo.xyz/protocol/tip403/overview>) and [https://docs.tempo.xyz/protocol/tip403/spec](<https://docs.tempo.xyz/protocol/tip403/spec>) | Tempo | TIP-403 docs. | Shared policy registry for whitelist/blacklist-style access control. |
| 10 | [https://docs.tempo.xyz/protocol/exchange/spec](<https://docs.tempo.xyz/protocol/exchange/spec>) | Tempo | Stablecoin DEX spec. | Enshrined stablecoin DEX, price-time priority orderbook, flip orders, multi-hop routing. |
| 11 | [https://docs.tempo.xyz/quickstart/evm-compatibility](<https://docs.tempo.xyz/quickstart/evm-compatibility>) and local code `crates/revm/src/handler.rs` | Tempo | EVM differences and local EVM behavior. | Partial EVM compatibility, no native value semantics, modified fee/token behavior. |
| 12 | [https://docs.base.org/llms.txt](<https://docs.base.org/llms.txt>) | Base | Current Base docs index. | Docs map for Base Chain, Base Account, Flashblocks, network fees, finality, security, RPC, account UX. |
| 13 | [https://docs.base.org/base-chain/flashblocks/overview](<https://docs.base.org/base-chain/flashblocks/overview>) | Base | Flashblocks overview. | 200ms incremental state updates, 10 Flashblocks per 2s block, preconfirmation semantics. |
| 14 | [https://docs.base.org/base-chain/network-information/transaction-finality](<https://docs.base.org/base-chain/network-information/transaction-finality>) | Base | Transaction finality docs. | \~200ms Flashblock inclusion, \~2s L2 inclusion, \~2m L1 batch inclusion, \~20m L1 batch finality, 7-day withdrawals. |
| 15 | [https://docs.base.org/base-chain/network-information/network-fees](<https://docs.base.org/base-chain/network-information/network-fees>) | Base | Base fee docs. | L2 execution fee + L1 security fee, OP Stack EIP-1559, minimum base fee, fee parameters. |
| 16 | [https://docs.base.org/base-chain/specs/protocol/overview](<https://docs.base.org/base-chain/specs/protocol/overview>) | Base | Base protocol overview. | OP Stack/Ethereum rollup framing, single active sequencer, Reth/op-reth execution references. |
| 17 | [https://docs.base.org/base-chain/security/security-council](<https://docs.base.org/base-chain/security/security-council>) and [https://docs.base.org/base-chain/specs/protocol/fault-proof/stage-one/index](<https://docs.base.org/base-chain/specs/protocol/fault-proof/stage-one/index>) | Base | Security/fault-proof docs. | Stage 1 posture, permissionless fault proofs, upgrade governance/security council. |
| 18 | [https://docs.base.org/base-account/overview/what-is-base-account](<https://docs.base.org/base-account/overview/what-is-base-account>) | Base | Base Account overview. | ERC-4337 smart wallet, passkeys, one-tap USDC payments, multichain support. |
| 19 | [https://docs.base.org/base-account/improve-ux/sponsor-gas/erc20-paymasters](<https://docs.base.org/base-account/improve-ux/sponsor-gas/erc20-paymasters>) | Base | ERC-20 paymaster docs. | ERC-20 gas payment through paymasters, including USDC; account/paymaster layer, not protocol gas. |
| 20 | [https://docs.base.org/base-account/guides/accept-recurring-payments](<https://docs.base.org/base-account/guides/accept-recurring-payments>) | Base | Recurring payments docs. | Base Subscriptions, Spend Permissions, automatic USDC payments, no merchant fee / instant settlement claims at account/app layer. |
| 21 | [https://docs.mantle.xyz/llms.txt](<https://docs.mantle.xyz/llms.txt>) | Mantle | Current Mantle docs index. | Docs map for Mantle v2 architecture, OP Succinct, DA migration, Arsia fee model, Quick Access, APIs, AA. |
| 22 | [https://docs.mantle.xyz/network/system-information/architecture.md](<https://docs.mantle.xyz/network/system-information/architecture.md>) | Mantle | Mantle v2 architecture. | ZK validity proof architecture, sequencer, op-batcher, Ethereum blobs, Succinct proposer, private tx pool. |
| 23 | [https://docs.mantle.xyz/network/system-information/transaction-lifecycle.md](<https://docs.mantle.xyz/network/system-information/transaction-lifecycle.md>) | Mantle | Transaction lifecycle. | Sequencer execution, batching, DA posting, proving, finalization flow. |
| 24 | [https://docs.mantle.xyz/network/introduction/updated-notices/migration-of-data-availability-to-ethereum-blobs.md](<https://docs.mantle.xyz/network/introduction/updated-notices/migration-of-data-availability-to-ethereum-blobs.md>) | Mantle | DA migration notice. | Migration from EigenDA/Validium-style DA toward Ethereum blobs / standard ZK Rollup framing; current status \[NEEDS VERIFICATION\]. |
| 25 | [https://docs.mantle.xyz/network/introduction/updated-notices/mantle-op-succinct-mainnet-upgrade-and-withdrawal-period-transition.md](<https://docs.mantle.xyz/network/introduction/updated-notices/mantle-op-succinct-mainnet-upgrade-and-withdrawal-period-transition.md>) | Mantle | OP Succinct transition notice. | ZK validity transition, 7-day to 12-hour bridge withdrawal framing; current status \[NEEDS VERIFICATION\]. |
| 26 | [https://docs.mantle.xyz/network/introduction/updated-notices/arsia-upgrade-mantles-new-fee-model-and-op-stack-alignment.md](<https://docs.mantle.xyz/network/introduction/updated-notices/arsia-upgrade-mantles-new-fee-model-and-op-stack-alignment.md>) | Mantle | Arsia upgrade docs. | L2 execution + L1 data + operator fee, dynamic EIP-1559, DA-aware block sizing, `eth_estimateTotalFee`. |
| 27 | [https://docs.mantle.xyz/network/for-developers/quick-access.md](<https://docs.mantle.xyz/network/for-developers/quick-access.md>) | Mantle | Quick Access. | Mainnet RPC, chain ID 5000, MNT token symbol, bridge/token list source of truth. |
| 28 | [https://docs.mantle.xyz/network/for-developers/resources-and-tooling/mantle-api.md](<https://docs.mantle.xyz/network/for-developers/resources-and-tooling/mantle-api.md>) | Mantle | Mantle API docs. | Ethereum JSON-RPC compatibility, custom methods, unsupported node-wallet methods. |
| 29 | [https://docs.mantle.xyz/network/for-developers/resources-and-tooling/account-abstraction.md](<https://docs.mantle.xyz/network/for-developers/resources-and-tooling/account-abstraction.md>) | Mantle | Account abstraction tooling page. | AA support documented through Etherspot and Particle, not protocol-native AA. |
| 30 | [https://solana.com/docs/core/accounts](<https://solana.com/docs/core/accounts>) | Solana | Accounts docs. | Account fields, 32-byte addresses, ownership/modification rules, rent. |
| 31 | [https://solana.com/docs/core/transactions](<https://solana.com/docs/core/transactions>) | Solana | Transactions docs. | Atomic instruction bundles, signatures, recent blockhash, 1,232-byte tx size, 150-slot blockhash expiry. |
| 32 | [https://solana.com/docs/core/programs](<https://solana.com/docs/core/programs>) | Solana | Programs docs. | Executable sBPF program accounts, stateless programs, mutable state in data accounts. |
| 33 | [https://solana.com/docs/core/fees](<https://solana.com/docs/core/fees>) and [https://solana.com/docs/core/fees/compute-budget](<https://solana.com/docs/core/fees/compute-budget>) | Solana | Fee and compute budget docs. | SOL fees, 5,000 lamports/signature, priority fee formula, CU and block/account limits. |
| 34 | [https://solana.com/docs/tokens](<https://solana.com/docs/tokens>) and [https://solana.com/docs/tokens/extensions](<https://solana.com/docs/tokens/extensions>) | Solana | Token and Token Extensions docs. | SPL Token, Token-2022 extensions including transfer fees, confidential transfer, memo transfer, default account state, transfer hooks, permanent delegate, pausable. |
| 35 | [https://spl.solana.com/memo](<https://spl.solana.com/memo>) | Solana | Memo Program docs. | UTF-8 memo validation and signer verification/logging. |
| 36 | [https://solana.com/docs/rpc](<https://solana.com/docs/rpc>) | Solana | RPC overview. | Processed/confirmed/finalized commitment definitions. |
| 37 | [https://docs.anza.xyz/consensus/commitments](<https://docs.anza.xyz/consensus/commitments>) | Solana | Anza commitment status. | Finalized requires 66%+ stake vote plus 31+ confirmed blocks atop target block. |
| 38 | [https://docs.anza.xyz/consensus/fork-generation](<https://docs.anza.xyz/consensus/fork-generation>) and [https://solana.com/docs/references/terminology](<https://solana.com/docs/references/terminology>) | Solana | Fork generation and terminology. | PoH/leader/fork model, votes, finality/root terminology. |

## Four-Chain Comparison Matrix

| Dimension | Tempo | Base | Mantle | Solana |
| -- | -- | -- | -- | -- |
| Architecture / execution model | Payment-specialized L1 with EVM/revm/Reth lineage plus protocol extensions: Tempo Transaction, TIP-20 precompiles, FeeManager/Fee AMM, Stablecoin DEX, payment-lane blockspace. Verified by docs and local code. | Ethereum L2 / OP Stack rollup with high EVM compatibility; Flashblocks infrastructure layered onto the sequencer path. Execution remains Ethereum-style. | Ethereum L2 / OP Stack-derived Mantle v2 architecture. Docs describe ZK validity proof architecture, Ethereum blobs, sequencer + op-batcher + Mantle-Succinct-Proposer. Current deployed status of each migration step is \[NEEDS VERIFICATION\]. | High-performance L1 with SVM/sBPF programs. State is accounts; programs are executable accounts; runtime parallelism depends on explicit account access and locks. |
| Consensus / finality | Simplex BFT via Commonware with deterministic sub-second finality in docs. Local code verifies consensus/header fields but not live validator performance. Exact current validator set and finality distribution are \[NEEDS VERIFICATION\]. | Sequencer preconfirmation through Flashblocks at \~200ms; L2 block inclusion \~2s; L1 batch inclusion \~2m; Ethereum-finalized batch \~20m; withdrawals to Ethereum still require 7 days under fault-proof flow. Flashblock inclusion is not equivalent to L1 deterministic BFT finality. | Rollup finality depends on sequencer inclusion, Ethereum DA posting, ZK proof submission/verification, and bridge rules. Official docs describe OP Succinct/ZK validity and 12-hour withdrawal target after transition, but current production status should be verified on-chain/releases. | PoH/leader schedule with stake-weighted voting and commitments. `processed` can roll back, `confirmed` has >2/3 stake vote, `finalized` has maximum lockout; Anza docs specify 31+ confirmed blocks atop for finalized. Exact wall-clock finality latency is \[NEEDS VERIFICATION\]. |
| Account / transaction model | EVM account surface with materially changed tx path. Tempo Tx type is `0x76` in local code, supports fee-payer signature, WebAuthn/P256/passkeys, batching, valid-before/valid-after, and expiring nonces. Native value transfers are rejected/zeroed in modified EVM paths. | Standard Ethereum transaction/account model plus ERC-4337 smart-wallet layer through Base Account. Flashblocks change perceived inclusion latency, not core Ethereum account semantics. | Ethereum account/transaction model and signed raw transactions. Mantle docs say nodes share Ethereum JSON-RPC API, with custom methods and blocked node-wallet methods such as `eth_sendTransaction`. AA is documented through Etherspot/Particle rather than native protocol AA. | Account-centric transaction model: transactions include instructions, signatures, recent blockhash, and explicit account addresses; all instructions are atomic. Blockhash validity is 150 slots; tx max size is 1,232 bytes. |
| Fee model | Stablecoin-native fees through TIP-20 fee tokens and FeeManager/Fee AMM. Local code shows hardfork-fixed base fee constants rather than standard EIP-1559 dynamic base fee. Liquidity availability in fee conversion is a protocol concern. | ETH-denominated L2 costs: L2 execution fee plus L1 security fee. OP Stack EIP-1559 parameters and minimum base fee are documented. ERC-20 gas payment exists through Base Account/paymasters, not protocol-native gas. | MNT gas. Arsia docs describe L2 execution fee + L1 data fee + operator fee, dynamic EIP-1559 parameters, DA-footprint-aware block sizing, and `eth_estimateTotalFee`. Mainnet activation status should be checked against releases/on-chain. | Fees are paid in SOL. Base fee is 5,000 lamports per signature, split burn/validator, with optional CU-price prioritization fee paid to validator. |
| Token / asset model | TIP-20 is a native stablecoin-first token standard with memos, rewards, fee payment compatibility, compliance/policy hooks, virtual addresses, and DEX quote-token behavior. No native ETH-like value token semantics in the same sense as Ethereum. | Standard ERC-20/721/1155 EVM asset model; USDC payment UX is account/app-layer through Base Account and Pay/Subscriptions. Network currency is ETH. | Standard ERC-20-style EVM model with MNT as native gas token and official bridge token-list mapping. No official protocol-native TIP-20-equivalent stablecoin standard found in current docs. | SPL Token and Token-2022 model. Token-2022 supports extensions that map to payment/compliance-like needs: transfer fees, confidential transfer, default account state, memo transfer, transfer hooks, permanent delegate, pausable, etc. |
| Payment suitability | Highest native fit. Fees, memos, sponsorship, batching, expiring nonces, virtual addresses, machine payments, stablecoin DEX, and TIP-403 directly target payment workloads. | Strong user/channel fit through Coinbase distribution, Base Account, USDC one-tap payments, subscriptions, paymasters, and Flashblocks. Protocol remains general-purpose ETH-gas OP Stack L2. | Moderate current protocol fit: cheap EVM L2, MNT ecosystem, bridge/token list, EVM tooling, and improving fee model. No verified payment lane, native stablecoin fee, protocol memo, or compliance registry equivalent. | Strong throughput and token-program fit, especially for low-cost transfers and mature stablecoin ecosystem, but SOL fee requirement and non-EVM account model add checkout/onboarding friction for EVM-native teams. |
| Stablecoin support | Core design goal: TIP-20 stablecoins, stablecoin fee payment, stablecoin DEX, MPP, issuance docs, and multi-stablecoin FX/fees. | USDC is well-supported at the account/app layer. Base Account docs emphasize one-tap USDC payments and subscriptions, but chain gas remains ETH absent paymaster abstraction. | Supports bridged/native ERC-20 stablecoins as EVM assets, but no verified chain-native stablecoin gas model. mRWA/stablecoin compliance approach is \[NEEDS VERIFICATION\]. | SPL/Token-2022 stablecoins are first-class token-program assets; USDC examples and ecosystem support are mature. Fees remain SOL. |
| Compliance / enterprise readiness | TIP-403 policy registry and TIP-20 policy integration are protocol-visible hooks for regulated issuers; Tempo docs also list compliance/security ecosystem partners. Production status and issuer adoption are \[NEEDS VERIFICATION\]. | Strong Coinbase distribution, Base Account identity/profile features, mature EVM tooling, and Security Council/governance docs. Compliance primitives are app/account-layer, not token-standard-native. | Official docs show bridge/token-list process, AA providers, audits, and ZK/DA security migration. A Mantle mRWA compliance mechanism comparable to TIP-403 was not found in official docs; mark as \[NEEDS VERIFICATION\]. | Token-2022 extensions provide configurable issuer controls and privacy/compliance-like primitives, but policy choices are token-program/app design rather than a single shared compliance registry. |
| Ecosystem and GTM | Emerging ecosystem, payment-first positioning, and Stripe/Tempo/Machine Payments narrative in docs; current live adoption beyond docs is \[NEEDS VERIFICATION\]. | Strong crypto-consumer distribution and Ethereum developer continuity: Coinbase/Base Account/Base App, EVM tooling, OP Stack, USDC flows. | EVM developer familiarity, MNT token/economic ecosystem, bridge/token lists, Bybit-adjacent market access \[NEEDS VERIFICATION for exact operator/GTM claims\], and active v2 protocol upgrades. | Large non-EVM ecosystem, mature wallets/exchanges/DeFi/payments, Anchor/Solana tooling, and performance reputation. Specific GTM claims not deeply researched here. |
| Developer experience | Familiar Solidity/Foundry/Viem entry points but with non-standard EVM behavior, new tx type, fee-token semantics, precompiles, and SDK-specific paths. Best for payment apps willing to integrate Tempo-specific primitives. | Best EVM continuity. Existing Ethereum tooling works, plus Base Account SDK and Flashblocks-aware RPC surfaces. | Strong EVM continuity with Mantle-specific fee estimation and RPC differences. Developer docs warn about rate limits, unsupported methods, and Mantle-specific APIs. | Mature but different stack: Rust/Anchor/sBPF, account constraints, compute budgets, PDAs, explicit accounts. Strong for Solana-native teams, high switching cost for EVM-only teams. |
| Decentralization / trust assumptions | L1 BFT with initially permissioned/institutional validator direction per upstream research; exact current validator set, permissioning, and permissionless roadmap need source-refresh before final report. \[NEEDS VERIFICATION\] | Single active sequencer/preconfirmation trust plus Ethereum settlement/fault-proof governance. Docs describe Stage 1 posture and security council/governance assumptions. | Sequencer/operator trust plus Ethereum DA/proof contracts and upgrade governance. ZK validity reduces some challenge assumptions if active, but current activation and bridge delay status need verification. | L1 validator set/stake-weighted consensus with forks, leaders, and commitment levels. Trust assumptions include stake distribution, validator/client diversity, and RPC provider quality. |
| What Mantle can realistically borrow | Stablecoin memos, virtual-address deposit attribution, fee sponsorship, payment-lane policy, issuer policy registry. Harder: stablecoin-native gas and L1 BFT finality because they conflict with MNT-gas L2 identity. | Highest near-term borrowing fit: Base Account-like smart wallet/payment UX, paymaster-funded ERC-20 gas, subscription flows, Flashblocks-like preconfirmations if compatible with Mantle sequencer stack. | Extend existing Mantle direction: Arsia total-fee API, OP Stack alignment, ZK validity proof messaging, bridge/token-list DX. Add payment-specific SDK/app primitives before protocol hardforks. | Borrow concepts, not architecture: explicit account-lock/congestion isolation, token extension patterns, memo/log conventions, compute-budget transparency. Full SVM model is not realistic for Mantle without abandoning EVM compatibility. |

## Chain-by-Chain Design Essence

### Tempo

Tempo’s essence is “payments as protocol semantics.” The design does not merely host ERC-20 transfers on a cheap chain; it changes transaction type, fee token model, token standard, blockspace policy, DEX, and compliance hooks around stablecoin payment needs.

Key design points:

* L1 architecture with Simplex BFT deterministic finality claims, using Reth/revm-derived implementation components.
* Tempo Transaction is an EIP-2718 transaction type. Local code verifies type ID `0x76`, fee-payer signatures, expiring nonce support, and time-window fields.
* Fees are paid in TIP-20 stablecoins with FeeManager/Fee AMM conversion and validator payout preferences, not a standard ETH/MNT/SOL gas-token model.
* TIP-20 extends ERC-20-like payment behavior with 32-byte memos, rewards, policy integration, and fee compatibility.
* TIP-403 provides shared transfer policy infrastructure for regulated/controlled stablecoins.
* Stablecoin DEX is enshrined protocol infrastructure with price-time priority orderbook/flip order/multi-hop mechanics.
* EVM compatibility is practical but partial. Local code confirms non-zero transaction value is rejected in relevant paths, so “EVM compatible” should not mean “Ethereum-equivalent.”

Risks and caveats:

* Exact live finality distribution, validator set decentralization, and current permissioning state are \[NEEDS VERIFICATION\].
* TIP status and hardfork activation status should be refreshed before WHI-317 freezes final claims.
* Liquidity assumptions for fee conversion and stablecoin DEX depth are \[NEEDS VERIFICATION\].

### Base

Base’s essence is “general-purpose Ethereum compatibility plus consumer-grade account UX.” It does not rebase the protocol around stablecoins; it keeps OP Stack/Ethereum semantics and moves payment UX into account, paymaster, wallet, and app layers.

Key design points:

* OP Stack/Ethereum L2 with rollup finality stages and Flashblocks sequencer preconfirmations.
* Flashblocks stream 200ms incremental state updates inside the standard 2s block interval; this is preconfirmation, not equivalent to Tempo’s BFT finality.
* Fees are ETH-denominated L2 execution + L1 security cost with OP Stack EIP-1559 parameters and a minimum base fee.
* Base Account is ERC-4337 smart-wallet infrastructure with passkeys, one-tap USDC payments, and multichain support.
* ERC-20 gas payment exists through paymasters, including USDC, but it is an account/paymaster-layer abstraction.
* Recurring payments are enabled through Base Subscriptions/Spend Permissions with USDC settlement at the application/account layer.

Risks and caveats:

* Flashblock reorg/preconfirmation behavior should not be overcompared with deterministic L1 finality.
* Base’s enterprise/compliance story is strong at Coinbase/account/product layer, but not a protocol-native TIP-403 equivalent in the sources reviewed.

### Mantle

Mantle’s essence is “EVM-compatible MNT-gas L2 with OP Stack alignment and ZK validity migration.” Its current differentiator is not payment-native semantics; it is Ethereum alignment, MNT ecosystem economics, and a modular/proof-upgrade path.

Key design points:

* Mantle v2 docs describe sequencer ordering, rollup block production, `op-batcher` posting to Ethereum blobs, and `Mantle-Succinct-Proposer` submitting ZK validity proofs.
* Transaction lifecycle is rollup-native: user transaction -> sequencer/op-geth execution -> batch/DA -> proof -> L1 verification/finalization.
* Official notices describe migration of DA to Ethereum blobs and OP Succinct withdrawal-period changes; wording mixes future transition notices and current architecture docs, so current mainnet activation status is \[NEEDS VERIFICATION\].
* Arsia introduces a three-part fee model: L2 execution fee + L1 data fee + operator fee, dynamic EIP-1559 parameters, and `eth_estimateTotalFee`.
* Mainnet network details list chain ID 5000 and MNT as token symbol.
* Mantle docs say the API shares Ethereum JSON-RPC implementation, with Mantle-specific methods and unsupported node-wallet methods.
* Account abstraction is documented through Etherspot and Particle, not protocol-native AA.

Risks and caveats:

* Current production status of Ethereum blob DA migration, OP Succinct proof flow, and 12-hour withdrawal period must be verified from on-chain contracts/releases before WHI-317.
* No official source reviewed shows Mantle-native stablecoin gas, payment lane, transfer memo standard, stablecoin DEX, or TIP-403-like shared compliance registry.
* Mantle mRWA compliance approach remains \[NEEDS VERIFICATION\].

### Solana

Solana’s essence is “custom high-performance L1 with explicit state access and programmable asset accounts.” It is not an EVM chain, but it is a valuable reference for throughput, account contention, token-program feature design, and payment-friendly primitives.

Key design points:

* Accounts are the fundamental state unit, keyed by 32-byte addresses, with lamports/data/owner/executable/rent fields.
* Transactions contain instructions, signatures, recent blockhash, and explicit account addresses; execution is atomic and tx size is capped at 1,232 bytes.
* Programs are executable sBPF accounts and are stateless; mutable state lives in separate data accounts.
* Fees are paid in SOL: 5,000 lamports per signature plus optional prioritization fee based on compute-unit price and limit.
* Token Extensions / Token-2022 provide rich token-level controls relevant to payments and compliance-like behavior.
* Memo Program validates UTF-8 memos and signer approvals/logs, giving an official memo convention but not the same as TIP-20-native memo semantics.
* Commitment levels are processed/confirmed/finalized; Anza docs state finalized requires 66%+ stake voting and 31+ confirmed blocks atop.

Risks and caveats:

* Exact current Solana finality wall-clock timing should be \[NEEDS VERIFICATION\]; this document avoids treating “\~400ms finality” as a sourced current fact.
* “Local fee markets” should be used carefully. Fetched official docs support compute-budget/account-lock/resource-limit facts; a precise current protocol description of localized fee markets needs a dedicated source pass.

## Innovation Analysis

| Innovation dimension | Tempo approach | Base approach | Mantle approach | Solana approach | Better for payment use cases | Better for general-purpose use cases | Evidence |
| -- | -- | -- | -- | -- | -- | -- | -- |
| Account abstraction | Protocol-native Tempo Transaction with passkeys/WebAuthn/P256, sponsorship, batching, fee payer signatures, and access-key style flows. | ERC-4337 smart-wallet layer through Base Account; passkeys and one-tap USDC payments live above the protocol. | Third-party ERC-4337-style tooling through Etherspot/Particle in current docs; no protocol-native AA found. | Program/account model enables custom signing/control patterns, PDAs, and programmatic ownership, but not ERC-4337-style account UX. | Tempo for protocol-native payment AA; Base for production-ready EVM checkout UX. | Base, because it preserves standard EVM/account semantics while adding smart-wallet UX. | Tempo Tx docs/local code; Base Account docs; Mantle AA docs; Solana accounts/programs docs. |
| Nonce model | Tempo Tx supports expiring nonce key/time-window semantics; local code verifies expiring nonce constants and valid-before/valid-after fields. | Standard Ethereum nonce model at protocol level; AA can abstract UX but not L2 protocol nonces. | Standard Ethereum-style signed transaction model in docs; no native parallel/expiring nonce primitive found. | Transactions use recent blockhash validity and explicit accounts; concurrency comes from account access/lock model rather than Ethereum nonce sequencing. | Tempo for payment concurrency and scheduled/expiring payment flows. | Solana for high-throughput custom execution where apps can manage explicit account access; Base/Mantle for EVM familiarity. | Tempo local code; Base/Mantle JSON-RPC/EVM docs; Solana transactions/accounts docs. |
| Gas token / fee abstraction | Fees paid in supported TIP-20 stablecoins via FeeManager/Fee AMM; no separate native gas token requirement in the user-facing model. | ETH is protocol gas; ERC-20/USDC gas payment can be handled through Base Account/paymasters. | MNT is gas token; Arsia introduces improved fee accounting but not stablecoin-native gas. | SOL is required for transaction fees. | Tempo, because stablecoin gas directly matches stablecoin payments. Base is strong when paymasters are available. | Base/Mantle for standard EVM economics; Solana for native SOL resource pricing. | Tempo fee docs/local base-fee code; Base network fees/paymaster docs; Mantle fee/quick access docs; Solana fee docs. |
| Blockspace / congestion isolation | Payment Lane reserves/prioritizes payment-class blockspace and constrains non-payment gas in spec; live behavior \[NEEDS VERIFICATION\]. | Flashblocks reduce perceived latency with 200ms preconfirmations, but blockspace remains general-purpose. | Arsia improves dynamic fee/modeling; no payment-specific lane found in docs. | Explicit account access, compute budgets, and account/resource limits support high parallelism and hot-account contention visibility; precise local fee market mechanics \[NEEDS VERIFICATION\]. | Tempo if Payment Lane works as specified; Solana for independent-account high-throughput transfers. | Base/Mantle for general-purpose EVM apps; Solana for non-EVM high-throughput apps. | Tempo blockspace docs/local header fields; Base Flashblocks docs; Mantle Arsia docs; Solana fees/compute/accounts docs. |
| Token standard | TIP-20 stablecoin-first standard with memos, fee compatibility, policy integration, rewards, virtual-address flows. | ERC-20 standard plus Base Account/USDC payment product layer. | ERC-20-style assets with Mantle bridge/token-list processes; no native payment token standard found. | SPL Token / Token-2022 with extensions for transfer fees, confidential transfer, memo transfer, default account state, transfer hooks, permanent delegate, pausable. | Tempo for stablecoin payments/reconciliation; Solana Token-2022 for flexible issuer controls. | Base/Mantle for EVM ecosystem compatibility; Solana for non-EVM token-program flexibility. | TIP-20 docs; Base Account/payment docs; Mantle Quick Access/token list docs; Solana token/extension docs. |
| Compliance / issuer controls | TIP-403 shared policy registry and TIP-20 policy integration are protocol-visible. Production adoption \[NEEDS VERIFICATION\]. | Compliance controls are app/token/account-layer; no reviewed protocol-native shared policy registry. | mRWA/compliance mechanism remains \[NEEDS VERIFICATION\]; no TIP-403 equivalent found in official network docs. | Token-2022 extensions can implement issuer controls, transfer hooks, default states, permanent delegates, pausing, and confidential transfer patterns. | Tempo for shared stablecoin issuer policy if production status is confirmed; Solana for flexible token-level issuer controls. | Base/Mantle for broad EVM app compatibility; Solana where custom token behavior is central. | TIP-403/TIP-20 docs; Base Account docs; Mantle docs gap; Solana Token Extensions docs. |
| Payment infrastructure | Stablecoin fees, TIP-20 memos, virtual addresses, MPP, enshrined Stablecoin DEX, Fee AMM, access keys, payment-lane blockspace. | Base Account, Base Pay/Subscriptions, Spend Permissions, ERC-20 paymasters, USDC flows, Flashblocks preconfirmations. | EVM L2, MNT gas, bridge/token list, AA providers, fee estimation; no native stablecoin payment stack found. | SPL/Token-2022 assets, Memo Program, low-cost transfers, high-performance account model; no fetched MPP-like official standard. | Tempo for protocol-native payment rails; Base for near-term consumer checkout distribution. | Base/Mantle for EVM generality; Solana for high-performance non-EVM applications. | Tempo payment/fee/DEX docs; Base Account/paymaster/subscription docs; Mantle Quick Access/API/AA docs; Solana token/memo docs. |

## Strategic Positioning Map

Axis definitions:

* X-axis: Payment-specialized -> General-purpose
* Y-axis: EVM-compatible / EVM-derived -> Custom VM / non-EVM

|  | Payment-specialized | General-purpose |
| -- | -- | -- |
| EVM-compatible / EVM-derived | Tempo: payment-specialized, EVM-derived but materially modified. It should be placed left of Mantle/Base, with a caveat that compatibility is partial and payment semantics are protocol-specific. | Base: standard EVM/OP Stack general-purpose L2 with strong account/payment product UX. Mantle: EVM/MNT-gas general-purpose L2 with OP Stack alignment, ZK-validity/blob-DA direction, and no verified native payment primitives. |
| Custom VM / non-EVM | No reviewed chain sits cleanly here. A hypothetical payment-specialized SVM/non-EVM chain would occupy this quadrant. | Solana: custom SVM/sBPF L1 with high-performance general-purpose execution and mature token-program ecosystem. |

```mermaid
quadrantChart
    title Four-Chain Positioning
    x-axis Payment-specialized --> General-purpose
    y-axis EVM-compatible / EVM-derived --> Custom VM / non-EVM
    quadrant-1 General-purpose Custom VM
    quadrant-2 Payment-specialized Custom VM
    quadrant-3 Payment-specialized EVM-derived
    quadrant-4 General-purpose EVM-compatible
    Tempo: [0.18, 0.25]
    Base: [0.78, 0.18]
    Mantle: [0.72, 0.20]
    Solana: [0.76, 0.86]
```

Interpretation for Mantle:

1. Mantle currently clusters closer to Base than Tempo. Both Mantle and Base preserve EVM-style developer assumptions, use non-stablecoin native gas, and rely on account/app/paymaster layers for better payment UX.
2. Tempo’s position is differentiated because it moves payment concerns into protocol semantics. Mantle can borrow selected primitives, but the more it borrows protocol-native stablecoin behavior, the more it must reconcile that with MNT gas and rollup economics.
3. Solana’s position is a technology benchmark, not a direct migration target. Its custom VM/account model helps explain why it scales different workloads, but Mantle’s EVM compatibility would be compromised by a direct execution-model copy.
4. The plausible Mantle move is a diagonal nudge leftward from “general-purpose EVM L2” toward “payment-capable EVM L2,” using account/paymaster UX, official payment metadata standards, and issuer policy interfaces before deep protocol changes.

## Payment Workload Fit

| Payment workload | Tempo fit | Base fit | Mantle fit | Solana fit | Mantle borrowing implication |
| -- | -- | -- | -- | -- | -- |
| Consumer checkout / one-time USDC payment | Very high: stablecoin fee payment, memos, sponsorship, fast deterministic settlement claims. | High: Base Account one-tap USDC payments and Flashblocks preconfirmation; still ETH gas underneath unless paymaster used. | Medium: EVM UX and cheap L2 possible, but no protocol-native stablecoin payment flow found. | Medium-high: mature stablecoin transfers, but SOL fee requirement and non-EVM onboarding. | Build paymaster/account abstraction first; consider transfer memo/payment request standards before protocol hardforks. |
| Merchant reconciliation / deposit attribution | Very high: TIP-20 memos and virtual-address deposits are purpose-built. | Medium: app-layer metadata, ERC-20 events, Base Account profile/payment APIs; no protocol token memo standard. | Medium-low: standard ERC-20 event indexing; no verified native memo/virtual-address primitive. | Medium-high: Memo Program and associated token accounts support conventions, but not built into every token transfer. | Add an official Mantle stablecoin payment SDK/spec for memo-like metadata and deposit attribution. |
| Subscriptions / delegated recurring charges | High: enhanced access keys and scheduled/authorized transaction docs suggest native-feeling delegation; exact production status \[NEEDS VERIFICATION\]. | High: Base Subscriptions and Spend Permissions are explicit. | Medium: possible through smart contracts/AA providers, but no official recurring payment primitive found. | Medium: programmable accounts can implement it, but wallet/account UX is application-specific. | Base-style Spend Permissions are the closest high-fit pattern for Mantle. |
| Machine/API payments | Very high: Tempo docs include Machine Payments Protocol and MPP-gated services. | Medium: Base has x402/AI-agent docs in index, but not deeply researched here. | Low-medium: generic EVM payments possible; no official Mantle machine-payment standard found. | Medium: low-cost token transfers possible, but no fetched official MPP-like standard. | If Mantle wants this wedge, start with SDK/protocol standard, not L1-style consensus changes. |
| Stablecoin FX / fee conversion | Very high: Fee AMM and enshrined Stablecoin DEX are protocol surfaces. | Medium: third-party DEX ecosystem/USDC liquidity; no enshrined DEX. | Medium: third-party DEX ecosystem; no enshrined stablecoin DEX found. | High ecosystem liquidity via third-party routers/DEXs; not enshrined. | Enshrined DEX is a large protocol commitment; a curated payment router/SDK is a lower-risk first step. |
| Regulated issuer token controls | High: TIP-403 registry and TIP-20 policy integration. | Medium: app/token contracts can enforce policies; no shared registry found. | \[NEEDS VERIFICATION\]: mRWA/compliance approach not sourced in official network docs. | Medium-high: Token-2022 extensions support issuer controls, but policy design is token-specific. | Investigate whether Mantle can standardize issuer policy interfaces without changing core gas/token economics. |
| High-volume unrelated payment bursts under congestion | High if Payment Lane works as designed; exact live behavior \[NEEDS VERIFICATION\]. | Medium: Flashblocks improve inclusion latency, but blockspace remains general-purpose. | Medium: Arsia fee model improves pricing; no differentiated payment lane found. | High for non-conflicting accounts; congestion around hot accounts still matters. | A sequencer policy / reserved transfer class is more realistic than adopting SVM. |

## Strategic Implications for Mantle

These are inputs for WHI-316 and WHI-317, not final recommendations.

1. Mantle’s current comparative gap is payment semantics, not raw EVM compatibility. Against Base, Mantle can already tell an EVM L2 story; Tempo’s gap is stablecoin-native UX, payment metadata, fee abstraction, and issuer/compliance primitives.
2. Base is the most realistic near-term borrowing target. Paymaster-based ERC-20 gas, smart-account checkout, spend permissions, and subscription UX map cleanly onto Mantle’s EVM stack without changing MNT as gas token.
3. Tempo shows what a payment-first chain looks like when protocol economics, token standard, transaction type, blockspace, and DEX are optimized for stablecoins. Mantle can borrow selected patterns, but stablecoin-native gas and deterministic L1 finality are structurally hard for a MNT-gas rollup.
4. Solana is useful mainly as a conceptual comparator. Account-local resource isolation, explicit account access, rich token extensions, and memo conventions are relevant. Replacing Mantle’s EVM with SVM-like execution is not a realistic borrow path for this strategy cycle.
5. Mantle’s existing Arsia/OP Succinct path can still support a payment narrative if paired with product-level primitives: stablecoin payment SDK, official memo/deposit attribution conventions, paymaster recipes, total-fee estimation, and curated issuer/token-list workflows.
6. Mantle should avoid claiming Tempo-equivalent finality unless it distinguishes sequencer preconfirmation, rollup finality, proof verification, Ethereum finality, and bridge withdrawal finality.
7. The strongest “Mantle-specific” angle may be payment/RWA productization on top of an Ethereum-aligned ZK-validity L2, not a wholesale protocol rewrite into a payment L1.

## Confidence Assessment

Legend: ✅ Verified = confirmed in current official docs and/or local code; ⚠️ Inferred = supported but involves interpretation, absence-of-evidence, or one chain has weaker documentation; ❓ Uncertain = roadmap/current status/adoption not sufficiently verified.

| Dimension | Tempo | Base | Mantle | Solana | Notes |
| -- | -- | -- | -- | -- | -- |
| Architecture / execution | ✅ | ✅ | ⚠️ | ✅ | Mantle architecture docs are clear, but current activation status of DA/proving migration needs verification. |
| Consensus / finality | ⚠️ | ✅ | ❓ | ⚠️ | Base docs distinguish stages clearly. Tempo finality is sourced but live validator/performance status is unverified. Mantle proof/bridge current status is uncertain. Solana commitment semantics are verified; exact wall-clock finality is not. |
| Account abstraction | ✅ | ✅ | ⚠️ | ⚠️ | Tempo/Base are explicitly documented. Mantle is third-party AA tooling. Solana “program-based AA” is a conceptual framing from account/program model, not a single official AA standard. |
| Nonce model | ✅ | ✅ | ✅ | ⚠️ | Tempo expiring nonce fields verified in code. Base/Mantle standard EVM nonce model. Solana blockhash/account model verified, but “per-account parallel nonce” shorthand should be avoided. |
| Gas token / fee model | ✅ | ✅ | ✅ | ✅ | Gas-token facts are directly sourced. Mantle Arsia activation status still needs confirmation if used as current mainnet behavior. |
| Blockspace / congestion isolation | ⚠️ | ✅ | ⚠️ | ⚠️ | Tempo Payment Lane spec exists but live behavior unknown. Base Flashblocks documented. Mantle has fee-model improvements, not payment lanes. Solana resource/account facts verified; local fee-market mechanics need more sourcing. |
| Token standard | ✅ | ✅ | ✅ | ✅ | TIP-20, ERC-20, ERC-20-style Mantle assets/token list, and SPL/Token-2022 are sourced. Mantle “no TIP-20 equivalent” is based on official-docs absence. |
| Compliance / issuer controls | ⚠️ | ⚠️ | ❓ | ⚠️ | TIP-403 and Token-2022 controls are documented; production adoption and exact compliance posture remain interpretive. Mantle mRWA/compliance is unresolved. |
| Payment infrastructure | ⚠️ | ✅ | ⚠️ | ⚠️ | Tempo has rich payment docs but adoption/liquidity unverified. Base Account payment flows are well documented. Mantle gap is inferred from docs absence. Solana has primitives but not a single official payment stack in fetched sources. |
| Ecosystem / GTM | ❓ | ✅ | ❓ | ⚠️ | Base has official account/product docs. Tempo adoption and Mantle/Bybit GTM claims require refresh. Solana ecosystem maturity is broadly known but not deeply sourced in this pass. |
| Developer experience | ⚠️ | ✅ | ✅ | ✅ | Tooling surfaces are sourced; Tempo DX is newer and non-standard despite EVM familiarity. |
| Mantle borrowability | ⚠️ | ⚠️ | ⚠️ | ⚠️ | Borrowability is analysis, not a sourced protocol fact. Treat as WHI-316 input, not final recommendation. |

## Open Questions / Needs Verification

* \[NEEDS VERIFICATION\] Mantle current mainnet status for Ethereum blob DA migration, OP Succinct proof verification, and 12-hour canonical bridge withdrawal period. Docs contain both current-architecture and dated transition language.
* \[NEEDS VERIFICATION\] Mantle mRWA/compliance mechanism. No official source reviewed showed a TIP-403-like registry or a detailed mRWA compliance architecture.
* \[NEEDS VERIFICATION\] Tempo current validator set, validator permissioning, and concrete permissionless roadmap dates.
* \[NEEDS VERIFICATION\] Tempo live finality distribution and production latency under payment/non-payment congestion.
* \[NEEDS VERIFICATION\] Tempo TIP activation status across TIP-1009, TIP-1011, TIP-1022, T2/T3/T4 upgrades, and any mainnet/testnet divergence.
* \[NEEDS VERIFICATION\] Fee AMM and stablecoin DEX liquidity depth on Tempo; protocol design alone does not prove production execution quality.
* \[NEEDS VERIFICATION\] Exact current Solana wall-clock finality timings. Official sources support commitment semantics and 31+ block lockout, not a current universal “\~400ms finality” claim.
* \[NEEDS VERIFICATION\] Precise current Solana local fee market mechanics from official Agave/Solana sources; fetched docs support compute-budget/account-lock/resource-limit facts, but not a complete localized-fee-market claim.
* \[NEEDS VERIFICATION\] Base roadmap for Flashblocks and whether future preconfirmation guarantees change materially beyond current docs.
* \[NEEDS VERIFICATION\] Bybit/Mantle GTM/operator relationship if used in final strategy language; keep phrasing conservative unless sourced from official Mantle material.

## Inputs for WHI-316 / WHI-317

For WHI-316 strategy work, treat these as candidate decision questions:

1. Should Mantle pursue payment differentiation primarily through account/paymaster/product standards, or through protocol changes?
2. Which Tempo primitives are high-leverage and low-conflict with MNT gas: memos, virtual deposit attribution, issuer policy registry, stablecoin fee sponsorship, or payment-lane scheduling?
3. Is the target competitor Base or Tempo? If Base, the priority is EVM UX and distribution; if Tempo, the priority is stablecoin-native semantics.
4. Can Mantle make MNT gas compatible with stablecoin checkout UX via paymasters without weakening MNT economics?
5. What proof/finality wording is safe for external strategy: sequencer inclusion, proof finalization, Ethereum finality, and bridge withdrawal should be separated.

For WHI-317 final report, recommended phrasing boundaries:

* Say: “Base narrows user-perceived latency through 200ms Flashblocks preconfirmations.” Do not say it has Tempo-equivalent deterministic finality.
* Say: “Tempo’s strongest differentiation is payment-native economic semantics.” Do not reduce Tempo to “low latency EVM.”
* Say: “Mantle’s official docs describe a ZK validity / Ethereum blob DA direction, but current deployment status needs confirmation.” Do not overclaim migration completion without release/on-chain verification.
* Say: “Solana provides a high-performance custom-L1 comparator with explicit account/state access.” Do not say Mantle can directly borrow Solana’s execution model without losing EVM compatibility.
* Say: “Mantle can realistically borrow Base-style account/paymaster UX fastest, then selectively standardize stablecoin payment metadata and issuer controls.” Do not present a final product roadmap until WHI-316 completes.