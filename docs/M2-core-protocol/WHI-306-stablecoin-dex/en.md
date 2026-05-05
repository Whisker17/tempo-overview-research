# [Section] Enshrined Stablecoin DEX — Orderbook, Flip Orders & Routing

# Executive Summary

Tempo's Stablecoin DEX is not an application-layer AMM: it is a protocol-enshrined singleton orderbook designed specifically for USD TIP-20 stablecoin trading, with deterministic routing through each token's quote-token tree. The most important architectural point is the separation of concerns: user stablecoin swaps use the Stablecoin DEX CLOB, while transaction-fee conversion uses the separate Fee AMM. For Mantle, the relevant question is not simply "should we add a DEX," but whether protocol-level stablecoin routing is worth the governance, ecosystem, and upgrade burden versus relying on app-layer venues.

# Key Findings

* Tempo's Stablecoin DEX is a singleton protocol contract at `0xdec0000000000000000000000000000000000000`, exposing pair creation, order lifecycle, swaps, quotes, and internal balance management for TIP-20 stablecoin trading. \[Source: [https://docs.tempo.xyz/protocol/exchange/spec.md](https://docs.tempo.xyz/protocol/exchange/spec.md)\]
* The DEX is an onchain central limit order book, not a constant-product AMM: orders rest at discrete ticks, better prices fill first, and orders at the same tick fill FIFO. \[Source: [https://docs.tempo.xyz/protocol/exchange/spec.md](https://docs.tempo.xyz/protocol/exchange/spec.md)\]
* The tick system uses `PRICE_SCALE = 100_000`, `price = PRICE_SCALE + tick`, `MIN_TICK = -2000`, `MAX_TICK = 2000`, and `TICK_SPACING = 10`, producing an effective 1 bp order grid within +/-2% of peg. \[Source: [https://docs.tempo.xyz/protocol/exchange/spec.md](https://docs.tempo.xyz/protocol/exchange/spec.md)\]
* Source code confirms the Rust precompile uses bitmap-backed tick discovery for the orderbook and tracks best bid / best ask ticks, which is consistent with the docs' "efficient discovery of the next initialized tick" description. \[Source: [https://raw.githubusercontent.com/tempoxyz/tempo/main/crates/precompiles/src/stablecoin_dex/orderbook.rs](https://raw.githubusercontent.com/tempoxyz/tempo/main/crates/precompiles/src/stablecoin_dex/orderbook.rs)\]
* Flip Orders behave as normal resting orders until fully filled, then attempt to place a new order on the opposite side at `flipTick`; the post-fill flip uses only the maker's internal DEX balance and does not fall back to `transferFrom`. \[Source: [https://docs.tempo.xyz/protocol/exchange/spec.md](https://docs.tempo.xyz/protocol/exchange/spec.md)\]
* Source code confirms post-fill flip creation swaps side and tick/flipTick, calls `place_flip(... internal_balance_only=true)`, and treats business logic flip failures as non-blocking for the taker swap. \[Source: [https://raw.githubusercontent.com/tempoxyz/tempo/main/crates/precompiles/src/stablecoin_dex/mod.rs](https://raw.githubusercontent.com/tempoxyz/tempo/main/crates/precompiles/src/stablecoin_dex/mod.rs)\]
* TIP-1030 is a Draft, T5-gated change that allows `flipTick == tick`, superseding only the same-tick flip-order portion of TIP-1002; it explicitly calls out locked-book and MEV implications. \[Source: [https://tips.sh/1030](https://tips.sh/1030)\]
* TIP-1003 is a Draft proposal for `clientOrderId` idempotency and tracking; the currently read `dispatch.rs` entrypoints still show `place` / `placeFlip` calls without a clientOrderId argument, so deployed/current implementation status needs verification. \[Source: [https://tips.sh/1003](https://tips.sh/1003); [https://raw.githubusercontent.com/tempoxyz/tempo/main/crates/precompiles/src/stablecoin_dex/dispatch.rs](https://raw.githubusercontent.com/tempoxyz/tempo/main/crates/precompiles/src/stablecoin_dex/dispatch.rs)\]
* Each TIP-20 has a single quote token; non-circular quote-token relationships force a tree, and the DEX can route between USD TIP-20 tokens by following the unique path through that tree. \[Source: [https://docs.tempo.xyz/protocol/exchange/quote-tokens.md](https://docs.tempo.xyz/protocol/exchange/quote-tokens.md)\]
* Source code confirms multi-hop DEX swaps are implemented via `find_trade_path`, with quote-token relationship traversal and hop-by-hop execution; intermediate balances are transitory. \[Source: [https://raw.githubusercontent.com/tempoxyz/tempo/main/crates/precompiles/src/stablecoin_dex/mod.rs](https://raw.githubusercontent.com/tempoxyz/tempo/main/crates/precompiles/src/stablecoin_dex/mod.rs)\]
* Swap functions support exact-in and exact-out execution with `minAmountOut` / `maxAmountIn` slippage protection; swaps walk the book from best to worse ticks and credit makers internally. \[Source: [https://docs.tempo.xyz/protocol/exchange/executing-swaps.md](https://docs.tempo.xyz/protocol/exchange/executing-swaps.md)\]
* TIP-1027 exists as revisioned `TIP-1027-1` and `TIP-1027-2` Draft Swap-and-Send proposals, adding recipient-targeted swap settlement; bare `https://tips.sh/1027` is not the canonical route. \[Source: [https://tips.sh/](https://tips.sh/); [https://tips.sh/1027-1](https://tips.sh/1027-1); [https://tips.sh/1027-2](https://tips.sh/1027-2)\]
* TIP-1033 is Fee AMM routing, not Stablecoin DEX routing: `TIP-1033-2` is listed as Approved and adds a specific two-hop Fee AMM fallback `userToken -> userToken.quoteToken() -> validatorToken`. \[Source: [https://tips.sh/1033-2](https://tips.sh/1033-2)\]
* The Fee AMM is separate from the Stablecoin DEX: it supports transaction-fee conversion through the FeeManager at `0xfeec000000000000000000000000000000000000`, with fixed-rate fee swaps and rebalancing. \[Source: [https://docs.tempo.xyz/protocol/fees/spec-fee-amm.md](https://docs.tempo.xyz/protocol/fees/spec-fee-amm.md)\]
* Tempo's stablecoin-fees blog frames TIP-20 plus Fee AMM as fee infrastructure and separately references the Stablecoin DEX as a protocol-native exchange for stablecoin trading. \[Source: [https://tempo.xyz/blog/stablecoin-fees](https://tempo.xyz/blog/stablecoin-fees)\]
* Uniswap V3/V4 comparison should be framed as orderbook vs AMM design: Uniswap docs describe concentrated-liquidity AMM ranges/ticks, while Tempo uses tick vocabulary for discrete resting orders, FIFO queues, and quote-token-tree routing. \[Source: [https://docs.uniswap.org/concepts/protocol/concentrated-liquidity](https://docs.uniswap.org/concepts/protocol/concentrated-liquidity); [https://docs.tempo.xyz/protocol/exchange/spec.md](https://docs.tempo.xyz/protocol/exchange/spec.md)\]
* Uniswap V4's singleton and hooks are app/protocol-contract architecture choices around AMM pools; they are not equivalent to Tempo's protocol-enforced Stablecoin DEX orderbook or Fee AMM fee-conversion path. \[Source: [https://docs.uniswap.org/contracts/v4/overview](https://docs.uniswap.org/contracts/v4/overview); [https://docs.tempo.xyz/protocol/exchange/spec.md](https://docs.tempo.xyz/protocol/exchange/spec.md)\]

# Technical Deep Dive

## Stablecoin DEX Architecture

Tempo's Stablecoin DEX is an enshrined exchange for TIP-20 stablecoins. The docs define it as a singleton contract/precompile at `0xdec0000000000000000000000000000000000000`, with protocol-level functions for creating pairs, placing and canceling limit/flip orders, executing swaps, quoting swaps, and managing internal balances.

```mermaid
flowchart TD
  User["Trader / Wallet"] --> DEX["Stablecoin DEX singleton\n0xdec0000000000000000000000000000000000000"]
  TIP20["TIP-20 stablecoins"] --> QuoteMeta["quoteToken() metadata"]
  QuoteMeta --> Tree["Quote-token tree\nnon-circular single quote token"]
  Tree --> Route["Unique DEX swap path\nLCA / quote-token traversal"]
  DEX --> Books["Orderbooks per base/quote pair"]
  Books --> BidAsk["Bid / ask tick queues\nprice-time priority + FIFO"]
  Books --> Bitmaps["Tick bitmaps\nnext initialized tick discovery"]
  DEX --> Balances["Internal DEX balances\nper user, per token"]
  DEX --> Swaps["Exact-in / exact-out swaps\nslippage checks"]
  DEX --> Orders["Limit orders + Flip Orders"]
  FeeAMM["Fee AMM / FeeManager\n0xfeec...\ntransaction-fee conversion"] -. separate protocol component .- DEX
```

The DEX has three design constraints that matter for comparison work:

1. It is specialized to stablecoins, currently USD-denominated TIP-20s in the core DEX spec.
2. It enforces one designated quote token per TIP-20, which reduces pair fragmentation and creates a single route between any two connected USD stablecoins.
3. It uses orderbook mechanics instead of pool reserves for user swaps.

## Orderbook Mechanics

The orderbook uses price-time priority. Better-priced orders fill first, and within the same tick earlier orders fill first. Bids buy the base token using the quote token; asks sell the base token for the quote token.

Ticks encode prices around peg:

| Parameter | Value | Meaning |
| -- | -- | -- |
| `PRICE_SCALE` | `100_000` | Tick 0 maps to price 1.00000 |
| `price` | `PRICE_SCALE + tick` | Scaled quote/base price |
| `MIN_TICK` | `-2000` | Lower bound, about -2% |
| `MAX_TICK` | `2000` | Upper bound, about +2% |
| `TICK_SPACING` | `10` | Orders on 1 bp grid |

This differs from Uniswap V3's tick/range design. Uniswap V3 ticks define price intervals where LP liquidity is active in an AMM curve; Tempo DEX ticks are discrete limit-order prices in an orderbook. The shared word "tick" should not be read as shared mechanics.

## Flip Order Mechanism

A Flip Order is a maker order that automatically attempts to re-post on the opposite side after the original order is completely filled. This is the main native market-making primitive in the Stablecoin DEX.

```mermaid
sequenceDiagram
  participant M as Maker
  participant D as Stablecoin DEX
  participant T as Taker
  M->>D: placeFlip(amount, side, tick, flipTick)
  D->>D: escrow bid quote or ask base
  T->>D: swap consumes resting order
  D->>M: credit proceeds to internal DEX balance
  alt fully filled and internal balance/policy checks pass
    D->>D: place opposite-side flip order
    D->>D: new tick = old flipTick; new flipTick = old tick
  else insufficient internal balance or business logic error
    D->>D: no new flip order
    D-->>T: swap still succeeds unless system error propagates
  end
```

Why this matters: Flip Orders approximate some maker automation normally done by offchain market-making systems or AMM positions, but they preserve explicit price points and FIFO priority. The maker can keep liquidity cycling between buy and sell prices without submitting a new transaction on every fill. That is attractive for stable pairs where market makers want narrow spreads and repeated inventory rebalancing.

Important caveat: post-fill flips are not guaranteed. The DEX only uses the maker's internal balance for the new order. If the internal balance is insufficient, or if a token policy blocks the flip path, the flip can fail without blocking the taker's swap. This is a good taker UX choice, but market makers must monitor whether their intended flip ladder is still alive.

## Same-Tick Flip Orders And Crossed Books

Current docs say crossed books are permitted, mainly to support flip-order scenarios. TIP-1002 originally proposed both preventing crossed order placement and allowing same-tick flips. TIP-1030 supersedes TIP-1002 by extracting only the same-tick flip change.

TIP-1030's practical implications are important for reviewers:

* `flipTick == tick` can create a book where `best_bid_tick == best_ask_tick`.
* The TIP explicitly warns that tighter or same-tick flips may increase backrunning MEV risk.
* Source code shows same-tick flips gated on `is_t5()` in the current `place_flip` path.

\[NEEDS VERIFICATION\] Current deployed hardfork / network status for T5 and TIP-1030 behavior. The issue scope verified the docs, TIP, and source behavior, not live network activation.

## Client Order IDs

TIP-1003 proposes optional `clientOrderId uint128` fields for order placement. The goal is idempotency and predictable tracking: a nonzero client order ID must be unique among a user's active orders, can be reused once the order is filled or canceled, and is inherited by a flipped order.

This is important for wallets and market makers because system-generated `orderId` is not known until transaction execution. Client-provided IDs make cancel, retry, and offchain reconciliation workflows more exchange-like.

\[NEEDS VERIFICATION\] Current implementation/deployment status. TIP-1003 is Draft, and the current `dispatch.rs` read during this issue still shows `place` and `placeFlip` dispatching without a `clientOrderId` argument.

## Swap And Routing Scope

Tempo's Stablecoin DEX supports two user swap modes:

* `swapExactAmountIn(tokenIn, tokenOut, amountIn, minAmountOut)`
* `swapExactAmountOut(tokenIn, tokenOut, amountOut, maxAmountIn)`

The DEX first uses the caller's internal DEX balance, then pulls any shortfall from the wallet. For output, standard swaps transfer the final output token to the caller's wallet. Order fills credit makers internally.

Routing is based on quote-token relationships. If `tokenIn` and `tokenOut` are not directly paired, the DEX finds the unique path through the quote-token tree and executes each hop. Source code confirms route discovery through `find_trade_path`, with hop-by-hop execution and transitory intermediate balances.

This is not a general liquidity router. There is no search across many pools or user-selected path optimization in the docs/source reviewed. The design deliberately reduces fragmentation by forcing every stablecoin to have one quote token.

## Swap-and-Send: TIP-1027

The current `tips.sh` index lists two revisioned Draft entries, `TIP-1027-1` and `TIP-1027-2`, both titled StablecoinDEX Swap-and-Send. These proposals add recipient-targeted swap functions such as exact-in/exact-out variants that can send output to another recipient or credit the DEX internal balance path.

This should be treated as a proposed settlement extension, not a different routing algorithm. The core routing, pricing, and fill-order logic are intended to stay the same; the semantic difference is final output settlement target, memo behavior, and policy checks.

\[NEEDS VERIFICATION\] Which revision is canonical for current reporting and whether either revision is deployed or only proposed. The `tips.sh` index currently labels the 1027 entries as Draft.

## Fee AMM Routing Is Separate

Tempo's Fee AMM is protocol-native, but it serves transaction-fee conversion rather than user trading. The FeeManager at `0xfeec000000000000000000000000000000000000` collects user fees, converts userToken to validatorToken when needed, refunds unused fee, and accumulates validator fees.

Key Fee AMM mechanics from the spec:

| Mechanism | Stablecoin DEX | Fee AMM |
| -- | -- | -- |
| Purpose | User stablecoin swaps and liquidity provision | Transaction-fee token conversion |
| Venue | `0xdec...` singleton DEX | `0xfeec...` FeeManager/Fee AMM |
| Pricing | Orderbook ticks and resting maker orders | Fixed rates |
| Normal swap direction | User-chosen stablecoin swap path | User fee token -> validator fee token |
| Routing | Quote-token-tree path between stablecoins | Direct pool; TIP-1033 adds a specific two-hop fallback |
| LP model | Limit orders / Flip Orders | Fee AMM pool liquidity |

TIP-1033 must not be cited as Stablecoin DEX routing. It is Fee AMM two-hop routing. `TIP-1033-2` is listed as Approved and adds `userToken -> userToken.quoteToken() -> validatorToken` only when the direct Fee AMM pool lacks sufficient liquidity; it does not introduce general graph routing.

## Design Philosophy Comparison With Uniswap V3/V4

| Dimension | Tempo Stablecoin DEX | Uniswap V3 | Uniswap V4 |
| -- | -- | -- | -- |
| Primary model | Protocol singleton orderbook for stablecoin pairs | AMM with concentrated liquidity ranges | AMM architecture with singleton PoolManager and hooks |
| Price representation | Discrete ticks as limit-order prices | Ticks define active liquidity ranges | AMM pool state plus extensible hooks |
| Maker model | Limit orders and Flip Orders | LP positions across price ranges | LP/pool behavior can be customized via hooks |
| Routing philosophy | One quote-token-tree path by protocol design | Routing across pools/paths via app/router layer | App/router layer plus v4 singleton/hook architecture |
| Stablecoin specialization | Explicitly stablecoin-focused | General token-pair AMM | General token-pair AMM framework |
| Main trade-off | Strong protocol coordination, lower fragmentation, more protocol complexity | Permissionless app-layer liquidity, broader asset support, fragmentation possible | More extensibility, but hook complexity and app-layer integration burden |

The comparison point for WHI-315 should be precise: Tempo borrows some market structure vocabulary (ticks), but not the AMM mechanism. Tempo's DEX gives makers exact resting prices and FIFO priority; Uniswap-style AMMs give LPs pool exposure across price ranges and route trades through curves/pools. V4's singleton is closer in deployment architecture vocabulary, but still not equivalent to a protocol-enshrined stablecoin orderbook.

## Implications For Mantle's DEX Ecosystem

\[NEEDS VERIFICATION\] Mantle's current stablecoin routing, app-layer DEX, market-maker, and partner landscape were not verified in WHI-306. This section therefore frames implications as decision criteria rather than factual claims about Mantle today.

A Tempo-style enshrined stablecoin DEX could be strategically relevant to Mantle if Mantle wants a chain-level stablecoin exchange primitive with predictable routing, native stablecoin UX, and a protocol-owned standard for stable pairs. It could reduce fragmentation around canonical stablecoin routes, especially if paired with an issuance or bridge strategy.

The cost is high. Enshrining the DEX moves exchange design into protocol governance and node/precompile implementation. That creates upgrade risk, policy risk, and ecosystem trade-offs: third-party DEXes and aggregators may see the native venue as competition, while market makers need confidence that rules, fee logic, and compliance paths are stable.

# Mantle Relevance Notes

* Mantle should consider an enshrined stablecoin DEX only if the strategic goal is protocol-level stablecoin interoperability, not merely "more DEX liquidity." \[NEEDS VERIFICATION\] Validate Mantle's current stablecoin UX and liquidity fragmentation before recommending this direction.
* The strongest product argument is stablecoin payments: a quote-token-tree DEX can provide deterministic one-path conversion between supported stablecoins, which is easier for wallets/payments flows to reason about than arbitrary routing.
* The strongest ecosystem objection is crowding out app-layer DEXes. \[NEEDS VERIFICATION\] WHI-315 should compare whether Mantle's third-party DEX ecosystem is a core strategic asset that would be harmed by a native orderbook.
* The governance burden is nontrivial: tick bounds, quote-token eligibility, TIP-20-equivalent policy checks, hardfork gating, same-tick flip behavior, and client order IDs all become protocol concerns.
* Fee AMM and Stablecoin DEX should remain separate in the comparison matrix. Tempo uses Fee AMM for gas/validator fee conversion and Stablecoin DEX for user swaps. Merging those concepts would distort the architectural comparison.
* WHI-315 should include rows for: enshrined CLOB vs app-layer AMM, quote-token tree routing, Flip Orders, internal exchange balances, same-tick flip/MEV risk, Fee AMM separation, and protocol upgrade surface.
* WHI-316 should pay attention to partner and UX consequences: wallets, issuers, market makers, third-party DEXes, and aggregators would all need clear incentives and integration paths if Mantle explored a similar primitive.

# Source Registry

| # | URL | Description | Key Data Extracted |
| -- | -- | -- | -- |
| 1 | [https://docs.tempo.xyz/llms.txt](https://docs.tempo.xyz/llms.txt) | Official Tempo docs index | Confirmed relevant DEX, Fee AMM, TIP-20, and protocol docs pages |
| 2 | [https://docs.tempo.xyz/protocol/exchange/spec.md](https://docs.tempo.xyz/protocol/exchange/spec.md) | Stablecoin DEX technical spec | Singleton address, orderbook scope, internal balances, ticks, quote-token tree, swaps, crossed books |
| 3 | [https://docs.tempo.xyz/protocol/exchange/providing-liquidity.md](https://docs.tempo.xyz/protocol/exchange/providing-liquidity.md) | Liquidity-provider guide | Limit orders, Flip Orders, exact-price maker behavior, tick examples, lifecycle |
| 4 | [https://docs.tempo.xyz/protocol/exchange/executing-swaps.md](https://docs.tempo.xyz/protocol/exchange/executing-swaps.md) | Swap execution guide | Exact-in/out APIs, slippage protection, book walking, balance behavior, gas drivers |
| 5 | [https://docs.tempo.xyz/protocol/exchange/quote-tokens.md](https://docs.tempo.xyz/protocol/exchange/quote-tokens.md) | Quote-token docs | Single quote token per TIP-20, pathUSD role, tree structure, single path between USD stablecoins |
| 6 | [https://docs.tempo.xyz/protocol/exchange/exchange-balance.md](https://docs.tempo.xyz/protocol/exchange/exchange-balance.md) | DEX balance docs | Internal balance priority, withdraw behavior, maker proceeds, order escrow/refunds |
| 7 | [https://docs.tempo.xyz/protocol/fees/spec-fee-amm.md](https://docs.tempo.xyz/protocol/fees/spec-fee-amm.md) | Fee AMM spec | FeeManager address, pool structure, fixed rates, fee swap/rebalance behavior |
| 8 | [https://docs.tempo.xyz/protocol/fees/fee-amm.md](https://docs.tempo.xyz/protocol/fees/fee-amm.md) | Fee AMM overview | Fee AMM purpose and user/validator fee-token conversion role |
| 9 | [https://docs.tempo.xyz/protocol/fees/spec-fee.md](https://docs.tempo.xyz/protocol/fees/spec-fee.md) | Fee specification | Context for stablecoin fee payment and protocol fee collection |
| 10 | [https://tempo.xyz/blog/stablecoin-fees](https://tempo.xyz/blog/stablecoin-fees) | Tempo blog | Official product framing: TIP-20 + Fee AMM for stablecoin fees; Stablecoin DEX as separate protocol-native exchange |
| 11 | [https://tips.sh/](https://tips.sh/) | TIP index | Current listed TIPs and statuses: TIP-1003 Draft, TIP-1030 Draft, TIP-1027 revisions Draft, TIP-1033-2 Approved |
| 12 | [https://tips.sh/1002](https://tips.sh/1002) | TIP-1002 | Crossed-order prevention plus same-tick flip proposal; superseded in part by TIP-1030 |
| 13 | [https://tips.sh/1003](https://tips.sh/1003) | TIP-1003 | Client order IDs proposal, idempotency, reuse, flip inheritance, new event/errors |
| 14 | [https://tips.sh/1030](https://tips.sh/1030) | TIP-1030 | Same-tick flip orders, T5, Draft, locked-book and MEV implications |
| 15 | [https://tips.sh/1027-1](https://tips.sh/1027-1) | TIP-1027 revision | Swap-and-Send proposal with recipient/memo settlement semantics |
| 16 | [https://tips.sh/1027-2](https://tips.sh/1027-2) | TIP-1027 revision | Earlier Swap-and-Send revision; compare before treating as canonical |
| 17 | [https://tips.sh/1033-2](https://tips.sh/1033-2) | TIP-1033-2 | Approved Two-Hop FeeAMM Routing; not DEX routing |
| 18 | [https://raw.githubusercontent.com/tempoxyz/tempo/main/crates/precompiles/src/stablecoin_dex/mod.rs](https://raw.githubusercontent.com/tempoxyz/tempo/main/crates/precompiles/src/stablecoin_dex/mod.rs) | Tempo source | Precompile implementation, swap route execution, flip handling, T5 same-tick behavior |
| 19 | [https://raw.githubusercontent.com/tempoxyz/tempo/main/crates/precompiles/src/stablecoin_dex/order.rs](https://raw.githubusercontent.com/tempoxyz/tempo/main/crates/precompiles/src/stablecoin_dex/order.rs) | Tempo source | Order/flip order data model and validation behavior |
| 20 | [https://raw.githubusercontent.com/tempoxyz/tempo/main/crates/precompiles/src/stablecoin_dex/orderbook.rs](https://raw.githubusercontent.com/tempoxyz/tempo/main/crates/precompiles/src/stablecoin_dex/orderbook.rs) | Tempo source | Tick constants, bitmap tick discovery, price conversion, best tick tracking |
| 21 | [https://raw.githubusercontent.com/tempoxyz/tempo/main/crates/precompiles/src/stablecoin_dex/dispatch.rs](https://raw.githubusercontent.com/tempoxyz/tempo/main/crates/precompiles/src/stablecoin_dex/dispatch.rs) | Tempo source | Current dispatch surface read for place/placeFlip; no visible clientOrderId in dispatch path |
| 22 | [https://docs.uniswap.org/concepts/protocol/concentrated-liquidity](https://docs.uniswap.org/concepts/protocol/concentrated-liquidity) | Uniswap docs | V3/V4 concentrated-liquidity AMM framing for comparison |
| 23 | [https://docs.uniswap.org/contracts/v4/overview](https://docs.uniswap.org/contracts/v4/overview) | Uniswap docs | V4 singleton/hook architecture framing for comparison |

# Confidence Assessment

| Claim | Assessment | Notes |
| -- | -- | -- |
| Stablecoin DEX singleton, address, and function scope | ✅ Verified | Directly in official DEX spec |
| Orderbook price-time priority, FIFO within tick, tick constants | ✅ Verified | DEX spec plus orderbook source |
| Internal DEX balances and maker proceeds | ✅ Verified | DEX spec and DEX balance docs |
| Flip Order lifecycle and internal-balance-only reposting | ✅ Verified | DEX spec and `mod.rs` source |
| Same-tick flip semantics in TIP-1030 | ✅ Verified | TIP-1030 and source show T5 gating |
| Whether same-tick flips are live on a deployed network | ❓ Uncertain | Needs hardfork/network activation verification |
| Client order IDs as a proposed DEX feature | ✅ Verified | TIP-1003 Draft text |
| Client order IDs implemented/deployed today | ❓ Uncertain | Current dispatch source read did not show new argument path; needs deployment/source review |
| DEX multi-hop routing via quote-token tree | ✅ Verified | DEX spec, quote-token docs, and source route implementation |
| Swap-and-Send exists in TIP index | ✅ Verified | `tips.sh` lists `TIP-1027-1` and `TIP-1027-2`; both Draft in index |
| Which TIP-1027 revision is canonical/current | ❓ Uncertain | Needs coordinator or Tempo confirmation |
| TIP-1033 is Fee AMM routing, not DEX routing | ✅ Verified | TIP title/body and Fee AMM scope confirm this |
| Uniswap comparison as AMM vs orderbook design | ⚠️ Inferred | Based on official Uniswap docs and Tempo DEX docs; adequate for matrix-level comparison |
| Mantle relevance notes | ⚠️ Inferred | No Mantle current-state facts verified in WHI-306 |
| Mantle current DEX/stablecoin ecosystem implications | ❓ Uncertain | Must be verified by WHI-315/316 or dedicated Mantle ecosystem research |

# Open Questions

* \[NEEDS VERIFICATION\] What is the current deployed network/hardfork status for T5 and TIP-1030 same-tick flip orders?
* \[NEEDS VERIFICATION\] Is TIP-1003 `clientOrderId` implemented or deployed anywhere, or is it still purely a Draft proposal?
* \[NEEDS VERIFICATION\] Which TIP-1027 revision (`1027-1` vs `1027-2`) should be treated as canonical for final reporting, and is Swap-and-Send deployed or only proposed?
* \[NEEDS VERIFICATION\] Is `TIP-1033-2` deployed in the relevant Tempo environment, or only approved as a TIP? It should remain classified as Fee AMM routing, not DEX routing.
* \[NEEDS VERIFICATION\] What is Mantle's current stablecoin routing/liquidity state, and would an enshrined DEX complement or compete with existing app-layer DEX partners?
* \[NEEDS VERIFICATION\] For WHI-315, should Uniswap comparison cover only V3/V4 design primitives, or also real deployments and router/aggregator behavior?
* \[NEEDS VERIFICATION\] For WHI-316, what partner/UX dimension should be prioritized: issuer onboarding, wallet routing, market-maker workflow, or third-party DEX ecosystem impact?
