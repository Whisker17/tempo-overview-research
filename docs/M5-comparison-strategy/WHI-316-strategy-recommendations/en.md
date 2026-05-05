# [Strategy] Actionable Design Recommendations for Mantle

## Executive Summary

Mantle should not try to become Tempo by copying a payment-specialized L1 design into a general-purpose MNT-gas Ethereum L2. The top three actionable recommendations are: build a stablecoin payment UX layer with paymaster-backed USDC/USDT gas abstraction, standardize payment reconciliation and deposit attribution at the SDK/contract/indexer layer, and make stablecoin onboarding/liquidity a first-class operational program rather than treating bridge support as sufficient. These three moves reuse Tempo's strongest lessons while preserving Mantle's verified strengths: EVM compatibility, MNT economics, existing DeFi liquidity, and Ethereum-aligned rollup architecture. Protocol-native stablecoin gas, payment lanes, native Tempo-style account abstraction, an enshrined DEX, and Zones-like privacy should be treated as PoC or discovery tracks until Mantle validates demand, implementation cost, and roadmap fit. WHI-320 is complete and incorporated; this document has no [PENDING WHI-320] claims.

Scoring: Impact, Effort, and Risk are 1-5 where 5 is highest. Confidence is evidence confidence, not business certainty.

## Prioritized Recommendations

| Priority | Direction | Recommendation | Bucket | Impact | Effort | Risk | Confidence | Evidence |
| -- | -- | -- | -- | -- | -- | -- | -- | -- |
| R1 | Stablecoin-native fee payment | Build a Mantle Stablecoin Payment UX layer: user pays USDC/USDT, paymaster/relayer pays MNT gas, SDK quotes stable fees, and treasury/rebalancing manages MNT exposure. Do not start with protocol-native multi-token gas. | Prioritize | 5 | 3 | 3 | High | WHI-304, WHI-302, WHI-318, WHI-315, WHI-320 |
| R2 | Transfer memos / payment reconciliation | Define a Mantle payment metadata standard: fixed payment reference, invoice ID, sender/receiver context, indexer schema, and optional wrapper contracts/events for stablecoin transfers. | Prioritize | 5 | 2 | 2 | High | WHI-303, WHI-318, WHI-315, WHI-320 |
| R3 | Stablecoin asset onboarding and liquidity | Create a payment-grade stablecoin registry and liquidity program: bridge-origin mapping, verified token metadata, stablecoin routing, paymaster reserve monitoring, and DEX/market-maker partnerships. | Prioritize | 5 | 2 | 2 | High | WHI-319, WHI-306, WHI-315, WHI-320 |
| R4 | Virtual addresses | PoC virtual-address-like deposit attribution through payment contracts, issuer-integrated flows, or CREATE2 deposit accounts, but label generic ERC-20 auto-forwarding as not possible without token/protocol support. | PoC | 4 | 3 | 3 | Medium | WHI-310, WHI-319, WHI-318 |
| R5 | Enterprise GTM and partnership model | Pick 1-2 payment verticals and run a design-partner / forward-deployed engineering motion, not a generic enterprise logo campaign. Best initial verticals: marketplace payouts, embedded finance, treasury/tokenized deposits, and agent-service payments. | Prioritize | 4 | 2 | 2 | Medium | WHI-312, WHI-318, WHI-315 |
| R6 | Developer experience | Ship Mantle payment DX: payment SDK, CLI dry-runs, machine-readable docs, paymaster recipes, memo/indexer examples, and wallet caveat checklists. | Prioritize | 4 | 2 | 1 | High | WHI-314, WHI-315, WHI-320 |
| R7 | Machine Payments Protocol / AI payments | Run an MPP/x402-compatible app-layer PoC using ERC-20 payments and a session escrow contract. Do not assume a precompile or protocol change is needed. | PoC | 4 | 3 | 3 | Medium | WHI-309, WHI-318, WHI-320 |
| R8 | Compliance-first design | Offer an issuer/compliance toolkit with audited token templates, shared policy-registry contracts, role dashboards, blacklist/whitelist hooks, and compliance partner integrations. Avoid claiming native TIP-403 parity. | Prioritize / PoC | 4 | 3 | 4 | Medium | WHI-303, WHI-311, WHI-315 |
| R9 | Native or deeper account abstraction | Strengthen Mantle-owned account/paymaster UX around ERC-4337/EIP-7702-style flows. Do not add a Tempo-like native transaction type unless adoption data proves middleware cannot meet UX needs. | PoC / Later protocol | 4 | 3 | 3 | Medium | WHI-302, WHI-310, WHI-314, WHI-320 |
| R10 | Payment workload prioritization | Use a workload filter before funding features: prioritize embedded finance, marketplace payouts, treasury/tokenized deposits, and agent payments; deprioritize payroll-grade privacy until demand is verified. | Strategy filter | 4 | 1 | 1 | High | WHI-318, WHI-308, WHI-312 |
| R11 | Payment lanes / priority blockspace | Start with measurement and soft sequencer policy for payment-shaped transactions. Consider proof/derivation-enforced payment lanes only if congestion data shows app-layer queues are insufficient. | PoC / Later protocol | 3 | 4 | 4 | Medium | WHI-305, WHI-318, WHI-315, WHI-320 |
| R12 | Enshrined stablecoin DEX / narrower liquidity primitive | Prefer an official stablecoin router/liquidity interface over existing DEXs before considering an enshrined orderbook. Enshrining a DEX is too large for the first strategy cycle. | PoC / Do not copy directly | 3 | 3 | 3 | Medium | WHI-306, WHI-319, WHI-315 |
| R13 | TIP-20-style rewards, issuer tooling, controls | Implement rewards and issuer tooling as optional contract templates and analytics, not as a Mantle-native token standard. | Selective adaptation | 3 | 2 | 3 | Medium | WHI-303, WHI-311 |
| R14 | Governance / upgrade velocity | Add a technical RFC/release-train layer for protocol-affecting changes under Mantle governance. Do not copy Tempo's internal-only TIP process or monthly hardfork cadence blindly. | Prioritize selectively | 3 | 2 | 2 | High | WHI-313, WHI-315 |
| R15 | Zones-like privacy / enterprise execution | Run enterprise privacy discovery and evaluate partner stacks before building anything native. Treat Zones as a design pattern, not a near-term Mantle feature. | Discovery / Do not copy now | 3 | 5 | 5 | Low-Medium | WHI-308, WHI-318, WHI-320 |

## Top 3 Deep Dives

### 1. Stablecoin Payment UX Layer

**Recommendation.** Mantle should make stablecoin payments feel native without changing the protocol fee market first. The user-facing flow should let a payer authorize USDC/USDT, see a USD-denominated fee quote, and complete a payment without first acquiring MNT. Under the hood, a paymaster, relayer, or smart-account provider pays MNT gas and charges the user or merchant in stablecoins.

**Evidence from Tempo / upstream docs.** WHI-304 shows Tempo's strongest payment UX improvement: fees are USD-denominated, paid in TIP-20 stablecoins, and converted through Fee AMM when payer and validator fee tokens differ. WHI-302 shows Tempo fee sponsorship is native to the transaction type rather than an ERC-4337 paymaster. WHI-318 maps payment workloads to fee predictability and fee-token flexibility. WHI-315/WHI-320 verify Mantle's current baseline as MNT gas with account abstraction documented through app/provider layers, and WHI-320 also highlights Base's paymaster/account approach as a more realistic near-term borrow path for Mantle.

**Why it matters specifically for Mantle.** Mantle's payment gap is not only low fees; it is gas-asset friction. Stablecoin payment users may hold USDC/USDT but not MNT, and payment operators want predictable accounting. Mantle also has a native-token economy, so immediately removing or bypassing MNT at protocol level would create strategic and governance tension. A paymaster-backed payment layer preserves MNT gas while hiding it from the end user where appropriate.

**How this could work on Mantle / OP Stack.** The first implementation should be app/account-layer. Mantle can provide a first-party or officially supported paymaster service for selected stablecoins, integrated with ERC-4337/EIP-7702-style smart accounts where available. The SDK should expose `quotePayment`, `authorizePayment`, `submitSponsoredPayment`, and `getReceipt` flows. The paymaster treasury holds MNT and stablecoin inventory, quotes a stablecoin-denominated fee with a spread, and rebalances through approved DEX/routing venues. Mantle's fee estimation surface should expose a stablecoin quote while still disclosing underlying MNT gas for auditability. For merchants, the payment SDK should combine amount, fee quote, memo/reference, route, and settlement status in one receipt.

**Technical path.** Phase 1 is a controlled pilot: support USDC and USDT, one or two AA providers, one official SDK, and a paymaster dashboard. Phase 2 adds risk controls: per-merchant limits, onchain reserve monitoring, DEX slippage caps, stablecoin/MNT treasury policies, and paymaster failover. Phase 3 evaluates whether a deeper protocol change is justified: protocol-native stablecoin gas, Fee AMM-like conversion, or fee-token introspection should only be considered if paymaster usage shows large demand and recurring failure modes that middleware cannot solve.

**Product value.** This directly supports checkout, payouts, embedded finance, agent payments, and treasury operations. It gives Mantle a payment narrative that is compatible with its L2 identity: "MNT remains protocol gas; payment apps can still settle in stablecoins." It also creates a measurable wedge against Base-style account UX without forcing Mantle to copy Tempo's no-native-token L1 design.

**Risks.** The main risks are paymaster insolvency, unstable MNT/stablecoin rebalancing costs, unclear liability for failed sponsored payments, compliance burden for custodial/sponsored flows, and user confusion if stablecoin fees diverge from underlying MNT costs. A protocol-native design would add larger risks: MNT economic dilution, client/proof changes, validator/sequencer accounting complexity, and governance friction.

**Validation plan.** Run a 60-90 day pilot with 2-3 design partners. Track payment success rate, MNT acquisition avoidance, average fee spread, paymaster reserve coverage, failed quote reasons, stablecoin settlement time, and support tickets. Graduate only if payment conversion and operator reliability materially improve versus standard MNT-gas flows.

**Dependencies / open questions.** [NEEDS VERIFICATION] Current Mantle AA/paymaster providers, EntryPoint/EIP-7702 support, wallet support, stablecoin liquidity depth, MNT rebalancing venues, and regulatory posture for sponsored payments.

### 2. Payment Reconciliation and Deposit Attribution Toolkit

**Recommendation.** Mantle should standardize payment metadata and deposit attribution before attempting protocol-level virtual addresses. Tempo's TIP-20 memos and virtual addresses solve real finance operations problems, but Mantle cannot intercept arbitrary ERC-20 transfers the way Tempo's TIP-20 precompile can. Mantle's first move should be a payment metadata standard, an indexer, and a small set of wrapper/payment contracts that participating apps and issuers can use.

**Evidence from Tempo / upstream docs.** WHI-303 shows TIP-20's 32-byte memo field is a core reconciliation primitive. WHI-310 shows virtual addresses let exchanges, ramps, and payment platforms derive many customer-facing deposit aliases while crediting one master account and preserving event attribution; it also warns the feature only applies to TIP-20 paths. WHI-318 maps memos and virtual addresses to global payouts, payroll, treasury, and embedded finance reconciliation needs. WHI-315/WHI-320 verify no comparable native Mantle memo or virtual-address primitive in the reviewed official docs.

**Why it matters specifically for Mantle.** Mantle can support stablecoin transfers today, but enterprise payment adoption depends on matching transfers to invoices, customers, orders, internal ledgers, and dispute workflows. Without a standard, every app invents its own event format, indexer, and reconciliation logic. A Mantle-standard payment reference gives wallets, indexers, bridge/ramp partners, and accounting systems a common integration target.

**How this could work on Mantle / OP Stack.** Start with a `MantlePaymentReference` standard rather than a protocol change. The core event can include token, payer, receiver, amount, payment reference, optional merchant ID, and offchain metadata hash/URI. A wrapper contract can pull ERC-20 funds from the payer and emit the reference event in the same transaction. Participating issuer tokens can optionally add a native `transferWithReference` method, but Mantle should not require this for the first version. The indexer should expose invoice lookup, duplicate detection, refund references, and settlement exports.

For virtual-address-like flows, Mantle has two realistic paths. If payments are routed through a payment contract, the "virtual address" can be an offchain/customer identifier or deterministic payment intent that credits the merchant directly without sweep. If the market requires literal per-customer ERC-20 deposit addresses, CREATE2 deposit accounts or proxy accounts can reduce key-management burden but will not eliminate sweep transactions for ordinary ERC-20 transfers. Direct no-sweep auto-forwarding would require participating token logic or protocol/precompile support; that should stay a later-stage option.

**Technical path.** Phase 1: publish the event/schema, SDK helper, subgraph/indexer, and a stablecoin payment wrapper. Phase 2: add merchant tooling, exports, dispute/refund references, and wallet display. Phase 3: run a virtual-deposit PoC with one exchange/ramp/neobank design partner and clearly separate no-sweep payment-contract flows from sweep-required deposit-account flows. Phase 4: only if the PoC proves high value, evaluate token-standard or precompile support.

**Product value.** This is one of the highest ROI moves because reconciliation is a real payment workload requirement and can ship without a chain identity change. It also complements R1: stablecoin gas abstraction makes the payment easy; standardized references make the payment usable by finance operations.

**Risks.** The largest risk is overclaiming: an app-layer standard is not equivalent to TIP-20 memos or virtual addresses. Ordinary ERC-20 transfers sent directly to a wallet address will not carry the standard unless the payer uses the wrapper or the token supports the extension. Literal deposit addresses can also create stuck funds or sweep complexity if users send unsupported assets.

**Validation plan.** Select one merchant/payout partner and one ramp/exchange-style partner. Measure auto-reconciliation rate, duplicate/incorrect memo rate, support ticket reduction, integration time, and number of payments that bypass the standard. For virtual-deposit PoC, measure whether it actually reduces sweeps, operational accounts, and reconciliation exceptions.

**Dependencies / open questions.** [NEEDS VERIFICATION] Which Mantle payment partners need invoice/deposit attribution, whether existing Mantle stablecoins can add optional methods, and whether indexers/wallets will adopt a Mantle payment reference standard.

### 3. Stablecoin Onboarding and Liquidity Bootstrapping Program

**Recommendation.** Mantle should treat stablecoin payment readiness as an operational stack: bridge/ramp access, token registry, contract verification, stablecoin routing, paymaster liquidity, and support monitoring. Tempo's lesson is that "a stablecoin exists on the chain" is not enough for payments.

**Evidence from Tempo / upstream docs.** WHI-319 shows Tempo's asset onboarding stack spans bridges/exchanges, wallet funding, token lists, contract verification, Stablecoin DEX liquidity, and Fee AMM liquidity. WHI-306 shows Tempo separates user stablecoin swaps through an enshrined DEX from fee-token conversion through Fee AMM. WHI-315 shows Mantle has official bridge/token-list surfaces and broader DeFi/liquidity positioning, but current stablecoin depth and payment-specific routing remain [NEEDS VERIFICATION]. WHI-320 reinforces that Mantle's practical path is a payment-capable EVM L2 rather than a wholesale payment L1 rewrite.

**Why it matters specifically for Mantle.** Mantle already has a liquidity-chain story and DeFi venues. That is an advantage, but payment users need stable, documented, low-surprise stablecoin rails. A payment operator cares whether the asset is canonical, bridgeable, discoverable, liquid enough for conversion, supported by wallets/indexers, and usable by the paymaster. Without an explicit program, liquidity fragments across bridges, DEXs, wrappers, and token lists.

**How this could work on Mantle / OP Stack.** Mantle should extend its token-list and bridge UX into a payment-grade registry. Each supported payment token should include canonical/bridged origin, bridge routes, contract verification status, decimals, issuer controls, known compliance restrictions, accepted paymasters, DEX/routing venues, depth metrics, and operational contacts. A stablecoin router SDK should route through existing DEXs/aggregators rather than an enshrined DEX. The paymaster service from R1 should consume the same registry and reject tokens/routes that lack enough MNT/stablecoin reserve coverage.

**Technical path.** Phase 1: define "Mantle payment token" criteria and publish registry metadata. Phase 2: add liquidity and route monitoring with public dashboards. Phase 3: partner with 2-3 DEXs/market makers to maintain payment-sized routes and with bridge/ramp providers to improve ingress/egress. Phase 4: add issuer onboarding and a support playbook for listing, verifying, monitoring, and delisting payment tokens.

**Product value.** This creates the foundation for stablecoin gas abstraction, enterprise payments, and agent payments. It also lets Mantle compete through ecosystem coordination rather than protocol enshrinement. The output should be legible to developers, payment operators, wallets, exchanges, and market makers.

**Risks.** Registry governance can become a liability if listings imply safety. Liquidity dashboards can expose weak depth. DEX/routing dependence creates failure modes outside Mantle's direct control. If incentives are too broad, the program can become generic liquidity farming rather than payment infrastructure.

**Validation plan.** Before public launch, verify current stablecoin liquidity depth, stable-to-MNT conversion capacity, bridge route reliability, and paymaster reserve needs. Track time to onboard a new stablecoin, route failure rate, average slippage for payment-sized conversions, token-list metadata freshness, and number of partner integrations using the registry.

**Dependencies / open questions.** [NEEDS VERIFICATION] Current Mantle stablecoin liquidity depth, canonical stablecoin strategy, top DEX/aggregator partners, bridge/ramp SLAs, and token-list governance process.

## Things Mantle Should Not Copy Directly

1. **Tempo's no-native-token fee model.** Tempo can make stablecoins the fee layer because its chain identity is payment-first and tokenless at the gas layer. Mantle has MNT gas, token-holder governance, and an L2 economic model. Adapt the UX with paymasters first.
2. **A TIP-20 precompile as the first issuer/compliance move.** TIP-20 works because Tempo controls a payment-native token substrate. Mantle should start with ERC-20 issuer templates, optional extensions, policy contracts, and registry standards.
3. **An enshrined Stablecoin DEX.** Tempo's DEX is a protocol commitment with market-maker, governance, and ecosystem consequences. Mantle should first coordinate existing DEX/router liquidity and measure whether fragmentation actually blocks payment use cases.
4. **Tempo's native transaction type.** Native AA gives Tempo excellent UX, but a Mantle native transaction type would touch clients, RPC, wallets, explorers, sequencer/prover assumptions, and governance. Use ERC-4337/EIP-7702-compatible paths first.
5. **Payment lanes as a protocol rule before evidence.** Tempo's payment lane is a block validity/gas accounting invariant. Mantle should not add proof/derivation-enforced lane rules until congestion data and design partners show soft sequencer policy or app queues are insufficient.
6. **Zones-like private execution as a near-term feature.** WHI-308 shows Zones are early/testnet-only with prover and operator trust caveats. Mantle should validate enterprise privacy demand and consider partner stacks before building native private execution.
7. **Tempo's internal-only upgrade process.** Tempo's controlled TIP process supports speed; Mantle's token-holder governance supports legitimacy. Mantle should add a technical RFC layer, not bypass governance.
8. **Stablecoin FX or non-USD fee support as a current-state assumption.** WHI-311 and WHI-318 mark Tempo onchain FX/multi-currency fees as future/in development, so Mantle should not use it as a copyable live benchmark.

## Source Cross-Reference

| Recommendation | Upstream evidence | How evidence supports the recommendation |
| -- | -- | -- |
| R1 Stablecoin Payment UX | WHI-304 Fee System; WHI-302 Tempo Transactions; WHI-318 Workload Fit; WHI-315 Matrix; WHI-320 Four-Chain | Stablecoin fees and sponsorship are core payment UX improvements; Mantle's verified baseline is MNT gas, so middleware/paymaster adaptation is the lower-risk path. |
| R2 Payment Reconciliation | WHI-303 TIP-20/TIP-403; WHI-310 Virtual Addresses; WHI-318 Workload Fit | Memos and virtual addresses solve invoice/deposit attribution; Mantle needs an EVM-compatible approximation with clear limits. |
| R3 Stablecoin Onboarding | WHI-319 Bridges/Ramps/Registry/Liquidity; WHI-306 Stablecoin DEX; WHI-315 Matrix | Payment readiness depends on registry, routes, liquidity, verification, and fee/paymaster reserves, not only token existence. |
| R4 Virtual Addresses PoC | WHI-310; WHI-307 EVM Differences; WHI-319 | Tempo's auto-forwarding depends on TIP-20/precompile paths; Mantle can only approximate it without protocol/token support. |
| R5 Enterprise GTM | WHI-312 Partnerships; WHI-318 Workloads | Tempo's GTM succeeds by matching design partners to concrete payment workflows, not generic chain adoption. |
| R6 Developer Experience | WHI-314 DX; WHI-315 Matrix; WHI-320 | Tempo packages protocol differences into SDK/CLI/docs/agent workflows; Mantle can adopt the DX pattern without protocol changes. |
| R7 MPP / AI Payments | WHI-309 MPP; WHI-318 Workload Fit; WHI-320 | MPP is stack-shaped and rail-agnostic; Mantle can PoC HTTP 402 + session escrow at app layer. |
| R8 Compliance-first design | WHI-303 TIP-403; WHI-311 Enterprise/Compliance/Issuance; WHI-315 | Issuer controls matter for institutional stablecoins; Mantle's native equivalents are not verified, so start with contract/tooling layer. |
| R9 Account Abstraction | WHI-302 Native AA; WHI-310 Access Keys; WHI-314 Accounts SDK; WHI-320 | Tempo shows the value of native AA, but Base/Mantle evidence points to account/paymaster layers as the realistic first step. |
| R10 Workload Prioritization | WHI-318; WHI-312; WHI-308 | Workload requirements determine whether a feature matters; privacy-heavy payroll should not outrank verified Mantle-fit payment verticals without demand evidence. |
| R11 Payment Lanes | WHI-305; WHI-318; WHI-315 | Payment lanes solve congestion determinism, but Mantle implementation strength depends on sequencer/proof enforcement and should start with measurement. |
| R12 Stablecoin Router vs Enshrined DEX | WHI-306; WHI-319; WHI-315 | Tempo's DEX and Fee AMM are separate protocol primitives; Mantle should first leverage existing DeFi liquidity. |
| R13 Rewards / Issuer Tooling | WHI-303; WHI-311 | TIP-20 rewards and issuer controls are useful, but Mantle can implement templates and dashboards before native standards. |
| R14 Governance Velocity | WHI-313; WHI-315 | Tempo's RFC/release train is useful; Mantle's public governance should remain distinct from implementation specs. |
| R15 Zones Privacy | WHI-308; WHI-318; WHI-320 | Zones are a strategic privacy pattern but have maturity and operator-trust caveats; Mantle demand is unverified. |

## Confidence Assessment

**High confidence**

- Mantle should prioritize app/paymaster-level stablecoin payment UX before protocol-native stablecoin gas. Evidence is strong from WHI-304, WHI-315, and WHI-320.
- Payment reconciliation and metadata are real payment workload needs. Evidence is strong from WHI-303, WHI-310, and WHI-318.
- Stablecoin onboarding must include registry, bridge/ramp, verification, liquidity, and route monitoring. Evidence is strong from WHI-319.
- Developer experience improvements can be adapted with low protocol risk. Evidence is strong from WHI-314.

**Medium confidence**

- Virtual-address-like deposit attribution is valuable, but Mantle implementation must avoid overclaiming no-sweep ERC-20 forwarding.
- MPP/agent payments are strategically plausible, but Mantle demand and stablecoin/gas UX must be validated.
- Compliance/issuer tooling likely matters for institutional stablecoins, but Mantle's current issuer/compliance ecosystem is [NEEDS VERIFICATION].
- Soft payment priority could help, but proof-enforced payment lanes are not justified without congestion and partner evidence.
- A technical RFC/release-train layer would likely improve protocol change quality, but governance adoption depends on Mantle process owners.

**Low confidence / discovery only**

- Building a native Zones-like privacy layer on Mantle.
- Enshrining a stablecoin DEX as a protocol primitive.
- Adding a native Tempo-style transaction type.
- Reworking Mantle protocol fees to accept stablecoins natively alongside or instead of MNT.

## Open Questions for Mantle Engineering / BD / Strategy

1. [NEEDS VERIFICATION] What is Mantle's current production AA/paymaster surface: providers, EntryPoint version, EIP-7702 support, bundler reliability, and wallet coverage?
2. [NEEDS VERIFICATION] Which stablecoins on Mantle have enough liquidity and bridge/ramp support for payment-sized flows and paymaster rebalancing?
3. [NEEDS VERIFICATION] How should stablecoin fee abstraction interact with MNT economics, treasury policy, and token-holder governance?
4. [NEEDS VERIFICATION] Which payment verticals does Mantle actually want: marketplace payouts, embedded finance, treasury/tokenized deposits, remittances, agent payments, or payroll?
5. [NEEDS VERIFICATION] Does Mantle already have enterprise payment partners, compliance providers, or issuer tooling that should be integrated rather than duplicated?
6. [NEEDS VERIFICATION] Can the sequencer support soft payment-priority policies, and would those policies be observable enough for enterprise users?
7. [NEEDS VERIFICATION] What is Mantle's live DA/proving/withdrawal state after Arsia and OP Succinct transitions, and what finality wording is safe for external reports?
8. [NEEDS VERIFICATION] What token-list governance, listing criteria, and SLA should payment-grade stablecoin registry entries require?
9. [NEEDS VERIFICATION] Are privacy requirements blocking actual Mantle prospects, or are fees, reconciliation, and liquidity the higher-order blockers?
10. [NEEDS VERIFICATION] Should Mantle build payment standards as open ecosystem specs, first-party hosted services, or partner-led integrations?

## Inputs for WHI-317

- Frame Mantle's path as "payment-capable EVM L2," not "Tempo clone." The strongest near-term recommendations are app/account/SDK/liquidity-layer moves.
- Top 3 recommendations to carry forward: stablecoin payment UX via paymasters, payment metadata/deposit attribution standard, and payment-grade stablecoin onboarding/liquidity program.
- No [PENDING WHI-320] caveat is needed; WHI-320 was complete and incorporated.
- Keep [NEEDS VERIFICATION] on Mantle AA/paymaster status, stablecoin liquidity depth, DA/proving live state, enterprise partner demand, and current compliance/issuer ecosystem.
- Separate user-perceived inclusion, sequencer inclusion, proof finalization, Ethereum finality, and bridge withdrawal timing in the final report.
- Do not present Tempo's Zones, Onchain FX, TIP-1034/precompile label, or some T3/T4/TIP activation statuses as fully mature without the existing upstream caveats.
- Do not recommend enshrined DEX, native transaction type, or protocol-native stablecoin gas as first-wave Mantle roadmap items.
- Use Tempo's design-partner/FDE/advisory motion as a GTM lesson only after Mantle chooses a narrow payment vertical.
- The final report should include a "what Mantle should not copy" section; otherwise the strategy will read like a feature checklist.
- Add a follow-up research task if decision-makers want production roadmap detail: verify Mantle stablecoin liquidity, AA providers, current payment partners, and compliance tooling against live sources.
