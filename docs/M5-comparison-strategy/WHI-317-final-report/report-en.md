## Table of Contents

 1. Executive Summary
 2. Tempo Architecture Overview
 3. What Changed Since January 2026
 4. Tempo vs Mantle Deep Comparison
 5. Four-Chain Context
 6. Payment Use Case, Ecosystem & Traction Analysis
 7. Recommendations for Mantle
 8. Open Questions / Needs Verification
 9. Appendix A — Merged Source Registry
10. Appendix B — TIP Catalog Summary
11. Appendix C — Glossary
12. Appendix D — Changelog from v1 to v2

## Source Basis and Confidence Labels

This report synthesizes the completed Tempo Deep Dive upstream documents from <issue id="20ca75aa-680f-43fc-9565-756ac63cf56c">WHI-300</issue> through <issue id="c571e9a7-250b-4919-94a9-cbf0c4f723fb">WHI-320</issue>, with <issue id="a75b4b42-3b27-493b-b4ed-da2c287bd86a">WHI-315</issue> as the primary Tempo-vs-Mantle comparison input, <issue id="b15dc9cb-dfc5-4e79-8649-a3fdfa6770a9">WHI-316</issue> as the primary recommendations input, and <issue id="c571e9a7-250b-4919-94a9-cbf0c4f723fb">WHI-320</issue> as supplemental four-chain context. It does not treat issue seed values as facts. Mantle-side claims are only used when they trace to <issue id="a75b4b42-3b27-493b-b4ed-da2c287bd86a">WHI-315</issue>, <issue id="b15dc9cb-dfc5-4e79-8649-a3fdfa6770a9">WHI-316</issue>, <issue id="c571e9a7-250b-4919-94a9-cbf0c4f723fb">WHI-320</issue>, or their cited Mantle sources; otherwise they are marked `[NEEDS VERIFICATION]`.

Confidence labels are inherited from upstream documents: `Verified / High` means the claim is directly sourced in upstream research; `Moderate` means the claim is supported but still has version drift, live-state, or implementation uncertainty; `[NEEDS VERIFICATION]` means the final report should not be used as an external public claim without a fresh source check.

## 1\. Executive Summary

Tempo is an EVM-compatible but materially payment-specialized chain. Its design moves stablecoin payment concerns into protocol and first-party surfaces: a native Tempo Transaction type, stablecoin fee payment, TIP-20 stablecoin semantics, TIP-403 policy controls, payment-lane blockspace, an enshrined Stablecoin DEX, Fee AMM conversion, Virtual Addresses, MPP for machine payments, and Zones for private enterprise execution. This matters to Mantle because Tempo shows what a chain looks like when payment UX, issuer controls, reconciliation, and fee predictability are first-order architecture goals rather than app-layer conveniences. \[U302\] \[U303\] \[U304\] \[U305\] \[U306\] \[U308\] \[U309\] \[U310\] \[U318\]

Mantle should not copy Tempo wholesale. Mantle is better framed as a general-purpose, Ethereum-aligned, MNT-gas L2 with EVM compatibility, existing DeFi/liquidity distribution, bridge/token-list infrastructure, public governance, and an OP Stack / ZK-validity / Ethereum blob DA direction that still requires live-state verification before final public wording. Mantle's opportunity is to become a payment-capable EVM L2, not a payment-specialized L1 clone. \[U315\] \[U316\] \[U320\] \[M-ARCH\] \[M-TXLIFE\] \[M-DA\] \[M-ARSIA\]

### Top 3 Takeaways for Decision-Makers

1. Tempo's strongest differentiation is not only speed; it is payment-native semantics. Stablecoin fees, memos, policy hooks, sponsored/batched/passkey transactions, payment-lane blockspace, virtual addresses, and MPP jointly reduce payment operational friction. \[U302\] \[U303\] \[U304\] \[U305\] \[U309\] \[U310\]
2. Mantle's best near-term path is app/account/SDK/liquidity-layer adaptation: paymaster-backed USDC/USDT payment UX, payment reference and deposit-attribution standards, and a payment-grade stablecoin registry/liquidity program. These moves preserve MNT gas and EVM compatibility. \[U316\]
3. The risky copy targets are protocol-native stablecoin gas, a Tempo-style native transaction type, an enshrined DEX, payment lanes as hard validity rules, and Zones-like private execution. These should be PoC/discovery/later tracks unless Mantle validates demand and feasibility. \[U316\] \[U315\]

### Key Differences in 30 Seconds

| Dimension | Tempo | Mantle | Decision Relevance | Confidence |
| -- | -- | -- | -- | -- |
| Chain identity | Payment-specialized L1 / EVM-derived chain | General-purpose Ethereum L2 / liquidity rollup | Borrow selectively; do not clone architecture | High \[U315\] |
| Gas / fees | USD-denominated stablecoin fees through TIP-20 and Fee AMM | MNT gas; Arsia fee model/current state needs live check | Use paymasters first, not native fee redesign | Moderate \[U304\] \[U316\] |
| Account UX | Native Tempo Tx with sponsorship, batching, passkeys, access keys, validity windows | Third-party / app-layer AA documented; native equivalent not verified | Base-style AA/paymaster path is fastest | High for Tempo, Moderate for Mantle \[U302\] \[U315\] |
| Token / compliance | TIP-20 + TIP-403 stablecoin/payment policy substrate | Standard ERC-20/token-list/bridge model; native policy registry not verified | Adapt as templates/registry/policy contracts | Moderate \[U303\] \[U311\] |
| Payment ops | Memos, Virtual Addresses, MPP, payment lanes, Stablecoin DEX | Generic EVM transfers/DeFi; native equivalents not verified | Build metadata/indexer/paymaster/liquidity stack | High for Tempo, Moderate for Mantle \[U318\] \[U319\] |

## 2\. Tempo Architecture Overview

### 2.1 Payment-Specific Architecture

Tempo is best understood as a payment-specialized EVM-derived chain, not as a standard EVM chain with cheaper transfers. Upstream research shows modifications across transaction encoding, fee collection, token precompiles, compliance policy hooks, orderbook exchange, blockspace accounting, private execution, and payment SDKs. \[U302\] \[U303\] \[U304\] \[U305\] \[U306\] \[U307\] \[U308\] \[U314\]

```mermaid
flowchart TB
    Users[Wallets, merchants, agents] --> Tx[Tempo Transaction 0x76]
    Tx --> AA[Native AA: passkeys, keychain, batching, sponsorship]
    Tx --> Fees[Fee token selection: TIP-20 stablecoins]
    Fees --> FeeAMM[Fee AMM / FeeManager]
    Tx --> Token[TIP-20 precompile]
    Token --> Policy[TIP-403 policies]
    Token --> Memo[Memos / rewards / fee eligibility]
    Tx --> Blockspace[Simplex BFT + Payment Lane accounting]
    Token --> DEX[Enshrined Stablecoin DEX]
    Users --> MPP[Machine Payments Protocol]
    Enterprise[Enterprise apps] --> Zones[Tempo Zones]
    Zones --> Mainnet[Tempo Mainnet settlement / bridging]
```

The strategic pattern is vertical integration around payment workflows. A payer can authorize a stablecoin payment with app-friendly account controls; an issuer can attach transfer policy; a merchant can reconcile through memos or virtual-address attribution; validators can be paid through a stablecoin fee preference and conversion path; and payment apps get a documented developer stack. \[U302\] \[U303\] \[U304\] \[U310\] \[U314\]

### 2.2 Transaction Model and Native Account Abstraction

Tempo Transaction type `0x76` is the verified current transaction type in upstream source review. The report preserves the upstream conflict that some docs/RPC references mention `0x54`; <issue id="d338f3f1-f935-4cba-a2fe-5440884fb5c9">WHI-302</issue>/<issue id="a75b4b42-3b27-493b-b4ed-da2c287bd86a">WHI-315</issue> use `0x76` as the implementation/spec-backed value and flag the conflict for verification. \[U302\] \[U315\]

The transaction model includes native payment-oriented account abstraction features: fee-token selection, batch calls, `fee_payer_signature` sponsorship semantics, key authorization, validity windows, P256/WebAuthn/passkey support, and parallel/expiring nonce patterns. The report avoids claiming an explicit `fee_payer` field unless verified; upstream research specifically called out that safer wording is sponsorship through `fee_payer_signature`. \[U302\] \[U310\]

```mermaid
sequenceDiagram
    participant User
    participant Wallet
    participant Sponsor as Fee payer / sponsor
    participant Tempo as Tempo RPC / execution
    participant Token as TIP-20 token
    User->>Wallet: Approves payment intent
    Wallet->>Wallet: Builds Tempo Tx 0x76 with calls, fee_token, validity window
    Sponsor->>Wallet: Adds fee_payer_signature when sponsored
    Wallet->>Tempo: Submits signed Tempo Tx
    Tempo->>Token: Checks balance, policy, memo, fee eligibility
    Tempo->>Tempo: Executes batched calls and nonce rules
    Tempo-->>User: Receipt with payment and fee-token outcome
```

For Mantle, the comparison point is that reviewed official docs point account-abstraction developers to third-party/provider layers such as Etherspot and Particle; no native Tempo-equivalent transaction type was verified. Mantle can still support strong payment UX through ERC-4337/EIP-7702-style smart accounts and paymasters, but that is middleware/product architecture rather than a protocol-native transaction model. \[U315\] \[U316\]

### 2.3 TIP-20, TIP-403, Compliance, and Fee Model

TIP-20 is Tempo's stablecoin-oriented token standard implemented at precompile/protocol level. Upstream research attributes memos, rewards, policy hooks, fee eligibility, virtual-address compatibility, and stablecoin payment semantics to TIP-20 rather than to arbitrary ERC-20 transfers. \[U303\] \[U310\]

TIP-403 provides a shared policy registry pattern for whitelist/blacklist and compound transfer policies. It is relevant because payment and issuer workflows require more than a transferable balance: issuers may need role-based controls, pausing, mint/burn, compliance policy, and stablecoin lifecycle tooling. Production issuer adoption and exact live policy usage still require verification. \[U303\] \[U311\]

```mermaid
flowchart LR
    Sender --> Transfer[TIP-20 transfer with optional memo]
    Transfer --> PolicyCheck{TIP-403 / token policy check}
    PolicyCheck -- pass --> Ledger[Token balance update]
    PolicyCheck -- fail --> Reject[Reject / revert]
    Ledger --> MemoLog[Memo / reference indexed]
    Issuer[Issuer / compliance admin] --> Registry[Policy registry]
    Registry --> PolicyCheck
    Wallet[Wallet / merchant SDK] --> MemoLog
```

Tempo's fee system is stablecoin-native. Fees are USD-denominated and paid in eligible TIP-20 stablecoins; FeeManager/Fee AMM can convert payer fee tokens into validator-preferred stablecoins. The Stablecoin DEX and the Fee AMM are separate systems: the DEX is an enshrined orderbook for stablecoin trading/routing, while the Fee AMM is for transaction-fee conversion. \[U304\] \[U306\] \[U315\]

```mermaid
flowchart TB
    Payer[Payer chooses eligible TIP-20 fee token] --> Quote[USD-denominated fee quote]
    Quote --> MaxFee[Max fee collected]
    MaxFee --> Execution[Transaction execution]
    Execution --> Refund[Unused amount refunded]
    Execution --> FeeManager[FeeManager]
    FeeManager --> FeeAMM[Fee AMM conversion]
    FeeAMM --> Validator[Validator preferred stablecoin]
    DEX[Stablecoin DEX orderbook] -. separate user liquidity path .-> UserSwap[User stablecoin swaps]
```

### 2.4 Consensus, Payment Lanes, and Stablecoin DEX

<issue id="e98dc2a0-473c-492a-be59-803a2f764a0e">WHI-305</issue> describes Tempo's use of Simplex BFT through Commonware and deterministic sub-second finality claims, with payment-lane blockspace designed to preserve payment throughput by constraining non-payment gas. Live validator set, validator economics, and production finality distribution remain `[NEEDS VERIFICATION]`. \[U305\] \[U312\]

```mermaid
flowchart LR
    Block[Candidate block] --> LaneCheck{Payment Lane accounting}
    LaneCheck --> PaymentGas[Payment-class gas]
    LaneCheck --> NonPaymentGas[Non-payment gas capped]
    PaymentGas --> BFT[Simplex BFT consensus]
    NonPaymentGas --> BFT
    BFT --> Final[Deterministic finalized block]
```

<issue id="5503cd1c-c3ba-4e79-b069-28aa442fe705">WHI-306</issue> describes an enshrined Stablecoin DEX: an orderbook-style stablecoin exchange with quote-token routing and Flip Orders. The DEX should be framed as a stablecoin liquidity primitive, not as the same component as fee conversion. The report does not use DEX existence as proof of production liquidity depth; liquidity, volume, market-maker participation, and routing quality remain verification items. \[U306\] \[U319\]

```mermaid
flowchart LR
    Trader[User / app swap] --> CLOB[Stablecoin DEX CLOB]
    CLOB --> Orderbook[Price-time priority orderbooks]
    CLOB --> Routing[Quote-token / multi-hop routing]
    CLOB --> Fill[Stablecoin swap fill]
    TxFee[Transaction fee payment] --> FeeAMM[Separate Fee AMM]
    FeeAMM --> ValidatorToken[Validator fee-token preference]
```

### 2.5 Zones, MPP, Virtual Addresses, and Recurring Payments

Tempo Zones are private validium-style execution environments attached to Tempo Mainnet. They are important for enterprise privacy and private workflow design, but upstream research flags readiness/trust limits: zone operator/sequencer assumptions, prover readiness, liveness, and production maturity should not be overstated. \[U308\]

MPP turns HTTP 402-style payment negotiation into a developer surface for machine/API payments, including one-time charges, sessions, streamed payments, vouchers, and CLI/agent flows. The upstream research marks the MPP TIP-1034/precompile label as unverified, so this report treats MPP as documented product/protocol stack rather than asserting a specific precompile label. \[U309\] \[U314\]

```mermaid
sequenceDiagram
    participant Agent
    participant API
    participant Wallet
    participant Tempo
    Agent->>API: Request protected resource
    API-->>Agent: HTTP 402 + Charge terms
    Agent->>Wallet: Approve Charge / Session / Stream
    Wallet->>Tempo: Submit stablecoin payment or voucher settlement
    Tempo-->>API: Verifiable payment receipt
    API-->>Agent: Resource / continued session access
```

Virtual Addresses provide TIP-20-only deposit forwarding/attribution. They are valuable for exchanges, ramps, and payment platforms because many customer-facing deposit aliases can credit a master account while preserving attribution. The feature should not be generalized to arbitrary tokens: non-TIP-20 transfers can be stranded. \[U310\] \[U319\]

Subscriptions and recurring payments are best described as wallet/app/product patterns using enhanced access keys, spending limits, validity windows, and delegated authorization. Upstream research does not verify a standalone subscription primitive that should be described as separate from the access-key/account model. \[U310\]

```mermaid
flowchart TB
    Customer[Customer virtual address] --> TIP20[TIP-20 transfer path]
    TIP20 --> Precompile[Virtual address / attribution logic]
    Precompile --> Master[Merchant master account]
    Precompile --> Event[Attribution event for customer / invoice]
    Other[Non-TIP-20 asset sent to alias] --> Risk[Stranded funds risk]
```

## 3\. What Changed Since January 2026

The old January report remains useful as narrative context, not as the source of technical truth. <issue id="20ca75aa-680f-43fc-9565-756ac63cf56c">WHI-300</issue> and <issue id="54a8d581-74ca-4d1e-b27d-19e7fe903584">WHI-301</issue> identify old claims that must be removed, caveated, or updated. The final v2 report should treat current upstream research and source registry entries as authoritative. \[U300\] \[U301\]

### 3.1 Errata from the Old Report

| Old / risky claim | v2 handling | Evidence |
| -- | -- | -- |
| Default Delegation / `DEFAULT_7702_IMPL` treated as settled current architecture | Remove or caveat unless freshly source-verified | \[U300\] \[U301\] |
| `systemTransferFrom` as user-facing authorization bypass or Payment Lane mechanism | Do not present as a user-facing bypass or lane mechanism without source verification | \[U301\] \[U307\] |
| Dual mempools such as `aa_2d_pool` / `protocol_pool` | Do not carry forward unless verified against current docs/source | \[U301\] |
| Old sub-block/proposer rebate details | Remove unless current source explicitly verifies | \[U301\] \[U305\] |
| Tempo Transaction type ambiguity (`0x54` vs `0x76`) | Use `0x76` as implementation/spec-backed; preserve conflict | \[U302\] \[U315\] |
| Subscriptions as a standalone protocol primitive | Reframe as pattern built from access keys / validity windows / wallet product flows | \[U310\] |
| Stablecoin DEX and Fee AMM as one system | Separate DEX user liquidity from Fee AMM fee conversion | \[U304\] \[U306\] |

### 3.2 New or Updated Since January

The v2 report adds or updates these areas: Simplex BFT through Commonware; current block/header fields and `shared_gas_limit`; TIP-20 permit, virtual addresses, and compound policies; enhanced access keys and expiring nonces; Stablecoin DEX; Zones; MPP; enterprise features; bridges/ramps/token registry; and the Mantle comparison/recommendation stack. \[U302\] \[U303\] \[U304\] \[U305\] \[U306\] \[U308\] \[U309\] \[U310\] \[U311\] \[U319\]

Tempo Zones changed the privacy story. Instead of treating Tempo only as a public payment chain, v2 must describe private enterprise execution as a strategic direction with explicit trust/readiness caveats. \[U308\]

MPP and AI-agent payments changed the developer-facing story. Tempo is not only optimizing human checkout and merchant settlement; it is also building a programmable payment handshake for APIs, agents, sessions, and streamed payment flows. \[U309\]

Virtual Addresses changed the reconciliation/deposit story. v2 should distinguish TIP-20-native attribution from generic ERC-20 deposit-address patterns and should preserve the stranded-funds caveat for non-TIP-20 transfers. \[U310\]

Enterprise and compliance features changed the issuer story. v2 should describe issuer roles, policy hooks, TIP-403, stablecoin issuance workflows, and advisory services as part of the stablecoin platform surface, while avoiding unverified production-adoption claims. \[U303\] \[U311\] \[U312\]

## 4\. Tempo vs Mantle Deep Comparison

<issue id="a75b4b42-3b27-493b-b4ed-da2c287bd86a">WHI-315</issue> is the primary source for this section. The central conclusion is that Tempo and Mantle optimize different things: Tempo optimizes stablecoin payment semantics; Mantle optimizes EVM/L2 compatibility, Ethereum-aligned settlement, MNT economics, governance, and existing liquidity distribution. \[U315\]

### 4.1 Side-by-Side Matrix

| Dimension | Tempo | Mantle | Strategic Interpretation | Confidence |
| -- | -- | -- | -- | -- |
| Positioning | Payment-specialized EVM-derived L1 | General-purpose Ethereum L2 / liquidity rollup | Mantle should add payment capability without abandoning identity | High \[U315\] |
| Transaction model | Native Tempo Tx `0x76`, sponsorship, batching, passkeys, validity windows | Standard EVM tx model; AA through provider/app layer in reviewed docs | Use smart accounts/paymasters first | High for Tempo; Moderate for Mantle \[U302\] \[U315\] |
| Gas / fees | Stablecoin-native USD fees, FeeManager/Fee AMM | MNT gas; Arsia fee model docs; live state \[NEEDS VERIFICATION\] | Stablecoin UX via paymasters, not protocol gas redesign first | Moderate \[U304\] \[U316\] |
| Token standard | TIP-20 stablecoin precompile with memos, rewards, policies, fee eligibility | ERC-20-style tokens, bridge/token list; no TIP-20 equivalent verified | Payment metadata standard and issuer templates are realistic | Moderate \[U303\] \[U316\] |
| Compliance | TIP-403 shared policy registry and issuer controls | Native equivalent not verified; app/token-level controls possible | Contract/tooling registry first; compliance partners \[NEEDS VERIFICATION\] | Moderate \[U303\] \[U311\] |
| Blockspace/finality | Simplex BFT + payment-lane gas accounting | L2 sequencer, Ethereum blobs/proofs/finality stages | Separate user inclusion from proof/bridge finality | Moderate \[U305\] \[U315\] |
| Privacy | Zones private validium-style environments, early/trust caveats | Native privacy primitive not verified | Discovery only for Mantle | Moderate / \[NEEDS VERIFICATION\] \[U308\] |
| DEX/liquidity | Enshrined Stablecoin DEX + separate Fee AMM | App-layer DeFi/DEX liquidity; depth \[NEEDS VERIFICATION\] | Curated stablecoin router/registry before enshrined DEX | Moderate \[U306\] \[U319\] |
| Asset onboarding | Stablecoin-focused bridges, token registry, liquidity, fee readiness | Official bridge/token list/SDK; standard asset movement | Mantle has a strong base but needs payment-grade registry | High \[U319\] \[U315\] |
| Governance | Faster, internal/security-gated TIP process; some TIP activation conflicts | Public MNT governance/MIP/Snapshot model | Add technical RFC layer, not internal-only process | Moderate \[U313\] \[U316\] |
| DX | Payment-aware SDK/CLI/docs, `tempo request`, machine-readable docs | Familiar EVM docs, Mantle APIs/SDK/Viem/Foundry paths | Build Mantle payment SDK/recipes | High \[U314\] \[U316\] |

### 4.2 Verified Facts vs Assumptions

Verified / high-confidence Tempo facts include native Tempo Transaction type `0x76`, TIP-20/TIP-403 documentation, stablecoin fee model and Fee AMM, Stablecoin DEX design, MPP documentation, and the existence of Zones documentation with explicit trust/readiness caveats. \[U302\] \[U303\] \[U304\] \[U306\] \[U308\] \[U309\]

Verified / high-confidence Mantle facts from upstream comparison include MNT gas, EVM/OP Stack-derived tooling, official bridge/token-list surfaces, Mantle governance parameters, and docs describing Ethereum blob DA and ZK-validity architecture. The live deployment state after Arsia / OP Succinct and exact withdrawal/proving behavior must remain `[NEEDS VERIFICATION]` unless freshly confirmed. \[U315\] \[M-ARCH\] \[M-TXLIFE\] \[M-DA\] \[M-ARSIA\]

Mantle native equivalents were not verified for stablecoin-native gas, payment lanes, TIP-20-like token semantics, TIP-403-like shared compliance registry, MPP, virtual addresses, or Zones-like private execution. This is a docs/source finding, not proof that no ecosystem provider exists; ecosystem equivalents remain `[NEEDS VERIFICATION]`. \[U315\] \[U316\]

### 4.3 Where Tempo Excels

Tempo excels where payment operations benefit from protocol-native behavior: payer UX without volatile gas acquisition, fee sponsorship, stablecoin accounting, memos, virtual deposit attribution, issuer policies, payment-specific blockspace, API/agent payment flows, and enterprise privacy direction. \[U302\] \[U303\] \[U304\] \[U305\] \[U308\] \[U309\] \[U310\] \[U318\]

### 4.4 Where Mantle Excels

Mantle excels where standard EVM compatibility, existing DeFi liquidity, public MNT governance, bridge/token-list maturity, Ethereum-aligned rollup settlement, and broader onchain finance distribution matter more than native payment semantics. Several architecture claims still need live status verification because upstream found doc version drift around DA/proving transitions. \[U315\] \[U319\] \[M-GOV-PARAMS\] \[M-LIQUIDITY\]

### 4.5 Conflicts and Version Drift to Preserve

| Conflict / drift | Treatment in final report | Source |
| -- | -- | -- |
| Tempo Tx type `0x54` vs `0x76` | Use `0x76`; flag conflict | \[U302\] \[U315\] |
| Mantle EigenDA references vs Ethereum blob DA / ZK-validity docs | State official current direction; mark live state `[NEEDS VERIFICATION]` | \[U315\] \[M-DA\] \[M-ARCH\] |
| Mantle Arsia / OP Succinct activation and withdrawal timing | Do not assert live mainnet state without post-activation/onchain verification | \[U315\] \[U316\] \[U320\] |
| Tempo T3/TIP activation for TIP-1011/TIP-1022/TIP-1038 | Preserve activation conflict and verify before production claims | \[U313\] \[U315\] |
| Zones readiness and proving | Treat as strategic/private execution direction, not mature production primitive | \[U308\] |
| Onchain FX/non-USD fee support | Future/in-development unless source verifies live status | \[U311\] \[U318\] |

## 5\. Four-Chain Context

<issue id="c571e9a7-250b-4919-94a9-cbf0c4f723fb">WHI-320</issue> is useful for positioning but should not dominate the Tempo report. Its key contribution is to show that Mantle's closest near-term borrow path is closer to Base-style account/paymaster UX than to Tempo's deeper protocol-native payment L1 model or Solana's custom execution architecture. \[U320\]

| Chain | Best Lesson for Mantle | Boundary |
| -- | -- | -- |
| Tempo | Payment-native semantics: stablecoin fees, memos, policy hooks, virtual addresses, MPP, payment lanes | Hard to borrow protocol-native gas/finality without changing Mantle identity \[U320\] |
| Base | Account/paymaster UX, USDC checkout, spend permissions/subscriptions, Flashblocks preconfirmations | Flashblocks are not Tempo-equivalent deterministic finality \[U320\] |
| Mantle | EVM compatibility, MNT gas, bridge/token list, Ethereum blob DA / ZK-validity direction | Live DA/proving/withdrawal status \[NEEDS VERIFICATION\] \[U315\] \[U320\] |
| Solana | Explicit account access, token-program extensions, memo conventions, high-performance design | Direct SVM borrowing would compromise EVM compatibility \[U320\] |

```mermaid
quadrantChart
    title Strategic Positioning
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

The four-chain comparison reinforces one recommendation: Mantle should compete as a payment-capable EVM L2. It can borrow Base's UX layer quickly, borrow Tempo's payment metadata and issuer-control lessons selectively, and use Solana mostly as a conceptual reference for token/account/resource design. \[U316\] \[U320\]

## 6\. Payment Use Case, Ecosystem & Traction Analysis

### 6.1 Payment Workload Taxonomy

<issue id="03795164-54b2-4d97-b5d4-d26edb4012b8">WHI-318</issue> maps Tempo features to payment workloads. The strongest fits are global payouts, merchant checkout, embedded finance, treasury/tokenized deposits, remittances, stablecoin issuance, recurring billing, microtransactions, and agent/API payments. Payroll and privacy-heavy enterprise workflows are strategically interesting but depend more heavily on Zones maturity and customer demand verification. \[U318\] \[U308\]

| Workload | Tempo Fit | Mantle Adaptation Path | Caveat |
| -- | -- | -- | -- |
| Merchant checkout | Stablecoin fees, sponsorship, fast settlement, memos | Paymaster-backed stablecoin checkout + payment references | Mantle AA/paymaster production surface \[NEEDS VERIFICATION\] |
| Marketplace payouts | Stablecoin fees, virtual addresses, memos, policy controls | Payment SDK + memo/reference standard + registry | Liquidity and partner demand \[NEEDS VERIFICATION\] |
| Embedded finance | Issuer controls, TIP-403, stablecoin issuance tooling | Issuer templates + policy contracts + compliance partners | Mantle compliance ecosystem \[NEEDS VERIFICATION\] |
| Treasury / tokenized deposits | Stablecoin DEX, Fee AMM, issuer controls | Payment-grade token registry + routing dashboards | Stablecoin depth/routes \[NEEDS VERIFICATION\] |
| Agent/API payments | MPP, HTTP 402, sessions, streamed payments | MPP/x402 app-layer PoC with ERC-20 escrow | Demand and UX \[NEEDS VERIFICATION\] |
| Payroll / private workflows | Zones + policies + stablecoins | Discovery only | Zones and Mantle privacy demand \[NEEDS VERIFICATION\] |

### 6.2 Ecosystem, Validators, and Enterprise GTM

Tempo's ecosystem research ties enterprise payments, validators, exchanges/bridges, wallet/custody/compliance infrastructure, and design-partner/advisory work to a stablecoin payment GTM. Announced validator/partner examples should not be turned into production volume claims without verification. \[U312\] \[U318\] \[U319\]

Mantle's ecosystem advantage is different: existing EVM/DeFi liquidity, MNT-native economics, bridge/token-list assets, public governance, and broader onchain finance positioning. For payments, Mantle needs a narrower GTM wedge: choose design partners and concrete workflows rather than adopting the generic word "payments" as a roadmap. \[U316\]

### 6.3 Bridges, Ramps, Token Registry, and Liquidity Bootstrapping

<issue id="96df889e-5bc4-44fa-9517-9285e17e6c67">WHI-319</issue>'s key lesson is that payment readiness is an operational stack, not a token-list checkbox. Stablecoin payment adoption requires asset ingress/egress, token provenance, verified contract metadata, route depth, paymaster reserves, DEX/router monitoring, and issuer/support processes. \[U319\]

For Mantle, the immediate gap is not simply whether USDC/USDT can exist on the chain. It is whether a payer, merchant, paymaster, wallet, exchange, and accounting system can rely on canonical assets, predictable fees, stable routes, and machine-readable metadata. \[U316\] \[U319\]

## 7\. Recommendations for Mantle

<issue id="b15dc9cb-dfc5-4e79-8649-a3fdfa6770a9">WHI-316</issue> is the primary input for recommendations. The strategic framing is: make Mantle a payment-capable EVM L2 through app/account/SDK/indexer/liquidity layers before considering protocol-native changes. \[U316\]

### 7.1 Tiered Roadmap

```mermaid
flowchart LR
    T0[0-90 days: payment UX pilot] --> T1[3-6 months: metadata + registry]
    T1 --> T2[6-12 months: MPP and issuer toolkit PoCs]
    T2 --> T3[12+ months: protocol discovery]
    T0 --> Paymaster[USDC/USDT paymaster + stable fee quotes]
    T1 --> Metadata[Payment reference events + indexer]
    T1 --> Registry[Payment-grade stablecoin registry]
    T2 --> MPPPoC[HTTP 402 / session escrow PoC]
    T2 --> Issuer[Issuer templates + policy registry contracts]
    T3 --> Lanes[Payment lane measurement / sequencer policy]
    T3 --> Native[Native tx / native stablecoin gas only if evidence supports]
```

### 7.2 Priority Recommendations

| Priority | Recommendation | Feasibility / Effort / Risk | Why |
| -- | -- | -- | -- |
| R1 | Stablecoin payment UX via paymasters: users pay USDC/USDT; paymaster pays MNT; SDK quotes stable fees | Feasible, medium effort, medium risk | Highest UX leverage while preserving MNT gas \[U316\] |
| R2 | Payment metadata and deposit attribution: standard reference events, SDK/indexer support, virtual-address-like PoCs with ERC-20 limits clear | Feasible, low-medium effort, low-medium risk | Solves reconciliation without protocol redesign \[U316\] |
| R3 | Payment-grade stablecoin onboarding/liquidity: registry, bridge-origin mapping, route monitoring, paymaster reserves | Feasible, low-medium effort, low-medium risk | Makes payments operationally reliable \[U316\] \[U319\] |
| R4 | MPP/x402 app-layer PoC | Medium feasibility, medium effort, medium risk | Tests agent payments without protocol commitment \[U309\] \[U316\] |
| R5 | Issuer/compliance toolkit at contract/tooling layer | Medium feasibility, medium effort, higher compliance risk | Adapts TIP-403 lesson without native standard \[U303\] \[U311\] \[U316\] |
| R6 | Payment lanes as measurement/soft sequencer policy first | Medium feasibility, high protocol risk if hardened | Avoids premature validity-rule changes \[U305\] \[U316\] |
| R7 | Enshrined DEX / Zones-like privacy / native transaction type | Discovery or later | Too much blast radius without demand evidence \[U316\] |

### 7.3 What Mantle Should Copy, Adapt, Avoid, or PoC

| Tempo Feature | Mantle Action | Reason |
| -- | -- | -- |
| Stablecoin fee UX | Adapt through paymasters first | Captures user value without MNT gas redesign \[U316\] |
| TIP-20 memos | Copy as payment-reference standard at app/indexer layer | High-value reconciliation, low protocol risk \[U303\] \[U316\] |
| Virtual Addresses | PoC carefully | Generic ERC-20 no-sweep forwarding is not equivalent \[U310\] \[U316\] |
| TIP-403 policies | Adapt as issuer templates/shared policy contracts | Avoid claiming native parity \[U303\] \[U311\] \[U316\] |
| MPP | PoC at app layer | HTTP 402/session escrow can run above Mantle \[U309\] \[U316\] |
| Payment Lanes | Measure first; maybe soft policy | Hard validity rules are high-risk \[U305\] \[U316\] |
| Stablecoin DEX | Avoid enshrining first; coordinate routers/liquidity | Existing DeFi venues may be sufficient \[U306\] \[U319\] \[U316\] |
| Zones | Discovery only | Demand and privacy stack maturity unverified \[U308\] \[U316\] |
| Native Tempo Tx | Avoid near-term | Wallet/client/prover/governance blast radius \[U302\] \[U316\] |

## 8\. Open Questions / Needs Verification

 1. `[NEEDS VERIFICATION]` Mantle current AA/paymaster providers, EntryPoint/EIP-7702 support, wallet support, bundler reliability, and production sponsorship UX. \[U316\]
 2. `[NEEDS VERIFICATION]` Mantle stablecoin liquidity depth, canonical/bridged asset strategy, bridge/ramp support, DEX/router routes, and paymaster rebalancing venues. \[U316\] \[U319\]
 3. `[NEEDS VERIFICATION]` Mantle live DA/proving/withdrawal state after Arsia / OP Succinct, including whether Ethereum blob DA, ZK proof flow, and 12-hour withdrawal language are safe current-state claims. \[U315\] \[U320\]
 4. `[NEEDS VERIFICATION]` Mantle enterprise payment partner demand, target verticals, issuer/compliance tooling, and existing ecosystem providers. \[U316\]
 5. `[NEEDS VERIFICATION]` Tempo T3/TIP activation conflicts for TIP-1011/TIP-1022/TIP-1038 and related mainnet/testnet divergence. \[U313\] \[U315\]
 6. `[NEEDS VERIFICATION]` Tempo Zones readiness: operator/sequencer trust model, prover status, liveness, production deployment, and enterprise adoption. \[U308\]
 7. `[NEEDS VERIFICATION]` Tempo live validator set, validator economics, production finality distribution, and real behavior during payment/non-payment congestion. \[U305\] \[U312\] \[U320\]
 8. `[NEEDS VERIFICATION]` Tempo Stablecoin DEX and Fee AMM liquidity depth, route quality, market-maker participation, and production volume. \[U306\] \[U319\]
 9. `[NEEDS VERIFICATION]` MPP TIP-1034/precompile label; treat MPP flows as documented payment product/protocol flows until verified. \[U309\]
10. `[NEEDS VERIFICATION]` Onchain FX/non-USD fee payments are future/in-development unless current sources verify live operation. \[U311\] \[U318\]
11. `[NEEDS VERIFICATION]` Base Flashblocks roadmap and any stronger future preconfirmation/finality guarantees; current report treats Flashblocks as preconfirmations, not deterministic finality. \[U320\]
12. `[NEEDS VERIFICATION]` Solana exact wall-clock finality and current localized-fee-market mechanics if used beyond conceptual comparison. \[U320\]
13. `[NEEDS VERIFICATION]` Production partner/customer volume for both Tempo and Mantle; announcements and ecosystem lists do not prove throughput or adoption. \[U312\] \[U320\]

## 9\. Appendix A — Merged Source Registry

### Upstream Linear Documents

| Tag | Document | Primary Use |
| -- | -- | -- |
| \[U300\] | [WHI-300 — Chapter-by-Chapter Accuracy Verification](<https://linear.app/whisker-personal/document/review-chapter-by-chapter-accuracy-verification-cbae8f0f55f1>) | Old-report accuracy baseline |
| \[U301\] | [WHI-301 — Errata List & Knowledge Gap Analysis](<https://linear.app/whisker-personal/document/review-errata-list-and-knowledge-gap-analysis-f5f1b57752d4>) | Errata and knowledge gaps |
| \[U302\] | [WHI-302 — Tempo Transaction Type & Native Account Abstraction](<https://linear.app/whisker-personal/document/section-tempo-transaction-type-and-native-account-abstraction-cca2939673ee>) | Tempo Tx, AA, sponsorship, nonces |
| \[U303\] | [WHI-303 — TIP-20 Token Standard & TIP-403 Compliance Policy](<https://linear.app/whisker-personal/document/section-tip-20-token-standard-and-tip-403-compliance-policy-2027d91aa9ea>) | TIP-20, memos, policy registry |
| \[U304\] | [WHI-304 — Tempo Fee System: Multi-Token Fees & Fee AMM](<https://linear.app/whisker-personal/document/section-tempo-fee-system-multi-token-fees-and-fee-amm-ac8f348e8487>) | Stablecoin fees and Fee AMM |
| \[U305\] | [WHI-305 — Simplex BFT Consensus & Payment Lane Blockspace](<https://linear.app/whisker-personal/document/section-simplex-bft-consensus-and-payment-lane-blockspace-d10286ac90f2>) | Consensus, finality, payment lanes |
| \[U306\] | [WHI-306 — Enshrined Stablecoin DEX](<https://linear.app/whisker-personal/document/section-enshrined-stablecoin-dex-orderbook-flip-orders-and-routing-4cea2f0103b9>) | Stablecoin DEX, orderbook, routing |
| \[U307\] | [WHI-307 — Tempo vs Standard EVM Differences Inventory](<https://linear.app/whisker-personal/document/protocol-tempo-vs-standard-evm-complete-differences-inventory-05bcc0fb6863>) | EVM differences and compatibility |
| \[U308\] | [WHI-308 — Tempo Zones](<https://linear.app/whisker-personal/document/section-tempo-zones-private-execution-environment-f022f683e9ed>) | Private execution and trust caveats |
| \[U309\] | [WHI-309 — MPP & AI Agent Payments](<https://linear.app/whisker-personal/document/section-machine-payments-protocol-mpp-and-ai-agent-payments-05e76ebe4e25>) | HTTP 402, sessions, streams, agent payments |
| \[U310\] | [WHI-310 — Virtual Addresses, Subscription Pattern & Enhanced Access Keys](<https://linear.app/whisker-personal/document/section-virtual-addresses-subscription-pattern-and-enhanced-access-b4aba7d31e2c>) | Virtual addresses, access keys, recurring pattern |
| \[U311\] | [WHI-311 — Enterprise Features, Compliance Controls & Stablecoin Issuance](<https://linear.app/whisker-personal/document/section-enterprise-features-compliance-controls-and-stablecoin-4ea4e3a173c2>) | Enterprise features and issuer tooling |
| \[U312\] | [WHI-312 — Enterprise Partnerships & Validator Network](<https://linear.app/whisker-personal/document/section-enterprise-partnerships-and-validator-network-996b233bdece>) | Partners, validators, GTM caveats |
| \[U313\] | [WHI-313 — TIP Governance, Network Upgrades & Engineering Velocity](<https://linear.app/whisker-personal/document/section-tip-governance-network-upgrades-and-engineering-velocity-630a8924ebf9>) | TIP process and activation conflicts |
| \[U314\] | [WHI-314 — SDK Ecosystem, CLI Tools & Documentation Quality](<https://linear.app/whisker-personal/document/devex-sdk-ecosystem-cli-tools-and-documentation-quality-ed5cd8495922>) | SDK, CLI, docs, agent DX |
| \[U315\] | [WHI-315 — Tempo vs Mantle Architecture Comparison Matrix](<https://linear.app/whisker-personal/document/analysis-tempo-vs-mantle-architecture-comparison-matrix-a4a82d121206>) | Primary comparison matrix |
| \[U316\] | [WHI-316 — Actionable Design Recommendations for Mantle](<https://linear.app/whisker-personal/document/strategy-actionable-design-recommendations-for-mantle-c01cf0c5a7c7>) | Primary recommendations |
| \[U318\] | [WHI-318 — Payment Use Cases, Workload Requirements & Tempo Feature Fit](<https://linear.app/whisker-personal/document/section-payment-use-cases-workload-requirements-and-tempo-feature-fit-ab0b4f9c3a96>) | Workload taxonomy and feature fit |
| \[U319\] | [WHI-319 — Bridges, Ramps, Token Registry & Liquidity Bootstrapping](<https://linear.app/whisker-personal/document/section-bridges-ramps-token-registry-and-liquidity-bootstrapping-600f0448f4a0>) | Asset onboarding and liquidity |
| \[U320\] | [WHI-320 — Four-Chain Horizontal Comparison](<https://linear.app/whisker-personal/document/analysis-four-chain-horizontal-comparison-tempo-vs-base-vs-mantle-vs-45fe29215e86>) | Supplemental four-chain context |

### External and Implementation Sources Carried Forward

| Tag | Source | Used For |
| -- | -- | -- |
| \[T-LLMS\] | [https://docs.tempo.xyz/llms.txt](<https://docs.tempo.xyz/llms.txt>) | Tempo documentation map |
| \[T-TX\] | [https://docs.tempo.xyz/protocol/transactions/spec-tempo-transaction](<https://docs.tempo.xyz/protocol/transactions/spec-tempo-transaction>) | Tempo Transaction spec |
| \[T-FEE\] | [https://docs.tempo.xyz/protocol/fees/spec-fee](<https://docs.tempo.xyz/protocol/fees/spec-fee>) and [https://docs.tempo.xyz/protocol/fees/spec-fee-amm](<https://docs.tempo.xyz/protocol/fees/spec-fee-amm>) | Fee system and Fee AMM |
| \[T-TIP20\] | [https://docs.tempo.xyz/protocol/tip20/spec](<https://docs.tempo.xyz/protocol/tip20/spec>) | TIP-20 token behavior |
| \[T-TIP403\] | [https://docs.tempo.xyz/protocol/tip403/spec](<https://docs.tempo.xyz/protocol/tip403/spec>) | Policy registry |
| \[T-DEX\] | [https://docs.tempo.xyz/protocol/exchange/spec](<https://docs.tempo.xyz/protocol/exchange/spec>) | Stablecoin DEX |
| \[T-BLOCKSPACE\] | [https://docs.tempo.xyz/protocol/blockspace/consensus](<https://docs.tempo.xyz/protocol/blockspace/consensus>) and `/payment-lane-specification` | Simplex BFT and payment lanes |
| \[T-CODE\] | Local code paths cited in <issue id="c571e9a7-250b-4919-94a9-cbf0c4f723fb">WHI-320</issue>: `crates/primitives/src/transaction/tempo_transaction.rs`, `crates/chainspec/src/constants.rs`, `crates/chainspec/src/spec.rs`, `crates/revm/src/handler.rs` | Tx type, fee constants, EVM behavior |
| \[M-ARCH\] | [https://docs.mantle.xyz/network/system-information/architecture.md](<https://docs.mantle.xyz/network/system-information/architecture.md>) | Mantle architecture |
| \[M-TXLIFE\] | [https://docs.mantle.xyz/network/system-information/transaction-lifecycle.md](<https://docs.mantle.xyz/network/system-information/transaction-lifecycle.md>) | Mantle transaction lifecycle |
| \[M-DA\] | [https://docs.mantle.xyz/network/introduction/updated-notices/migration-of-data-availability-to-ethereum-blobs.md](<https://docs.mantle.xyz/network/introduction/updated-notices/migration-of-data-availability-to-ethereum-blobs.md>) | Mantle DA migration claims |
| \[M-ARSIA\] | [https://docs.mantle.xyz/network/introduction/updated-notices/arsia-upgrade-mantles-new-fee-model-and-op-stack-alignment.md](<https://docs.mantle.xyz/network/introduction/updated-notices/arsia-upgrade-mantles-new-fee-model-and-op-stack-alignment.md>) | Mantle fee-model update |
| \[M-AA\] | [https://docs.mantle.xyz/network/for-developers/resources-and-tooling/account-abstraction.md](<https://docs.mantle.xyz/network/for-developers/resources-and-tooling/account-abstraction.md>) | Mantle AA providers |
| \[M-BRIDGE\] | [https://docs.mantle.xyz/network/for-developers/common-use-cases/moving-assets-and-data.md](<https://docs.mantle.xyz/network/for-developers/common-use-cases/moving-assets-and-data.md>) | Mantle asset movement |
| \[M-GOV\] | [https://docs.mantle.xyz/governance/introduction/overview.md](<https://docs.mantle.xyz/governance/introduction/overview.md>) and governance parameter docs | Mantle governance |
| \[B-FLASH\] | [https://docs.base.org/base-chain/flashblocks/overview](<https://docs.base.org/base-chain/flashblocks/overview>) | Base Flashblocks preconfirmation context |
| \[B-ACCOUNT\] | [https://docs.base.org/base-account/overview/what-is-base-account](<https://docs.base.org/base-account/overview/what-is-base-account>) | Base Account / smart wallet context |
| \[S-TOKEN\] | [https://solana.com/docs/tokens](<https://solana.com/docs/tokens>) and token extension docs | Solana token-program context |
| \[S-COMMIT\] | [https://docs.anza.xyz/consensus/commitments](<https://docs.anza.xyz/consensus/commitments>) | Solana commitment/finality context |

## 10\. Appendix B — TIP Catalog Summary

| TIP / Area | Role in Report | Status Handling |
| -- | -- | -- |
| TIP-20 | Stablecoin-first token standard: memos, fee eligibility, rewards, policy integration, virtual-address compatibility | High confidence for documented design; production usage metrics \[NEEDS VERIFICATION\] \[U303\] |
| TIP-403 | Shared compliance/policy registry for token transfers | High confidence for documented design; adoption \[NEEDS VERIFICATION\] \[U303\] |
| Tempo Transaction / type `0x76` | Native transaction and account-abstraction surface | Use `0x76`; preserve `0x54` conflict \[U302\] |
| Fee AMM / FeeManager | Transaction-fee conversion between payer and validator stablecoin preferences | High confidence for design; liquidity depth \[NEEDS VERIFICATION\] \[U304\] |
| Payment Lane | Payment blockspace accounting / non-payment gas constraint | Design sourced; live behavior \[NEEDS VERIFICATION\] \[U305\] |
| Stablecoin DEX | Enshrined stablecoin orderbook and routing | Design sourced; production liquidity \[NEEDS VERIFICATION\] \[U306\] |
| Zones | Private validium-style enterprise execution | Strategic direction; readiness/prover/operator state \[NEEDS VERIFICATION\] \[U308\] |
| MPP | HTTP 402 / Charge / Session / Streamed Payments | Flow sourced; TIP-1034/precompile label \[NEEDS VERIFICATION\] \[U309\] |
| TIP-1011 / TIP-1022 / TIP-1038 | T3-related items referenced in upstream activation conflicts | Activation status conflict; verify before final public claim \[U313\] \[U315\] |

## 11\. Appendix C — Glossary

| Term | Meaning |
| -- | -- |
| Tempo Transaction | Tempo's native EIP-2718-style transaction type used for account abstraction and payment features. |
| Native AA | Account-abstraction behavior implemented in the chain transaction/account model rather than only through ERC-4337 middleware. |
| TIP-20 | Tempo's stablecoin-oriented token standard with payment features such as memos, policy hooks, rewards, and fee eligibility. |
| TIP-403 | Tempo policy registry pattern for compliance-style transfer controls. |
| Fee AMM | Tempo component for converting transaction-fee payments into validator-preferred stablecoins. Separate from the Stablecoin DEX. |
| Stablecoin DEX | Tempo's enshrined stablecoin orderbook/routing system for user and app stablecoin swaps. |
| Payment Lane | Tempo blockspace accounting mechanism intended to preserve payment throughput under congestion. |
| Virtual Address | TIP-20-only deposit attribution/forwarding mechanism; not safe to generalize to arbitrary tokens. |
| MPP | Machine Payments Protocol, using HTTP 402-style payment negotiation, sessions, and streamed payment flows. |
| Zones | Tempo private execution environments with validium-style design and important operator/proving trust caveats. |
| Arsia | Mantle v2 fee/model alignment work; live state must be verified before public claims. |
| Payment-Capable EVM L2 | Recommended Mantle positioning: keep EVM/MNT/L2 identity while adding payment UX, metadata, registry, and paymaster layers. |

## 12\. Appendix D — Changelog from v1 to v2

| Area | v1 / January Treatment | v2 Treatment |
| -- | -- | -- |
| Source authority | Old report narrative | Upstream documents and source registries are authoritative \[U300\] \[U301\] |
| Transaction type | Conflicting or stale values possible | Use `0x76`, preserve conflict \[U302\] |
| Account abstraction | Incomplete / stale delegation framing | Native Tempo Tx, passkeys, sponsorship, access keys, validity windows \[U302\] \[U310\] |
| Fees | Stablecoin fees noted but less precise | FeeManager/Fee AMM, USD fees, eligible TIP-20 tokens, refund/conversion distinctions \[U304\] |
| DEX | Potentially conflated with Fee AMM | Stablecoin DEX is separate from Fee AMM \[U306\] |
| Blockspace | Old sub-block/proposer details removed | Simplex BFT + payment lanes with live behavior caveats \[U305\] |
| Token/compliance | TIP-20/TIP-403 less complete | Memos, rewards, policy hooks, compound policies, issuer controls \[U303\] \[U311\] |
| Zones | New section | Private execution direction with readiness caveats \[U308\] |
| MPP | New section | HTTP 402, charges, sessions, streams, agent/API flows \[U309\] |
| Virtual Addresses | New/expanded section | TIP-20-only deposit attribution; stranded-funds caveat \[U310\] |
| Mantle comparison | Not central | Full Tempo-vs-Mantle matrix and recommendations \[U315\] \[U316\] |
| Four-chain context | Not included | Base and Solana used only for relevant Mantle strategy context \[U320\] |

## Closing Synthesis

Tempo is the clearest example in this research set of payment features becoming chain semantics. Mantle should learn from that integration, but it should adapt through lower-blast-radius layers first: stablecoin payment UX, metadata/reconciliation, token registry/liquidity operations, issuer/compliance tooling, and MPP-like application standards. Protocol-native copies should wait for evidence that product-layer work cannot satisfy the payment workloads Mantle actually wants to win. \[U316\]