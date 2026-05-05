# [Section] TIP-20 Token Standard & TIP-403 Compliance Policy

# Executive Summary

Tempo moves stablecoin behavior from per-token Solidity contracts into protocol-level TIP-20 precompiles, then layers TIP-403 transfer policies, payment lanes, fee payment, memos, and rewards around that common token substrate. The main strategic takeaway for Mantle is that Tempo is making regulated stablecoin issuance a chain-native primitive, while Mantle's verified model remains EVM/ERC-20-compatible and therefore pushes most issuer-specific controls into token contracts or shared application contracts.

# Key Findings

* TIP-20 is implemented as a suite of protocol precompiles rather than issuer-specific Solidity contracts, while preserving ERC-20-style balances, allowances, transfers, and delegated transfers. \[Source: [https://docs.tempo.xyz/protocol/tip20/spec.md](https://docs.tempo.xyz/protocol/tip20/spec.md)\]
* TIP-20 adds payment-specific primitives missing from baseline ERC-20: 32-byte memos on transfers/mints/burns, reward distribution, transfer policies, role-based controls, currency identifiers, quote tokens, and system functions used by Fee AMM / DEX flows. \[Source: [https://docs.tempo.xyz/protocol/tip20/spec.md](https://docs.tempo.xyz/protocol/tip20/spec.md)\]
* Payment lanes reserve blockspace for payment transactions by bounding non-payment gas with `general_gas_limit`; classification is based on transaction targets using the TIP-20 payment prefix, not on mutable chain state. \[Source: [https://docs.tempo.xyz/protocol/blockspace/payment-lane-specification.md](https://docs.tempo.xyz/protocol/blockspace/payment-lane-specification.md)\]
* TIP-403 provides a shared policy registry at `0x403c000000000000000000000000000000000000`, with built-in policy IDs 0 and 1 for always-reject and always-allow; custom policies start at ID 2. \[Source: [https://docs.tempo.xyz/protocol/tip403/spec.md](https://docs.tempo.xyz/protocol/tip403/spec.md)\]
* TIP-20 tokens default to `transferPolicyId = 1` and enforce the configured TIP-403 policy on token-moving operations; reward operations also run TIP-403 checks before moving funds. \[Source: [https://docs.tempo.xyz/protocol/tip20/spec.md](https://docs.tempo.xyz/protocol/tip20/spec.md)\]
* TIP-1015 is marked Mainnet/T2 on `tips.sh` and extends TIP-403 with compound policies that separately authorize senders, recipients, and mint recipients. \[Source: [https://tips.sh/1015](https://tips.sh/1015)\]
* TIP-20 Rewards uses an opt-in reward-recipient model and a `globalRewardPerToken` accumulator scaled by `1e18`, so reward distribution does not require iterating over all holders. \[Source: [https://docs.tempo.xyz/protocol/tip20-rewards/spec.md](https://docs.tempo.xyz/protocol/tip20-rewards/spec.md)\]
* TIP-1004 is marked Mainnet/T2 and adds EIP-2612-style `permit()` to TIP-20; `permit()` changes allowance state but does not run transfer-policy checks until a token transfer actually occurs. \[Source: [https://tips.sh/1004](https://tips.sh/1004)\]
* TIP-1006 `burnAt` is only marked In Review / protocolVersion TBD on `tips.sh`; it should be treated as a proposed or not-yet-verified capability, not assumed live, until coordinator confirms active network status. \[Source: [https://tips.sh/1006](https://tips.sh/1006)\]
* TIP-1035 Implicit Approval List is marked Draft/T5 on `tips.sh`; if activated, FeeManager and StablecoinDEX would be able to pull TIP-20 tokens through `system_transfer_from` without prior allowance, while still enforcing TIP-403 and other checks. \[Source: [https://tips.sh/1035](https://tips.sh/1035)\]
* Tempo's VM has no native token balance semantics: `BALANCE` and `SELFBALANCE` always return 0, so contracts should use TIP-20 `balanceOf` for token balances. \[Source: [https://docs.tempo.xyz/quickstart/evm-compatibility.md](https://docs.tempo.xyz/quickstart/evm-compatibility.md)\]
* Tempo Zones docs say zone nodes have direct synchronous access to Tempo Mainnet state, including TIP-403 policy information, and token management docs show policy inheritance from mainnet to zone; the exact rule for every zone-side transfer still needs source-level verification. \[Source: [https://docs.tempo.xyz/protocol/zones/architecture.md](https://docs.tempo.xyz/protocol/zones/architecture.md); [https://docs.tempo.xyz/protocol/zones/execution.md](https://docs.tempo.xyz/protocol/zones/execution.md)\]
* Mantle's official docs describe Mantle as EVM-compatible and say ERC-20 contracts function the same way they do on Ethereum; MNT is the native L2 gas token in Mantle v2. \[Source: [https://docs.mantle.xyz/network/introduction/overviews.md](https://docs.mantle.xyz/network/introduction/overviews.md); [https://docs.mantle.xyz/network/for-developers/common-use-cases/adding-mantle-to-a-cex.md](https://docs.mantle.xyz/network/for-developers/common-use-cases/adding-mantle-to-a-cex.md); [https://docs.mantle.xyz/network/system-information/fee-mechanism/native-token-migration.md](https://docs.mantle.xyz/network/system-information/fee-mechanism/native-token-migration.md)\]

# Technical Deep Dive

## TIP-20 vs ERC-20 Feature Comparison

| Dimension | ERC-20 Baseline | Tempo TIP-20 |
| -- | -- | -- |
| Implementation model | Usually a Solidity contract deployed per token. | Protocol precompile suite with standardized behavior across TIP-20 tokens. |
| Deployment | Issuer deploys token contract code or a factory clone. | Issuer calls `TIP20Factory.createToken`; address is deterministic under the TIP-20 prefix. |
| Basic token methods | `name`, `symbol`, `decimals`, `totalSupply`, `balanceOf`, `transfer`, `approve`, `transferFrom`. | Exposes ERC-20-compatible methods and fixes `decimals()` at 6. |
| Memo support | Not part of ERC-20; usually custom events or app-layer metadata. | `transferWithMemo`, `transferFromWithMemo`, `mintWithMemo`, `burnWithMemo` with fixed 32-byte memo field. |
| Fee token role | ERC-20 normally cannot pay gas directly on Ethereum-style chains. | USD-denominated TIP-20 tokens can pay transaction fees; Fee AMM handles conversion. |
| Dedicated payment blockspace | Not part of token standard. | TIP-20 payment-prefix transactions can access payment lanes with non-payment gas constrained separately. |
| Rewards | Usually staking or distribution contracts, often requiring deposits or per-holder accounting. | Built-in opt-in pro-rata rewards with reward-per-token accumulator and claim flow. |
| Compliance controls | Custom logic per token, or external allowlist/denylist contracts chosen by issuer. | TIP-403 shared policy registry; tokens store a `transferPolicyId` and enforce policy checks on token movement. |
| Sender/recipient asymmetry | Custom implementation required. | TIP-1015 compound policies separately check sender, recipient, and mint recipient policies. |
| Admin controls | Implementation-specific roles such as owner/minter/pauser. | Standard roles: `DEFAULT_ADMIN_ROLE`, `ISSUER_ROLE`, `PAUSE_ROLE`, `UNPAUSE_ROLE`, `BURN_BLOCKED_ROLE`; TIP-1006 proposes `BURN_AT_ROLE`. |
| Permit | Optional ERC-20 extension via EIP-2612. | TIP-1004 adds EIP-2612-compatible `permit()` to TIP-20. |
| Allowance bypass | Not standard; dangerous if implemented ad hoc. | TIP-1035 proposes a hardfork-gated, discoverable implicit approval list for reviewed precompiles only. |
| Native balance opcodes | Native token balance can be read with `BALANCE`; ERC-20 balances via contract calls. | `BALANCE` / `SELFBALANCE` return 0; token balances must use TIP-20 `balanceOf`. |
| Zones/private execution | Not part of ERC-20. | Tempo Zones can enable TIP-20 tokens; docs show mainnet TIP-403 policy information is readable in zones and failed policy/pause withdrawals bounce back. |

## Protocol Implementation Model

TIP-20 is best understood as a protocol-managed stablecoin interface, not a token library. The factory deploys deterministic TIP-20 addresses under a reserved prefix and initializes default state: `transferPolicyId = 1`, max supply cap, unpaused state, and zero total supply. The docs explicitly warn integrators not to read precompile storage slots directly and to use the ABI instead. \[Source: [https://docs.tempo.xyz/protocol/tip20/spec.md](https://docs.tempo.xyz/protocol/tip20/spec.md)\]

The precompile model matters because stablecoin issuers get uniform behavior without deploying or auditing separate token implementations. That improves integration consistency, but it also means feature changes such as `burnAt`, compound policy semantics, or implicit approval are protocol/hardfork concerns rather than contract upgrade choices.

## Transfer Memos and Payment Lanes

TIP-20 memo methods attach a fixed 32-byte memo to transfers, mints, and burns. The docs position this for invoice IDs, payment references, and reconciliation, and the blog explicitly frames memos as a bridge between stablecoin transfers and existing payment engines. \[Source: [https://docs.tempo.xyz/protocol/tip20/spec.md](https://docs.tempo.xyz/protocol/tip20/spec.md); [https://tempo.xyz/blog/tip20/](https://tempo.xyz/blog/tip20/)\]

Payment lanes are separate from memos: they are a consensus gas-accounting mechanism. A transaction is treated as a payment transaction when its target, or every Tempo Transaction call target, starts with the TIP-20 payment prefix. Blocks must keep non-payment proposer-lane gas under `general_gas_limit`, preserving capacity for payment transactions even during application congestion. \[Source: [https://docs.tempo.xyz/protocol/blockspace/payment-lane-specification.md](https://docs.tempo.xyz/protocol/blockspace/payment-lane-specification.md)\]

## Roles, Mint/Burn, and Administrative Control

TIP-20 standardizes operational roles. `ISSUER_ROLE` can mint and burn; `PAUSE_ROLE` and `UNPAUSE_ROLE` split emergency halt and restart control; `BURN_BLOCKED_ROLE` can burn from addresses blocked by the configured transfer policy. Roles can be granted, revoked, renounced, and have their admin role changed. \[Source: [https://docs.tempo.xyz/protocol/tip20/spec.md](https://docs.tempo.xyz/protocol/tip20/spec.md)\]

TIP-1006 proposes `BURN_AT_ROLE`, allowing privileged callers to burn from any account without transfer-policy checks, except protected precompile addresses. Because `tips.sh/1006` marks it In Review / protocolVersion TBD, this should be treated as `[NEEDS VERIFICATION]` for active-network claims. \[Source: [https://tips.sh/1006](https://tips.sh/1006)\]

## TIP-20 Rewards Mechanism

TIP-20 Rewards is built into the token rather than implemented as an external staking contract. Users opt in with `setRewardRecipient`, which adds their balance to `optedInSupply`; distributors call `distributeReward(amount)`, which increases `globalRewardPerToken`; holders later call `claimRewards`, and rewards are paid to their configured recipient. Pending rewards are computed from each user's stored reward-per-token snapshot and current balance. \[Source: [https://docs.tempo.xyz/protocol/tip20-rewards/spec.md](https://docs.tempo.xyz/protocol/tip20-rewards/spec.md)\]

```mermaid
flowchart LR
  Distributor["Reward distributor"] -->|distributeReward(amount)| TIP20["TIP-20 token"]
  Holder["Token holder"] -->|setRewardRecipient(recipient)| TIP20
  TIP20 --> RPT["globalRewardPerToken += amount * 1e18 / optedInSupply"]
  TIP20 --> Snapshot["Per-user rewardPerToken snapshot"]
  Snapshot --> Claim["claimRewards()"]
  Claim --> Recipient["Configured reward recipient"]
  TIP403["TIP-403 policy checks"] --> TIP20
```

Product relevance:

* Stablecoin issuers can distribute reserve income, loyalty incentives, or promotional rewards without requiring holders to stake into a separate contract.
* Payroll and embedded finance products can use opt-in recipients to route rewards to a treasury, employee, customer, or distributor account, but compliance checks still apply.
* The reward-per-token accumulator gives constant-time distribution at the point of scheduling, avoiding per-holder loops that do not scale.

## TIP-403 Compliance Policy Architecture

TIP-403 is a shared registry that stores whitelist and blacklist policies by ID. TIP-20 tokens store a `transferPolicyId` and call the registry during token movement. Under the base TIP-403 model, both sender and recipient must be authorized under the same policy. \[Source: [https://docs.tempo.xyz/protocol/tip403/spec.md](https://docs.tempo.xyz/protocol/tip403/spec.md)\]

TIP-1015 adds compound policies with separate sender, recipient, and mint-recipient policies. Compound policy references are immutable after creation, but the referenced simple policies remain mutable by their admins. This is the key primitive for asymmetric compliance: a token can allow broad recipients but restrict senders, require KYC on recipients, or handle mint recipients differently from transfers. \[Source: [https://tips.sh/1015](https://tips.sh/1015)\]

```mermaid
flowchart TD
  Issuer["Issuer / policy admin"] -->|create/update policy set| Registry["TIP-403 Registry"]
  Registry --> Simple["Simple policy: whitelist or blacklist"]
  Simple --> Compound["Optional compound policy: sender / recipient / mint recipient"]
  Token["TIP-20 token"] -->|stores transferPolicyId| Registry
  Transfer["transfer / transferFrom / memo transfer"] -->|check sender + recipient| Token
  Mint["mint / mintWithMemo"] -->|check mint recipient| Token
  Rewards["distributeReward / setRewardRecipient / claimRewards"] -->|policy-checked movement| Token
  Zones["Tempo Zones"] -. "reads mainnet TIP-403 policy info [NEEDS VERIFICATION for every zone-side path]" .-> Registry
```

## `system_transfer_from` vs Standard `transferFrom`

Standard `transferFrom` remains allowance-based and continues to check and decrement allowances. TIP-20 also exposes system-level transfer paths that are restricted to Tempo protocol precompiles and power fee collection, refunds, Fee AMM, and DEX internal accounting. \[Source: [https://docs.tempo.xyz/protocol/tip20/spec.md](https://docs.tempo.xyz/protocol/tip20/spec.md)\]

TIP-1035 proposes an explicit Implicit Approval List for precompiles that may call `system_transfer_from` without a prior `approve()`. The initial draft list contains `TipFeeManager (FeeAMM)` and `StablecoinDEX`; the proposal says allowance semantics for `approve`, `permit`, `allowance`, and regular `transferFrom` remain unchanged. Because `tips.sh/1035` marks this Draft/T5, availability is `[NEEDS VERIFICATION]` before using it in final claims. \[Source: [https://tips.sh/1035](https://tips.sh/1035)\]

## BALANCE Opcode Implication

Tempo has no native gas token balance in the EVM sense. The docs state that `BALANCE` and `SELFBALANCE` return 0 and `CALLVALUE` returns 0, so contracts that gate logic on native balances will break or always see zero. Integrators should query TIP-20 `balanceOf` for token balances and avoid native-balance assumptions. \[Source: [https://docs.tempo.xyz/quickstart/evm-compatibility.md](https://docs.tempo.xyz/quickstart/evm-compatibility.md)\]

## Zones and Policy Inheritance

Tempo Zones are still early/testnet-only according to the docs. Zone architecture says zone nodes have direct, synchronous access to Tempo Mainnet state, including TIP-403 policy information. Execution docs say enabled TIP-20 tokens use the same address as their Tempo Mainnet counterpart, cannot be created inside the zone, and withdrawals remain subject to the token's own compliance policy. Bridging docs add that failed withdrawals from policy checks or token pauses bounce back instead of blocking the queue. \[Source: [https://docs.tempo.xyz/protocol/zones/architecture.md](https://docs.tempo.xyz/protocol/zones/architecture.md); [https://docs.tempo.xyz/protocol/zones/execution.md](https://docs.tempo.xyz/protocol/zones/execution.md); [https://docs.tempo.xyz/protocol/zones/bridging.md](https://docs.tempo.xyz/protocol/zones/bridging.md)\]

Interpretation: policy inheritance is strongly implied for zone-enabled TIP-20s, especially for withdrawals and mainnet state reads, but the docs do not fully enumerate every zone-side transfer path. Mark broad statements such as "all zone-internal transfers inherit mainnet TIP-403 policies" as `[NEEDS VERIFICATION]` until source code or a dedicated Zones policy spec confirms it.

# Mantle Relevance Notes

## Verified Mantle Baseline

Mantle official docs describe Mantle Network as an EVM-compatible scaling solution for Ethereum. They also state that ERC-20 contracts on Mantle function the same way they do on Ethereum, and that Mantle v2 uses MNT as the native L2 token for the system / fees. \[Source: [https://docs.mantle.xyz/network/introduction/overviews.md](https://docs.mantle.xyz/network/introduction/overviews.md); [https://docs.mantle.xyz/network/for-developers/common-use-cases/adding-mantle-to-a-cex.md](https://docs.mantle.xyz/network/for-developers/common-use-cases/adding-mantle-to-a-cex.md); [https://docs.mantle.xyz/network/system-information/fee-mechanism/native-token-migration.md](https://docs.mantle.xyz/network/system-information/fee-mechanism/native-token-migration.md)\]

This means the clean comparison for WHI-315 is:

* Tempo: protocol-native stablecoin substrate with built-in memos, policy checks, fee eligibility, payment lanes, rewards, deterministic token addresses, and proposed implicit approvals.
* Mantle: EVM-compatible rollup where ERC-20 token behavior is generally contract-defined; fees are paid in native MNT, and stablecoin-specific features depend on issuer contracts, shared app contracts, bridges, or ecosystem tooling.

## Could Mantle Implement Protocol-Level Token Features?

Technically yes, but the cost is much higher than adding an ERC-20 extension library. Matching TIP-20 at the protocol layer would likely require L2 client/system-contract/predeploy changes, network upgrade governance, bridge and explorer/indexer updates, wallet behavior decisions, and careful compatibility analysis for existing ERC-20 assumptions. This is an inference from Mantle's EVM-compatible rollup architecture and Tempo's precompile-based design, not a verified Mantle roadmap item. \[Source: [https://docs.mantle.xyz/network/introduction/overviews.md](https://docs.mantle.xyz/network/introduction/overviews.md); [https://docs.tempo.xyz/protocol/tip20/spec.md](https://docs.tempo.xyz/protocol/tip20/spec.md)\]

Lower-cost Mantle alternatives could include audited issuer templates, a shared policy-registry contract, Permit2 / EIP-2612 patterns, app-layer memos, and token reward contracts. Those alternatives preserve EVM norms but do not provide Tempo's chain-native payment lanes, gas-token integration, uniform precompile behavior, or hardfork-gated implicit approval surface.

## Notes for WHI-315 / WHI-316

* WHI-315 should treat TIP-20 + TIP-403 as a bundled protocol feature, not as "Tempo has another ERC-20 implementation."
* WHI-315 should separate confirmed live TIPs from proposed/in-review TIPs: TIP-1004 and TIP-1015 are marked Mainnet; TIP-1006 and TIP-1035 are not confirmed live.
* WHI-316 should watch the "policy + rewards + fee/DEX precompile" interaction surface: the most interesting risk/advantage is not a single token feature, but the way compliance policy checks sit under rewards, fee payment, DEX flows, virtual addresses, and zone withdrawals.
* Mantle-specific ecosystem claims, such as which Mantle stablecoins have compliance controls, rewards, permits, or freeze/burn powers today, are `[NEEDS VERIFICATION]` and should be verified per issuer/token before the final report.

# Source Registry

| \# | URL | Description | Key Data Extracted |
| -- | -- | -- | -- |
| 1 | [https://docs.tempo.xyz/llms.txt](https://docs.tempo.xyz/llms.txt) | Official Tempo docs index | Confirmed relevant docs pages and TIP pages. |
| 2 | [https://docs.tempo.xyz/protocol/tip20/overview.md](https://docs.tempo.xyz/protocol/tip20/overview.md) | TIP-20 overview | Fee payment, payment lanes, transfer memos, rewards, RBAC, TIP-403 policies, currency/quote token behavior. |
| 3 | [https://docs.tempo.xyz/protocol/tip20/spec.md](https://docs.tempo.xyz/protocol/tip20/spec.md) | TIP-20 technical spec | Precompile model, ERC-20 interface, memo methods, policy checks, roles, system functions, factory, deterministic prefix, pause behavior. |
| 4 | [https://docs.tempo.xyz/protocol/tip20-rewards/overview.md](https://docs.tempo.xyz/protocol/tip20-rewards/overview.md) | Rewards overview | Built-in rewards, opt-in participation, proportional distribution, policy compliance. |
| 5 | [https://docs.tempo.xyz/protocol/tip20-rewards/spec.md](https://docs.tempo.xyz/protocol/tip20-rewards/spec.md) | Rewards spec | `globalRewardPerToken`, `optedInSupply`, opt-in recipient model, claim flow, TIP-403 integration, virtual-address restriction. |
| 6 | [https://docs.tempo.xyz/guide/issuance/distribute-rewards.md](https://docs.tempo.xyz/guide/issuance/distribute-rewards.md) | Issuer rewards guide | Anyone can distribute rewards; holders must opt in and can claim rewards. |
| 7 | [https://docs.tempo.xyz/protocol/tip403/overview.md](https://docs.tempo.xyz/protocol/tip403/overview.md) | TIP-403 overview | Shared registry for TIP-20 access control. |
| 8 | [https://docs.tempo.xyz/protocol/tip403/spec.md](https://docs.tempo.xyz/protocol/tip403/spec.md) | TIP-403 spec | Registry address, policy IDs, whitelist/blacklist semantics, admin control, token integration, virtual-address policy behavior. |
| 9 | [https://tips.sh/1004](https://tips.sh/1004) | TIP-1004 canonical TIP page | Status Mainnet/T2; EIP-2612-style permit; no policy checks on approval-only permit. |
| 10 | [https://tips.sh/1006](https://tips.sh/1006) | TIP-1006 canonical TIP page | Status In Review/TBD; proposed `burnAt` and `BURN_AT_ROLE`; protected precompile exceptions. |
| 11 | [https://tips.sh/1015](https://tips.sh/1015) | TIP-1015 canonical TIP page | Status Mainnet/T2; compound policies with sender, recipient, and mint-recipient policy IDs. |
| 12 | [https://tips.sh/1035](https://tips.sh/1035) | TIP-1035 canonical TIP page | Status Draft/T5; implicit approval list, initial FeeManager and StablecoinDEX addresses, unchanged allowance semantics. |
| 13 | [https://docs.tempo.xyz/protocol/blockspace/payment-lane-specification.md](https://docs.tempo.xyz/protocol/blockspace/payment-lane-specification.md) | Payment lane spec | Payment classification by TIP-20 prefix and separate non-payment gas constraint. |
| 14 | [https://docs.tempo.xyz/quickstart/evm-compatibility.md](https://docs.tempo.xyz/quickstart/evm-compatibility.md) | EVM differences | No native token; `BALANCE` / `SELFBALANCE` return 0; use TIP-20 `balanceOf`. |
| 15 | [https://docs.tempo.xyz/protocol/zones/architecture.md](https://docs.tempo.xyz/protocol/zones/architecture.md) | Zones architecture | Early/testnet status; zones read Tempo Mainnet state including TIP-403 policy info; trust model. |
| 16 | [https://docs.tempo.xyz/protocol/zones/execution.md](https://docs.tempo.xyz/protocol/zones/execution.md) | Zones execution and gas | Enabled TIP-20s, same token address as mainnet, no zone token creation, policy inheritance diagram. |
| 17 | [https://docs.tempo.xyz/protocol/zones/bridging.md](https://docs.tempo.xyz/protocol/zones/bridging.md) | Zones bridging | Deposits/withdrawals, withdrawal bounce-back on policy or pause failure. |
| 18 | [https://docs.tempo.xyz/protocol/zones/accounts.md](https://docs.tempo.xyz/protocol/zones/accounts.md) | Zones accounts | Private `balanceOf` / `allowance` restrictions and fixed gas side-channel context. |
| 19 | [https://tempo.xyz/blog/tip20/](https://tempo.xyz/blog/tip20/) | Official TIP-20 blog | Product framing: custom stablecoin issuance, payment lanes, gas in stablecoins, DEX, memos, compliance, rewards. |
| 20 | [https://docs.mantle.xyz/network/introduction/overviews.md](https://docs.mantle.xyz/network/introduction/overviews.md) | Mantle official overview | EVM-compatible ZK validity rollup; Ethereum tools/contracts usable with minimal modification. |
| 21 | [https://docs.mantle.xyz/network/for-developers/common-use-cases/adding-mantle-to-a-cex.md](https://docs.mantle.xyz/network/for-developers/common-use-cases/adding-mantle-to-a-cex.md) | Mantle CEX integration guide | ERC-20 contracts function like Ethereum; Mantle has standard bridge flows; MNT is native on L2. |
| 22 | [https://docs.mantle.xyz/network/system-information/fee-mechanism/native-token-migration.md](https://docs.mantle.xyz/network/system-information/fee-mechanism/native-token-migration.md) | Mantle native token migration | Mantle v2 uses MNT as native system token. |
| 23 | [https://docs.mantle.xyz/network/system-information/fee-mechanism.md](https://docs.mantle.xyz/network/system-information/fee-mechanism.md) | Mantle fee mechanism | L2 execution fee and L1 rollup fee; fees denominated in MNT under Mantle v2. |

# Confidence Assessment

* ✅ **Verified** — TIP-20 is precompile-based, extends ERC-20 behavior, uses 32-byte memos, has standard roles, enforces TIP-403 on token-moving operations, and uses deterministic factory addresses. Official TIP-20 spec confirms this.
* ✅ **Verified** — TIP-20 Rewards uses opt-in recipients, `globalRewardPerToken`, `optedInSupply`, per-user snapshots, and TIP-403 checks. Official rewards spec confirms this.
* ✅ **Verified** — TIP-403 supports whitelist/blacklist policies, built-in policy IDs 0/1, custom policy IDs from 2, policy admins, and token-level `transferPolicyId`. Official TIP-403 spec confirms this.
* ✅ **Verified** — TIP-1004 and TIP-1015 are marked Mainnet on `tips.sh` as of 2026-05-04.
* ✅ **Verified** — TIP-1006 is marked In Review and TIP-1035 is marked Draft on `tips.sh` as of 2026-05-04; they should not be treated as confirmed live features.
* ✅ **Verified** — Tempo `BALANCE` and `SELFBALANCE` return 0; docs recommend TIP-20 `balanceOf` for token balances.
* ✅ **Verified** — Mantle docs describe Mantle as EVM-compatible, say ERC-20 contracts function like Ethereum, and state MNT is native in Mantle v2.
* ⚠️ **Inferred** — Mantle could implement protocol-level token features only through L2 protocol/system-contract/predeploy upgrades and ecosystem coordination. This is based on architecture, not a Mantle roadmap.
* ⚠️ **Inferred** — TIP-20's strategic moat is the composition of token standard + policy + fees + lanes + DEX + zones, not any individual ERC-20 extension.
* ❓ **Uncertain** — Whether all zone-internal TIP-20 transfer paths inherit mainnet TIP-403 policy checks exactly as withdrawals do. Docs imply policy inheritance but do not enumerate every path.
* ❓ **Uncertain** — Which Mantle stablecoins or bridged assets currently implement issuer compliance controls, rewards, permits, freezes, or burn-from-any-address permissions. Requires per-token verification.

# Open Questions

* \[NEEDS VERIFICATION\] Confirm active-network status for TIP-1006 `burnAt` and TIP-1035 Implicit Approval List against actual hardfork activation, not just docs presence.
* \[NEEDS VERIFICATION\] Confirm via `tempoxyz/tempo` source whether every Tempo Zone TIP-20 operation, not only withdrawals and mainnet state reads, enforces the same TIP-403 policy semantics.
* \[NEEDS VERIFICATION\] Determine whether TIP-1035's initial implicit approval list remains only FeeManager and StablecoinDEX at activation, or whether additional precompiles are planned.
* \[NEEDS VERIFICATION\] For Mantle comparison, inventory major Mantle stablecoins and record whether each uses plain ERC-20, EIP-2612 permit, blacklist/whitelist/freeze, bridge mint/burn roles, reward distribution, or other issuer controls.
* \[NEEDS VERIFICATION\] For final report, separate Tempo product claims from deployed protocol facts: docs/blog describe the intended issuer value proposition, but TIP status determines what can be described as live.
