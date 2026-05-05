# [Slides] Tempo Deep Dive v2 — Key Findings Deck

## Slide 1 — Title / Purpose

* Tempo Deep Dive v2: technical findings and Mantle strategy implications.
* Audience: Mantle internal decision-makers, engineering, BD, ecosystem, and product strategy.
* Source base: WHI-300 through WHI-320; WHI-315 primary comparison, WHI-316 primary recommendations, WHI-320 supplemental context.
* Boundary: this deck summarizes; the final technical report is the source of record.

Suggested visual: simple title slide with source snapshot and document links.

## Slide 2 — Executive Thesis

* Tempo is not just a faster EVM chain; it is a payment-specialized protocol surface.
* Its strongest differentiation is stablecoin payment semantics: fees, memos, policies, account UX, blockspace, DEX, MPP, and Zones.
* Mantle should not copy Tempo wholesale.
* Mantle's best path is becoming a payment-capable EVM L2 while preserving MNT gas, EVM compatibility, and liquidity ecosystem strengths. [U316]

Suggested visual: one-line thesis plus Tempo vs Mantle identity split.

## Slide 3 — Key Differences in 30 Seconds

* Tempo: payment-specialized L1 / EVM-derived, stablecoin-native fee UX, native AA, TIP-20/TIP-403, payment lanes.
* Mantle: general-purpose Ethereum L2, MNT gas, EVM tooling, bridge/token-list maturity, public governance.
* Base: closest near-term UX benchmark for Mantle through account/paymaster patterns.
* Solana: useful high-performance/token-program comparator, not a direct execution-model target. [U315] [U320]

Suggested visual: 4-column quick comparison table.

## Slide 4 — Tempo Architecture: Payment Semantics as Protocol

* Tempo integrates payment concerns across transaction, token, fee, blockspace, exchange, private execution, and SDK layers.
* Native features reinforce each other: stablecoin fee tokens, TIP-20 memos, policy hooks, Fee AMM, Stablecoin DEX, MPP, and Zones.
* The result is a coherent payment stack, not isolated features. [U302-U310]

Suggested visual: layered architecture diagram from report Section 2.

## Slide 5 — Native Account Abstraction and Tempo Transaction

* Tempo Transaction type `0x76` is the verified implementation/spec-backed value; `0x54` remains a documented conflict to preserve. [U302]
* Features include sponsorship via `fee_payer_signature`, batching, passkeys/P256/WebAuthn, validity windows, and parallel/expiring nonce patterns.
* This removes ERC-4337 bundler/paymaster dependency from the core payment UX.
* Mantle currently has app/provider-layer AA in reviewed docs, not a native Tempo equivalent. [U315]

Suggested visual: sequence diagram: payer, wallet, sponsor, Tempo execution, TIP-20 token.

## Slide 6 — Stablecoin Fees and Fee AMM

* Tempo charges USD-denominated fees in eligible TIP-20 stablecoins.
* FeeManager/Fee AMM converts between payer fee tokens and validator-preferred stablecoins.
* Stablecoin fee UX is central to checkout, payouts, treasury, and agent payments.
* Mantle should adapt this through paymasters first, not by redesigning MNT gas immediately. [U304] [U316]

Suggested visual: fee-token flow diagram with payer token, Fee AMM, validator token.

## Slide 7 — TIP-20 and TIP-403: Token Semantics for Payments

* TIP-20 adds payment-oriented behavior to stablecoin transfers: memos, rewards, fee eligibility, policy integration, and virtual-address compatibility.
* TIP-403 supplies shared policy-registry controls for whitelist/blacklist and compound policies.
* These features target issuer, compliance, and reconciliation needs.
* Mantle should adapt as ERC-20 templates, shared policy contracts, and registry standards before any native token standard. [U303] [U311] [U316]

Suggested visual: policy flow diagram: transfer -> policy check -> ledger/event.

## Slide 8 — Blockspace, Finality, and Payment Lanes

* WHI-305 describes Simplex BFT / Commonware and deterministic sub-second finality claims.
* Payment Lanes preserve payment throughput by constraining non-payment gas.
* Live validator set, validator economics, and production finality distribution remain `[NEEDS VERIFICATION]`.
* Mantle should start with measurement and soft sequencer policy before hard payment-lane validity rules. [U305] [U316]

Suggested visual: blockspace split between payment gas and non-payment gas.

## Slide 9 — Stablecoin DEX vs Fee AMM

* Tempo's Stablecoin DEX is an enshrined stablecoin orderbook/routing system.
* Fee AMM is a separate transaction-fee conversion path.
* Do not conflate user stablecoin liquidity with validator fee-token settlement.
* Mantle should coordinate existing DEX/router liquidity before considering any enshrined DEX. [U306] [U304] [U316]

Suggested visual: side-by-side: DEX user swaps vs Fee AMM validator fees.

## Slide 10 — What Changed Since January 2026

* Old report is a narrative baseline, not technical source of truth. [U300] [U301]
* Remove/caveat stale claims around default delegation, `systemTransferFrom`, dual mempools, old sub-block/proposer rebate details.
* Add/update Simplex BFT, current block/header fields, TIP-20 policy additions, enhanced access keys, Stablecoin DEX, Zones, MPP, enterprise controls, bridges/ramps/registry.
* Preserve known conflicts instead of silently choosing one view.

Suggested visual: v1-to-v2 changelog table.

## Slide 11 — New Feature Cluster: Zones, MPP, Virtual Addresses, Subscriptions

* Zones: private validium-style enterprise execution, with operator/prover/liveness caveats. [U308]
* MPP: HTTP 402, Charge, Session, Streamed Payment, and agent/API payment flows. [U309]
* Virtual Addresses: TIP-20-only deposit attribution; non-TIP-20 transfers can be stranded. [U310]
* Subscriptions: app/wallet/access-key pattern, not verified as a standalone protocol primitive. [U310]

Suggested visual: four-tile feature cluster with confidence labels.

## Slide 12 — Tempo vs Mantle: Strategic Comparison

* Tempo is structurally ahead for stablecoin payment UX, reconciliation, issuer controls, private/payment-specific workflows, and machine payments.
* Mantle is structurally ahead for standard EVM migration, MNT token economics, bridge/token-list maturity, DeFi liquidity, public governance, and Ethereum-aligned rollup settlement direction.
* Mantle live DA/proving/withdrawal state after Arsia / OP Succinct remains `[NEEDS VERIFICATION]`.
* The right question is feature fit, not generic chain superiority. [U315]

Suggested visual: side-by-side strengths table.

## Slide 13 — Four-Chain Context Without Letting It Dominate

* Base is the closest practical UX benchmark: smart accounts, paymasters, USDC flows, subscriptions, Flashblocks preconfirmations.
* Base Flashblocks are not Tempo-equivalent deterministic finality. [U320]
* Solana is useful for account/resource/token-program concepts, not a direct Mantle execution migration target.
* Mantle can move leftward toward payment capability while remaining in the EVM-compatible quadrant. [U320]

Suggested visual: 2x2 positioning map: payment-specialized vs general-purpose, EVM-compatible vs custom VM.

## Slide 14 — Payment Workload Fit

* Tempo fits merchant checkout, payouts, treasury/tokenized deposits, remittances, stablecoin issuance, microtransactions, and agent/API payments especially well. [U318]
* Privacy-heavy payroll and enterprise private workflows depend on Zones maturity and demand verification. [U308] [U318]
* Mantle's most realistic payment wedges are embedded finance, marketplace payouts, stablecoin checkout, treasury/tokenized deposits, and agent services. [U316]
* Workload selection should drive feature funding.

Suggested visual: workload vs feature-fit heatmap.

## Slide 15 — Ecosystem and Liquidity Readiness

* Tempo's ecosystem story combines validators, partners, bridges/ramps, token registry, stablecoin liquidity, compliance, and payment SDKs.
* Announcements do not prove production payment volume; production traction remains `[NEEDS VERIFICATION]`. [U312]
* Mantle's bridge/token-list and DeFi ecosystem are assets, but payment readiness requires canonical assets, route depth, paymaster reserves, and monitoring. [U319] [U316]

Suggested visual: payment infrastructure stack: bridge/ramp -> registry -> liquidity -> paymaster -> merchant SDK.

## Slide 16 — Recommendation 1: Stablecoin Payment UX via Paymasters

* User pays USDC/USDT; paymaster or relayer pays MNT gas.
* SDK shows stable fee quotes and receipts while preserving underlying MNT accounting.
* Start with 2-3 design partners and limited stablecoin support.
* Key risks: paymaster solvency, MNT/stablecoin rebalancing, compliance, and quote reliability. [U316]

Suggested visual: user stablecoin payment flow with paymaster treasury.

## Slide 17 — Recommendations 2 and 3: Metadata + Stablecoin Onboarding

* Payment metadata: standard payment reference events, invoice IDs, indexer schema, receipts, refund references.
* Deposit attribution: virtual-address-like PoCs, but generic ERC-20 no-sweep forwarding must not be overclaimed.
* Stablecoin onboarding: payment-grade token registry, bridge-origin mapping, route monitoring, verified metadata, paymaster reserves.
* These are high-value, lower-risk adaptations from Tempo. [U316] [U319]

Suggested visual: two-lane roadmap: reconciliation standard and liquidity registry.

## Slide 18 — Roadmap, Caveats, and Decision Ask

* 0-90 days: stablecoin paymaster pilot + payment SDK.
* 3-6 months: payment reference standard, indexer, token registry, route/paymaster monitoring.
* 6-12 months: MPP/x402 PoC and issuer/compliance toolkit.
* 12+ months: evaluate soft payment priority, native gas changes, enshrined DEX, native tx changes, or Zones-like privacy only if evidence supports.
* Decision ask: approve discovery/pilots for the first two roadmap bands; keep protocol-native copies as gated options. [U316]

Suggested visual: roadmap timeline with gates and `[NEEDS VERIFICATION]` callouts.

## Appendix Slide — Remaining `[NEEDS VERIFICATION]` Items

* Mantle AA/paymaster production surface and wallet support.
* Mantle stablecoin liquidity, bridge/ramp depth, DEX/router routes, and paymaster rebalancing venues.
* Mantle live DA/proving/withdrawal state after Arsia / OP Succinct.
* Mantle enterprise payment partner demand and compliance/issuer tooling.
* Tempo TIP activation conflicts, Zones readiness, validator/finality/liquidity production state, MPP TIP-1034/precompile label, and production partner/customer volume.

Suggested visual: risk register table with owner: engineering, BD, ecosystem, research.
