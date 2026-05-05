# [Section] TIP Governance, Network Upgrades & Engineering Velocity

## Section 1: Executive Summary

Tempo shows a fast but highly controlled protocol evolution model: TIP-0000 defines an internal, review-gated TIP lifecycle from draft through mainnet activation, while the node docs state a monthly hardfork cadence with testnet-first rollout and mainnet lead-time windows. [Source: https://docs.tempo.xyz/protocol/tips/tip-0000.md](https://docs.tempo.xyz/protocol/tips/tip-0000.md); [Source: https://docs.tempo.xyz/guide/node/upgrade-cadence.md](https://docs.tempo.xyz/guide/node/upgrade-cadence.md)

The verified public-chain state as of 2026-05-04 is T3 active on mainnet; T2 and T3 are confirmed by upgrade docs, RPC fork schedule, and local chainspec, while T4 is only verified as a Draft meta TIP with no official activation timestamp found. [Source: https://docs.tempo.xyz/protocol/upgrades/t2.md](https://docs.tempo.xyz/protocol/upgrades/t2.md); [Source: https://docs.tempo.xyz/protocol/upgrades/t3.md](https://docs.tempo.xyz/protocol/upgrades/t3.md); [Source: https://docs.tempo.xyz/protocol/rpc.md](https://docs.tempo.xyz/protocol/rpc.md); [Source: https://docs.tempo.xyz/protocol/tips/tip-1046.md](https://docs.tempo.xyz/protocol/tips/tip-1046.md); Source: local code, /Users/whisker/Work/src/networks/tempo/tempo/crates/chainspec/src/genesis/presto.json

## Section 2: Source Map / Key Findings

### Key Findings

* TIP-0000 defines a lifecycle of `Draft -> In Review -> Ready for Consideration -> Approved/Backlog/Rejected -> Scheduled -> Testnet -> Mainnet`, and explicitly says external TIP submissions are not accepted at this time. [Source: https://docs.tempo.xyz/protocol/tips/tip-0000.md](https://docs.tempo.xyz/protocol/tips/tip-0000.md)
* TIP review is engineering-led and risk-gated: a draft needs problem/design/assumptions/alternatives/threat model/tooling impact/success criteria, stakeholder review, engineering review, security review, implications review, and engineering/research/security approval before network-upgrade-call consideration. [Source: https://docs.tempo.xyz/protocol/tips/tip-0000.md](https://docs.tempo.xyz/protocol/tips/tip-0000.md)
* Tempo documents a monthly upgrade cadence: testnet activation is announced at least 3 days ahead, mainnet activation at least 7 days ahead, and mainnet typically follows testnet by about one week. [Source: https://docs.tempo.xyz/guide/node/upgrade-cadence.md](https://docs.tempo.xyz/guide/node/upgrade-cadence.md)
* T2 mainnet activation is documented for March 31, 2026 at timestamp `1774965600`; T2 included compound transfer policies, TIP-20 permit support, Validator Config V2, and TIP-1036 security/audit hardening. [Source: https://docs.tempo.xyz/protocol/upgrades/t2.md](https://docs.tempo.xyz/protocol/upgrades/t2.md); [Source: https://docs.tempo.xyz/guide/node/network-upgrades.md](https://docs.tempo.xyz/guide/node/network-upgrades.md)
* T3 mainnet activation is documented for April 27, 2026 at timestamp `1777298400`; T3 included enhanced access keys, signature verification precompile, and TIP-20 virtual addresses. [Source: https://docs.tempo.xyz/protocol/upgrades/t3.md](https://docs.tempo.xyz/protocol/upgrades/t3.md); [Source: https://docs.tempo.xyz/guide/node/network-upgrades.md](https://docs.tempo.xyz/guide/node/network-upgrades.md)
* `tempo_forkSchedule` currently reports mainnet `active: "T3"`, with T0/T1/T1A/T1B/T1C/T2/T3 in the schedule and no T4 entry. [Source: https://docs.tempo.xyz/protocol/rpc.md](https://docs.tempo.xyz/protocol/rpc.md); live RPC call to https://rpc.tempo.xyz on 2026-05-04
* `tips.sh` lists 52 visible TIP variants on 2026-05-04: Draft 33, In Review 3, Approved 5, Testnet 4, Mainnet 6, Backlog 1. [Source: https://tips.sh/](https://tips.sh/)
* The visible Draft/Approved pipeline clusters around stablecoin DEX routing, address/policy controls, MPP/channel escrow, payment classification, admin/access-key hardening, and transaction signing improvements. [Source: https://tips.sh/](https://tips.sh/)
* Tempo's public mainnet announcement is dated March 18, 2026, while local chainspec has earlier T0/T1 activation timestamps; treat March 18 as public/mainnet availability rather than chainspec genesis. [Source: https://tempo.xyz/blog/mainnet](https://tempo.xyz/blog/mainnet); Source: local code, /Users/whisker/Work/src/networks/tempo/tempo/crates/chainspec/src/genesis/presto.json
* Ethereum's EIP process is public/community-facing, with authors responsible for consensus-building and editors handling administrative/editorial work; this differs from Tempo's current internal-only TIP intake. [Source: https://eips.ethereum.org/EIPS/eip-1](https://eips.ethereum.org/EIPS/eip-1); [Source: https://docs.tempo.xyz/protocol/tips/tip-0000.md](https://docs.tempo.xyz/protocol/tips/tip-0000.md)
* Mantle MIPs are token-holder governance artifacts introduced as forum discussions, voted by delegated $MNT holders through Snapshot, and mostly implemented off-chain after ratification; this differs from Tempo's protocol-spec-to-upgrade pipeline. [Source: https://docs.mantle.xyz/governance/introduction/overview.md](https://docs.mantle.xyz/governance/introduction/overview.md); [Source: https://docs.mantle.xyz/governance/parameters/governance.md](https://docs.mantle.xyz/governance/parameters/governance.md)

### Source Registry

| \# | URL / Source | Description | Key Data Extracted |
| -- | -- | -- | -- |
| 1 | [https://docs.tempo.xyz/llms.txt](https://docs.tempo.xyz/llms.txt) | Official Tempo docs index | Confirmed relevant docs for TIPs, upgrades, payment lanes, fees, transactions, zones. |
| 2 | [https://docs.tempo.xyz/protocol/tips/tip-0000.md](https://docs.tempo.xyz/protocol/tips/tip-0000.md) | TIP process | Lifecycle, review gates, internal-only submissions, approvals, network upgrade call. |
| 3 | [https://tips.sh/](https://tips.sh/) | Current visible TIP list | 52 visible TIP variants and current status distribution on 2026-05-04. |
| 4 | [https://docs.tempo.xyz/guide/node/upgrade-cadence.md](https://docs.tempo.xyz/guide/node/upgrade-cadence.md) | Upgrade cadence | Monthly hardfork cadence, testnet/mainnet lead times, release priority categories. |
| 5 | [https://docs.tempo.xyz/guide/node/network-upgrades.md](https://docs.tempo.xyz/guide/node/network-upgrades.md) | Node upgrade timeline | T2/T3 releases, activation dates, release priorities, patch releases. |
| 6 | [https://docs.tempo.xyz/protocol/upgrades/t2.md](https://docs.tempo.xyz/protocol/upgrades/t2.md) | T2 upgrade page | T2 feature bundle and activation timestamps. |
| 7 | [https://docs.tempo.xyz/protocol/upgrades/t3.md](https://docs.tempo.xyz/protocol/upgrades/t3.md) | T3 upgrade page | T3 feature bundle, breaking changes, SDK compatibility, activation timestamps. |
| 8 | [https://docs.tempo.xyz/protocol/tips/tip-1046.md](https://docs.tempo.xyz/protocol/tips/tip-1046.md) | T4 meta TIP | T4 hardening bundle is specified as Draft; no activation date in page. |
| 9 | [https://docs.tempo.xyz/protocol/rpc.md](https://docs.tempo.xyz/protocol/rpc.md) | Tempo RPC reference | `tempo_forkSchedule` fields and example schedule; live RPC also returned T3 active. |
| 10 | [https://tempo.xyz/blog/mainnet](https://tempo.xyz/blog/mainnet) | Public mainnet announcement | March 18, 2026 public mainnet availability and MPP launch context. |
| 11 | Local code: `/Users/whisker/Work/src/networks/tempo/tempo/crates/chainspec/src/genesis/presto.json` | Mainnet chainspec | `t2Time: 1774965600`, `t3Time: 1777298400`, no `t4Time`. |
| 12 | Local code: `/Users/whisker/Work/src/networks/tempo/tempo/crates/chainspec/src/spec.rs` | Fork logic tests | Mainnet and Moderato tests assert latest fork is T3 at max timestamp. |
| 13 | Local code: `/Users/whisker/Work/src/networks/tempo/tempo/crates/chainspec/src/hardfork.rs` | Fork activation mappings | Mainnet/Moderato T4 activation timestamp returns `None`. |
| 14 | Local git in `/Users/whisker/Work/src/networks/tempo/tempo`, branch `main`, HEAD `496fbbd7` | Engineering activity signal | 342 commits on `main` since 2026-03-18; 1370 commits across all refs since 2026-03-18. |
| 15 | [https://eips.ethereum.org/EIPS/eip-1](https://eips.ethereum.org/EIPS/eip-1) | Ethereum EIP process | EIP purpose, public author/champion role, EIP editors, AllCoreDevs coordination. |
| 16 | [https://docs.mantle.xyz/governance/introduction/overview.md](https://docs.mantle.xyz/governance/introduction/overview.md) | Mantle governance overview | MIPs authorize changes; forum feedback then Snapshot vote; implementation can be on/off-chain. |
| 17 | [https://docs.mantle.xyz/governance/parameters/governance.md](https://docs.mantle.xyz/governance/parameters/governance.md) | Mantle governance parameters | Off-chain governance, Snapshot, delegation, 200k MNT proposal threshold, 7-day vote, 100M MNT quorum. |
| 18 | [https://docs.mantle.xyz/governance/guidance/g0001.md](https://docs.mantle.xyz/governance/guidance/g0001.md) | Mantle governance guidance | Ordinary governance process spans 2-4 weeks, minimum 7-day forum and 7-day vote. |
| 19 | [https://docs.mantle.xyz/network/for-node-operators/network-updates/changelogs/mantle-v2-v1.5.4-arsia-upgrade.md](https://docs.mantle.xyz/network/for-node-operators/network-updates/changelogs/mantle-v2-v1.5.4-arsia-upgrade.md) | Mantle Arsia release | Mainnet Arsia activation on April 22, 2026 and required node upgrade. |
| 20 | [https://docs.mantle.xyz/network/introduction/updated-notices/arsia-upgrade-mantles-new-fee-model-and-op-stack-alignment.md](https://docs.mantle.xyz/network/introduction/updated-notices/arsia-upgrade-mantles-new-fee-model-and-op-stack-alignment.md) | Mantle Arsia overview | Compression-based fee model, operator fee, dynamic EIP-1559 params, OP Stack alignment. |

## Section 3: Detailed Findings / Technical Deep Dive

### TIP Governance Process

Tempo's current governance process is not a public DAO proposal process; TIP-0000 says external TIP submissions are not accepted at this time. [Source: https://docs.tempo.xyz/protocol/tips/tip-0000.md](https://docs.tempo.xyz/protocol/tips/tip-0000.md)

A TIP begins with an owner, a `tip/xxxx` branch, a draft PR, and a complete specification containing problem statement, design, assumptions, alternatives, threat model, tooling/user impact, and success criteria. [Source: https://docs.tempo.xyz/protocol/tips/tip-0000.md](https://docs.tempo.xyz/protocol/tips/tip-0000.md)

Formal review requires stakeholder review, evidence that the problem is worth solving now, engineering feasibility/robustness review, security review, implications review for tooling/integrators/partners, and engineering/research/security approval. [Source: https://docs.tempo.xyz/protocol/tips/tip-0000.md](https://docs.tempo.xyz/protocol/tips/tip-0000.md)

A network upgrade call decides whether a `Ready for Consideration` TIP becomes Approved, Backlog, or Rejected, and Approved TIPs only become Scheduled when capacity, target upgrade, timing rationale, and implementation-ready spec are all present. [Source: https://docs.tempo.xyz/protocol/tips/tip-0000.md](https://docs.tempo.xyz/protocol/tips/tip-0000.md)

### TIP Status Distribution, 2026-05-04

Source: `tips.sh` visible list on 2026-05-04. [Source: https://tips.sh/](https://tips.sh/)

| Status | Count | Notes |
| -- | -- | -- |
| Draft | 33 | Most pipeline work remains early-stage. |
| In Review | 3 | Includes TIP-1036 even though T2 docs say the T2 hardfork included TIP-1036; status synchronization needs review. |
| Approved | 5 | Includes TIP-0000-1, TIP-1016-1, TIP-1016-2, TIP-1031, TIP-1033-2. |
| Testnet | 4 | Includes T3-related TIPs and TIP-1038 even though RPC reports T3 active on mainnet; status synchronization needs review. |
| Mainnet | 6 | Includes TIP-1000, TIP-1004, TIP-1009, TIP-1010, TIP-1015, TIP-1017. |
| Backlog | 1 | TIP-1016 base variant. |
| Total | 52 | Count is source-date-specific and should not be treated as fixed. |

### Network Upgrade Timeline

| Milestone | Verified activation / status | Evidence |
| -- | -- | -- |
| Public mainnet availability | March 18, 2026 blog announcement says public RPC endpoints are available. | [Source: https://tempo.xyz/blog/mainnet](https://tempo.xyz/blog/mainnet) |
| T2 Moderato | March 26, 2026 16:00 CET, timestamp `1774537200`. | [Source: https://docs.tempo.xyz/protocol/upgrades/t2.md](https://docs.tempo.xyz/protocol/upgrades/t2.md) |
| T2 Presto | March 31, 2026 16:00 CEST, timestamp `1774965600`. | [Source: https://docs.tempo.xyz/protocol/upgrades/t2.md](https://docs.tempo.xyz/protocol/upgrades/t2.md); Source: local code, crates/chainspec/src/genesis/presto.json |
| T3 Moderato | April 21, 2026 16:00 CEST, timestamp `1776780000`. | [Source: https://docs.tempo.xyz/protocol/upgrades/t3.md](https://docs.tempo.xyz/protocol/upgrades/t3.md); Source: local code, crates/chainspec/src/genesis/moderato.json |
| T3 Presto | April 27, 2026 16:00 CEST, timestamp `1777298400`; live RPC reports T3 active. | [Source: https://docs.tempo.xyz/protocol/upgrades/t3.md](https://docs.tempo.xyz/protocol/upgrades/t3.md); [Source: https://docs.tempo.xyz/protocol/rpc.md](https://docs.tempo.xyz/protocol/rpc.md); Source: local code, crates/chainspec/src/genesis/presto.json |
| T4 | Draft meta TIP exists; no activation date found in network-upgrades page, RPC fork schedule, or local Presto chainspec. | [Source: https://docs.tempo.xyz/protocol/tips/tip-1046.md](https://docs.tempo.xyz/protocol/tips/tip-1046.md); [Source: https://docs.tempo.xyz/protocol/rpc.md](https://docs.tempo.xyz/protocol/rpc.md); Source: local code, crates/chainspec/src/hardfork.rs |

Measured against the March 18 public mainnet announcement, T2 mainnet activated 13 days later and T3 mainnet activated 40 days later; measured from T2 to T3, mainnet hardfork spacing was 27 days. [Source: https://tempo.xyz/blog/mainnet](https://tempo.xyz/blog/mainnet); [Source: https://docs.tempo.xyz/protocol/upgrades/t2.md](https://docs.tempo.xyz/protocol/upgrades/t2.md); [Source: https://docs.tempo.xyz/protocol/upgrades/t3.md](https://docs.tempo.xyz/protocol/upgrades/t3.md)

### Upcoming Feature Roadmap From Draft / Approved TIPs

The visible Draft/Approved pipeline points to a roadmap shaped by payments, issuer controls, stablecoin liquidity, and transaction/account UX. [Source: https://tips.sh/](https://tips.sh/)

| TIP | Current visible status | Roadmap signal | Confidence |
| -- | -- | -- | -- |
| TIP-1027-1 / TIP-1027-2 StablecoinDEX Swap-and-Send | Draft | Stablecoin swap plus payment delivery flow. | ⚠️ Inferred from title/status. [Source: https://tips.sh/](https://tips.sh/) |
| TIP-1028-1 / -2 / -3 Address-Level Receive Policies | Draft | More granular receive-side payment controls. | ⚠️ Inferred from title/status. [Source: https://tips.sh/](https://tips.sh/) |
| TIP-1033-1 / TIP-1033-2 Two-Hop FeeAMM Routing | Draft / Approved | More robust fee-token conversion paths. | ⚠️ Inferred from title/status. [Source: https://tips.sh/](https://tips.sh/) |
| TIP-1034-1 / TIP-1034-2 TIP-20 Channel Escrow Precompile | Draft | Likely related to payment-channel/session settlement for MPP, but exact MPP linkage needs TIP-body verification. | ❓ \[NEEDS VERIFICATION\] [Source: https://tips.sh/](https://tips.sh/); [Source: https://docs.tempo.xyz/learn/tempo/machine-payments.md](https://docs.tempo.xyz/learn/tempo/machine-payments.md) |
| TIP-1045 Payment Transaction Classification | Draft | Expansion/refinement of payment-lane eligibility logic. | ⚠️ Inferred from title/status. [Source: https://tips.sh/](https://tips.sh/); [Source: https://docs.tempo.xyz/protocol/blockspace/payment-lane-specification.md](https://docs.tempo.xyz/protocol/blockspace/payment-lane-specification.md) |
| TIP-1049 Admin Access Keys | Draft | More account/key management for operational payment workflows. | ⚠️ Inferred from title/status. [Source: https://tips.sh/](https://tips.sh/) |
| TIP-1050 P384 and SHA-384 Extension | Draft | Broader enterprise/WebAuthn signature compatibility. | ⚠️ Inferred from title/status. [Source: https://tips.sh/](https://tips.sh/); [Source: https://docs.tempo.xyz/protocol/transactions/spec-tempo-transaction.md](https://docs.tempo.xyz/protocol/transactions/spec-tempo-transaction.md) |
| TIP-1051 EIP-712 Signing for Tempo Transactions and Key Authorizations | Draft | Better wallet/developer signing ergonomics. | ⚠️ Inferred from title/status. [Source: https://tips.sh/](https://tips.sh/); [Source: https://docs.tempo.xyz/protocol/transactions/spec-tempo-transaction.md](https://docs.tempo.xyz/protocol/transactions/spec-tempo-transaction.md) |

TIP-1043 / Block Access Lists was not found in the reviewed official sources and should remain \[NEEDS VERIFICATION\]. [Source: https://tips.sh/](https://tips.sh/); [Source: https://docs.tempo.xyz/llms.txt](https://docs.tempo.xyz/llms.txt)

### Engineering Velocity Assessment

Tempo's official upgrade cadence target is monthly protocol upgrades, and the verified T2-to-T3 mainnet interval was 27 days. [Source: https://docs.tempo.xyz/guide/node/upgrade-cadence.md](https://docs.tempo.xyz/guide/node/upgrade-cadence.md); [Source: https://docs.tempo.xyz/protocol/upgrades/t2.md](https://docs.tempo.xyz/protocol/upgrades/t2.md); [Source: https://docs.tempo.xyz/protocol/upgrades/t3.md](https://docs.tempo.xyz/protocol/upgrades/t3.md)

Tempo also publishes patch releases between hardforks for security, performance, and non-consensus fixes, with priority categories of Required, Recommended, and RPC only. [Source: https://docs.tempo.xyz/guide/node/upgrade-cadence.md](https://docs.tempo.xyz/guide/node/upgrade-cadence.md); [Source: https://docs.tempo.xyz/guide/node/network-upgrades.md](https://docs.tempo.xyz/guide/node/network-upgrades.md)

Local git activity is high but should be treated as a rough activity signal, not a clean shipping metric: on branch `main` at HEAD `496fbbd7`, `git rev-list --count --since=2026-03-18 HEAD` returned 342 commits and `git rev-list --count --since=2026-03-18 --all` returned 1370 commits. [Source: local git, /Users/whisker/Work/src/networks/tempo/tempo]

## Section 4: Tempo Design Essence

Tempo's governance design is closer to an engineering RFC and release-train system than to token-holder governance: a proposal needs a named owner, review evidence, explicit threat modeling, security review, and upgrade-call scheduling before it ships. [Source: https://docs.tempo.xyz/protocol/tips/tip-0000.md](https://docs.tempo.xyz/protocol/tips/tip-0000.md)

The upgrade mechanism is operator-aware: hardforks activate on testnet first, public docs specify lead times, and releases carry operational priority labels. [Source: https://docs.tempo.xyz/guide/node/upgrade-cadence.md](https://docs.tempo.xyz/guide/node/upgrade-cadence.md); [Source: https://docs.tempo.xyz/guide/node/network-upgrades.md](https://docs.tempo.xyz/guide/node/network-upgrades.md)

The roadmap visible through Draft/Approved TIPs is not generic EVM maintenance; it is concentrated around stablecoin payment execution, fee conversion, policy/compliance controls, key management, and payment-specific transaction classification. [Source: https://tips.sh/](https://tips.sh/); [Source: https://docs.tempo.xyz/protocol/blockspace/payment-lane-specification.md](https://docs.tempo.xyz/protocol/blockspace/payment-lane-specification.md); [Source: https://docs.tempo.xyz/protocol/fees/spec-fee.md](https://docs.tempo.xyz/protocol/fees/spec-fee.md)

## Section 5: EVM / Mantle Implications / Mantle Relevance Notes

### Ethereum EIP Comparison

Ethereum EIPs are public design documents for the Ethereum community, and the EIP author/champion is responsible for building community consensus and documenting dissent. [Source: https://eips.ethereum.org/EIPS/eip-1](https://eips.ethereum.org/EIPS/eip-1)

Ethereum's process separates authors, EIP editors, and Ethereum Core Developers; editors assign numbers and merge properly formatted EIPs but do not pass technical judgment, while Core EIPs are coordinated through AllCoreDevs rough consensus. [Source: https://eips.ethereum.org/EIPS/eip-1](https://eips.ethereum.org/EIPS/eip-1)

Tempo currently has a narrower, internal-only proposal intake but more explicit internal engineering/security/research gates before scheduling. [Source: https://docs.tempo.xyz/protocol/tips/tip-0000.md](https://docs.tempo.xyz/protocol/tips/tip-0000.md); [Source: https://eips.ethereum.org/EIPS/eip-1](https://eips.ethereum.org/EIPS/eip-1)

### Mantle MIP Comparison

Mantle MIPs are a token-holder governance mechanism: MIPs are introduced as forum discussions, revised after community feedback, then ratified by delegated $MNT holders through the Governance Module. [Source: https://docs.mantle.xyz/governance/introduction/overview.md](https://docs.mantle.xyz/governance/introduction/overview.md); [Source: https://docs.mantle.xyz/governance/parameters/governance.md](https://docs.mantle.xyz/governance/parameters/governance.md)

Mantle governance is primarily off-chain: Snapshot votes do not automatically execute code updates or treasury actions, and current implementation is mostly handled off-chain by core contributor teams. [Source: https://docs.mantle.xyz/governance/parameters/governance.md](https://docs.mantle.xyz/governance/parameters/governance.md)

Mantle's guidance says ordinary governance spans 2-4 weeks with at least a 7-day forum discussion and 7-day governance vote, which is slower than Tempo's documented monthly hardfork train for purely technical protocol changes. [Source: https://docs.mantle.xyz/governance/guidance/g0001.md](https://docs.mantle.xyz/governance/guidance/g0001.md); [Source: https://docs.tempo.xyz/guide/node/upgrade-cadence.md](https://docs.tempo.xyz/guide/node/upgrade-cadence.md)

Mantle has also shipped required network upgrades such as Arsia, which activated on Mantle Mainnet at timestamp `1776841200` on April 22, 2026 and required node operators to upgrade. [Source: https://docs.mantle.xyz/network/for-node-operators/network-updates/changelogs/mantle-v2-v1.5.4-arsia-upgrade.md](https://docs.mantle.xyz/network/for-node-operators/network-updates/changelogs/mantle-v2-v1.5.4-arsia-upgrade.md)

### Mantle Relevance Notes

Mantle should not copy Tempo's monthly cadence blindly; the relevant lesson is the combination of explicit scope, status, lead-time communication, fork schedule visibility, and post-activation source-of-truth docs. [Source: https://docs.tempo.xyz/protocol/tips/tip-0000.md](https://docs.tempo.xyz/protocol/tips/tip-0000.md); [Source: https://docs.tempo.xyz/guide/node/upgrade-cadence.md](https://docs.tempo.xyz/guide/node/upgrade-cadence.md); [Source: https://docs.tempo.xyz/protocol/rpc.md](https://docs.tempo.xyz/protocol/rpc.md)

Mantle could benefit from a technical RFC/TIP-like layer for protocol changes that is separate from token-holder MIP authorization, because Mantle's official docs describe MIPs as broad governance authorization rather than detailed implementation specs. [Source: https://docs.mantle.xyz/governance/introduction/overview.md](https://docs.mantle.xyz/governance/introduction/overview.md); [Source: https://docs.mantle.xyz/governance/parameters/governance.md](https://docs.mantle.xyz/governance/parameters/governance.md)

For WHI-315, the comparison axis should separate governance legitimacy from engineering release mechanics: Mantle has token-holder authorization; Tempo has tighter internal engineering/research/security gating and a documented hardfork train. [Source: https://docs.mantle.xyz/governance/parameters/governance.md](https://docs.mantle.xyz/governance/parameters/governance.md); [Source: https://docs.tempo.xyz/protocol/tips/tip-0000.md](https://docs.tempo.xyz/protocol/tips/tip-0000.md)

## Section 6: Open Questions / Needs Verification / Confidence Assessment

### Confidence Assessment

* ✅ Verified: TIP-0000 lifecycle, review gates, and current internal-only submission policy. [Source: https://docs.tempo.xyz/protocol/tips/tip-0000.md](https://docs.tempo.xyz/protocol/tips/tip-0000.md)
* ✅ Verified: Monthly upgrade cadence and testnet/mainnet lead-time windows. [Source: https://docs.tempo.xyz/guide/node/upgrade-cadence.md](https://docs.tempo.xyz/guide/node/upgrade-cadence.md)
* ✅ Verified: T2 and T3 activation timestamps from docs, RPC, and local chainspec. [Source: https://docs.tempo.xyz/protocol/upgrades/t2.md](https://docs.tempo.xyz/protocol/upgrades/t2.md); [Source: https://docs.tempo.xyz/protocol/upgrades/t3.md](https://docs.tempo.xyz/protocol/upgrades/t3.md); [Source: https://docs.tempo.xyz/protocol/rpc.md](https://docs.tempo.xyz/protocol/rpc.md); Source: local code, crates/chainspec/src/genesis/presto.json
* ✅ Verified: T4 meta TIP exists as a Draft and local/source/RPC checks did not show a scheduled T4 activation. [Source: https://docs.tempo.xyz/protocol/tips/tip-1046.md](https://docs.tempo.xyz/protocol/tips/tip-1046.md); [Source: https://docs.tempo.xyz/protocol/rpc.md](https://docs.tempo.xyz/protocol/rpc.md); Source: local code, crates/chainspec/src/hardfork.rs
* ✅ Verified: Mantle governance parameters and Arsia mainnet upgrade facts from official Mantle docs. [Source: https://docs.mantle.xyz/governance/parameters/governance.md](https://docs.mantle.xyz/governance/parameters/governance.md); [Source: https://docs.mantle.xyz/network/for-node-operators/network-updates/changelogs/mantle-v2-v1.5.4-arsia-upgrade.md](https://docs.mantle.xyz/network/for-node-operators/network-updates/changelogs/mantle-v2-v1.5.4-arsia-upgrade.md)
* ⚠️ Inferred: Draft/Approved TIP roadmap direction from titles/statuses; exact feature semantics need individual TIP-body review for each item. [Source: https://tips.sh/](https://tips.sh/)
* ⚠️ Inferred: Commit counts indicate high activity but are not a normalized engineering productivity metric. [Source: local git, /Users/whisker/Work/src/networks/tempo/tempo]
* ❓ Uncertain: Whether `tips.sh` status labels lag behind network activation docs for some shipped items. \[NEEDS VERIFICATION\] [Source: https://tips.sh/](https://tips.sh/); [Source: https://docs.tempo.xyz/protocol/rpc.md](https://docs.tempo.xyz/protocol/rpc.md)

### Open Questions / Needs Verification

* \[NEEDS VERIFICATION\] T4 activation date and scope beyond TIP-1046; official docs, live RPC, and local Presto chainspec did not show a scheduled T4 activation on 2026-05-04. [Source: https://docs.tempo.xyz/protocol/tips/tip-1046.md](https://docs.tempo.xyz/protocol/tips/tip-1046.md); [Source: https://docs.tempo.xyz/protocol/rpc.md](https://docs.tempo.xyz/protocol/rpc.md); Source: local code, crates/chainspec/src/genesis/presto.json
* \[NEEDS VERIFICATION\] `tips.sh` status synchronization: T3-related items appear as Testnet while RPC reports T3 active on mainnet; TIP-1036 appears In Review while T2 docs say T2 included TIP-1036. [Source: https://tips.sh/](https://tips.sh/); [Source: https://docs.tempo.xyz/protocol/upgrades/t2.md](https://docs.tempo.xyz/protocol/upgrades/t2.md); [Source: https://docs.tempo.xyz/protocol/rpc.md](https://docs.tempo.xyz/protocol/rpc.md)
* \[NEEDS VERIFICATION\] TIP-1043 / Block Access Lists was not found in `tips.sh` or `llms.txt` during this pass. [Source: https://tips.sh/](https://tips.sh/); [Source: https://docs.tempo.xyz/llms.txt](https://docs.tempo.xyz/llms.txt)
* \[NEEDS VERIFICATION\] The exact design and production target for TIP-1034 Channel Escrow Precompile relative to MPP sessions should be verified from a TIP body or implementation PR. [Source: https://tips.sh/](https://tips.sh/); [Source: https://docs.tempo.xyz/learn/tempo/machine-payments.md](https://docs.tempo.xyz/learn/tempo/machine-payments.md)
* \[NEEDS VERIFICATION\] Local git commit counts should be normalized against merge strategy, generated commits, and branch naming before being used as a headline velocity metric. [Source: local git, /Users/whisker/Work/src/networks/tempo/tempo]

## Section 7: Inputs for WHI-315 / WHI-316

* WHI-315 should compare Tempo and Mantle on separate axes: proposal intake, technical review gates, public governance legitimacy, hardfork scheduling, operator lead times, live fork schedule visibility, and status synchronization quality. [Source: https://docs.tempo.xyz/protocol/tips/tip-0000.md](https://docs.tempo.xyz/protocol/tips/tip-0000.md); [Source: https://docs.mantle.xyz/governance/parameters/governance.md](https://docs.mantle.xyz/governance/parameters/governance.md)
* WHI-315 should mark Tempo T4 as not activated unless coordinator review verifies a newer fork schedule; current verified state is T3 active. [Source: https://docs.tempo.xyz/protocol/rpc.md](https://docs.tempo.xyz/protocol/rpc.md); Source: local code, crates/chainspec/src/hardfork.rs
* WHI-316 should treat Tempo's monthly upgrade train as a design pattern for high-velocity protocol iteration, but the recommendation for Mantle should be a protocol RFC/release-train layer rather than simply shorter governance votes. [Source: https://docs.tempo.xyz/guide/node/upgrade-cadence.md](https://docs.tempo.xyz/guide/node/upgrade-cadence.md); [Source: https://docs.mantle.xyz/governance/guidance/g0001.md](https://docs.mantle.xyz/governance/guidance/g0001.md)
* WHI-316 should recommend that Mantle separate broad MIP authorization from detailed implementation specs when changes affect fee markets, block construction, protocol accounting, or payment workloads. [Source: https://docs.mantle.xyz/governance/introduction/overview.md](https://docs.mantle.xyz/governance/introduction/overview.md); [Source: https://docs.mantle.xyz/network/introduction/updated-notices/arsia-upgrade-mantles-new-fee-model-and-op-stack-alignment.md](https://docs.mantle.xyz/network/introduction/updated-notices/arsia-upgrade-mantles-new-fee-model-and-op-stack-alignment.md)
