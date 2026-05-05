## Executive Summary

Tempo's fee system is built around a direct product claim: users should not need a volatile native gas token to transact. Fees are denominated in USD and paid in USD-denominated TIP-20 stablecoins. The protocol resolves a fee token before execution, collects a max fee from the fee payer, refunds unused amount after execution, and converts the spent fee into the validator's preferred stablecoin through the protocol-native Fee AMM when the user token and validator token differ. Sources: [Fee Specification](https://docs.tempo.xyz/protocol/fees/spec-fee.md), [Fee AMM Specification](https://docs.tempo.xyz/protocol/fees/spec-fee-amm.md), [Stablecoin Fees on Tempo](https://tempo.xyz/blog/stablecoin-fees/).

The highest-order design difference versus a conventional EVM L2 is that gas abstraction is not bolted on through paymasters alone. It is a protocol-level flow involving transaction fields, account preferences, contract-aware defaults, a FeeManager precompile, validator preferences, and a dedicated AMM for stablecoin fee conversion. That gives Tempo a coherent stablecoin-native UX, but also introduces a new operational dependency: every user-token to validator-token pair needs sufficient Fee AMM liquidity, or transactions can be invalid before execution. Sources: [Fee Specification](https://docs.tempo.xyz/protocol/fees/spec-fee.md), [Managing Fee Liquidity](https://docs.tempo.xyz/guide/stablecoin-dex/managing-fee-liquidity.md).

The main caution is deployment/status ambiguity around newer TIP behavior. TIP-1007 specifies `getFeeToken()` fee-token introspection, but deployed availability is still \[NEEDS VERIFICATION\]. TIP-1033 specifies two-hop FeeAMM routing through `userToken -> userToken.quoteToken() -> validatorToken` when the direct Fee AMM pool lacks liquidity, but the current public docs page is 404 and GitHub PR #3743 was still open and unmerged when checked on 2026-05-04. Sources: [TIP-1007](https://docs.tempo.xyz/protocol/tips/tip-1007.md), [tips.sh TIP-1007](https://tips.sh/1007), [TIP-1033](https://tips.sh/1033-1), [TIP-1033 source branch](https://raw.githubusercontent.com/tempoxyz/tempo/tip/1033/tips/tip-1033.md), [PR #3743](https://github.com/tempoxyz/tempo/pull/3743).

## Key Findings

 1. **Tempo has no native gas token in the fee model; fees are USD-denominated and paid in TIP-20 stablecoins.** The fee spec says transaction fee fields and the block base fee are in attodollars per gas, while TIP-20 tokens use 6 decimals, so transaction fee units convert from attodollars to microdollars with `ceil(base_fee * gas_used / 10^12)`. Sources: [Fee Specification](https://docs.tempo.xyz/protocol/fees/spec-fee.md), [EVM Differences](https://docs.tempo.xyz/quickstart/evm-compatibility.md), [Stablecoin Fees on Tempo](https://tempo.xyz/blog/stablecoin-fees/).
 2. **Fee token selection is a five-layer precedence chain, not a single wallet option.** The protocol checks transaction-level `fee_token`, account-level `setUserToken`, TIP-20 contract defaults for specific calls, Stablecoin DEX `tokenIn` for supported swaps, then pathUSD fallback. At the first matching layer, invalid token, insufficient balance, or insufficient Fee AMM liquidity invalidates the transaction rather than falling through. Source: [Fee Specification](https://docs.tempo.xyz/protocol/fees/spec-fee.md).
 3. **Fee sponsorship is native to Tempo Transactions.** If a `fee_payer_signature` is present, the fee payer, not the sender, selects the fee token and pays gas. Sender and fee payer signatures must both validate, and the fee payer must have sufficient balance. The sponsor guide also notes that sponsored transactions omit `fee_token` from the sender signing payload so the fee payer can choose it. Sources: [Fee Specification](https://docs.tempo.xyz/protocol/fees/spec-fee.md), [Sponsor User Fees](https://docs.tempo.xyz/guide/payments/sponsor-user-fees.md).
 4. **Validators can choose the token in which they receive fees, so the Fee AMM decouples payer token from validator payout token.** Validators set preferences via `setValidatorToken`; if they do not set one, the fallback is pathUSD. On Moderato testnet, validators currently expect alphaUSD. Source: [Fee Specification](https://docs.tempo.xyz/protocol/fees/spec-fee.md).
 5. **The Fee AMM uses fixed-rate directional pools rather than a general price-discovery AMM.** Fee swaps execute userToken to validatorToken at `0.9970` validatorToken per userToken. Rebalancing swaps run the reverse direction at `0.9985` userToken per validatorToken and can be called by anyone. Sources: [Fee AMM Specification](https://docs.tempo.xyz/protocol/fees/spec-fee-amm.md), [Fee AMM source](https://github.com/tempoxyz/tempo/blob/main/crates/precompiles/src/tip_fee_manager/amm.rs).
 6. **Liquidity shortage is a transaction validity risk.** Before execution, the protocol checks user balance and reserves or verifies enough validator-token liquidity for the max fee swap. If liquidity is insufficient, the transaction is invalid. Sources: [Fee Specification](https://docs.tempo.xyz/protocol/fees/spec-fee.md), [Fee AMM Specification](https://docs.tempo.xyz/protocol/fees/spec-fee-amm.md), [Managing Fee Liquidity](https://docs.tempo.xyz/guide/stablecoin-dex/managing-fee-liquidity.md).
 7. **The FeeManager precompile is the control plane for user preferences, validator preferences, AMM functions, and fee distribution.** The docs list Fee Manager at `0xfeec000000000000000000000000000000000000`; source confirms a `TipFeeManager` precompile at `TIP_FEE_MANAGER_ADDRESS` with user token, validator token, collected fees, pools, total supply, and liquidity balances. Sources: [Predeployed Contracts](https://docs.tempo.xyz/quickstart/predeployed-contracts.md), [Fee AMM Specification](https://docs.tempo.xyz/protocol/fees/spec-fee-amm.md), [tempoxyz/tempo FeeManager source](https://github.com/tempoxyz/tempo/blob/main/crates/precompiles/src/tip_fee_manager/mod.rs).
 8. **Fee-token introspection is specified but not verified as shipped.** TIP-1007 adds `getFeeToken()` and defines transient-storage behavior, but the current main branch ABI checked during this research does not expose that selector. Deployed availability is \[NEEDS VERIFICATION\]. Sources: [TIP-1007](https://docs.tempo.xyz/protocol/tips/tip-1007.md), [tips.sh TIP-1007](https://tips.sh/1007), [tempoxyz/tempo FeeManager ABI](https://github.com/tempoxyz/tempo/blob/main/crates/contracts/src/precompiles/tip_fee_manager.rs).
 9. **TIP-1033 is FeeManager / Fee AMM routing, not Stablecoin DEX routing.** It preserves the direct pool as the preferred path and only falls back to `userToken -> userToken.quoteToken() -> validatorToken` when the direct Fee AMM pool lacks liquidity; it explicitly avoids a general graph search or router. Deployment/current-docs status is \[NEEDS VERIFICATION\] because the docs page was 404 and PR #3743 was open/unmerged when checked on 2026-05-04. Sources: [TIP-1033](https://tips.sh/1033-1), [TIP-1033 source branch](https://raw.githubusercontent.com/tempoxyz/tempo/tip/1033/tips/tip-1033.md), [PR #3743](https://github.com/tempoxyz/tempo/pull/3743), [docs TIP-1033 404](https://docs.tempo.xyz/protocol/tips/tip-1033.md).
10. **For Mantle comparison, the verified baseline difference is native gas asset.** Mantle's official tokenomics page says `$MNT` is used for gas fees on Mantle Network. Whether Mantle has any current first-party or ecosystem gas abstraction that should be compared to Tempo's protocol-native multi-stablecoin fee flow is \[NEEDS VERIFICATION\] outside WHI-304. Source: [Mantle Tokenomics](https://docs.mantle.xyz/governance/parameters/tokenomics).

## Technical Deep Dive

### Fee Unit Model

Tempo's fee accounting is explicitly USD-native. Transaction fields such as `max_base_fee_per_gas` and `max_fee_per_gas`, plus the block `base_fee_per_gas`, are in attodollars per gas. TIP-20 tokens have 6 decimals, so final token units are microdollars. This lets the protocol express low fees precisely while collecting in stablecoins. The fixed base fee is set so a standard TIP-20 transfer costs less than $0.001, and TIP-1010 currently lists base fee at `2 x 10^10` attodollars per gas, a 500M total block gas limit, and 30M general gas limit. Source: [Fee Specification](https://docs.tempo.xyz/protocol/fees/spec-fee.md).

### Fee Token Resolution Flow

The fee token is resolved before user code executes. The key property is short-circuiting: once a preference layer is selected, the protocol validates that token and does not continue to later fallbacks if validation fails.

```mermaid
flowchart TD
    A[Transaction submitted] --> B{Transaction fee_token set?}
    B -- yes --> V[Validate USD TIP-20, balance, Fee AMM liquidity]
    B -- no --> C{fee_payer account preference set?}
    C -- yes --> V
    C -- no --> D{Top-level TIP-20 transfer / transferWithMemo / startReward?}
    D -- yes --> V
    D -- no --> E{Stablecoin DEX swap with USD TIP-20 tokenIn?}
    E -- yes --> V
    E -- no --> F[pathUSD fallback]
    F --> V
    V -- valid --> G[Deduct max fee pre-tx]
    V -- invalid --> X[Transaction invalid before execution]
```

Resolution layers:

1. Transaction level: Tempo Transactions can specify `fee_token`, overriding account and contract defaults. Sponsored transactions let the fee payer choose.
2. Account level: fee payer can set a persistent default with `setUserToken` on FeeManager.
3. TIP-20 contract level: selected TIP-20 methods default to the token contract being called.
4. Stablecoin DEX level: selected swaps default to `tokenIn`.
5. Fallback: pathUSD.

Sources: [Fee Specification](https://docs.tempo.xyz/protocol/fees/spec-fee.md), [Pay Fees in Any Stablecoin](https://docs.tempo.xyz/guide/payments/pay-fees-in-any-stablecoin.md).

### Fee Lifecycle

Before execution:

* Determine `fee_payer`.
* Determine `fee_token`.
* Compute max fee from gas limit and gas price.
* Deduct max fee from the fee payer's `fee_token` balance.
* If conversion is needed, verify enough Fee AMM liquidity for the validator's preferred token.

After execution:

* Compute refund from unused gas.
* Refund unused `fee_token` to the fee payer.
* Emit the actual fee payment as a TIP-20 `Transfer` event from user to FeeManager.
* If the validator token differs from the user token, execute a Fee AMM swap immediately.
* Accumulate validator fees in FeeManager until `distributeFees()` is called.

Source: [Fee Specification](https://docs.tempo.xyz/protocol/fees/spec-fee.md).

### Sponsored Transactions

Tempo supports a `fee_payer` different from `tx.origin`. In the spec, if no `fee_payer_signature` exists, the fee payer is the sender. If `fee_payer_signature` is present, it derives the fee payer according to the Tempo Transaction spec. The sender signs with a blank fee token field, then the fee payer selects the fee token and signs. This keeps the sponsorship flow protocol-native and avoids needing application-level reimbursement after execution. Sources: [Fee Specification](https://docs.tempo.xyz/protocol/fees/spec-fee.md), [Sponsor User Fees](https://docs.tempo.xyz/guide/payments/sponsor-user-fees.md).

### Fee AMM Diagram

```mermaid
flowchart LR
    U[User / fee payer] -- pays actual fee in userToken --> FM[FeeManager precompile]
    FM -- if userToken == validatorToken --> CF[Collected fees ledger]
    FM -- if userToken != validatorToken --> AMM[Directional Fee AMM pool userToken to validatorToken]
    AMM -- fixed fee swap rate 0.9970 --> CF
    CF -- distributeFees validator token --> V[Validator]
    LP[Liquidity provider / rebalancer] -- adds validator-token liquidity or rebalances at 0.9985 --> AMM
```

The AMM is not the same as Tempo's general Stablecoin DEX. It is a dedicated FeeManager-integrated AMM for protocol fee conversion. Pools are directional. For tokens A and B, pool A to B and pool B to A are separate. Fee swaps are protocol-only and occur during post-transaction fee collection. Rebalancing swaps can be called by anyone to refill validator-token reserves. Sources: [Fee AMM Specification](https://docs.tempo.xyz/protocol/fees/spec-fee-amm.md), [Fee AMM source](https://github.com/tempoxyz/tempo/blob/main/crates/precompiles/src/tip_fee_manager/amm.rs).

### TIP-1033: Two-Hop FeeAMM Routing

TIP-1033 is a FeeManager / Fee AMM routing proposal, not a Stablecoin DEX routing rule. It changes the fee-collection path used when the fee payer's `userToken` differs from the validator's `validatorToken`. The direct Fee AMM pool remains preferred: `userToken -> validatorToken` is checked first and used if it has enough validator-token liquidity. Sources: [TIP-1033](https://tips.sh/1033-1), [TIP-1033 source branch](https://raw.githubusercontent.com/tempoxyz/tempo/tip/1033/tips/tip-1033.md).

### Liquidity and Failure Mode

The protocol checks Fee AMM liquidity against the max fee before execution. This is conservative: the actual fee may be lower after gas refund, but the max fee path must be liquid enough up front. The user-facing implication is important: a wallet can have enough stablecoin balance and still fail if the selected stablecoin pair lacks validator-token reserves. The liquidity guide explicitly tells LPs and operators to monitor pool reserves, add liquidity when reserves are low, and rebalance pools to restore validator-token reserves. Sources: [Fee Specification](https://docs.tempo.xyz/protocol/fees/spec-fee.md), [Managing Fee Liquidity](https://docs.tempo.xyz/guide/stablecoin-dex/managing-fee-liquidity.md).

### FeeManager Precompile and ABI Surface

The FeeManager precompile is documented at `0xfeec000000000000000000000000000000000000`. It exposes preference, AMM, and distribution surfaces. Source confirms `TipFeeManager` stores validator token preferences, user token preferences, collected fees, pools, total supply, liquidity balances, and a transient reservation mapping used to protect pending fee swaps in newer hardfork logic.

Current source ABI checked in this research exposes:

* `userTokens(address)`
* `validatorTokens(address)`
* `setUserToken(address)`
* `setValidatorToken(address)`
* `distributeFees(address,address)`
* `collectedFees(address,address)`
* AMM functions such as `getPoolId`, `getPool`, `mint`, `burn`, `rebalanceSwap`, `totalSupply`, and `liquidityBalances`

Source: [Predeployed Contracts](https://docs.tempo.xyz/quickstart/predeployed-contracts.md), [FeeManager source](https://github.com/tempoxyz/tempo/blob/main/crates/precompiles/src/tip_fee_manager/mod.rs), [FeeManager ABI source](https://github.com/tempoxyz/tempo/blob/main/crates/contracts/src/precompiles/tip_fee_manager.rs).

### Fee Token Introspection Notes

TIP-1007 proposes `getFeeToken()` on FeeManager. The returned token should be the same token resolved during transaction validation. The TIP specifies transient storage, automatic clearing at transaction end, stable value across internal calls, `address(0)` in `eth_call` simulations where the transaction handler does not run, and a 100 gas warm `TLOAD` read before CALL overhead.

Implementation status is \[NEEDS VERIFICATION\]. The TIP is In Review, and `getFeeToken()` was not present in the current `IFeeManager` ABI source checked from `tempoxyz/tempo` main. Source: [TIP-1007](https://docs.tempo.xyz/protocol/tips/tip-1007.md), [tips.sh TIP-1007](https://tips.sh/1007), [FeeManager ABI source](https://github.com/tempoxyz/tempo/blob/main/crates/contracts/src/precompiles/tip_fee_manager.rs).

### Mantle Comparison

Verified Mantle baseline for this WHI-304 scope: Mantle docs state `$MNT` is used for gas fees on Mantle Network. Tempo's design instead eliminates a native gas token from the user fee path and denominates fee fields in USD. The direct comparison point for WHI-315 is therefore not "does the chain have low fees?" but "where does fee-currency choice live?"

Comparison dimensions for WHI-315:

* **Fee asset:** Tempo supports USD TIP-20 fee tokens; Mantle uses MNT for gas fees per official tokenomics. Any Mantle stablecoin-fee path is \[NEEDS VERIFICATION\].
* **Decision locus:** Tempo has protocol, account, contract, DEX, fallback, sponsor, and validator preference layers. Mantle equivalent layers are \[NEEDS VERIFICATION\].
* **Conversion mechanism:** Tempo has a protocol-native Fee AMM with fixed rates and liquidity constraints. Mantle equivalent, if any, is \[NEEDS VERIFICATION\].
* **App UX:** Tempo lets payment flows avoid acquiring a separate gas asset; Mantle UX around gas abstraction, paymasters, or sponsored stablecoin payments is \[NEEDS VERIFICATION\].

Sources: [Fee Specification](https://docs.tempo.xyz/protocol/fees/spec-fee.md), [Fee AMM Specification](https://docs.tempo.xyz/protocol/fees/spec-fee-amm.md), [Mantle Tokenomics](https://docs.mantle.xyz/governance/parameters/tokenomics).

## Mantle Relevance Notes

### Protocol

* Verified Mantle baseline: Mantle docs state `$MNT` is used for gas fees on Mantle Network. Any claim that Mantle supports protocol-native stablecoin gas, validator preferred stablecoin payout, or an enshrined fee AMM is \[NEEDS VERIFICATION\]. Source: [Mantle Tokenomics](https://docs.mantle.xyz/governance/parameters/tokenomics).
* Tempo's protocol-level comparison object is the FeeManager plus Fee AMM: fee token selection, max-fee collection/refund, validator-token preference, and fee conversion are part of transaction validity rather than only wallet UX. For Mantle, whether an equivalent protocol path could allow USDC/USDT fees alongside MNT is \[NEEDS VERIFICATION\] and likely belongs in WHI-315/316. Sources: [Fee Specification](https://docs.tempo.xyz/protocol/fees/spec-fee.md), [Fee AMM Specification](https://docs.tempo.xyz/protocol/fees/spec-fee-amm.md).

### Middleware

* Tempo's sponsored transaction flow is protocol-native, but app and wallet middleware still need to choose fee tokens, surface liquidity failures, and support fee-payer signing. Mantle paymaster, relayer, account-abstraction, or third-party sponsorship paths are \[NEEDS VERIFICATION\] before comparing them to Tempo's model. Sources: [Fee Specification](https://docs.tempo.xyz/protocol/fees/spec-fee.md), [Sponsor User Fees](https://docs.tempo.xyz/guide/payments/sponsor-user-fees.md), [Mantle Tokenomics](https://docs.mantle.xyz/governance/parameters/tokenomics).

### Contract

* Tempo contracts can potentially become fee-token-aware through TIP-1007 `getFeeToken()`, but deployed availability is \[NEEDS VERIFICATION\]. Mantle contract-level primitives for detecting, reimbursing, or enforcing fee assets are also \[NEEDS VERIFICATION\]. Sources: [TIP-1007](https://docs.tempo.xyz/protocol/tips/tip-1007.md), [tips.sh TIP-1007](https://tips.sh/1007), [FeeManager ABI source](https://github.com/tempoxyz/tempo/blob/main/crates/contracts/src/precompiles/tip_fee_manager.rs).

### Ecosystem

* Tempo's ecosystem burden is fee-acceptance liquidity: token issuers, LPs, validators, and wallets need to monitor reserves, add validator-token liquidity, rebalance pools, and handle invalid transactions when liquidity is insufficient. Whether Mantle has an analogous operational burden through bridges, DEXs, paymasters, apps, or wallets is \[NEEDS VERIFICATION\]. Source: [Managing Fee Liquidity](https://docs.tempo.xyz/guide/stablecoin-dex/managing-fee-liquidity.md).
* TIP-1033 would reduce the number of direct Fee AMM pairs that need deep liquidity by allowing one specific two-hop path through `userToken.quoteToken()`, but its deployment/current-docs status is \[NEEDS VERIFICATION\]. WHI-315/316 should not treat TIP-1033 as live behavior unless separately verified. Sources: [TIP-1033](https://tips.sh/1033-1), [TIP-1033 source branch](https://raw.githubusercontent.com/tempoxyz/tempo/tip/1033/tips/tip-1033.md), [PR #3743](https://github.com/tempoxyz/tempo/pull/3743).

## Source Registry

| Source | Type | Used for | Confidence |
| -- | -- | -- | -- |
| [https://docs.tempo.xyz/llms.txt](https://docs.tempo.xyz/llms.txt) | Official docs index | Scope discovery and page registry | High |
| [https://docs.tempo.xyz/protocol/fees/spec-fee.md](https://docs.tempo.xyz/protocol/fees/spec-fee.md) | Official protocol spec | Fee units, lifecycle, token selection, sponsorship, validator preferences | High |
| [https://docs.tempo.xyz/protocol/fees/spec-fee-amm.md](https://docs.tempo.xyz/protocol/fees/spec-fee-amm.md) | Official protocol spec | Fee AMM rates, pool model, FeeManager functions, events, gas | High |
| [https://docs.tempo.xyz/protocol/fees/fee-amm/](https://docs.tempo.xyz/protocol/fees/fee-amm/) | Official docs overview | Conceptual Fee AMM behavior | Medium |
| [https://docs.tempo.xyz/protocol/tips/tip-1007.md](https://docs.tempo.xyz/protocol/tips/tip-1007.md) | Official TIP docs | Fee-token introspection design and status | High for proposal, medium for deployed status |
| [https://tips.sh/1007](https://tips.sh/1007) | Official TIP registry | Cross-check TIP-1007 status/content | High for proposal, medium for deployed status |
| [https://tips.sh/1033-1](https://tips.sh/1033-1) | Official TIP registry | TIP-1033 two-hop FeeAMM routing content, author/date, PR linkage, Draft metadata | High for proposal content, uncertain for deployment |
| [https://raw.githubusercontent.com/tempoxyz/tempo/tip/1033/tips/tip-1033.md](https://raw.githubusercontent.com/tempoxyz/tempo/tip/1033/tips/tip-1033.md) | Official source branch | TIP-1033 branch text, Approved metadata, T5 protocolVersion, detailed routing rules | High for branch content, uncertain for deployment |
| [https://github.com/tempoxyz/tempo/pull/3743](https://github.com/tempoxyz/tempo/pull/3743) | Official GitHub PR | TIP-1033 PR status; open/unmerged when checked on 2026-05-04 | High for PR status at check time |
| [https://docs.tempo.xyz/protocol/tips/tip-1033.md](https://docs.tempo.xyz/protocol/tips/tip-1033.md) | Official docs URL | Returned 404 when checked on 2026-05-04; current docs publication status | High for 2026-05-04 check, uncertain after that |
| [https://docs.tempo.xyz/quickstart/evm-compatibility.md](https://docs.tempo.xyz/quickstart/evm-compatibility.md) | Official docs | No native token implications, wallet behavior, fee-token selection UX | High |
| [https://docs.tempo.xyz/guide/payments/pay-fees-in-any-stablecoin.md](https://docs.tempo.xyz/guide/payments/pay-fees-in-any-stablecoin.md) | Official guide | SDK/account-level fee-token UX | High |
| [https://docs.tempo.xyz/guide/payments/sponsor-user-fees.md](https://docs.tempo.xyz/guide/payments/sponsor-user-fees.md) | Official guide | Sponsorship flow and signing payload behavior | High |
| [https://docs.tempo.xyz/guide/stablecoin-dex/managing-fee-liquidity.md](https://docs.tempo.xyz/guide/stablecoin-dex/managing-fee-liquidity.md) | Official guide | LP and reserve management implications | High |
| [https://docs.tempo.xyz/quickstart/predeployed-contracts.md](https://docs.tempo.xyz/quickstart/predeployed-contracts.md) | Official docs | FeeManager address and predeploy registry | High |
| [https://tempo.xyz/blog/stablecoin-fees/](https://tempo.xyz/blog/stablecoin-fees/) | Official blog | Product framing and ecosystem value claims | Medium-high |
| [https://github.com/tempoxyz/tempo/blob/main/crates/precompiles/src/tip_fee_manager/mod.rs](https://github.com/tempoxyz/tempo/blob/main/crates/precompiles/src/tip_fee_manager/mod.rs) | Official source | FeeManager storage and collection implementation | High for main branch |
| [https://github.com/tempoxyz/tempo/blob/main/crates/precompiles/src/tip_fee_manager/amm.rs](https://github.com/tempoxyz/tempo/blob/main/crates/precompiles/src/tip_fee_manager/amm.rs) | Official source | AMM constants, pool behavior, reservation logic | High for main branch |
| [https://github.com/tempoxyz/tempo/blob/main/crates/contracts/src/precompiles/tip_fee_manager.rs](https://github.com/tempoxyz/tempo/blob/main/crates/contracts/src/precompiles/tip_fee_manager.rs) | Official source | Exposed ABI surface and absence of `getFeeToken()` in current source | High for main branch |
| [https://docs.mantle.xyz/governance/parameters/tokenomics](https://docs.mantle.xyz/governance/parameters/tokenomics) | Official Mantle docs | Verification that MNT is used for gas fees on Mantle Network | High for that narrow fact |

## Confidence Assessment

### ✅ Verified

* Tempo's intended fee model is tokenless at the native-gas layer, USD-denominated, and stablecoin-paid.
* The fee token selection precedence is transaction -> account -> TIP-20 contract -> Stablecoin DEX tokenIn -> pathUSD.
* Fee AMM fixed rates are 0.9970 for protocol fee swaps and 0.9985 for rebalancing.
* FeeManager precompile address is `0xfeec000000000000000000000000000000000000`.
* Liquidity shortage can invalidate transactions before execution.
* TIP-1033 proposal/source content defines direct-preferred two-hop FeeAMM fallback through `userToken.quoteToken()`, not a Stablecoin DEX route or general graph search.
* Mantle's official tokenomics page states `$MNT` is used for gas fees on Mantle Network.

### ⚠️ Inferred

* Source main reflects the current deployed/testnet behavior. It is official source, but deployment version needs chain-level verification.
* Moderato testnet validator preference currently expecting alphaUSD; mainnet validator default/preference behavior needs deployment confirmation.
* Blog framing reflects Tempo product intent, but protocol specs are the source of truth for mechanics.
* TIP-1033 is likely not published in current docs/main as of the 2026-05-04 check because the docs URL and main-branch raw URL returned 404, while PR #3743 was open/unmerged.

### ❓ Uncertain

* `getFeeToken()` deployed availability. TIP-1007 is In Review and main ABI source did not expose it.
* TIP-1033 deployed availability, exact network activation, and final status because tips.sh embedded Draft metadata, the branch file says Approved/T5, the docs page was 404, and PR #3743 was open/unmerged when checked on 2026-05-04.
* Mantle's complete fee-abstraction and sponsorship landscape beyond the verified MNT-gas baseline.
* Non-USD stablecoin fee roadmap and FX conversion mechanics.

## Open Questions

 1. Is TIP-1007 deployed on any Tempo network, or only proposed? If deployed, which chain/hardfork and what selector/address should integrators rely on?
 2. Does the live FeeManager ABI include `getFeeToken()` even though current main source did not show it?
 3. Is TIP-1033 deployed on any Tempo network, and if so which network/hardfork activates it? \[NEEDS VERIFICATION\]
 4. Which TIP-1033 status should downstream research treat as canonical: tips.sh embedded Draft, branch-file Approved/T5, PR #3743 open/unmerged, or a later published docs page? \[NEEDS VERIFICATION\]
 5. What is the canonical validator preferred token set for mainnet launch, and how will validators coordinate preference changes?
 6. Who bootstraps initial Fee AMM liquidity for new USD TIP-20 fee tokens: issuers, validators, Tempo Foundation, LPs, or all of the above?
 7. Are Fee AMM constants `M=9970` and `N=9985` hardfork-governed, contract-governed, or fixed indefinitely?
 8. How should wallets handle fee-token failure UX when user balance is sufficient but Fee AMM liquidity is insufficient?
 9. How does Tempo plan to extend from USD-only fee tokens to non-USD stablecoins, and where will FX risk settle?
10. For WHI-315/316: what Mantle-native or ecosystem-supported paymaster/gas sponsorship paths should be compared against Tempo's protocol-native design? \[NEEDS VERIFICATION\]
