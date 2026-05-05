# Tempo Deep Dive — Research Documents Guide

> This folder contains all research documents produced during the **Tempo Deep Dive** project, organized by milestone and issue. Each issue folder includes:
> - `en.md` — Original English research document
> - `zh.md` — Chinese translation (technical terms preserved in English)

---

## Project Overview

The Tempo Deep Dive is a structured research project analyzing Tempo's blockchain architecture, protocol innovations, ecosystem, and strategic implications for Mantle. The research spans 21 issues across 5 milestones, progressing from historical review through core protocol analysis, new feature research, ecosystem mapping, competitive comparison, and strategic recommendations.

---

## Document Index

### M1: Historical Report Review & Errata

| Issue | Document | Description |
|-------|----------|-------------|
| [WHI-300](M1-historical-review/WHI-300-report-accuracy-review/) | Chapter-by-Chapter Accuracy Verification | Cross-references the January 2026 Tempo Deep Dive PDF against current official docs, verifying each technical claim |
| [WHI-301](M1-historical-review/WHI-301-errata-gap-analysis/) | Errata List & Knowledge Gap Analysis | Consolidates all corrections needed and lists features the old report missed entirely |

---

### M2: Core Protocol Deep Dive

| Issue | Document | Description |
|-------|----------|-------------|
| [WHI-302](M2-core-protocol/WHI-302-tempo-transaction/) | Tempo Transaction Type & Native Account Abstraction | Tempo's custom transaction format, passkey authentication, access keys, and how it differs from EIP-4337 |
| [WHI-303](M2-core-protocol/WHI-303-tip20-tip403/) | TIP-20 Token Standard & TIP-403 Compliance Policy | Precompile-level token standard with built-in compliance controls (freeze, whitelist, blacklist, compound policies) |
| [WHI-304](M2-core-protocol/WHI-304-fee-system/) | Tempo Fee System — Multi-Token Fees & Fee AMM | How users pay fees in any stablecoin, with Fee AMM converting to the chain's quote token |
| [WHI-305](M2-core-protocol/WHI-305-simplex-bft-consensus/) | Simplex BFT Consensus & Payment Lane Blockspace | Sub-second finality via Commonware's Simplex BFT, plus dedicated Payment Lane for transaction prioritization |
| [WHI-306](M2-core-protocol/WHI-306-stablecoin-dex/) | Enshrined Stablecoin DEX — Orderbook, Flip Orders & Routing | Protocol-level orderbook DEX for stablecoin pairs, integrated with Fee AMM for routing |
| [WHI-307](M2-core-protocol/WHI-307-evm-differences/) | Tempo vs Standard EVM — Complete Differences Inventory | Comprehensive catalog of how Tempo's EVM diverges from standard Ethereum (opcodes, precompiles, state model) |

---

### M3: New Features Research (2026 Additions)

| Issue | Document | Description |
|-------|----------|-------------|
| [WHI-308](M3-new-features/WHI-308-tempo-zones/) | Tempo Zones — Private Execution Environment | Privacy-preserving execution via validium-style zones with validity proofs |
| [WHI-309](M3-new-features/WHI-309-machine-payments/) | Machine Payments Protocol (MPP) & AI Agent Payments | Protocol for machine-to-machine and AI agent payment flows (one-time, session, streamed) |
| [WHI-310](M3-new-features/WHI-310-virtual-addresses/) | Virtual Addresses, Subscription Pattern & Enhanced Access Keys | TIP-1022 virtual addresses for deposit attribution, subscription billing, and granular access key permissions |
| [WHI-311](M3-new-features/WHI-311-enterprise-compliance/) | Enterprise Features, Compliance Controls & Stablecoin Issuance | Enterprise payment features, TIP-403 compliance in practice, and full stablecoin issuance workflow |

---

### M4: Ecosystem & Business Analysis

| Issue | Document | Description |
|-------|----------|-------------|
| [WHI-312](M4-ecosystem-business/WHI-312-partnerships-validators/) | Enterprise Partnerships & Validator Network | Mapping of Stripe, Visa, DoorDash, and other enterprise partners; validator economics analysis |
| [WHI-313](M4-ecosystem-business/WHI-313-governance-tips/) | TIP Governance, Network Upgrades & Engineering Velocity | TIP governance process, T2/T3/T4 hardfork history, upgrade cadence, and engineering maturity signals |
| [WHI-314](M4-ecosystem-business/WHI-314-sdk-devex/) | SDK Ecosystem, CLI Tools & Documentation Quality | Multi-language SDK coverage, Accounts SDK, CLI tools, developer onboarding, and docs architecture |
| [WHI-318](M4-ecosystem-business/WHI-318-payment-use-cases/) | Payment Use Cases, Workload Requirements & Tempo Feature Fit | Use-case-driven taxonomy mapping payment workloads to Tempo features, with Mantle gap analysis |
| [WHI-319](M4-ecosystem-business/WHI-319-bridges-ramps-liquidity/) | Bridges, Ramps, Token Registry & Liquidity Bootstrapping | Asset onboarding paths (LayerZero, Relay, OKX), token registry, DEX/Fee AMM liquidity architecture |

---

### M5: Mantle Comparison & Strategic Recommendations

| Issue | Document | Description |
|-------|----------|-------------|
| [WHI-315](M5-comparison-strategy/WHI-315-tempo-vs-mantle-matrix/) | Tempo vs Mantle Architecture Comparison Matrix | Structured side-by-side comparison across 12+ architectural dimensions with evidence citations |
| [WHI-316](M5-comparison-strategy/WHI-316-strategy-recommendations/) | Actionable Design Recommendations for Mantle | Prioritized, evidence-based recommendations with impact/effort/risk assessment and feasibility sketches |
| [WHI-317](M5-comparison-strategy/WHI-317-final-report/) | Final Tempo Deep Dive v2 Technical Report + Key Findings Deck | Consolidated 25-35 page report synthesizing all research, plus a 15-20 slide summary deck |
| [WHI-320](M5-comparison-strategy/WHI-320-four-chain-comparison/) | Four-Chain Horizontal Comparison: Tempo vs Base vs Mantle vs Solana | Comprehensive 4-chain comparison across architecture, innovations, trade-offs, and strategic positioning |

---

## Reading Order

### For a complete understanding (recommended):

1. **Start with M1** (WHI-300 → WHI-301) — Understand what changed since the last report
2. **Read M2 in order** (WHI-302 → WHI-307) — Build protocol-level understanding
3. **Read M3** (WHI-308 → WHI-311) — Understand 2026 feature additions
4. **Read M4** (WHI-312 → WHI-319) — Ecosystem, business, and operational context
5. **Finish with M5** (WHI-315 → WHI-317) — Comparative analysis, strategic recommendations, and final report

### For quick strategic review:

1. WHI-317 — Final consolidated report (start here for the full picture)
2. WHI-316 — Actionable design recommendations for Mantle
3. WHI-315 — Tempo vs Mantle comparison matrix
4. WHI-320 — Four-chain horizontal comparison

### For protocol deep dive:

1. WHI-302 — Tempo Transaction (account abstraction)
2. WHI-303 — TIP-20 & TIP-403 (token + compliance)
3. WHI-305 — Simplex BFT (consensus)
4. WHI-304 — Fee system
5. WHI-306 — Stablecoin DEX
6. WHI-307 — EVM differences

### For new features focus:

1. WHI-308 — Tempo Zones (privacy)
2. WHI-309 — Machine Payments Protocol
3. WHI-310 — Virtual Addresses & Subscriptions
4. WHI-311 — Enterprise & Compliance

---

## Source & Tracking

- **Linear Project**: [Tempo Deep Dive](https://linear.app/whisker-personal/project/tempo-deep-dive)
- **Persistence Task**: WHI-321 — [Ops] Persist All Research Documents to Local Folder with Issue-Based Organization
- **Generated**: 2026-05-04, updated 2026-05-05

---

> **Note**: WHI-317 contains two documents — `report-en.md` / `report-zh.md` (full technical report) and `slides-en.md` / `slides-zh.md` (key findings deck). All other issues follow the standard `en.md` / `zh.md` convention.
