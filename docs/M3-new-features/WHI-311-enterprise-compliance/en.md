# [Section] Enterprise Features, Compliance Controls & Stablecoin Issuance

## Executive Summary

Tempo's enterprise story combines payments-specific protocol primitives with a business-facing go-to-market layer: enhanced access keys and virtual addresses support recurring billing and reconciliation, TIP-20/TIP-403/RBAC support regulated stablecoin issuance and compliance controls, and Stablecoin Advisory is a service layer for enterprise adoption rather than a protocol primitive. Onchain FX and non-USD fee payments are explicitly future/currently-in-development items in the docs, so they should not be presented as live protocol capabilities without further verification. \[Sources: [Enterprise payments blog](https://tempo.xyz/blog/new-features-for-enterprise-payments), [Compliance controls blog](https://tempo.xyz/blog/compliance-controls), [Stablecoin issuance blog](https://tempo.xyz/blog/stablecoin-issuance), [Onchain FX docs](https://docs.tempo.xyz/learn/tempo/fx.md)\]

## Source Map

| \# | Source | Description | Key Data Extracted | Confidence |
| -- | -- | -- | -- | -- |
| 1 | [docs llms.txt](https://docs.tempo.xyz/llms.txt) | Official docs index | Confirms issuance, TIP-20, TIP-403, fees, FX, and enterprise-related docs are official Tempo pages. | Verified |
| 2 | [Enterprise payments blog](https://tempo.xyz/blog/new-features-for-enterprise-payments) | Apr 27, 2026 product launch post | Enterprise features: subscription billing/auto-pay/metered billing via enhanced access keys; deposit attribution/invoice reconciliation/multi-tenant wallet structures via virtual addresses; blog says live on mainnet. | Verified for Tempo claim, activation needs review |
| 3 | [Enterprise / Stablecoin Advisory blog](https://tempo.xyz/blog/enterprise) | Apr 21, 2026 advisory launch | Stablecoin Advisory is a hands-on service covering use-case scoping, architecture, forward-deployed engineering, and infrastructure partner access. | Verified |
| 4 | [Compliance controls blog](https://tempo.xyz/blog/compliance-controls) | Feb 19, 2026 compliance post | Native compliance controls: TIP-20 pause/unpause/burn, TIP-403 allowlist/blacklist policies, transfer memos; account-level policies described as future. | Verified, with future caveat |
| 5 | [Issuing Stablecoins blog](https://tempo.xyz/blog/stablecoin-issuance) | Mar 10, 2026 issuer positioning | Issuer value props: distribution into payment flows, fee-driven demand, protocol-level compliance, RBAC, rewards distribution, Stablecoin DEX, Onchain FX roadmap. | Verified for Tempo claim |
| 6 | [Stablecoin Issuance guide](https://docs.tempo.xyz/guide/issuance.md) | Issuance docs hub | Workflow pages for create, mint, fee eligibility, roles, policy management, rewards. | Verified |
| 7 | [Create a Stablecoin](https://docs.tempo.xyz/guide/issuance/create-a-stablecoin.md) | Developer guide | TIP-20 stablecoins have built-in compliance features, role-based permissions, and immutable currency; only USD stablecoins can be used for fees today. | Verified |
| 8 | [Manage Your Stablecoin](https://docs.tempo.xyz/guide/issuance/manage-stablecoin.md) | Developer guide | Grant/revoke roles; set supply cap; configure transfer policies; pause/unpause. | Verified |
| 9 | [Mint Stablecoins](https://docs.tempo.xyz/guide/issuance/mint-stablecoins.md) | Developer guide | Minting requires `ISSUER_ROLE`; mint/mintWithMemo examples. | Verified |
| 10 | [Use Your Stablecoin for Fees](https://docs.tempo.xyz/guide/issuance/use-for-fees.md) | Developer guide | Issuers add Fee AMM liquidity between issued token and validator-accepted tokens; validator token mix changes. | Verified |
| 11 | [Distribute Rewards](https://docs.tempo.xyz/guide/issuance/distribute-rewards.md) | Developer guide | Holders opt in via reward recipient; anyone can distribute rewards proportionally to opted-in holders. | Verified |
| 12 | [Onchain FX docs](https://docs.tempo.xyz/learn/tempo/fx.md) | FX roadmap docs | Onchain FX and multi-currency fees are in development/future release; design involves regulated non-USD stablecoin issuers. | Verified |
| 13 | [TIP-20 spec](https://docs.tempo.xyz/protocol/tip20/spec.md) | Token standard spec | TIP-20 extends ERC-20 with memos, rewards, transfer policies, role-based controls, pause/unpause, fee system functions, and factory deployment. | Verified |
| 14 | [TIP-403 spec](https://docs.tempo.xyz/protocol/tip403/spec.md) | Policy registry spec | Whitelist/blacklist policy registry; policies shared across tokens; token transfers check policy IDs; virtual addresses rejected in policy membership from T3. | Verified |
| 15 | [tips.sh/1015](https://tips.sh/1015) | TIP registry | Compound Transfer Policies listed as Mainnet. | Verified |
| 16 | [tips.sh home](https://tips.sh/) | TIP registry list | Address-level receive policies TIP-1028 are Draft; useful for account-level compliance status caveat. | Verified |
| 17 | [Local code: TIP20Factory](https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/precompiles/src/tip20_factory/mod.rs#L43-L154) | Tempo source | Deterministic token address, quote-token validation, initialize token, emit `TokenCreated`. | Verified at commit `496fbbd` |
| 18 | [Local code: TIP-20 token](https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/precompiles/src/tip20/mod.rs#L119-L125) and [initialize](https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/precompiles/src/tip20/mod.rs#L856-L883) | Tempo source | Role constants; default transfer policy, supply cap, paused=false, totalSupply=0, role initialization. | Verified at commit `496fbbd` |
| 19 | [Local code: TIP-403 registry](https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/precompiles/src/tip403_registry/mod.rs#L238-L357) and [compound policies](https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/precompiles/src/tip403_registry/mod.rs#L484-L574) | Tempo source | Create/modify whitelist and blacklist policies; compound sender/recipient/mint-recipient policies. | Verified at commit `496fbbd` |
| 20 | [Local code: TIP-20 rewards](https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/precompiles/src/tip20/rewards.rs#L23-L74) | Tempo source | Reward distribution uses a reward-per-token accumulator for opted-in holders. | Verified at commit `496fbbd` |

## Detailed Findings

### Key Findings

* Enterprise features in the Apr 27 product post map to two primitive families: recurring billing/auto-pay/metered billing through enhanced access keys, and deposit attribution/invoice reconciliation/multi-tenant wallet structures through virtual addresses. \[Source: [Enterprise payments blog](https://tempo.xyz/blog/new-features-for-enterprise-payments)\]
* Tempo's enterprise positioning emphasizes scale, reliability, compliance, privacy, and cost predictability, with features including payment lanes, fixed dollar-denominated fees, virtual addresses, programmable account controls, private Tempo Zones, metadata, batching, fee sponsorship, and passkey authentication. \[Source: [Enterprise / Advisory blog](https://tempo.xyz/blog/enterprise)\]
* Compliance controls are native to TIP-20/TIP-403 rather than only app-layer contracts: TIP-20 supports pause/unpause, burn/burnBlocked, memos, RBAC, and transfer-policy integration; TIP-403 supplies whitelist/blacklist policy registries shared across tokens. \[Sources: [Compliance controls blog](https://tempo.xyz/blog/compliance-controls), [TIP-20 spec](https://docs.tempo.xyz/protocol/tip20/spec.md), [TIP-403 spec](https://docs.tempo.xyz/protocol/tip403/spec.md)\]
* Stablecoin issuance is protocol-integrated through TIP-20 Factory deployment, role management, mint/burn flows, supply caps, transfer policies, fee eligibility via liquidity, and rewards distribution. \[Sources: [Stablecoin Issuance guide](https://docs.tempo.xyz/guide/issuance.md), [TIP-20 spec](https://docs.tempo.xyz/protocol/tip20/spec.md), [TIP20Factory source](https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/precompiles/src/tip20_factory/mod.rs#L43-L154)\]
* Current fee-token eligibility appears USD-only in the TIP-20 spec and create guide; Onchain FX and multi-currency fee payments are described as future/in development, so non-USD stablecoin fee support is \[NEEDS VERIFICATION\] for any current-state claim. \[Sources: [TIP-20 spec](https://docs.tempo.xyz/protocol/tip20/spec.md), [Create a Stablecoin](https://docs.tempo.xyz/guide/issuance/create-a-stablecoin.md), [Onchain FX docs](https://docs.tempo.xyz/learn/tempo/fx.md)\]
* Stablecoin Advisory is a business/service layer: it offers scoping, architecture, forward-deployed engineering, and partner access; it is not itself a protocol feature. \[Source: [Enterprise / Advisory blog](https://tempo.xyz/blog/enterprise)\]
* Account-level policies are not verified as live: the compliance blog says they will soon support custodial account restrictions, while [tips.sh](http://tips.sh) lists address-level receive policies TIP-1028 as Draft. \[Sources: [Compliance controls blog](https://tempo.xyz/blog/compliance-controls), [tips.sh home](https://tips.sh/)\]

### Enterprise Payment Features Inventory

| Enterprise need | Tempo capability | Layer | Evidence |
| -- | -- | -- | -- |
| Subscription billing | User authorizes per-period spending cap once; service charges within cap. | Account/protocol primitive plus app billing flow | [Enterprise payments blog](https://tempo.xyz/blog/new-features-for-enterprise-payments), [TIP-1011](https://docs.tempo.xyz/protocol/tips/tip-1011.md) |
| Auto-pay | Same access-key primitive supports recurring obligations with revocation and service scoping. | Account/protocol primitive plus app billing flow | [Enterprise payments blog](https://tempo.xyz/blog/new-features-for-enterprise-payments) |
| Metered / usage-based billing | Customer grants a maximum per period; service charges based on actual usage within ceiling. | App billing pattern over enhanced access keys | [Enterprise payments blog](https://tempo.xyz/blog/new-features-for-enterprise-payments), [Authorize access keys guide](https://docs.tempo.xyz/guide/use-accounts/authorize-access-keys.md) |
| Per-customer deposit attribution | Register one master wallet and derive virtual addresses offline; deposits credit master while preserving event attribution. | TIP-1022 / TIP-20 precompile | [Virtual addresses docs](https://docs.tempo.xyz/protocol/tip20/virtual-addresses.md), [Enterprise payments blog](https://tempo.xyz/blog/new-features-for-enterprise-payments) |
| Invoice-level reconciliation | Issue a virtual address per invoice so inbound payments match finance records automatically. | Product pattern over virtual addresses | [Enterprise payments blog](https://tempo.xyz/blog/new-features-for-enterprise-payments) |
| Multi-tenant wallet structures | One master wallet with many user-facing virtual addresses, analogous to virtual accounts. | Product pattern over virtual addresses | [Enterprise payments blog](https://tempo.xyz/blog/new-features-for-enterprise-payments), [Virtual addresses blog](https://tempo.xyz/blog/virtual-addresses) |
| Batch payouts | Tempo Transactions support atomic batch operations in one transaction. | Tempo transaction type | [Modern transactions docs](https://docs.tempo.xyz/learn/tempo/modern-transactions.md) |
| Fee sponsorship | Separate sponsor can pay fees for user transactions. | Tempo transaction/fee system | [Modern transactions docs](https://docs.tempo.xyz/learn/tempo/modern-transactions.md) |
| Payments metadata | TIP-20 memos attach fixed 32-byte references to transfers/mints/burns. | TIP-20 token standard | [TIP-20 spec](https://docs.tempo.xyz/protocol/tip20/spec.md), [Compliance controls blog](https://tempo.xyz/blog/compliance-controls) |
| Enterprise advisory | Scoping, technical architecture, FDE, infrastructure partner access. | Business/service layer | [Enterprise / Advisory blog](https://tempo.xyz/blog/enterprise) |

### Compliance Control Capability Matrix

| Requirement / Scenario | Tempo mechanism | What is verified | Caveat |
| -- | -- | -- | -- |
| Sanctions / AML blocking | TIP-403 blacklist policy | Blacklisted addresses are blocked from transfers; compliance blog frames this as freezing funds in place. \[Sources: [TIP-403 spec](https://docs.tempo.xyz/protocol/tip403/spec.md), [Compliance controls blog](https://tempo.xyz/blog/compliance-controls)\] | Applies to token-level policy unless future account-level controls are verified. |
| KYC-gated circulation | TIP-403 whitelist policy | Only whitelisted addresses can transfer tokens; compliance blog maps this to KYC-gating. \[Sources: [TIP-403 spec](https://docs.tempo.xyz/protocol/tip403/spec.md), [Compliance controls blog](https://tempo.xyz/blog/compliance-controls)\] | Whitelist operation design must be maintained by issuer/admin. |
| Emergency halt | TIP-20 `pause` / `unpause` | Pause controls halt transfers and related flows; pause/unpause require separate roles. \[Sources: [TIP-20 spec](https://docs.tempo.xyz/protocol/tip20/spec.md), [TIP-20 source](https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/precompiles/src/tip20/mod.rs#L280-L296)\] | Operational policy for when to pause is offchain governance/compliance. |
| Legal seizure / asset recovery | Blacklist plus `burnBlocked` | Compliance blog says issuers can blacklist then burn; TIP-20 has `BURN_BLOCKED_ROLE`. \[Sources: [Compliance controls blog](https://tempo.xyz/blog/compliance-controls), [TIP-20 spec](https://docs.tempo.xyz/protocol/tip20/spec.md), [TIP-20 source](https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/precompiles/src/tip20/mod.rs#L502-L522)\] | Requires correct legal process and role assignment; legal workflow not verified here. |
| Separation of duties | TIP-20 RBAC | Roles include issuer, pause, unpause, burn-blocked, and admin; roles can be granted/revoked. \[Sources: [Manage guide](https://docs.tempo.xyz/guide/issuance/manage-stablecoin.md), [TIP-20 spec](https://docs.tempo.xyz/protocol/tip20/spec.md), [roles source](https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/precompiles/src/tip20/mod.rs#L119-L125)\] | Role governance model is issuer-specific. |
| Auditability | Events and onchain role/policy actions | TIP-403 and TIP-20 specs define events for policy updates, role changes, pause state, supply cap, memo transfers, mint/burn. \[Sources: [TIP-403 spec](https://docs.tempo.xyz/protocol/tip403/spec.md), [TIP-20 spec](https://docs.tempo.xyz/protocol/tip20/spec.md)\] | External reporting pipeline is app/institution responsibility. |
| Travel Rule / reconciliation references | 32-byte TIP-20 transfer memos | Compliance blog says memos can reference IVMS101 or SWIFT messages; TIP-20 spec defines fixed 32-byte memo fields. \[Sources: [Compliance controls blog](https://tempo.xyz/blog/compliance-controls), [TIP-20 spec](https://docs.tempo.xyz/protocol/tip20/spec.md)\] | Tempo stores memo reference, not the full offchain compliance payload. |
| Custodial account-level restrictions | Future account-level policies | Compliance blog says account-level policies will soon support send/receive/token controls; [tips.sh](http://tips.sh) lists address-level receive policies as Draft. \[Sources: [Compliance controls blog](https://tempo.xyz/blog/compliance-controls), [tips.sh home](https://tips.sh/)\] | \[NEEDS VERIFICATION\] before treating as live. |

### Stablecoin Issuance Full Flow

```mermaid
flowchart TD
  A[Define requirements: peg, users, jurisdiction, compliance] --> B[Create TIP-20 token via Factory]
  B --> C[Immutable currency + quote token]
  B --> D[Default admin role]
  D --> E[Grant operational roles]
  E --> F[Issuer role mints / burns]
  E --> G[Pause / unpause roles]
  E --> H[Burn-blocked role]
  D --> I[Supply cap]
  D --> J[Transfer policy ID]
  J --> K[TIP-403 whitelist / blacklist / compound policies]
  F --> L[Optional memos for issuance tracking]
  B --> M[Add Fee AMM liquidity for fee payment]
  B --> N[Opt-in TIP-20 rewards distribution]
  B --> O[Stablecoin DEX / future Onchain FX]
```

The creation flow is officially supported in the issuance guide and implemented in the TIP20Factory precompile: the factory computes a deterministic TIP-20 address, validates the quote token, initializes token metadata/currency/quote token, and emits `TokenCreated`. \[Sources: [Create a Stablecoin](https://docs.tempo.xyz/guide/issuance/create-a-stablecoin.md), [TIP-20 spec](https://docs.tempo.xyz/protocol/tip20/spec.md), [TIP20Factory source](https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/precompiles/src/tip20_factory/mod.rs#L43-L154)\]

New TIP-20 tokens default to `transferPolicyId = 1` (always allow), `supplyCap = type(uint128).max`, `paused = false`, and `totalSupply = 0`, and the provided admin receives the default admin role. \[Sources: [TIP-20 spec](https://docs.tempo.xyz/protocol/tip20/spec.md), [TIP-20 initialize source](https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/precompiles/src/tip20/mod.rs#L856-L883)\]

Minting requires `ISSUER_ROLE`, and minting can include an optional memo for tracking. \[Sources: [Mint Stablecoins](https://docs.tempo.xyz/guide/issuance/mint-stablecoins.md), [TIP-20 spec](https://docs.tempo.xyz/protocol/tip20/spec.md), [TIP-20 source](https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/precompiles/src/tip20/mod.rs#L390-L452)\]

Fee eligibility requires liquidity in the Fee AMM between the issued token and validator-accepted tokens, and docs caution that validator token mix changes by environment. \[Source: [Use Your Stablecoin for Fees](https://docs.tempo.xyz/guide/issuance/use-for-fees.md)\]

Rewards are opt-in for holders: users set a reward recipient, and reward distributions allocate tokens proportionally to opted-in holders using a reward-per-token accumulator in source. \[Sources: [Distribute Rewards](https://docs.tempo.xyz/guide/issuance/distribute-rewards.md), [rewards source](https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/precompiles/src/tip20/rewards.rs#L23-L74)\]

### Onchain FX and Multi-Currency Fees

Onchain FX is not currently verified as live. The FX docs state that Tempo is exploring a design for direct onchain FX liquidity with regulated non-USD stablecoin issuers and that Onchain FX is currently in development for a future release. \[Source: [Onchain FX docs](https://docs.tempo.xyz/learn/tempo/fx.md)\]

The current TIP-20 spec and create guide state that only tokens with `currency == "USD"` are eligible for paying transaction fees, so any claim that non-USD stablecoins can currently pay network fees should be marked \[NEEDS VERIFICATION\]. \[Sources: [TIP-20 spec](https://docs.tempo.xyz/protocol/tip20/spec.md), [Create a Stablecoin](https://docs.tempo.xyz/guide/issuance/create-a-stablecoin.md)\]

## Tempo Design Essence

Tempo's enterprise design is issuer-centric: it makes stablecoin issuance, controls, and payment operations standardized at the token/precompile layer instead of relying on each issuer to ship custom ERC-20 extensions. TIP-20 standardizes memos, transfer policies, rewards, roles, and fee-system hooks; TIP-403 standardizes allowlist/blacklist enforcement; the issuance guides package these into an operational workflow. \[Sources: [TIP-20 spec](https://docs.tempo.xyz/protocol/tip20/spec.md), [TIP-403 spec](https://docs.tempo.xyz/protocol/tip403/spec.md), [Stablecoin Issuance guide](https://docs.tempo.xyz/guide/issuance.md)\]

The go-to-market layer complements the protocol rather than replacing it. Stablecoin Advisory helps enterprises scope use cases, architecture, engineering, and partner selection, while the protocol offers stablecoin-native primitives that advisory can assemble into production payment flows. \[Sources: [Enterprise / Advisory blog](https://tempo.xyz/blog/enterprise), [Stablecoin issuance blog](https://tempo.xyz/blog/stablecoin-issuance)\]

The main constraint is current-vs-future framing. Compliance primitives such as TIP-20/TIP-403 are documented and implemented, while account-level policies and Onchain FX are explicitly future/draft/in development based on the sources reviewed here. \[Sources: [Compliance controls blog](https://tempo.xyz/blog/compliance-controls), [tips.sh home](https://tips.sh/), [Onchain FX docs](https://docs.tempo.xyz/learn/tempo/fx.md)\]

## EVM / Mantle Implications

* A Mantle stablecoin-issuer platform could imitate pieces with ERC-20 extensions and contracts, but Tempo's differentiation is standardization through precompiles and native token semantics; Mantle's existing issuer/compliance modules were not reverified here and must be marked \[NEEDS VERIFICATION\]. \[Sources: [TIP-20 spec](https://docs.tempo.xyz/protocol/tip20/spec.md), [TIP-403 spec](https://docs.tempo.xyz/protocol/tip403/spec.md)\]
* To attract enterprise-grade issuers, Mantle should compare whether it can offer a coherent issuance package: deterministic deployment/factory, RBAC, policy registry, pause/burn-blocked, memos, fee-token eligibility, rewards, liquidity, partner/advisory support. This is a recommendation inferred from Tempo's documented package, not a verified Mantle fact. \[Sources: [Stablecoin Issuance guide](https://docs.tempo.xyz/guide/issuance.md), [Enterprise / Advisory blog](https://tempo.xyz/blog/enterprise)\]
* Compliance-first design likely matters for institutional users because Tempo's compliance blog frames compliance as prerequisite for stablecoin institutional adoption; whether Mantle's target customers require the same native controls is \[NEEDS VERIFICATION\]. \[Source: [Compliance controls blog](https://tempo.xyz/blog/compliance-controls)\]
* If Mantle wants a similar platform without protocol changes, it can start at the contract/tooling layer: audited ERC-20 templates, policy registries, issuer dashboards, role governance, and compliance partner integrations. Exact parity with Tempo's fee system, token precompile, or native policy enforcement would likely require deeper protocol integration. \[Sources: [TIP-20 spec](https://docs.tempo.xyz/protocol/tip20/spec.md), [TIP-403 spec](https://docs.tempo.xyz/protocol/tip403/spec.md)\]
* Mantle should not claim non-USD fee support by analogy to Tempo's roadmap unless separately verified, because Tempo itself documents Onchain FX as a future release and current TIP-20 fee eligibility as USD-only. \[Sources: [Onchain FX docs](https://docs.tempo.xyz/learn/tempo/fx.md), [TIP-20 spec](https://docs.tempo.xyz/protocol/tip20/spec.md)\]

## Open Questions / Needs Verification

| Claim / Question | Status | Why it matters | Sources |
| -- | -- | -- | -- |
| Are the Apr 27 enterprise features live on mainnet, given TIP-1011/TIP-1022 are listed as Testnet? | \[NEEDS VERIFICATION\] | WHI-315 should not overstate production readiness. | [Enterprise payments blog](https://tempo.xyz/blog/new-features-for-enterprise-payments), [tips.sh/1011](https://tips.sh/1011), [tips.sh/1022](https://tips.sh/1022) |
| Are account-level policies live? | \[NEEDS VERIFICATION\] | Compliance blog says they will soon be available; [tips.sh](http://tips.sh) lists related address-level receive policy TIPs as Draft. | [Compliance controls blog](https://tempo.xyz/blog/compliance-controls), [tips.sh home](https://tips.sh/) |
| Is Onchain FX live? | \[NEEDS VERIFICATION\] | Docs say currently in development/future release. | [Onchain FX docs](https://docs.tempo.xyz/learn/tempo/fx.md) |
| Are non-USD stablecoins currently eligible for network fees? | \[NEEDS VERIFICATION\] | TIP-20 spec says only USD tokens are eligible today; FX docs describe future multi-currency fees. | [TIP-20 spec](https://docs.tempo.xyz/protocol/tip20/spec.md), [Onchain FX docs](https://docs.tempo.xyz/learn/tempo/fx.md) |
| Mantle's existing compliance/issuer/paymaster capabilities | \[NEEDS VERIFICATION\] | User required Mantle facts to be reverified; this issue intentionally did not research Mantle docs/source. | N/A for Mantle in this issue |
| Legal sufficiency of blacklist/burn/pause for specific jurisdictions | \[NEEDS VERIFICATION\] | Tempo provides technical controls, but jurisdiction-specific legal compliance requires legal review. | [Compliance controls blog](https://tempo.xyz/blog/compliance-controls) |

Confidence assessment:

| Major claim | Rating | Basis |
| -- | -- | -- |
| TIP-20/TIP-403 provide native issuer/compliance primitives. | Verified | Docs, specs, and local source. |
| Stablecoin issuance uses TIP-20 Factory and role/policy management. | Verified | Issuance docs, TIP-20 spec, TIP20Factory source. |
| Stablecoin Advisory is a service/business layer. | Verified | Enterprise advisory blog. |
| Account-level policies are future/unverified. | Verified as future/unverified | Compliance blog and [tips.sh](http://tips.sh) draft status. |
| Onchain FX is future/in development. | Verified | FX docs. |
| Mantle parity or gaps. | Uncertain | Not researched here; must be reverified separately. |

## Inputs for WHI-315 / WHI-316

| Input | Why it matters downstream | Source |
| -- | -- | -- |
| Compare native stablecoin issuance stacks, not just transaction speed: TIP-20 Factory, RBAC, TIP-403, memos, rewards, fee liquidity, and advisory support. | This is likely the right comparison axis for enterprise issuer attraction. | [Stablecoin Issuance guide](https://docs.tempo.xyz/guide/issuance.md), [TIP-20 spec](https://docs.tempo.xyz/protocol/tip20/spec.md), [TIP-403 spec](https://docs.tempo.xyz/protocol/tip403/spec.md) |
| Mark Onchain FX as roadmap/future unless coordinator verifies current release state. | Prevents final report from overstating non-USD functionality. | [Onchain FX docs](https://docs.tempo.xyz/learn/tempo/fx.md) |
| Separate protocol from GTM: Stablecoin Advisory is useful enterprise packaging, not a protocol primitive. | WHI-316 should distinguish technical architecture from business motion. | [Enterprise / Advisory blog](https://tempo.xyz/blog/enterprise) |
| Include a compliance matrix in the Tempo vs Mantle comparison: whitelist/blacklist, pause, burn-blocked, RBAC, memos, account-level policy status, audit events. | This is directly relevant to institutional stablecoin issuers. | [Compliance controls blog](https://tempo.xyz/blog/compliance-controls), [TIP-20 spec](https://docs.tempo.xyz/protocol/tip20/spec.md), [TIP-403 spec](https://docs.tempo.xyz/protocol/tip403/spec.md) |
| Add a current-state caveat for account-level policies and TIP-1028. | Avoids converting draft/future controls into current claims. | [tips.sh home](https://tips.sh/), [Compliance controls blog](https://tempo.xyz/blog/compliance-controls) |
| Mantle-side rows should remain blank or \[NEEDS VERIFICATION\] until a separate Mantle source pass confirms them. | User explicitly required Mantle-side facts to be reverified. | This issue did not perform Mantle source verification. |
