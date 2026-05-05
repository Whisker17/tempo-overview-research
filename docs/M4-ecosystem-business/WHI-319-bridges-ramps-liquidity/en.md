# [Section] Bridges, Ramps, Token Registry & Liquidity Bootstrapping

## Executive Summary

Tempo's asset onboarding architecture is a layered operational stack: bridges/exchanges bring stablecoin inventory in, the token list and verification services make assets/contracts legible to wallets and apps, the enshrined Stablecoin DEX concentrates cross-stablecoin liquidity through quote-token paths, and the Fee AMM makes stablecoins usable for transaction fees when validator-token liquidity exists. The strongest design point is that liquidity onboarding is not only ecosystem work: parts of it are protocol-shaped through TIP-20 fee eligibility, quote-token routing, stablecoin-native gas, and Fee AMM reserve checks. [Source: Bridges & Exchanges](https://docs.tempo.xyz/ecosystem/bridges.md); [Source: Token List Registry](https://docs.tempo.xyz/quickstart/tokenlist.md); [Source: Stablecoin DEX spec](https://docs.tempo.xyz/protocol/exchange/spec.md); [Source: Fee spec](https://docs.tempo.xyz/protocol/fees/spec-fee.md)

## Source Map

| # | URL | Description | Key Data Extracted |
| -- | -- | -- | -- |
| 1 | [https://docs.tempo.xyz/llms.txt](https://docs.tempo.xyz/llms.txt) | Official Tempo docs index | Confirms relevant Tempo pages for bridges, token registry, verification, fees, DEX, EVM compatibility. |
| 2 | [https://docs.tempo.xyz/ecosystem/bridges.md](https://docs.tempo.xyz/ecosystem/bridges.md) | Bridges & Exchanges ecosystem page | Across, Bungee, LayerZero/Stargate, Relay, Squid, Uniswap, and 0x ecosystem roles. |
| 3 | [https://docs.tempo.xyz/guide/getting-funds.md](https://docs.tempo.xyz/guide/getting-funds.md) | Getting Funds on Tempo | Tempo Wallet fiat/bridge funding, CLI `tempo wallet fund`, supported bridge options, testnet faucet. |
| 4 | [https://docs.tempo.xyz/guide/bridge-layerzero.md](https://docs.tempo.xyz/guide/bridge-layerzero.md) | LayerZero bridge guide | Stargate and standard OFT flows; bridged token table; Tempo Endpoint ID `30410`; LZEndpointDollar stablecoin-fee adapter. |
| 5 | [https://docs.tempo.xyz/guide/bridge-relay.md](https://docs.tempo.xyz/guide/bridge-relay.md) | Relay bridge guide | Relay chain ID `4217`, ERC20Router/ApprovalProxy addresses, quote/execute/fill/status flow, dynamic supported-token discovery. |
| 6 | [https://tempo.xyz/blog/okx-launches-as-tempos-first-international-exchange-partner](https://tempo.xyz/blog/okx-launches-as-tempos-first-international-exchange-partner) | OKX announcement, Apr 24 2026 | OKX first international exchange partner; USDT0 deposits/withdrawals; OKX Wallet support. |
| 7 | [https://docs.tempo.xyz/quickstart/tokenlist.md](https://docs.tempo.xyz/quickstart/tokenlist.md) | Tempo Token List Registry | Uniswap Token Lists compatibility; endpoints; add-token PR process; `bridgeInfo`, icons, CoinGecko mapping. |
| 8 | [https://tokenlist.tempo.xyz/list/4217](https://tokenlist.tempo.xyz/list/4217) | Live Tempo tokenlist API | Query-time evidence: Tempo Mainnet Presto token list, timestamp `2026-04-14T17:12:36Z`, 17 tokens observed on 2026-05-04. |
| 9 | [https://docs.tempo.xyz/quickstart/verify-contracts.md](https://docs.tempo.xyz/quickstart/verify-contracts.md) | Contract Verification | `contracts.tempo.xyz` Sourcify-compatible verification via Foundry, Hardhat, REST API; Explorer source/ABI display. |
| 10 | [https://docs.tempo.xyz/protocol/exchange/spec.md](https://docs.tempo.xyz/protocol/exchange/spec.md) | Stablecoin DEX spec | Enshrined DEX, price-time priority, internal balances, flip orders, quote-token tree, USD-only scope. |
| 11 | [https://docs.tempo.xyz/protocol/exchange/quote-tokens.md](https://docs.tempo.xyz/protocol/exchange/quote-tokens.md) | Quote Tokens | Each USD TIP-20 chooses one quote token; pathUSD optional neutral quote token and fallback gas token. |
| 12 | [https://docs.tempo.xyz/protocol/exchange/exchange-balance.md](https://docs.tempo.xyz/protocol/exchange/exchange-balance.md) | DEX Balance | Internal DEX balances reduce repeated transfers/gas; maker proceeds credited internally. |
| 13 | [https://docs.tempo.xyz/guide/stablecoin-dex/providing-liquidity.md](https://docs.tempo.xyz/guide/stablecoin-dex/providing-liquidity.md) | Providing Liquidity | Limit/flip orders, approvals, order placement, maker operations. |
| 14 | [https://docs.tempo.xyz/protocol/fees/spec-fee.md](https://docs.tempo.xyz/protocol/fees/spec-fee.md) | Fee Specification | No native token; fees in USD stablecoins; fee preference hierarchy; validator preferred fee token; reserve/liquidity checks. |
| 15 | [https://docs.tempo.xyz/protocol/fees/fee-amm.md](https://docs.tempo.xyz/protocol/fees/fee-amm.md) | Fee AMM overview | Automatic stablecoin fee conversion; 0.9970 validator-token output; LP 0.3% fee; batched/end-of-block framing in overview. |
| 16 | [https://docs.tempo.xyz/protocol/fees/spec-fee-amm.md](https://docs.tempo.xyz/protocol/fees/spec-fee-amm.md) | Fee AMM spec | Directional pools; fixed fee swap 0.9970; rebalance price; protocol-only fee swaps; validator fee distribution. |
| 17 | [https://docs.tempo.xyz/guide/issuance/use-for-fees.md](https://docs.tempo.xyz/guide/issuance/use-for-fees.md) | Use Your Stablecoin for Fees | Stablecoin issuers must add Fee AMM liquidity against validator-accepted tokens; monitor reserves. |
| 18 | [https://docs.tempo.xyz/guide/stablecoin-dex/managing-fee-liquidity.md](https://docs.tempo.xyz/guide/stablecoin-dex/managing-fee-liquidity.md) | Managing Fee Liquidity | Pool reserves, LP balances, add/remove Fee AMM liquidity workflow. |
| 19 | [https://docs.tempo.xyz/quickstart/evm-compatibility.md](https://docs.tempo.xyz/quickstart/evm-compatibility.md) | EVM Differences | EVM compatibility, no native gas token, `eth_getBalance` workaround, `BALANCE`/`SELFBALANCE` zero, pathUSD fallback. |
| 20 | [https://api.relay.link/chains](https://api.relay.link/chains) | Relay chains API | Query-time evidence on 2026-05-04: Tempo chain `4217`; bridgeable token observed as USDC at query time. Dynamic, not permanent. |
| 21 | [https://token-list.mantle.xyz/](https://token-list.mantle.xyz/) | Official Mantle token list | Source of truth for Mantle Bridge token availability; PR/review token-list process. |
| 22 | [https://www.mantle.xyz/blog/ecosystem/building-the-liquidity-chain-one-block-at-a-time](https://www.mantle.xyz/blog/ecosystem/building-the-liquidity-chain-one-block-at-a-time) | Official Mantle blog, May 26 2025 | Mantle positioning as Liquidity Chain; native yield assets; EigenDA/SP1 roadmap; Bungee/SOCKET chain abstraction. |

## Detailed Findings

### Key Findings

* Tempo's official bridge/exchange ecosystem includes Across, Bungee, LayerZero/Stargate, Relay, Squid, Uniswap, and 0x; these are positioned as asset movement, route aggregation, DEX aggregation, and exchange/liquidity access infrastructure rather than protocol primitives. [Source: Bridges & Exchanges](https://docs.tempo.xyz/ecosystem/bridges.md)
* Users can fund Tempo via Tempo Wallet's add-funds flow, CLI `tempo wallet fund`, bridges, or the testnet faucet for development; Tempo Wallet explicitly supports fiat onramp or bridging directly in-app. [Source: Getting Funds](https://docs.tempo.xyz/guide/getting-funds.md)
* LayerZero bridging on Tempo uses Stargate for USDC.e/EURC.e and standard OFT adapters for issuer-deployed OFT tokens such as USDT0, frxUSD, cUSD, stcUSD, GUSD, rUSD, and wsrUSD; Tempo's LayerZero Endpoint ID is `30410`. [Source: LayerZero guide](https://docs.tempo.xyz/guide/bridge-layerzero.md)
* Because Tempo has no native gas token, LayerZero's LZEndpointDollar routes LayerZero messaging fees through a TIP-20 stablecoin when bridging out from Tempo, so no `msg.value`/native value is needed on Tempo. [Source: LayerZero EndpointDollar section](https://docs.tempo.xyz/guide/bridge-layerzero.md#endpointdollar); [Source: EVM Differences](https://docs.tempo.xyz/quickstart/evm-compatibility.md)
* Relay uses an intent/solver model: quote from API, execute source-chain deposit, solver fills destination funds, and status is tracked by request ID; Tempo's Relay chain ID is `4217`. [Source: Relay guide](https://docs.tempo.xyz/guide/bridge-relay.md)
* Relay-supported tokens are explicitly dynamic; the official Tempo guide instructs developers to query `https://api.relay.link/chains` for current bridging availability. On 2026-05-04, the Relay API response I queried showed Tempo `4217` with bridgeable USDC only; this should be treated as query-time evidence, not a permanent route list. [Source: Relay guide](https://docs.tempo.xyz/guide/bridge-relay.md#supported-tokens); [Source: Relay API](https://api.relay.link/chains)
* OKX is announced as Tempo's first international exchange partner with Tempo mainnet deposits/withdrawals for USDT0 and native OKX Wallet support; this is a direct exchange/ramp path distinct from bridge aggregators. [Source: OKX announcement, Apr 24 2026](https://tempo.xyz/blog/okx-launches-as-tempos-first-international-exchange-partner)
* Tempo's Token List Registry is Uniswap Token Lists-compatible and exposes `/list/{chain_id}`, `/asset/{chain_id}/{id}`, and icon endpoints; new tokens are added by PR to `tempoxyz/tempo-apps` with metadata, icons, and optional `bridgeInfo`. [Source: Token List Registry](https://docs.tempo.xyz/quickstart/tokenlist.md)
* The mainnet tokenlist API returned 17 tokens with timestamp `2026-04-14T17:12:36Z` in my 2026-05-04 query; this is query-time evidence and should be refreshed before final publication. [Source: Tempo tokenlist API](https://tokenlist.tempo.xyz/list/4217)
* Contract verification is handled through `contracts.tempo.xyz`, a Sourcify-compatible service that supports Foundry, Hardhat, and REST API verification, and verified source/ABI appear in Tempo Explorer. [Source: Contract Verification](https://docs.tempo.xyz/quickstart/verify-contracts.md)
* The Stablecoin DEX is enshrined as a singleton onchain orderbook for TIP-20 stablecoins, with price-time priority, internal balances, limit orders, flip orders, and one quote-token path between stablecoins to reduce liquidity fragmentation. [Source: Stablecoin DEX spec](https://docs.tempo.xyz/protocol/exchange/spec.md)
* pathUSD is an optional neutral USD quote token and fallback gas token; quote-token relationships form a tree so there is one path between any two USD stablecoins. [Source: Quote Tokens](https://docs.tempo.xyz/protocol/exchange/quote-tokens.md)
* The Fee AMM converts user-paid fee stablecoins to the current validator's preferred fee token; if Fee AMM liquidity is insufficient, transactions using that fee token can be invalid before execution. [Source: Fee spec](https://docs.tempo.xyz/protocol/fees/spec-fee.md); [Source: Fee AMM spec](https://docs.tempo.xyz/protocol/fees/spec-fee-amm.md)
* Stablecoin issuers must add Fee AMM liquidity between their token and validator-accepted tokens for users to pay fees with that token, and should monitor/rebalance pool reserves. [Source: Use Your Stablecoin for Fees](https://docs.tempo.xyz/guide/issuance/use-for-fees.md); [Source: Managing Fee Liquidity](https://docs.tempo.xyz/guide/stablecoin-dex/managing-fee-liquidity.md)

### Asset Onboarding Flow

```mermaid
flowchart LR
  A[External stablecoin inventory] --> B[Bridge / Exchange / Ramp]
  B --> C[Tempo Wallet or app wallet]
  C --> D[Token List + Contract Verification]
  D --> E[Stablecoin DEX liquidity]
  D --> F[Fee AMM liquidity]
  E --> G[Payment app settlement]
  F --> G
  B --> G
```

* Bridge/exchange/ramp layer: LayerZero/Stargate/OFT, Relay, Across, Bungee, Squid, and OKX move or source stablecoin inventory into Tempo. [Source: Bridges & Exchanges](https://docs.tempo.xyz/ecosystem/bridges.md); [Source: OKX announcement](https://tempo.xyz/blog/okx-launches-as-tempos-first-international-exchange-partner)
* Wallet/onboarding layer: Tempo Wallet supports fiat add-funds and bridge paths; developers can also use CLI `tempo wallet fund`; testnet developers use faucet funds. [Source: Getting Funds](https://docs.tempo.xyz/guide/getting-funds.md)
* Discoverability layer: tokenlist metadata, icons, CoinGecko mapping, and `bridgeInfo` help wallets/apps/indexers interpret assets and map bridged tokens to canonical assets. [Source: Token List Registry](https://docs.tempo.xyz/quickstart/tokenlist.md)
* Execution/liquidity layer: Stablecoin DEX supplies cross-stablecoin liquidity through quote-token routes, while Fee AMM supplies gas-fee conversion liquidity. [Source: Stablecoin DEX spec](https://docs.tempo.xyz/protocol/exchange/spec.md); [Source: Fee AMM spec](https://docs.tempo.xyz/protocol/fees/spec-fee-amm.md)
* Payment use-case layer: once assets are present, discoverable, swappable, and fee-eligible, apps can settle payouts/remittances/merchant payments without users holding a native gas token. [Source: Fee spec](https://docs.tempo.xyz/protocol/fees/spec-fee.md); [Source: EVM Differences](https://docs.tempo.xyz/quickstart/evm-compatibility.md)

### Capability Matrix

| Component | Primary Role | Tempo-Specific Mechanics | Operational Notes |
| -- | -- | -- | -- |
| LayerZero / Stargate | Lock/burn/mint bridge path for OFT-compatible assets | Stargate `sendToken()` for USDC.e/EURC.e; OFT `send()` for issuer adapters; Endpoint ID `30410`; EndpointDollar handles outbound fees in TIP-20 stablecoins. [Source](https://docs.tempo.xyz/guide/bridge-layerzero.md) | Route availability and source-chain adapter addresses need continuous verification; outbound from Tempo differs because no native value is sent. |
| Relay | Intent-based instant bridge/fill network | Quote API, approval/deposit transaction, solver fill, status polling; Tempo chain ID `4217`; ERC20Router and ApprovalProxy on Tempo. [Source](https://docs.tempo.xyz/guide/bridge-relay.md) | Supported tokens are dynamic; docs instruct querying API for current token support. [Source](https://docs.tempo.xyz/guide/bridge-relay.md#supported-tokens) |
| Across / Bungee / Squid | Bridge or swap+bridge aggregation | Ecosystem pages position these as fast/capital-efficient or intent-based routes to and from Tempo. [Source](https://docs.tempo.xyz/ecosystem/bridges.md) | Exact supported routes, fees, settlement times, and risk models require per-provider current checks. \[NEEDS VERIFICATION\] |
| OKX | Exchange/ramp and self-custody wallet access | USDT0 deposits/withdrawals on Tempo and OKX Wallet support at launch. [Source](https://tempo.xyz/blog/okx-launches-as-tempos-first-international-exchange-partner) | Exchange availability by jurisdiction/user segment and supported asset expansion are \[NEEDS VERIFICATION\]. |
| Token List Registry | Asset metadata and discoverability | Uniswap Token Lists-compatible; endpoints for chain list, asset lookup, chain icon, token icons; PR process in `tempo-apps`; `bridgeInfo` for bridged token mapping. [Source](https://docs.tempo.xyz/quickstart/tokenlist.md) | Token metadata quality, icons, and origin mapping become operational dependencies for wallets, explorers, and analytics. |
| Contract Verification | Contract source/ABI transparency | Sourcify-compatible `contracts.tempo.xyz`; Foundry/Hardhat/API verification; Explorer displays source/ABI. [Source](https://docs.tempo.xyz/quickstart/verify-contracts.md) | Verification does not prove economic safety; it improves legibility and integration confidence. \[Inferred from source scope\] |
| Stablecoin DEX | Cross-stablecoin liquidity | Enshrined orderbook, internal balances, price-time priority, flip orders, quote-token tree, unique route between stablecoins. [Source](https://docs.tempo.xyz/protocol/exchange/spec.md) | Insufficient orderbook liquidity causes swaps/quotes to fail or produce worse execution; market-maker operations are required. |
| Fee AMM | Fee-token conversion liquidity | Directional pools convert userToken to validatorToken at 0.9970 and support rebalancing; FeeManager accumulates validator fees. [Source](https://docs.tempo.xyz/protocol/fees/spec-fee-amm.md) | Insufficient reserves can invalidate transactions before execution; issuers must seed and monitor pools. [Source](https://docs.tempo.xyz/protocol/fees/spec-fee.md) |

### Liquidity Architecture Map

| Liquidity Layer | What It Solves | What Can Break |
| -- | -- | -- |
| External bridge/exchange liquidity | Gets assets into/out of Tempo and connects external stablecoin inventory to Tempo balances. [Source](https://docs.tempo.xyz/ecosystem/bridges.md) | Route downtime, token support changes, bridge/solver limits, exchange account/jurisdiction limits. |
| Token registry/discoverability | Lets wallets/apps/indexers identify assets, icons, canonical bridge origins, and price identifiers. [Source](https://docs.tempo.xyz/quickstart/tokenlist.md) | Bad metadata, stale `bridgeInfo`, missing icons, or delayed PR review can degrade UX and analytics. |
| Stablecoin DEX orderbook | Lets users/apps swap between USD TIP-20 stablecoins over one quote-token route, reducing pair fragmentation. [Source](https://docs.tempo.xyz/protocol/exchange/spec.md); [Source](https://docs.tempo.xyz/protocol/exchange/quote-tokens.md) | Thin books, stale orders, maker authorization changes, and path dependency through quote-token tree. |
| DEX internal balances | Reduces repeated wallet/DEX token transfers for active traders and credits maker proceeds internally. [Source](https://docs.tempo.xyz/protocol/exchange/exchange-balance.md) | Users/makers must manage withdraws and monitor balances; insufficient internal balance can prevent flip re-placement. [Source](https://docs.tempo.xyz/protocol/exchange/spec.md) |
| Fee AMM pools | Lets fee payers use one USD TIP-20 while validators receive another preferred token. [Source](https://docs.tempo.xyz/protocol/fees/spec-fee-amm.md) | Pool reserve depletion can invalidate transactions; rebalancing incentives/monitoring are operationally critical. [Source](https://docs.tempo.xyz/protocol/fees/spec-fee.md) |

### Risk Analysis

* Bridge trust/adapter risk: LayerZero/Stargate/OFT flows rely on source-chain contracts, endpoint configuration, and issuer/adapter deployments; route and adapter addresses should be monitored rather than assumed static. \[Inferred from LayerZero mechanics; Source: [LayerZero guide](https://docs.tempo.xyz/guide/bridge-layerzero.md)\]
* Relay solver/API dependency: Relay bridging depends on quote API results, transaction steps, solver fills, and status polling; supported tokens change over time and must be queried. [Source: Relay guide](https://docs.tempo.xyz/guide/bridge-relay.md)
* Token support drift: live tokenlist and Relay API data are point-in-time; final reports should refresh `tokenlist.tempo.xyz/list/4217` and Relay routes close to publication. [Source: Tokenlist API](https://tokenlist.tempo.xyz/list/4217); [Source: Relay API](https://api.relay.link/chains)
* Fee AMM reserve risk: if the selected user fee token lacks sufficient Fee AMM liquidity against the validator's preferred token, the transaction is invalid before execution. [Source: Fee spec](https://docs.tempo.xyz/protocol/fees/spec-fee.md)
* Stablecoin DEX liquidity risk: swaps can revert for insufficient liquidity, and the one-path quote-token tree concentrates routing dependency into the chosen quote-token graph. [Source: Stablecoin DEX spec](https://docs.tempo.xyz/protocol/exchange/spec.md); [Source: Quote Tokens](https://docs.tempo.xyz/protocol/exchange/quote-tokens.md)
* Compliance/policy risk: DEX makers and DEX contract usage can be constrained by TIP-403 transfer policies; token issuers can prevent unauthorized trading or stale orders, which is useful for compliance but creates operational edge cases for liquidity. [Source: Stablecoin DEX spec](https://docs.tempo.xyz/protocol/exchange/spec.md)
* Exchange/ramp concentration risk: OKX provides direct USDT0 access and wallet support, but jurisdictional support, custody model, limits, and operational SLAs were not specified in the Tempo announcement. \[NEEDS VERIFICATION\] [Source: OKX announcement](https://tempo.xyz/blog/okx-launches-as-tempos-first-international-exchange-partner)

### Confidence Assessment

* ✅ Verified: Tempo docs list LayerZero/Stargate, Relay, Across, Bungee, Squid, Uniswap, and 0x in the bridges/exchanges ecosystem. [Source](https://docs.tempo.xyz/ecosystem/bridges.md)
* ✅ Verified: LayerZero uses Stargate and OFT paths on Tempo, with Endpoint ID `30410` and LZEndpointDollar for no-native-token outbound fees. [Source](https://docs.tempo.xyz/guide/bridge-layerzero.md)
* ✅ Verified: Relay uses chain ID `4217` and a quote/execute/fill/status model. [Source](https://docs.tempo.xyz/guide/bridge-relay.md)
* ✅ Verified: Token registry is Uniswap Token Lists-compatible and uses a PR process for new tokens/icons/metadata. [Source](https://docs.tempo.xyz/quickstart/tokenlist.md)
* ✅ Verified: Stablecoin DEX and Fee AMM are protocol-level liquidity components. [Source](https://docs.tempo.xyz/protocol/exchange/spec.md); [Source](https://docs.tempo.xyz/protocol/fees/spec-fee-amm.md)
* ⚠️ Inferred: Tempo's liquidity onboarding stack is intentionally full-stack, spanning ecosystem partners and protocol-level liquidity primitives. \[Source set above\]
* ❓ Uncertain: Current full bridge route availability, exchange support by jurisdiction, provider-specific SLAs, and current Mantle bridge contracts/UX. \[NEEDS VERIFICATION\]

## Tempo Design Essence

Tempo treats stablecoin liquidity onboarding as a product surface, not just bridge availability. The bridge/exchange layer solves inventory ingress/egress; token registry and verification solve asset/app legibility; the Stablecoin DEX solves cross-stablecoin execution; the Fee AMM solves gas-token eligibility; and TIP-20/fee rules tie those layers back into payment UX. [Source: Bridges & Exchanges](https://docs.tempo.xyz/ecosystem/bridges.md); [Source: Token List Registry](https://docs.tempo.xyz/quickstart/tokenlist.md); [Source: Stablecoin DEX spec](https://docs.tempo.xyz/protocol/exchange/spec.md); [Source: Fee spec](https://docs.tempo.xyz/protocol/fees/spec-fee.md)

The core design lesson is that "stablecoin support" has multiple liquidity surfaces: canonical deposits/withdrawals, wallet funding, token metadata, DEX conversion, and fee-token conversion. Tempo exposes or documents each surface separately, which makes operations more tractable for issuers and payment apps. \[Inferred from official docs; Source: [Getting Funds](https://docs.tempo.xyz/guide/getting-funds.md); Source: [Use for Fees](https://docs.tempo.xyz/guide/issuance/use-for-fees.md)\]

## EVM / Mantle Implications

Tempo is EVM-compatible but deliberately diverges on native-token assumptions: no native gas token, fees in USD stablecoins, `eth_getBalance` returning a large compatibility value, `BALANCE`/`SELFBALANCE` returning zero, and outbound LayerZero fees routed through TIP-20 stablecoins rather than `msg.value`. [Source: EVM Differences](https://docs.tempo.xyz/quickstart/evm-compatibility.md); [Source: LayerZero guide](https://docs.tempo.xyz/guide/bridge-layerzero.md#endpointdollar)

For Mantle comparison, the reverified official facts are limited: Mantle frames itself as a Liquidity Chain with native yield-bearing assets, EigenDA integration, a planned SP1 ZK validity-rollup migration, and chain-abstracted access through Bungee/SOCKET. [Source: Mantle Liquidity Chain blog](https://www.mantle.xyz/blog/ecosystem/building-the-liquidity-chain-one-block-at-a-time)

Mantle also has an official token list that describes itself as the source of truth for Mantle Bridge token availability and uses PR/review flow for token changes. That is directly comparable to Tempo's token registry discipline, but Mantle's current bridge contracts, token support, sequencer/gas model, and stablecoin-payment liquidity path need fresh verification before being used in WHI-315/WHI-316. [Source: Mantle token list](https://token-list.mantle.xyz/); \[NEEDS VERIFICATION\]

## Open Questions / Needs Verification

* Refresh dynamic support before final report: Relay supported tokens/routes, tokenlist entries, OKX supported Tempo assets, and bridge provider routes can change. [Source: Relay guide](https://docs.tempo.xyz/guide/bridge-relay.md#supported-tokens); [Source: Tokenlist API](https://tokenlist.tempo.xyz/list/4217)
* Verify provider-specific risk assumptions for Across, Bungee, Squid, Uniswap, 0x, LayerZero, Relay, and OKX from their official docs/security pages if the final report makes provider-level safety claims. \[NEEDS VERIFICATION\]
* Verify whether tokenlist PR review has explicit acceptance criteria, maintainer SLA, legal/compliance checks, or issuer identity checks. Tempo docs only say to submit a PR with helpful review information. [Source: Token List Registry](https://docs.tempo.xyz/quickstart/tokenlist.md)
* Verify mainnet Fee AMM pool depths, validator preferred tokens, and practical reserve-monitoring requirements. Docs explain mechanics, not live reserve levels. [Source: Fee spec](https://docs.tempo.xyz/protocol/fees/spec-fee.md)
* Verify current Stablecoin DEX orderbook depth, spreads, active market makers, and pathUSD liquidity before making adoption-readiness claims. [Source: Stablecoin DEX spec](https://docs.tempo.xyz/protocol/exchange/spec.md)
* Verify Mantle's current bridge/token registry/gas-token/sequencer architecture from official sources before final comparison. \[NEEDS VERIFICATION\]

## Inputs for WHI-315 / WHI-316

* WHI-315 comparison axis: separate asset onboarding into bridge/exchange access, token metadata, contract verification, swap liquidity, and fee liquidity. Tempo has explicit official docs for each; Mantle's corresponding surfaces need fresh source-backed mapping. [Source: Tempo tokenlist](https://docs.tempo.xyz/quickstart/tokenlist.md); [Source: Tempo contract verification](https://docs.tempo.xyz/quickstart/verify-contracts.md); [Source: Mantle token list](https://token-list.mantle.xyz/)
* WHI-315 comparison axis: compare "protocol-level liquidity primitives" separately from ecosystem liquidity. Tempo's Stablecoin DEX and Fee AMM are protocol-level; bridges/exchanges are ecosystem-level. [Source: Stablecoin DEX spec](https://docs.tempo.xyz/protocol/exchange/spec.md); [Source: Fee AMM spec](https://docs.tempo.xyz/protocol/fees/spec-fee-amm.md)
* WHI-315 comparison axis: EVM compatibility should include no-native-gas implications. Tempo's LZEndpointDollar and `eth_getBalance` behavior are direct examples of payment-specific EVM adaptation. [Source: EVM Differences](https://docs.tempo.xyz/quickstart/evm-compatibility.md); [Source: LayerZero EndpointDollar](https://docs.tempo.xyz/guide/bridge-layerzero.md#endpointdollar)
* WHI-316 recommendation: Mantle should consider a stablecoin asset-discoverability strategy with explicit bridge origin mapping, token icons, price IDs, and app/wallet integration expectations if it wants payment-grade UX. This is inferred from Tempo's tokenlist design and Mantle's official token-list source-of-truth pattern. [Source: Tempo Token List Registry](https://docs.tempo.xyz/quickstart/tokenlist.md); [Source: Mantle token list](https://token-list.mantle.xyz/)
* WHI-316 recommendation: For payment adoption, Mantle should distinguish "users can bridge assets" from "issuers/apps can keep a stablecoin usable for fees, swaps, settlement, reconciliation, and support operations." Tempo documents this stack explicitly through bridge, DEX, Fee AMM, and verification flows. [Source: Getting Funds](https://docs.tempo.xyz/guide/getting-funds.md); [Source: Use Your Stablecoin for Fees](https://docs.tempo.xyz/guide/issuance/use-for-fees.md); [Source: Stablecoin DEX spec](https://docs.tempo.xyz/protocol/exchange/spec.md)
* WHI-316 recommendation: Before recommending Mantle copy any Tempo element, verify whether Mantle's current strategic priority is DeFi liquidity/yield, payment settlement, or both; official Mantle evidence currently emphasizes Liquidity Chain positioning more than enterprise payment settlement workflows. [Source: Mantle Liquidity Chain blog](https://www.mantle.xyz/blog/ecosystem/building-the-liquidity-chain-one-block-at-a-time)
