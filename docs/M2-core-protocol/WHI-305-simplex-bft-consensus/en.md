## Executive Summary

Tempo combines Simplex BFT consensus via Commonware with explicit payment-oriented blockspace rules: finalized blocks are deterministic, while Payment Lanes protect payment throughput by capping non-payment gas rather than creating a separate visible transaction path. Source review of `/Users/whisker/Work/src/networks/tempo/tempo` resolves the base-fee conflict for this section: Tempo's current implementation uses a hardfork-fixed base fee (`T0 = 10_000_000_000`, `T1+ = 20_000_000_000` attodollars/gas), not a demand-adjusted EIP-1559-style base-fee curve.

For Mantle comparison, the main caveat remains versioning: WHI-305 names "OP Stack + EigenDA," but current Mantle docs also describe migration from EigenDA to Ethereum blobs and a ZK-rollup path. WHI-315/316 should pin the target Mantle network/version before final comparison.

## Key Findings

* Tempo uses Simplex BFT through Commonware for deterministic finality; finalized blocks are irreversible and need no extra confirmations. \[Source: [https://docs.tempo.xyz/protocol/blockspace/consensus.md](https://docs.tempo.xyz/protocol/blockspace/consensus.md)\]
* Tempo docs state ~600ms block production under normal conditions: 500ms builder loop plus network latency and validation. The <250ms claim appears in the Tempo x Commonware blog as a future collaboration goal. \[Source: [https://docs.tempo.xyz/protocol/blockspace/consensus.md](https://docs.tempo.xyz/protocol/blockspace/consensus.md); [https://tempo.xyz/blog/tempo-commonware](https://tempo.xyz/blog/tempo-commonware)\]
* Commonware Simplex advertises fast block times in 2 network hops, finalization in 3 network hops, VRF support, application-defined blocks, and pluggable cryptography. \[Source: [https://docs.rs/commonware-consensus/0.0.65/commonware_consensus/simplex/](https://docs.rs/commonware-consensus/0.0.65/commonware_consensus/simplex/)\]
* Tempo starts with permissioned validators: testnet has 4 validators, mainnet launches with institutional validators, and docs state a roadmap toward permissionless validation. \[Source: [https://docs.tempo.xyz/protocol/blockspace/consensus.md](https://docs.tempo.xyz/protocol/blockspace/consensus.md)\]
* Visa, Stripe, and Zodia Custody by Standard Chartered are verified as first external validators via Visa's official announcement. \[Source: [https://corporate.visa.com/en/sites/visa-perspectives/newsroom/visa-tempo-network-validator.html](https://corporate.visa.com/en/sites/visa-perspectives/newsroom/visa-tempo-network-validator.html)\]
* Tempo extends Ethereum headers with `general_gas_limit`, `shared_gas_limit`, and `timestamp_millis_part`; TIP-1031 adds trailing optional consensus context after activation. \[Source: [https://docs.tempo.xyz/protocol/blockspace/overview.md](https://docs.tempo.xyz/protocol/blockspace/overview.md); [https://docs.tempo.xyz/protocol/tips/tip-1031.md](https://docs.tempo.xyz/protocol/tips/tip-1031.md)\]
* Tempo source confirms the header extension and consensus context fields (`epoch`, `view`, `parent_view`, `proposer`); TIP-1031 text uses `leader`, so use "proposer/leader" unless source naming matters. \[Source: [https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/primitives/src/header.rs#L7-L58](https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/primitives/src/header.rs#L7-L58)\]
* Payment Lanes are consensus gas constraints: total gas remains bounded by `gas_limit`, while non-payment transactions in the proposer lane are capped by `general_gas_limit`; payment transactions can use remaining capacity. \[Source: [https://docs.tempo.xyz/protocol/blockspace/payment-lane-specification.md](https://docs.tempo.xyz/protocol/blockspace/payment-lane-specification.md)\]
* TIP-1010 sets 500M total gas/block, 50M shared gas, 450M non-shared gas, and 30M general gas, leaving at least 420M proposer gas for payment traffic when general traffic fills its cap. \[Source: [https://docs.tempo.xyz/protocol/tips/tip-1010.md](https://docs.tempo.xyz/protocol/tips/tip-1010.md)\]
* TIP-1010's ~20,000 TPS figure is a design target under the `10,000 transfers/block x 500ms blocks` assumption, not a measured/current throughput claim; using the consensus docs' ~600ms normal production figure gives lower arithmetic throughput unless independently verified. \[Source: [https://docs.tempo.xyz/protocol/tips/tip-1010.md](https://docs.tempo.xyz/protocol/tips/tip-1010.md); [https://docs.tempo.xyz/protocol/blockspace/consensus.md](https://docs.tempo.xyz/protocol/blockspace/consensus.md)\]
* Base fee is source-verified as hardfork-fixed in the current implementation: `TempoHardfork::base_fee()` returns T0 or T1+ constants, and `TempoChainSpec::next_block_base_fee(_parent, target_timestamp)` ignores parent utilization and returns `tempo_hardfork_at(target_timestamp).base_fee()`. \[Source: [https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/chainspec/src/constants.rs#L14-L29](https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/chainspec/src/constants.rs#L14-L29); [https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/chainspec/src/hardfork.rs#L196-L208](https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/chainspec/src/hardfork.rs#L196-L208); [https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/chainspec/src/spec.rs#L322-L324](https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/chainspec/src/spec.rs#L322-L324)\]
* Consensus validation enforces the source-derived base fee: a T1 test that puts the T0 base fee in the child header expects `ConsensusError::BaseFeeDiff`. \[Source: [https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/consensus/src/lib.rs#L128-L132](https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/consensus/src/lib.rs#L128-L132); [https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/consensus/src/lib.rs#L719-L751](https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/consensus/src/lib.rs#L719-L751)\]
* Tempo still supports EIP-1559-style transaction fee fields and effective-gas-price math, but that is transaction pricing against a hardfork-fixed base fee; it is not evidence that the protocol base fee dynamically adjusts with block utilization. \[Source: [https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/primitives/src/transaction/tempo_transaction.rs#L660-L665](https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/primitives/src/transaction/tempo_transaction.rs#L660-L665); [https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/transaction-pool/src/tt_2d_pool.rs#L76-L80](https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/transaction-pool/src/tt_2d_pool.rs#L76-L80)\]
* TIP-1000 raises state-creation costs, while TIP-1016 uses a reservoir model so users pay state gas but state gas does not count toward block limits; this preserves new-account payment throughput. \[Source: [https://docs.tempo.xyz/protocol/tips/tip-1000.md](https://docs.tempo.xyz/protocol/tips/tip-1000.md); [https://docs.tempo.xyz/protocol/tips/tip-1016.md](https://docs.tempo.xyz/protocol/tips/tip-1016.md)\]
* TIP-1045 is Draft and would replace broad TIP-20-prefix payment classification with an allow-list over targets/selectors/calldata length plus empty access lists; payment classification is version-sensitive. \[Source: [https://tips.sh/1045](https://tips.sh/1045)\]
* Mantle docs confirm an OP Stack-derived, sequencer-based architecture, but also show a DA transition from EigenDA to Ethereum blobs; "Mantle = OP Stack + EigenDA" is \[NEEDS VERIFICATION\] for the exact comparison date. \[Source: [https://docs.mantle.xyz/network/system-information/off-chain-system/node-introduction.md](https://docs.mantle.xyz/network/system-information/off-chain-system/node-introduction.md); [https://docs.mantle.xyz/network/introduction/updated-notices/migration-of-data-availability-to-ethereum-blobs.md](https://docs.mantle.xyz/network/introduction/updated-notices/migration-of-data-availability-to-ethereum-blobs.md)\]

## Technical Deep Dive

### Simplex BFT Consensus Mechanism

Tempo uses Simplex BFT via Commonware. In Tempo's docs, blocks are produced around 600ms in normal conditions, proposer selection uses a VRF, finalized blocks cannot be reverted, and the protocol preserves safety over liveness by halting rather than finalizing conflicting blocks if the BFT threshold is exceeded. The docs state safety requires fewer than one-third Byzantine validators and liveness requires at least two-thirds honest/online.

```mermaid
sequenceDiagram
    autonumber
    participant L as VRF-selected proposer/leader
    participant V as Validators
    participant C as Commonware Simplex
    participant E as Tempo execution
    L->>E: Build block with Tempo header and tx sections
    L->>V: Propose block for view v
    V->>V: Verify parent, payload, lane rules, consensus context
    V->>C: Broadcast notarize(c, v)
    C-->>V: 2f+1 notarize messages mark block notarized
    V->>C: Broadcast finalize(c, v)
    C-->>E: 2f+1 finalize messages mark block finalized
    E-->>V: Finalized block is canonical; no post-finality reorg
```

Comparison framing:

| Protocol family | Shape | Tempo relevance |
| -- | -- | -- |
| PBFT | Classical BFT replication with multi-phase voting. | Baseline deterministic BFT, but not tailored to app-defined blockchain block formats. |
| Tendermint / CometBFT | Propose / prevote / precommit rounds with +2/3 thresholds. | Mature blockchain BFT comparison point for deterministic finality. |
| HotStuff | Leader-based partially synchronous BFT with linear communication and responsiveness goals. | Similar modern BFT design lineage. |
| Commonware Simplex | Simplex-inspired BFT with 2-hop block time, 3-hop finality, VRF, pluggable crypto, app-defined block format. | Directly used by Tempo for low-latency payment settlement. |

### Tempo vs Ethereum Block Structure

| Area | Ethereum baseline | Tempo difference |
| -- | -- | -- |
| Header | Canonical fields such as parent hash, state root, gas limit, gas used, timestamp, base fee. | `TempoHeader` wraps canonical `inner` header and adds `general_gas_limit`, `shared_gas_limit`, `timestamp_millis_part`, and activated consensus context. |
| Time | Seconds-level timestamp. | Full timestamp is `inner.timestamp * 1000 + timestamp_millis_part`. |
| Gas capacity | Single block gas limit. | General/non-payment cap plus shared gas reserved for validator subblocks. |
| Base fee | EIP-1559 base fee changes as a function of parent utilization and target gas. | Source code overrides `next_block_base_fee` to return the active Tempo hardfork's constant base fee; parent utilization is not used. |
| Consensus context | No Simplex context. | TIP-1031 commits epoch/view/parent view/proposer into the header once activated. |
| Body ordering | Standard transaction body. | Start-of-block system txs, proposer lane txs, remaining shared-gas txs, end-of-block system txs; Rewards Registry must be first. |

### Payment Lane Mechanism Architecture

```mermaid
flowchart TD
    A[Incoming tx pool] --> B{Payment classification}
    B -->|Payment| C[May use remaining payment capacity]
    B -->|Non-payment| D[Counts against general_gas_limit]
    D --> E{Within non-payment cap?}
    E -->|No| F[Skip or invalid for proposer lane]
    E -->|Yes| G[Include]
    C --> H{Within non_shared_gas_limit?}
    G --> H
    H -->|Yes| I[Execute and update regular block gas]
    H -->|No| J[Leave shared gas for validator subblocks]
    I --> K[Validate total gas, non-payment gas, shared gas]
```

TIP-1010 parameters:

| Parameter | Value | Function |
| -- | -- | -- |
| Total block gas | 500,000,000 | Overall block capacity. |
| Shared gas | 50,000,000 | Reserved for validator subblocks. |
| Non-shared gas | 450,000,000 | Proposer pool capacity. |
| General gas | 30,000,000 | Cap for non-payment proposer-lane transactions. |
| Guaranteed proposer payment capacity if general fills cap | 420,000,000 | `450M - 30M`. |

### Base Fee Source Resolution

The current Tempo source should be treated as the controlling source for WHI-305. It resolves the earlier conflict in favor of a hardfork-fixed base fee:

| Evidence | Source result | Implication |
| -- | -- | -- |
| Constants | `TEMPO_T0_BASE_FEE = 10_000_000_000`; `TEMPO_T1_BASE_FEE = 20_000_000_000`. | Base fee values are named constants. |
| Hardfork API | `TempoHardfork::base_fee()` returns T1 base fee for `is_t1()`, otherwise T0. | Base fee is selected by hardfork. |
| Chain spec override | `next_block_base_fee(&self, _parent, target_timestamp)` returns `tempo_hardfork_at(target_timestamp).base_fee()`. | Parent block utilization is ignored. |
| Block construction path | `next_evm_env` passes `chain_spec().next_block_base_fee(parent, attributes.timestamp)` into `EvmEnv::for_eth_next_block`. | New blocks get the hardfork-derived value. |
| Consensus validation | `validate_against_parent_eip1559_base_fee` is called with `TempoChainSpec`; a test rejects a T1 child header that uses the T0 base fee. | Headers must match the hardfork-derived base fee. |
| Transaction pool | Comment states: "Since Tempo has a constant base fee, priority never changes after insertion." | Pool ordering assumes base fee does not fluctuate. |

Fee model finding: Payment Lane has verified capacity differentiation, not a separate Payment Lane base-fee schedule. TIP-1010's `2 x 10^10` attodollars/gas value supports the stated ~0.1 cent TIP-20 transfer pricing target, and source review verifies that this is the T1+ protocol base fee. EIP-1559 transaction fields and `effective_gas_price` still exist, but they operate against the hardfork-fixed base fee and do not imply a utilization-adjusted base-fee curve.

TIP-1016 contains prose about a "base fee update rule" in its gas-accounting discussion. For WHI-305, treat that as lower-priority than the current runtime implementation above unless WHI-315 pins a later source commit showing a different `next_block_base_fee` implementation.

Payment classification is also moving: the current Payment Lane spec uses TIP-20 prefix checks, while Draft TIP-1045 formalizes an allow-list and empty-access-list rule for T5. WHI-315/316 should compare by protocol version.

### State Creation Cost Differences

| Operation | TIP-1000 / TIP-1016 result |
| -- | -- |
| New state element | TIP-1000 raises new zero-to-nonzero state creation to 250,000 gas; TIP-1016 splits costs into regular + state gas. |
| Account creation | 250,000 total gas when nonce first transitions 0 -> 1. |
| Contract creation | 500,000 upfront cost; TIP-1016 raises code storage to 2,500 gas/byte split as 200 regular + 2,300 state. |
| TIP-20 transfer to existing address | ~50,000 regular gas; TIP-1010 uses this to derive the ~20,000 TPS design target under a 500ms-block assumption. |
| TIP-20 transfer to new address | ~70,000 regular + 230,000 state gas; state gas is paid but excluded from block limits under TIP-1016. |

TIP-1016's highest-value implication is that it keeps state growth expensive without letting state creation consume payment block capacity. The docs estimate new-account transfer capacity improves from ~1,700 transfers/block without exemption to ~7,150 transfers/block with the reservoir model, while existing-account transfers remain ~10,000 transfers/block.

### Comparison with Mantle Consensus / Block Production

| Dimension | Tempo | Mantle | Note |
| -- | -- | -- | -- |
| Core model | Purpose-built L1 with Simplex BFT validators. | OP Stack-derived rollup with sequencer, batcher, proposer/prover, and Ethereum settlement. | Verified. |
| Block producer | Distributed validator proposer/leader selected by VRF. | Sequencer accepts transactions and produces rollup blocks; sequencer nodes are not open in docs. | Verified. |
| Finality path | Direct deterministic BFT finality. | Sequencer inclusion -> batching/DA -> proof/state submission -> L1 verification/finalization. | Exact user-facing finality is \[NEEDS VERIFICATION\]. |
| DA | Native Tempo block data in reviewed docs. | Docs include EigenDA language and newer Ethereum blobs migration language. | \[NEEDS VERIFICATION\] for target snapshot. |
| Payment priority | Consensus-enforced non-payment gas cap. | No official dedicated payment lane found; Mantle docs describe private tx pool ordering by base/priority fee. | \[NEEDS VERIFICATION\] if roadmap/source says otherwise. |
| Fees | Hardfork-fixed Tempo base fee, EIP-1559 tx fields, no separate verified Payment Lane fee curve. | Arsia docs: L2 execution fee + L1 data fee + operator fee, dynamic EIP-1559, DA-footprint-aware block management. | Tempo source verified at commit `496fbbd7`; Mantle Arsia verified from docs. |

## Mantle Relevance Notes

Could Mantle implement Payment Lanes or priority blockspace?

* Soft sequencer prioritization is plausible but weaker than Tempo's design. Tempo's lane is a block validity / gas accounting invariant, not merely a mempool ordering rule. This Mantle feasibility claim is \[NEEDS VERIFICATION\] because Mantle source was not reviewed.
* A Tempo-equivalent Mantle design would need payment classification, lane gas accounting, fee-estimation semantics, and enforcement through OP Stack derivation/proof rules or another auditable mechanism.
* Current Mantle docs do not show an official dedicated payment lane. They show a private tx pool and transaction processing by base fee / priority fee.

Layer table for WHI-316 recommendation scoring:

| Layer | Example implementation | Guarantee strength | Equivalent to Tempo Payment Lane? |
| -- | -- | -- | -- |
| Application / ecosystem level | App-specific priority queues, payout batchers, preferred relayers. | Helps selected workflows but does not constrain block production. | No. Useful product tooling, not protocol blockspace. |
| Middleware / ops-level sequencer policy | Sequencer sorts or reserves capacity for payment-shaped transactions by local policy. | Better UX if honored, but weaker because users must trust sequencer operations and policy continuity. | Partial. Easier to ship, weaker guarantee. |
| Protocol-level derivation / proof-enforced rule | OP Stack derivation, validity/fault proof, or block-validity rules reject blocks that violate payment lane gas accounting. | Strongest; makes lane behavior auditable/enforceable. | Closest to Tempo. Highest engineering and governance cost. |

How does OP Stack's sequencer model compare?

* Tempo distributes block production across BFT validators; Mantle centralizes L2 block production in sequencer infrastructure, with Ethereum settlement/proving downstream.
* Tempo finality is direct and deterministic on its chain. Mantle finality must distinguish sequencer inclusion from DA/proof/L1 finalization.
* For WHI-315: include a version-pinned Mantle DA row. Do not use "EigenDA" as a timeless current fact.
* For WHI-316: the product question is whether a Mantle priority lane is an app/ecosystem queue, a soft sequencer policy, or a protocol-level derivation/proof-enforced rule.

## Source Registry

| # | URL | Description | Key Data Extracted |
| -- | -- | -- | -- |
| 1 | [https://docs.tempo.xyz/llms.txt](https://docs.tempo.xyz/llms.txt) | Tempo docs index | Relevant protocol docs and TIP pages. |
| 2 | [https://docs.tempo.xyz/protocol/blockspace/consensus.md](https://docs.tempo.xyz/protocol/blockspace/consensus.md) | Consensus docs | Simplex BFT, ~600ms blocks, finality, validator set, BFT thresholds. |
| 3 | [https://docs.rs/commonware-consensus/0.0.65/commonware_consensus/simplex/](https://docs.rs/commonware-consensus/0.0.65/commonware_consensus/simplex/) | Commonware Simplex docs | 2-hop block time, 3-hop finalization, VRF, app-defined block format. |
| 4 | [https://tempo.xyz/blog/tempo-commonware](https://tempo.xyz/blog/tempo-commonware) | Tempo x Commonware blog | Commonware adoption and <250ms as future target. |
| 5 | [https://corporate.visa.com/en/sites/visa-perspectives/newsroom/visa-tempo-network-validator.html](https://corporate.visa.com/en/sites/visa-perspectives/newsroom/visa-tempo-network-validator.html) | Visa validator announcement | Visa/Stripe/Zodia as first external validators. |
| 6 | [https://docs.tempo.xyz/protocol/blockspace/overview.md](https://docs.tempo.xyz/protocol/blockspace/overview.md) | Blockspace overview | Header fields, body ordering, system transactions. |
| 7 | [https://docs.tempo.xyz/protocol/blockspace/payment-lane-specification.md](https://docs.tempo.xyz/protocol/blockspace/payment-lane-specification.md) | Payment Lane spec | Payment classification and non-payment gas cap. |
| 8 | [https://docs.tempo.xyz/protocol/tips/tip-1000.md](https://docs.tempo.xyz/protocol/tips/tip-1000.md) | TIP-1000 | State-creation cost increases. |
| 9 | [https://docs.tempo.xyz/protocol/tips/tip-1010.md](https://docs.tempo.xyz/protocol/tips/tip-1010.md) | TIP-1010 | Mainnet gas parameters, payment capacity, 20k TPS target arithmetic, T1 base-fee target. |
| 10 | [https://docs.tempo.xyz/protocol/tips/tip-1016.md](https://docs.tempo.xyz/protocol/tips/tip-1016.md) | TIP-1016 | Reservoir model and state-gas exemption; prose mentions base-fee update rule but current source overrides runtime base-fee selection. |
| 11 | [https://docs.tempo.xyz/protocol/tips/tip-1031.md](https://docs.tempo.xyz/protocol/tips/tip-1031.md) | TIP-1031 | Header consensus context. |
| 12 | [https://tips.sh/1045](https://tips.sh/1045) | TIP-1045 Draft | Future allow-list payment classification. |
| 13 | [https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/primitives/src/header.rs#L7-L58](https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/primitives/src/header.rs#L7-L58) | Tempo source | Header/context implementation. |
| 14 | [https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/payload/builder/src/lib.rs#L303-L309](https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/payload/builder/src/lib.rs#L303-L309) | Tempo source | Shared/non-shared/general gas calculation. |
| 15 | [https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/payload/builder/src/lib.rs#L480-L535](https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/payload/builder/src/lib.rs#L480-L535) | Tempo source | Builder lane enforcement. |
| 16 | [https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/chainspec/src/constants.rs#L14-L29](https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/chainspec/src/constants.rs#L14-L29) | Tempo source | T0/T1 base fee constants. |
| 17 | [https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/chainspec/src/hardfork.rs#L196-L208](https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/chainspec/src/hardfork.rs#L196-L208) | Tempo source | `TempoHardfork::base_fee()` hardfork-derived base fee. |
| 18 | [https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/chainspec/src/spec.rs#L322-L324](https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/chainspec/src/spec.rs#L322-L324) | Tempo source | `next_block_base_fee` ignores parent utilization and returns active hardfork base fee. |
| 19 | [https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/evm/src/lib.rs#L174-L179](https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/evm/src/lib.rs#L174-L179) | Tempo source | Block construction uses `next_block_base_fee`. |
| 20 | [https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/consensus/src/lib.rs#L128-L132](https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/consensus/src/lib.rs#L128-L132) | Tempo source | Header validation calls base-fee validation against Tempo chain spec. |
| 21 | [https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/consensus/src/lib.rs#L719-L751](https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/consensus/src/lib.rs#L719-L751) | Tempo source test | Wrong T1 base fee is rejected as `BaseFeeDiff`. |
| 22 | [https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/transaction-pool/src/tt_2d_pool.rs#L76-L80](https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/transaction-pool/src/tt_2d_pool.rs#L76-L80) | Tempo source | Transaction pool assumes constant base fee. |
| 23 | [https://docs.mantle.xyz/network/system-information/off-chain-system/node-introduction.md](https://docs.mantle.xyz/network/system-information/off-chain-system/node-introduction.md) | Mantle node docs | Sequencer/batcher/proposer roles. |
| 24 | [https://docs.mantle.xyz/network/for-node-operators/network-roles.md](https://docs.mantle.xyz/network/for-node-operators/network-roles.md) | Mantle roles | Sequencer/proposer/batcher/DA nodes not open. |
| 25 | [https://docs.mantle.xyz/network/system-information/transaction-lifecycle.md](https://docs.mantle.xyz/network/system-information/transaction-lifecycle.md) | Mantle lifecycle | Blobs, proving, L1 finalization path. |
| 26 | [https://docs.mantle.xyz/network/for-developers/the-differences-between-mantle-op-stack-and-ethereum.md](https://docs.mantle.xyz/network/for-developers/the-differences-between-mantle-op-stack-and-ethereum.md) | Mantle OP Stack differences | OP Stack basis and EigenDA language. |
| 27 | [https://docs.mantle.xyz/network/introduction/updated-notices/migration-of-data-availability-to-ethereum-blobs.md](https://docs.mantle.xyz/network/introduction/updated-notices/migration-of-data-availability-to-ethereum-blobs.md) | Mantle DA migration | EigenDA-to-blobs migration caveat. |
| 28 | [https://docs.mantle.xyz/network/introduction/whats-new-in-mantle-v2-arsia.md](https://docs.mantle.xyz/network/introduction/whats-new-in-mantle-v2-arsia.md) | Mantle Arsia | Modular fee model, dynamic EIP-1559, OP Stack alignment. |

## Confidence Assessment

* ✅ Verified — Tempo uses Simplex BFT via Commonware with deterministic finalized-block semantics.
* ✅ Verified — Tempo docs support ~600ms block production; <250ms should not be stated as current production without more evidence.
* ✅ Verified — Tempo starts permissioned/institutional and has a path toward permissionless validation.
* ✅ Verified — Visa/Stripe/Zodia are first external validators.
* ✅ Verified — Tempo block headers and source include lane gas fields and consensus context.
* ✅ Verified — Payment Lanes are capacity/gas-limit enforcement, not a separate verified fee curve.
* ✅ Verified — Tempo current source uses a hardfork-fixed base fee: T0 = `10_000_000_000`, T1+ = `20_000_000_000` attodollars/gas; `next_block_base_fee` ignores parent utilization.
* ✅ Verified — Tempo supports EIP-1559 transaction fields/effective gas price calculation, but that is distinct from dynamic protocol base-fee adjustment.
* ✅ Verified — TIP-1010 gas parameters support the stated ~20k TPS design-target arithmetic under a 500ms assumption.
* ✅ Verified — TIP-1000/TIP-1016 combine state-growth deterrence with state-gas exemption from block limits.
* ✅ Verified — Mantle is OP Stack-derived and sequencer-based.
* ⚠️ Inferred — Mantle could implement soft priority lanes at sequencer policy level, but matching Tempo's guarantee likely requires protocol-level enforcement.
* ❓ Uncertain — Current active status of TIP-1045 payment classification.
* ❓ Uncertain — Exact Mantle DA mode for the WHI-315 comparison snapshot.
* ❓ Uncertain — Full Tempo validator admission/removal/slashing process.

## Open Questions

* \[NEEDS VERIFICATION\] Which Tempo protocol version should the final report use for payment classification: prefix-based spec or TIP-1045 allow-list?
* \[NEEDS VERIFICATION\] What is Tempo mainnet's exact active validator count and full current validator roster?
* \[NEEDS VERIFICATION\] What is the formal validator admission/removal/slashing process and path to permissionless validation?
* \[NEEDS VERIFICATION\] Is <250ms finality only a roadmap target, or has it been achieved in a verifiable environment?
* \[NEEDS VERIFICATION\] Does Payment Lane have any separate fee/priority-tip behavior beyond shared fixed-base-fee mechanics and capacity eligibility?
* \[NEEDS VERIFICATION\] Is Mantle currently EigenDA, Ethereum blobs, or in migration for the comparison snapshot?
* \[NEEDS VERIFICATION\] For WHI-316, should a Mantle priority lane be modeled as an app/ecosystem queue, sequencer policy, derivation rule, or proof-enforced validity rule?
* \[NEEDS VERIFICATION\] The Sub-block Specification referenced by TIP-1010 was not separately reviewed; shared gas and validator subblocks may need a follow-up pass.
