# Executive Summary

Tempo's enterprise ecosystem is not just a logo wall: the clearest pattern is a payments-first go-to-market where validators, design partners, exchange access, wallet/custody/compliance infrastructure, and forward-deployed advisory all point at production stablecoin payment flows. Stripe, Visa, and Zodia Custody are announced as active validators, while DoorDash, Stripe, Coastal, ARQ, Felix, Karta, OnePay, and Howard Hughes are framed around concrete payment, settlement, reconciliation, or treasury workflows rather than generic chain adoption. [Source: Tempo validator announcement, Apr 14 2026](https://tempo.xyz/blog/stripe-visa-zodia-join-as-validators); [Source: Tempo enterprise/advisory announcement, Apr 21 2026](https://tempo.xyz/blog/enterprise)

# Source Map

| \# | URL | Description | Key Data Extracted |
| -- | -- | -- | -- |
| 1 | [https://docs.tempo.xyz/llms.txt](https://docs.tempo.xyz/llms.txt) | Official Tempo docs index | Confirms docs coverage for validator, ecosystem, fees, DEX, TIPs, and EVM differences. |
| 2 | [https://tempo.xyz/blog/stripe-visa-zodia-join-as-validators](https://tempo.xyz/blog/stripe-visa-zodia-join-as-validators) | Validator partner announcement, Apr 14 2026 | Stripe, Visa, and Zodia Custody are validators; they were design partners; Tempo says it will expand toward permissionless validation. |
| 3 | [https://docs.tempo.xyz/guide/node/validator.md](https://docs.tempo.xyz/guide/node/validator.md) | Validator overview | Active validator set is currently permissioned; interested validators contact Tempo. |
| 4 | [https://docs.tempo.xyz/guide/node/validator-setup.md](https://docs.tempo.xyz/guide/node/validator-setup.md) | Validator onboarding guide | Requires ed25519 signing key, add-validator signature, validator address, ingress/egress, fee recipient, and submission to Tempo team. |
| 5 | [https://docs.tempo.xyz/protocol/tips/tip-1017.md](https://docs.tempo.xyz/protocol/tips/tip-1017.md) | ValidatorConfig V2 TIP | On-chain validator info, owner-only add, ed25519 proof, unique public keys/ingress, lifecycle/history fields. |
| 6 | [https://docs.tempo.xyz/protocol/fees/spec-fee.md](https://docs.tempo.xyz/protocol/fees/spec-fee.md) | Fee system spec | No native token; fees paid in USD stablecoins; validators set preferred fee token; Fee AMM converts fees. |
| 7 | [https://docs.tempo.xyz/protocol/fees/spec-fee-amm.md](https://docs.tempo.xyz/protocol/fees/spec-fee-amm.md) | Fee AMM spec | Fee swaps convert user fee token to validator token at fixed 0.9970 rate; validators can claim accumulated fees. |
| 8 | [https://tempo.xyz/blog/enterprise](https://tempo.xyz/blog/enterprise) | Enterprise + Stablecoin Advisory announcement, Apr 21 2026 | DoorDash, Stripe, Coastal, ARQ are production/design partners; advisory scope includes strategy, architecture, FDE, partner access. |
| 9 | [https://tempo.xyz/blog/stripe-and-tempo-stablecoin-settlement-for-global-money-movement](https://tempo.xyz/blog/stripe-and-tempo-stablecoin-settlement-for-global-money-movement) | Stripe case, Apr 21 2026 | Stripe money management stablecoin transfers on Tempo; 100+ countries; under-second settlement; fixed $0.001 claim. |
| 10 | [https://tempo.xyz/blog/doordash-partners-with-tempo-to-bring-stablecoin-payments-to-its-global-marketplace](https://tempo.xyz/blog/doordash-partners-with-tempo-to-bring-stablecoin-payments-to-its-global-marketplace) | DoorDash case, Apr 21 2026 | Marketplace payouts for merchants/Dashers across 40+ countries. |
| 11 | [https://tempo.xyz/blog/coastal-bank-partners-with-tempo-to-build-stablecoin-settled-cross-border-payments](https://tempo.xyz/blog/coastal-bank-partners-with-tempo-to-build-stablecoin-settled-cross-border-payments) | Coastal case, Apr 21 2026 | Permissioned bank/fintech cross-border corridor; existing compliance/messaging retained; settlement moves to stablecoins on Tempo. |
| 12 | [https://tempo.xyz/blog/arq-is-building-cross-border-payment-infrastructure-on-tempo](https://tempo.xyz/blog/arq-is-building-cross-border-payment-infrastructure-on-tempo) | ARQ case, Apr 21 2026 | 2M+ customers, $10B+ annualized volume, settlement infrastructure moving to Tempo. |
| 13 | [https://tempo.xyz/blog/felix-brings-instant-remittance-settlement-on-tempo](https://tempo.xyz/blog/felix-brings-instant-remittance-settlement-on-tempo) | Felix case, Apr 22 2026 | WhatsApp remittance product; 1M+ users; $5B+ cumulative volume; Tempo added for redundancy/settlement. |
| 14 | [https://tempo.xyz/blog/karta-is-building-its-self-custody-money-app-on-tempo](https://tempo.xyz/blog/karta-is-building-its-self-custody-money-app-on-tempo) | Karta case, Apr 23 2026 | Karta treasury live; Karta Personal soon; Privy + Bridge + Tempo; card/self-custody constraints mapped to Tempo primitives. |
| 15 | [https://tempo.xyz/blog/onepay](https://tempo.xyz/blog/onepay) | OnePay partnership, Apr 28 2026 | Stablecoin payouts/account funding focus; OnePay plans to launch a Tempo validator. |
| 16 | [https://tempo.xyz/blog/howard-hughes](https://tempo.xyz/blog/howard-hughes) | Howard Hughes customer story, May 1 2026 | TDV/OneRail pilot for reconciliation, audit, cash management; path toward stablecoin settlement. |
| 17 | [https://tempo.xyz/blog/okx-launches-as-tempos-first-international-exchange-partner](https://tempo.xyz/blog/okx-launches-as-tempos-first-international-exchange-partner) | OKX announcement, Apr 24 2026 | OKX first international exchange partner; USDT0 deposits/withdrawals and OKX Wallet support. |
| 18 | [https://tempo.xyz/blog/tempo-x-merkle](https://tempo.xyz/blog/tempo-x-merkle) | Merkle announcement, Feb 9 2026 | Merkle/Farcaster team joins Tempo for protocol/product engineering. |
| 19 | [https://tempo.xyz/blog/tempo-x-ithaca](https://tempo.xyz/blog/tempo-x-ithaca) | Ithaca acquisition, Oct 17 2025 | Ithaca team joins Tempo; Foundry/Reth/Alloy/Solar/Porto continue as neutral OSS. |
| 20 | [https://tempo.xyz/blog/infra-partners](https://tempo.xyz/blog/infra-partners) | Infrastructure partner announcement, Sep 23 2025 / Dec 9 update | Initial and expanded infrastructure partner cohorts; categories include custody, compliance, ramps, cards, orchestration, tooling. |
| 21 | [https://docs.tempo.xyz/ecosystem/node-infrastructure.md](https://docs.tempo.xyz/ecosystem/node-infrastructure.md) | Node infrastructure ecosystem page | RPC/managed node partners include Alchemy, Blockdaemon, Chainstack, Conduit, QuickNode, Validation Cloud, etc. |
| 22 | [https://docs.tempo.xyz/ecosystem/wallets.md](https://docs.tempo.xyz/ecosystem/wallets.md) | Wallet ecosystem page | Wallet partners include embedded, custodial/institutional, self-custodial, and agentic categories. |
| 23 | [https://www.mantle.xyz/blog/ecosystem/building-the-liquidity-chain-one-block-at-a-time](https://www.mantle.xyz/blog/ecosystem/building-the-liquidity-chain-one-block-at-a-time) | Official Mantle blog, May 26 2025 | Mantle frames itself as a Liquidity Chain with native yield assets, EigenDA, SP1 ZK roadmap, and Bungee/SOCKET access. |
| 24 | [https://token-list.mantle.xyz/](https://token-list.mantle.xyz/) | Official Mantle token list | Token list states it is source of truth for Mantle Bridge token availability and uses PR/review process. |

# Detailed Findings

## Key Findings

* Stripe, Visa, and Zodia Custody by Standard Chartered are announced as Tempo validators; Tempo says they process trillions of dollars in payments annually, have been involved as design partners, and are building payment flows on Tempo. [Source: Tempo validator announcement, Apr 14 2026](https://tempo.xyz/blog/stripe-visa-zodia-join-as-validators)
* Tempo's validator set is currently permissioned; interested validators must contact the Tempo team, and onboarding requires an ed25519 keypair, proof signature, validator operator address, ingress/egress network info, fee recipient, and Tempo-team submission. [Source: Validator guide](https://docs.tempo.xyz/guide/node/validator.md); [Source: Validator onboarding](https://docs.tempo.xyz/guide/node/validator-setup.md)
* ValidatorConfig V2 stores validator information on-chain and adds ed25519 key ownership verification, historical lifecycle fields, unique public keys, and uniqueness constraints for active validator ingress/address data. [Source: TIP-1017](https://docs.tempo.xyz/protocol/tips/tip-1017.md)
* Confirmed validator economics are fee-based, not native-token gas-based: Tempo has no native token, transaction fees are paid in USD stablecoins, validators choose preferred fee tokens, and Fee AMM converts user-paid fee tokens into validator-preferred tokens. [Source: Fee spec](https://docs.tempo.xyz/protocol/fees/spec-fee.md); [Source: Fee AMM spec](https://docs.tempo.xyz/protocol/fees/spec-fee-amm.md)
* I did not find an official Tempo source explicitly stating "no staking rewards"; treating "no native token = no staking rewards" as a conclusion would overstate the evidence. \[NEEDS VERIFICATION\] [Source: Fee spec confirms no native token but does not describe staking rewards](https://docs.tempo.xyz/protocol/fees/spec-fee.md)
* DoorDash is working with Tempo on stablecoin-powered payouts for merchants and Dashers across 40+ countries, emphasizing faster payouts, lower cross-border costs, and reconciliation. [Source: DoorDash announcement, Apr 21 2026](https://tempo.xyz/blog/doordash-partners-with-tempo-to-bring-stablecoin-payments-to-its-global-marketplace)
* Stripe's money management capabilities support stablecoin transfers on Tempo for businesses in 100+ countries, with Tempo described as settlement infrastructure for holding, sending, and receiving stablecoins directly from Stripe. [Source: Stripe announcement, Apr 21 2026](https://tempo.xyz/blog/stripe-and-tempo-stablecoin-settlement-for-global-money-movement)
* Coastal is building a cross-border corridor where existing messaging, KYC/AML screening, bank confirmations, known counterparties, and whitelisted wallets remain, while settlement moves to stablecoins on Tempo. [Source: Coastal announcement, Apr 21 2026](https://tempo.xyz/blog/coastal-bank-partners-with-tempo-to-build-stablecoin-settled-cross-border-payments)
* ARQ is moving settlement infrastructure to Tempo for a Latin America cross-border platform with 2M+ customers and $10B+ annualized transaction volume. [Source: ARQ announcement, Apr 21 2026](https://tempo.xyz/blog/arq-is-building-cross-border-payment-infrastructure-on-tempo)
* Felix is adding Tempo as settlement redundancy for a WhatsApp-based remittance product serving 1M+ users and $5B+ cumulative volume. [Source: Felix announcement, Apr 22 2026](https://tempo.xyz/blog/felix-brings-instant-remittance-settlement-on-tempo)
* Karta's treasury is live on Tempo; Karta Personal is planned, and the stack is described as Privy for self-custody wallets, Bridge for fiat rails/virtual accounts, and Tempo for settlement. [Source: Karta announcement, Apr 23 2026](https://tempo.xyz/blog/karta-is-building-its-self-custody-money-app-on-tempo)
* OnePay is partnering with Tempo around stablecoin payouts and instant account funding and plans to launch a Tempo validator. [Source: OnePay announcement, Apr 28 2026](https://tempo.xyz/blog/onepay)
* Howard Hughes is piloting TDV and OneRail on Tempo for reconciliation, audit, cash management, and a path toward stablecoin settlement. [Source: Howard Hughes story, May 1 2026](https://tempo.xyz/blog/howard-hughes)
* OKX is Tempo's first international exchange partner, supporting Tempo mainnet deposits/withdrawals for USDT0 and native support in OKX Wallet. [Source: OKX announcement, Apr 24 2026](https://tempo.xyz/blog/okx-launches-as-tempos-first-international-exchange-partner)
* Tempo's Stablecoin Advisory is a hands-on practice covering use-case scoping, economics, solution architecture, forward-deployed engineering, and access to custody/compliance/ramp/card/orchestration partners. [Source: Enterprise/advisory announcement, Apr 21 2026](https://tempo.xyz/blog/enterprise)

## Tempo Ecosystem Partnership Map

| Category | Partners / Examples | What They Validate |
| -- | -- | -- |
| Validators | Stripe, Visa, Zodia Custody by Standard Chartered; OnePay planned validator | Institutional operations, network reliability, payments credibility. [Source: Validator announcement](https://tempo.xyz/blog/stripe-visa-zodia-join-as-validators); [Source: OnePay announcement](https://tempo.xyz/blog/onepay) |
| Enterprise payment operators | DoorDash, Stripe, Coastal, ARQ, Felix, Karta, OnePay | Production payout, cross-border, account funding, card/self-custody, remittance, and settlement workflows. [Source: Enterprise announcement](https://tempo.xyz/blog/enterprise) |
| Reconciliation / treasury operators | Howard Hughes | Onchain verification, audit, cash-management, and future settlement workflows. [Source: Howard Hughes story](https://tempo.xyz/blog/howard-hughes) |
| Exchange / ramp access | OKX | Direct USDT0 deposits/withdrawals and OKX Wallet support reduce onboarding friction. [Source: OKX announcement](https://tempo.xyz/blog/okx-launches-as-tempos-first-international-exchange-partner) |
| Engineering / protocol/product talent | Ithaca, Merkle | Reth/Foundry/Alloy/Solar/Porto and Farcaster/product experience join Tempo. [Source: Ithaca announcement](https://tempo.xyz/blog/tempo-x-ithaca); [Source: Merkle announcement](https://tempo.xyz/blog/tempo-x-merkle) |
| Ecosystem infrastructure | Across, LayerZero, Relay, wallet/custody/compliance/RPC/orchestration partners | Production stack around custody, compliance, on/off ramps, cards, orchestration, wallets, RPC, and tooling. [Source: Infrastructure partners](https://tempo.xyz/blog/infra-partners); [Source: Node infrastructure](https://docs.tempo.xyz/ecosystem/node-infrastructure.md); [Source: Wallets](https://docs.tempo.xyz/ecosystem/wallets.md) |
| Advisory / implementation | Stablecoin Advisory | Converts partner learnings into repeatable GTM/service motion for enterprise adoption. [Source: Enterprise/advisory announcement](https://tempo.xyz/blog/enterprise) |

## Validator Set Analysis

Tempo's validator posture is institutional-first at launch: the active set is permissioned, and the first announced validator partners are Stripe, Visa, and Zodia Custody by Standard Chartered. This gives Tempo a validator story aligned with payment-network reliability rather than permissionless validator scale on day one. [Source: Validator guide](https://docs.tempo.xyz/guide/node/validator.md); [Source: Validator announcement](https://tempo.xyz/blog/stripe-visa-zodia-join-as-validators)

The technical admission workflow is more like a curated operator onboarding process than an open staking flow: generate ed25519 signing keys, create an add-validator signature over validator details, provide operator address, public key, ingress, egress, fee recipient, and signature to the Tempo team, then wait for on-chain addition and next-epoch activation. [Source: Validator onboarding](https://docs.tempo.xyz/guide/node/validator-setup.md)

ValidatorConfig V2 reinforces that curated model while preparing for more self-service lifecycle operations: it stores validator records on-chain, requires ed25519 proof for registration, reserves public keys forever, tracks added/deactivated heights, and limits addValidator to the owner. [Source: TIP-1017](https://docs.tempo.xyz/protocol/tips/tip-1017.md)

Economic evidence is limited to transaction-fee flow: users pay fees in USD TIP-20 stablecoins; validators choose preferred fee tokens; the Fee AMM converts when user token differs from validator token; validators can claim accumulated fees via FeeManager distribution. I found no official staking/reward schedule, no validator bond requirements, and no native-token staking mechanics. [Source: Fee spec](https://docs.tempo.xyz/protocol/fees/spec-fee.md); [Source: Fee AMM spec](https://docs.tempo.xyz/protocol/fees/spec-fee-amm.md)

## Enterprise Adoption Pattern Analysis

The repeated adoption wedge is operational pain in high-volume payments: marketplace payouts, cross-border settlement, remittances, self-custody card flows, bank corridors, and reconciliation/audit workflows. This is visible in DoorDash, Stripe, Coastal, ARQ, Felix, Karta, OnePay, and Howard Hughes announcements. [Source: Enterprise announcement](https://tempo.xyz/blog/enterprise); [Source: Howard Hughes story](https://tempo.xyz/blog/howard-hughes)

Tempo's feature narrative maps tightly to these use cases: sub-second deterministic finality, dollar-denominated fees, payment lanes, memo fields, compliance controls, access keys/account controls, and privacy zones are repeatedly invoked as reasons for enterprise adoption. [Source: Enterprise announcement](https://tempo.xyz/blog/enterprise); [Source: Stripe case](https://tempo.xyz/blog/stripe-and-tempo-stablecoin-settlement-for-global-money-movement); [Source: Karta case](https://tempo.xyz/blog/karta-is-building-its-self-custody-money-app-on-tempo)

The business model pattern appears to combine protocol usage with an enterprise services motion: the Stablecoin Advisory offers scoping, architecture, forward-deployed engineering, and infrastructure partner access. This suggests Tempo is reducing adoption risk by helping enterprises design the full payments stack, not only exposing a chain. [Inferred from official announcement; Source: Stablecoin Advisory section](https://tempo.xyz/blog/enterprise)

## Comparison With Mantle's Partnership Strategy

Tempo's official story centers on enterprise payment operators and institutional validators moving specific payment workflows into production. [Source: Enterprise announcement](https://tempo.xyz/blog/enterprise); [Source: Validator announcement](https://tempo.xyz/blog/stripe-visa-zodia-join-as-validators)

Mantle's official story, based on currently reverified sources, centers on becoming a "Liquidity Chain" through native yield-bearing assets, DeFi composability, EigenDA, planned SP1 ZK validity rollup migration, and chain-abstracted access through Bungee/SOCKET. [Source: Mantle Liquidity Chain blog, May 26 2025](https://www.mantle.xyz/blog/ecosystem/building-the-liquidity-chain-one-block-at-a-time)

Mantle has an official token list that describes itself as the source of truth for Mantle Bridge token availability and uses a PR/review process for tokens; this is a parallel to Tempo's token-list and asset-discoverability work, but does not by itself evidence a payments-specific enterprise BD motion. [Source: Mantle token list](https://token-list.mantle.xyz/)

Unverified Mantle claims that should not be used without fresh evidence: current sequencer/validator architecture, current bridge contracts, current stablecoin settlement partners, current gas-token UX, and any enterprise payment production flows comparable to Stripe/DoorDash. \[NEEDS VERIFICATION\]

# Tempo Design Essence

Tempo is packaging protocol design, validator credibility, and go-to-market together. Permissioned institutional validators give credibility to regulated payment operators; stablecoin-native fees remove native-token accounting friction; payment lanes and deterministic finality support operational guarantees; memo fields, policy controls, and privacy zones speak directly to reconciliation and compliance; advisory/FDE support closes the gap between "chain available" and "payment flow in production." [Source: Validator announcement](https://tempo.xyz/blog/stripe-visa-zodia-join-as-validators); [Source: Fee spec](https://docs.tempo.xyz/protocol/fees/spec-fee.md); [Source: Enterprise/advisory announcement](https://tempo.xyz/blog/enterprise)

This is a full-stack enterprise adoption strategy: protocol primitives are shaped by design partners, infra partners fill production gaps, and Stablecoin Advisory turns hard-won partner integrations into a repeatable motion. [Inferred from official sources; Source: Enterprise/advisory announcement](https://tempo.xyz/blog/enterprise); [Source: Infrastructure partners](https://tempo.xyz/blog/infra-partners)

# EVM / Mantle Implications

Tempo remains EVM-compatible while intentionally differing from Ethereum where payment UX requires it: there is no native gas token, fee tokens are USD stablecoins, and wallet/native balance handling differs from standard ETH assumptions. [Source: EVM differences](https://docs.tempo.xyz/quickstart/evm-compatibility.md); [Source: Fee spec](https://docs.tempo.xyz/protocol/fees/spec-fee.md)

For Mantle comparison work, the key implication is not simply "add enterprise logos." Tempo's evidence suggests that enterprise BD, validator participation, payment-lane semantics, token/fee UX, memo/compliance primitives, and advisory implementation support reinforce each other. [Inferred from official sources; Source: Enterprise announcement](https://tempo.xyz/blog/enterprise); [Source: Validator announcement](https://tempo.xyz/blog/stripe-visa-zodia-join-as-validators)

Mantle's reverified positioning is stronger on liquidity/capital efficiency than on payment-operator workflow evidence: official Mantle sources emphasize mETH/cmETH/FBTC, DeFi integrations, Bungee/SOCKET access, EigenDA, and SP1 ZK roadmap. Whether Mantle has comparable enterprise payment production partners remains \[NEEDS VERIFICATION\]. [Source: Mantle Liquidity Chain blog](https://www.mantle.xyz/blog/ecosystem/building-the-liquidity-chain-one-block-at-a-time)

# Open Questions / Needs Verification

* Validator rewards/staking economics: no official source found for staking rewards, validator bonds, or non-fee validator compensation. Mark "no staking rewards" as \[NEEDS VERIFICATION\] unless a Tempo source confirms it. [Source gap: Fee spec only confirms no native token and fee flow](https://docs.tempo.xyz/protocol/fees/spec-fee.md)
* Validator decentralization path: Tempo says it will expand toward permissionless validation, but timing, criteria, stake/bond model, and governance process are \[NEEDS VERIFICATION\]. [Source: Validator announcement](https://tempo.xyz/blog/stripe-visa-zodia-join-as-validators)
* Partnership depth: many partner pages describe building, piloting, or planning; exact production volume on Tempo, launch date, and contractual/commercial terms are \[NEEDS VERIFICATION\] unless specified in the official page. [Source: Enterprise announcement](https://tempo.xyz/blog/enterprise)
* OnePay validator status: official source says "plans to launch" a validator, not that it is live. [Source: OnePay announcement](https://tempo.xyz/blog/onepay)
* Mantle enterprise payment partner set, current bridge UX, current sequencer/validator model, and gas-token UX require fresh official Mantle verification before final comparison. \[NEEDS VERIFICATION\]
* Stablecoin Advisory monetization is not specified; whether it is paid consulting, bundled enterprise BD, ecosystem enablement, or implementation support is \[NEEDS VERIFICATION\]. [Source: Advisory announcement](https://tempo.xyz/blog/enterprise)

# Inputs for WHI-315 / WHI-316

* WHI-315 comparison axis: GTM model should distinguish "enterprise payment workflow production" from "DeFi liquidity/capital efficiency ecosystem." Tempo is strongly evidenced in the former; Mantle is reverified in the latter. [Source: Tempo enterprise announcement](https://tempo.xyz/blog/enterprise); [Source: Mantle Liquidity Chain blog](https://www.mantle.xyz/blog/ecosystem/building-the-liquidity-chain-one-block-at-a-time)
* WHI-315 comparison axis: validator/sequencer model should separate permissioned institutional validator credibility from permissionless decentralization. Tempo is permissioned at launch with an announced path to permissionless validation; Mantle current validator/sequencer details need fresh official verification. [Source: Tempo validator guide](https://docs.tempo.xyz/guide/node/validator.md); [Source: Validator announcement](https://tempo.xyz/blog/stripe-visa-zodia-join-as-validators)
* WHI-315 comparison axis: fee UX should compare Tempo's no-native-token USD stablecoin fee system against Mantle's current gas-token and fee model only after re-verification. [Source: Tempo fee spec](https://docs.tempo.xyz/protocol/fees/spec-fee.md); Mantle side \[NEEDS VERIFICATION\]
* WHI-316 recommendation: Mantle can study Tempo's design-partner/FDE/advisory loop as a stablecoin-payments adoption pattern, but should not copy it without picking a narrow vertical wedge such as payouts, treasury, remittance, or tokenized deposits. [Inferred from Tempo partner set; Source: Enterprise announcement](https://tempo.xyz/blog/enterprise)
* WHI-316 recommendation: If Mantle wants payment operators, it likely needs a clearer asset metadata/token-list story, bridge/ramp story, compliance/reconciliation story, and enterprise implementation motion. This is an inference from Tempo's documented adoption stack and Mantle's verified token-list/liquidity positioning. [Source: Tempo infrastructure partners](https://tempo.xyz/blog/infra-partners); [Source: Mantle token list](https://token-list.mantle.xyz/)

# Confidence Assessment

* ✅ Verified: Stripe, Visa, and Zodia Custody are Tempo validators. [Source](https://tempo.xyz/blog/stripe-visa-zodia-join-as-validators)
* ✅ Verified: Tempo's active validator set is currently permissioned. [Source](https://docs.tempo.xyz/guide/node/validator.md)
* ✅ Verified: Validator onboarding requires ed25519 key/signature and Tempo-team submission details. [Source](https://docs.tempo.xyz/guide/node/validator-setup.md)
* ✅ Verified: Tempo has no native token and fees are paid in USD stablecoins. [Source](https://docs.tempo.xyz/protocol/fees/spec-fee.md)
* ✅ Verified: Fee AMM converts fee tokens to validator-preferred tokens and validators can claim accumulated fees. [Source](https://docs.tempo.xyz/protocol/fees/spec-fee-amm.md)
* ⚠️ Inferred: Tempo's GTM is a full-stack enterprise adoption motion combining protocol features, validators, infra partners, advisory, and FDE. [Source](https://tempo.xyz/blog/enterprise)
* ❓ Uncertain: No staking rewards / no validator bond / validator economics beyond transaction fees. \[NEEDS VERIFICATION\]
* ✅ Verified: Mantle official blog frames Mantle as a Liquidity Chain with native yield assets and SP1/EigenDA roadmap. [Source](https://www.mantle.xyz/blog/ecosystem/building-the-liquidity-chain-one-block-at-a-time)
* ❓ Uncertain: Mantle's current enterprise payment partnership depth comparable to Tempo. \[NEEDS VERIFICATION\]
