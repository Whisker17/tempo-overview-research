# [Section] Tempo Zones — Private Execution Environment

## Section 1: Executive Summary

Tempo Zones are best understood as private validium-style execution environments attached to Tempo Mainnet: they keep zone activity off the public chain while anchoring funds, state commitments, and withdrawal settlement through mainnet contracts. The core tradeoff is explicit: users get enterprise-friendly privacy and interoperability, but they trust the zone sequencer/operator for privacy, liveness, ordering, and data availability while validity proofs protect against invalid state transitions. The most important caveat for downstream strategy work is that Tempo's official proving page says the zone prover is not yet live, so current conclusions about proving are about the planned architecture rather than a production-proven system.

## Section 2: Key Findings

* Tempo Zones are early-stage and testnet-only today; official docs warn to expect breaking changes and not to use Zones in production. \[Source: [https://docs.tempo.xyz/protocol/zones.md](https://docs.tempo.xyz/protocol/zones.md)\]
* A Tempo Zone is a separate Tempo chain/private validium with its own sequencer and no zone transaction data published on Tempo Mainnet; the sequencer posts state commitments and proofs to mainnet. \[Source: [https://docs.tempo.xyz/protocol/zones/architecture.md](https://docs.tempo.xyz/protocol/zones/architecture.md)\]
* The Zone Portal is the authoritative mainnet bridge/settlement contract: it locks deposits, tracks proven batches, and processes withdrawals. \[Source: [https://docs.tempo.xyz/protocol/zones/architecture.md](https://docs.tempo.xyz/protocol/zones/architecture.md)\]
* The privacy model is sequencer-trusted, not cryptographic privacy from the operator: the sequencer can see zone transactions, balances, and relationships, and it can halt, censor, or reorder transactions, but validity proofs are intended to prevent theft or forged state transitions. \[Source: [https://docs.tempo.xyz/protocol/zones/architecture.md](https://docs.tempo.xyz/protocol/zones/architecture.md)\]
* Tempo uses a two-layer privacy model: execution-level restrictions make TIP-20 `balanceOf` and `allowance` private, while RPC-level scoping blocks raw storage, full block transaction access, mempool observation, and cross-account queries. \[Source: [https://docs.tempo.xyz/protocol/zones/accounts.md](https://docs.tempo.xyz/protocol/zones/accounts.md); [https://docs.tempo.xyz/protocol/zones/rpc.md](https://docs.tempo.xyz/protocol/zones/rpc.md)\]
* Deposits can encrypt the zone recipient and memo with the sequencer's secp256k1 encryption key; token, sender, and amount remain public on Tempo Mainnet because the portal must escrow and account for funds. \[Source: [https://docs.tempo.xyz/protocol/zones/bridging.md](https://docs.tempo.xyz/protocol/zones/bridging.md)\]
* Withdrawals preserve sender privacy with `senderTag = keccak256(abi.encodePacked(sender, txHash))`; users can selectively disclose by revealing the blinding `txHash`, and `encryptedSender` can automate disclosure to another zone sequencer. \[Source: [https://docs.tempo.xyz/protocol/zones/bridging.md](https://docs.tempo.xyz/protocol/zones/bridging.md)\]
* Composable withdrawals let a withdrawal call a Tempo Mainnet contract through `ZoneMessenger`; failed transfers/callbacks bounce funds back into the zone so the withdrawal queue does not block. \[Source: [https://docs.tempo.xyz/protocol/zones/bridging.md](https://docs.tempo.xyz/protocol/zones/bridging.md); [https://github.com/tempoxyz/zones/blob/main/specs/ref-impls/src/zone/ZonePortal.sol](https://github.com/tempoxyz/zones/blob/main/specs/ref-impls/src/zone/ZonePortal.sol)\]
* Zone proving is planned around a pure Rust state transition function that can run in both SP1 ZKVM and SGX/TDX TEE modes, but the official proving page explicitly states that the zone prover is not yet live. \[Source: [https://docs.tempo.xyz/protocol/zones/proving.md](https://docs.tempo.xyz/protocol/zones/proving.md)\]
* Zones fix all user-facing TIP-20 transfer/approval operations at 100,000 gas to remove gas-based storage-state side channels; contract creation via `CREATE`/`CREATE2` is currently disabled. \[Source: [https://docs.tempo.xyz/protocol/zones/execution.md](https://docs.tempo.xyz/protocol/zones/execution.md)\]
* Token compliance is a first-class design constraint: TIP-20 issuer policies via TIP-403 are mirrored/enforced across zones, and issuer policy changes on mainnet affect zone withdrawals/deposits. \[Source: [https://docs.tempo.xyz/protocol/zones.md](https://docs.tempo.xyz/protocol/zones.md); [https://docs.tempo.xyz/protocol/tip403/spec.md](https://docs.tempo.xyz/protocol/tip403/spec.md)\]
* The public blog frames Zones as enterprise privacy for payroll, treasury, settlement, and tokenized deposits, while keeping access to Tempo Mainnet liquidity and infrastructure. \[Source: [https://tempo.xyz/blog/privacy-on-tempo](https://tempo.xyz/blog/privacy-on-tempo)\]

## Section 3: Technical Deep Dive

### 3.1 What a Tempo Zone is

A Tempo Zone is a private execution environment attached to Tempo Mainnet. Architecturally, it resembles an L2 validium more than a normal application contract: the zone runs as a separate chain with its own EIP-155 chain ID, its own sequencer, its own private state, and system contracts deployed inside the zone. Unlike a rollup that publishes transaction data to the base layer, official docs say no zone data is published on Tempo Mainnet; mainnet sees commitments, proofs/attestations, deposits, withdrawals, and bridge-side metadata. \[Source: [https://docs.tempo.xyz/protocol/zones/architecture.md](https://docs.tempo.xyz/protocol/zones/architecture.md)\]

This gives Zones two purposes at once:

* Privacy: balances, transactions, histories, and relationships are invisible to public observers and normal RPC users.
* Horizontal scaling: each new zone adds separate blockspace without congesting Tempo Mainnet. \[Source: [https://tempo.xyz/blog/introducing-tempo-zones](https://tempo.xyz/blog/introducing-tempo-zones)\]

The non-negotiable tradeoff is that the sequencer/operator sees zone activity and is trusted for privacy, inclusion, ordering, liveness, and data availability. Validity proofs address correctness, not operator confidentiality or censorship. \[Source: [https://docs.tempo.xyz/protocol/zones/architecture.md](https://docs.tempo.xyz/protocol/zones/architecture.md)\]

### 3.2 Tempo Zones technical architecture diagram

```mermaid
flowchart LR
  User["User / wallet"]

  subgraph Mainnet["Tempo Mainnet"]
    ZF["ZoneFactory"]
    ZP["ZonePortal\nlocks funds, verifies batches, queues withdrawals"]
    ZM["ZoneMessenger\ncallback execution"]
    DEX["Tempo Stablecoin DEX"]
    TIP403["TIP-403 policy registry"]
  end

  subgraph Zone["Tempo Zone chain"]
    Seq["Zone sequencer/operator"]
    TS["TempoState\nmainnet view"]
    ZI["ZoneInbox\ndeposit processing"]
    ZO["ZoneOutbox\nwithdrawal requests"]
    ZC["ZoneConfig"]
    PT["Private TIP-20 tokens"]
  end

  User -->|deposit TIP-20| ZP
  ZP -->|deposit queue events| Seq
  Seq -->|advanceTempo| TS
  Seq -->|mint credited funds| ZI
  ZI --> PT
  User -->|private tx via scoped RPC| Seq
  Seq -->|private execution| PT
  User -->|withdraw request| ZO
  Seq -->|submitBatch proof / attestation| ZP
  ZP -->|process withdrawal| ZM
  ZM -->|optional callback| DEX
  DEX -->|optional deposit to another zone| ZP
  TIP403 -->|policy reads mirrored into zone proofs| TS
```

### 3.3 Main contracts and data flow

Mainnet side:

* `ZoneFactory` deploys Zone Portal and Zone Messenger contracts with deterministic addresses. \[Source: [https://docs.tempo.xyz/protocol/zones/architecture.md](https://docs.tempo.xyz/protocol/zones/architecture.md)\]
* `ZonePortal` is the bridge and settlement hub: it locks deposits, verifies proof submissions, tracks deposit/withdrawal queues, and processes withdrawals. \[Source: [https://docs.tempo.xyz/protocol/zones/architecture.md](https://docs.tempo.xyz/protocol/zones/architecture.md)\]
* `ZoneMessenger` executes withdrawal callbacks so a withdrawal can atomically interact with a mainnet contract. If callback execution fails, the withdrawal flow can fail without blocking the queue. \[Source: [https://docs.tempo.xyz/protocol/zones/bridging.md](https://docs.tempo.xyz/protocol/zones/bridging.md)\]

Zone side:

* `TempoState` stores the zone's view of finalized Tempo Mainnet state.
* `ZoneInbox` processes deposits from the mainnet portal and mints zone-side tokens.
* `ZoneOutbox` burns zone-side tokens and records withdrawal requests.
* `ZoneConfig` reads sequencer and token registry configuration from mainnet state.

The source repository's reference implementation matches these high-level contracts: `ZonePortal.sol` contains `depositEncrypted`, `processWithdrawal`, `submitBatch`, token enable/pause controls, and sequencer encryption key management; `PrivateZoneToken.sol` implements balance/allowance restrictions and fixed-gas transfer/approval wrappers. \[Source: [https://github.com/tempoxyz/zones/blob/main/specs/ref-impls/src/zone/ZonePortal.sol](https://github.com/tempoxyz/zones/blob/main/specs/ref-impls/src/zone/ZonePortal.sol); [https://github.com/tempoxyz/zones/blob/main/specs/ref-impls/src/zone/PrivateZoneToken.sol](https://github.com/tempoxyz/zones/blob/main/specs/ref-impls/src/zone/PrivateZoneToken.sol)\]

### 3.4 Privacy model analysis

#### Strengths

* Public observers, block explorers, and indexers do not see internal zone balances, transfers, transaction histories, or counterparties. \[Source: [https://docs.tempo.xyz/protocol/zones.md](https://docs.tempo.xyz/protocol/zones.md)\]
* Contract-level privacy prevents onchain leakage through ordinary TIP-20 read methods: `balanceOf(account)` only succeeds for `account` or sequencer, and `allowance(owner, spender)` only succeeds for owner, spender, or sequencer. \[Source: [https://docs.tempo.xyz/protocol/zones/accounts.md](https://docs.tempo.xyz/protocol/zones/accounts.md)\]
* RPC-level privacy blocks storage probing, full transaction block views, mempool observation, unauthorized transaction/receipt lookup, and logs unrelated to the authenticated account. \[Source: [https://docs.tempo.xyz/protocol/zones/rpc.md](https://docs.tempo.xyz/protocol/zones/rpc.md)\]
* Timing protections require scoped methods that fetch data before authorization checks to have a 100 ms minimum response time, reducing existence-probing side channels. \[Source: [https://docs.tempo.xyz/protocol/zones/rpc.md](https://docs.tempo.xyz/protocol/zones/rpc.md)\]
* Gas-based side channels are reduced by fixed 100,000 gas pricing for user-facing TIP-20 transfers and approvals. \[Source: [https://docs.tempo.xyz/protocol/zones/execution.md](https://docs.tempo.xyz/protocol/zones/execution.md)\]
* Encrypted deposits hide the recipient and memo on mainnet, and withdrawal sender tags hide the zone sender from public mainnet observers. \[Source: [https://docs.tempo.xyz/protocol/zones/bridging.md](https://docs.tempo.xyz/protocol/zones/bridging.md)\]

#### Limitations

* Sequencer privacy is trusted, not hidden: the operator sees all zone activity. \[Source: [https://docs.tempo.xyz/protocol/zones/architecture.md](https://docs.tempo.xyz/protocol/zones/architecture.md)\]
* Sequencer liveness and inclusion are trusted: the sequencer can halt, censor, or reorder. \[Source: [https://docs.tempo.xyz/protocol/zones/architecture.md](https://docs.tempo.xyz/protocol/zones/architecture.md)\]
* Data availability is sequencer-dependent: official architecture docs say reconstructing zone state without the sequencer is impossible. \[Source: [https://docs.tempo.xyz/protocol/zones/architecture.md](https://docs.tempo.xyz/protocol/zones/architecture.md)\]
* Deposits reveal token, sender, and amount on Tempo Mainnet; withdrawals reveal that funds left a zone, and the blog notes amount/origin zone/target zone visibility for zone-to-zone transfers routed through mainnet. \[Source: [https://docs.tempo.xyz/protocol/zones/bridging.md](https://docs.tempo.xyz/protocol/zones/bridging.md); [https://tempo.xyz/blog/introducing-tempo-zones](https://tempo.xyz/blog/introducing-tempo-zones)\]
* The proving system is not live yet, so current implementation risk cannot be treated as settled. \[Source: [https://docs.tempo.xyz/protocol/zones/proving.md](https://docs.tempo.xyz/protocol/zones/proving.md)\]

### 3.5 Accounts and RPC access control

Tempo explicitly says execution-level privacy and RPC-level privacy are both required. Execution-only privacy can be bypassed by raw storage reads; RPC-only privacy can be bypassed by contracts that read and return other users' state. \[Source: [https://docs.tempo.xyz/protocol/zones/accounts.md](https://docs.tempo.xyz/protocol/zones/accounts.md)\]

RPC requests require a short-lived authorization token signed by the caller's Tempo account key. The token includes a `TempoZoneRPC` domain separator, spec version, zone ID, chain ID, issuance timestamp, and expiry timestamp; the source code confirms this packed token structure and validation. \[Source: [https://docs.tempo.xyz/protocol/zones/rpc.md](https://docs.tempo.xyz/protocol/zones/rpc.md); [https://github.com/tempoxyz/zones/blob/main/crates/rpc/src/auth/token.rs](https://github.com/tempoxyz/zones/blob/main/crates/rpc/src/auth/token.rs)\]

The API design is intentionally conservative:

* Cross-account balance/nonce/transaction queries return dummy values or null rather than explicit existence leaks.
* Raw state and debug/admin/txpool APIs are sequencer-only or disabled.
* Logs are filtered to TIP-20 events involving the authenticated account.
* Block headers are sanitized by omitting transactions and zeroing `logsBloom`.

### 3.6 Bridging mechanism

Deposits:

1. User deposits a supported TIP-20 into `ZonePortal` on Tempo Mainnet.
2. The portal validates token availability, deducts the deposit fee, locks funds, and appends a deposit to the queue.
3. The sequencer observes mainnet deposit events and processes them inside the zone via `ZoneInbox.advanceTempo()`.
4. Batch proof verification must confirm correct deposit processing. \[Source: [https://docs.tempo.xyz/protocol/zones/bridging.md](https://docs.tempo.xyz/protocol/zones/bridging.md)\]

Encrypted deposits replace `(to, memo)` with ciphertext. Public bridge data remains token, sender, and amount. The sequencer publishes a secp256k1 encryption key with proof of possession, and the user encrypts the zone recipient/memo with ECIES/AES-256-GCM. The `ZonePortal.sol` reference implementation validates key index, ephemeral public key, ciphertext size, fee, and token state before queueing an encrypted deposit. \[Source: [https://docs.tempo.xyz/protocol/zones/bridging.md](https://docs.tempo.xyz/protocol/zones/bridging.md); [https://github.com/tempoxyz/zones/blob/main/specs/ref-impls/src/zone/ZonePortal.sol](https://github.com/tempoxyz/zones/blob/main/specs/ref-impls/src/zone/ZonePortal.sol)\]

Withdrawals:

1. User burns zone-side funds through `ZoneOutbox` and specifies a mainnet recipient, optional callback, and fallback recipient.
2. Sequencer finalizes a withdrawal batch and submits a proof/attestation through `ZonePortal.submitBatch`.
3. Sequencer processes withdrawals from the oldest queue slot on Tempo Mainnet.
4. Failed withdrawals are popped from the queue and re-deposited into the same zone for `fallbackRecipient`. \[Source: [https://docs.tempo.xyz/protocol/zones/bridging.md](https://docs.tempo.xyz/protocol/zones/bridging.md)\]

### 3.7 Composable withdrawal flow diagram

```mermaid
sequenceDiagram
  participant U as User in Zone A
  participant ZA as Zone A Outbox
  participant S as Zone Sequencer
  participant P as Zone A Portal on Tempo Mainnet
  participant M as ZoneMessenger
  participant D as Mainnet Stablecoin DEX / Target Contract
  participant ZB as Zone B Portal

  U->>ZA: Burn zone token + request withdrawal(callbackData, fallbackRecipient)
  S->>ZA: finalizeWithdrawalBatch()
  S->>P: submitBatch(proof or TEE attestation)
  P->>P: verify transition + enqueue withdrawals
  S->>P: processWithdrawal(next withdrawal)
  alt Simple withdrawal
    P->>U: Transfer token on mainnet recipient
  else Callback withdrawal
    P->>M: relayMessage(token, senderTag, target, amount, gasLimit, callbackData)
    M->>D: transferFrom(portal, target, amount) + onWithdrawalReceived(...)
    D->>ZB: Optional swap result deposit into Zone B
  end
  alt Transfer/callback fails
    P->>P: enqueue bounce-back deposit for fallbackRecipient
  end
```

This flow is the key interoperability idea: a zone can privately withdraw, swap on mainnet liquidity, and deposit into another zone without revealing the originating zone address to public observers. The main caveat is that the zone operator and bridge metadata still see more than the public does. \[Source: [https://docs.tempo.xyz/protocol/zones/bridging.md](https://docs.tempo.xyz/protocol/zones/bridging.md); [https://tempo.xyz/blog/introducing-tempo-zones](https://tempo.xyz/blog/introducing-tempo-zones)\]

### 3.8 Proving system

Official docs describe settlement through validity proofs, but also warn that the prover is not yet live. The planned prover implements a `no_std` Rust state transition function that can run in SP1 ZKVM or inside a TEE such as SGX/TDX. \[Source: [https://docs.tempo.xyz/protocol/zones/proving.md](https://docs.tempo.xyz/protocol/zones/proving.md)\]

A batch submission includes:

* Tempo block number committed by the zone.
* Optional recent Tempo block number for ancestry mode.
* Zone block hash transition.
* Deposit queue transition.
* Withdrawal queue hash.
* Verifier configuration.
* Proof or TEE attestation.

The verifier checks the block hash transition, Tempo state commitment, anchor block hash, withdrawal batch data, deposit processing, and sequencer beneficiary. Ancestry proofs are designed to prevent inactive zones from becoming stuck when their committed Tempo block falls outside EIP-2935's recent block hash window. \[Source: [https://docs.tempo.xyz/protocol/zones/proving.md](https://docs.tempo.xyz/protocol/zones/proving.md)\]

Risk note: because the prover is not live, any comparison matrix should separate designed security properties from deployed security properties. \[Source: [https://docs.tempo.xyz/protocol/zones/proving.md](https://docs.tempo.xyz/protocol/zones/proving.md)\]

### 3.9 Execution environment and gas mechanics

Each zone transaction includes a `feeToken`; any enabled USD TIP-20 token can pay zone gas, and the sequencer accepts enabled tokens directly without a Fee AMM. Deposits charge `FIXED_DEPOSIT_GAS × zoneGasRate`, with `FIXED_DEPOSIT_GAS = 100,000`; withdrawals charge `gasLimit × tempoGasRate`. \[Source: [https://docs.tempo.xyz/protocol/zones/execution.md](https://docs.tempo.xyz/protocol/zones/execution.md)\]

All user-facing TIP-20 transfer and approval operations cost exactly 100,000 gas to avoid storage-state leakage. Contract creation is currently disabled, and each zone runs a fixed set of system contracts/predeploys. Tokens use the same address as their Tempo Mainnet counterpart; `ZoneInbox` mints on deposit and `ZoneOutbox` burns on withdrawal. \[Source: [https://docs.tempo.xyz/protocol/zones/execution.md](https://docs.tempo.xyz/protocol/zones/execution.md)\]

### 3.10 Comparison with Aztec / ZKsync privacy approaches

| Dimension | Tempo Zones | Aztec | ZKsync Prividium |
| -- | -- | -- | -- |
| Primary privacy model | Operator-trusted private validium; public observers/RPC users cannot see internal activity, but sequencer can. | Cryptographic privacy-first L2 with private/public state and private/public execution; private functions execute client-side. | Permissioned Validium chain where transaction data/state stay offchain in a private database; zero-knowledge proofs/state roots anchor to Ethereum. |
| Developer model | Tempo/EVM-compatible zone with current restrictions such as disabled `CREATE`/`CREATE2` and fixed system contracts. | Aztec-specific stack using [Aztec.nr/Noir](http://Aztec.nr/Noir) and private/public function annotations; not a drop-in EVM privacy layer. | ZK Stack enterprise deployment model with Proxy RPC, roles, permissions, and licensed product terms. |
| Operator trust | High for privacy, liveness, ordering, and data availability. | Lower privacy trust in sequencer for private execution because private functions execute on user devices and private state is encrypted to users, but public execution still uses sequencer infrastructure. | High operational control by permissioned chain operator; privacy and access control enforced through private infra and Proxy RPC, with proofs/state roots posted to Ethereum. |
| Public data | Mainnet sees deposits/withdrawals/proofs/commitments; internal zone data not published. | Ethereum receives rollup data/proofs depending on Aztec protocol design; private state is represented with notes/nullifiers rather than public account balances. | Docs state only state roots and ZK proofs are public; transaction inputs, addresses, and calldata are not public/inferable from public data. |
| Enterprise fit | Strong if enterprises accept a known operator seeing activity; optimized for stablecoin liquidity, compliance, and mainstream UX. | Stronger cryptographic privacy, but likely higher developer/wallet/proving complexity. | Very close enterprise pattern: private permissioned validium with ZK proofs and permissioned access; product/licensing and ZK Stack assumptions differ. |

Sources: Tempo Zones docs and blog; Aztec docs on private/public state and private functions; ZKsync Prividium docs. \[Source: [https://docs.tempo.xyz/protocol/zones.md](https://docs.tempo.xyz/protocol/zones.md); [https://tempo.xyz/blog/privacy-on-tempo](https://tempo.xyz/blog/privacy-on-tempo); [https://docs.aztec.network/developers/docs/foundational-topics/state_management](https://docs.aztec.network/developers/docs/foundational-topics/state_management); [https://docs.aztec.network/developers/docs/aztec-nr/framework-description/functions/how_to_define_functions](https://docs.aztec.network/developers/docs/aztec-nr/framework-description/functions/how_to_define_functions); [https://docs.zksync.io/zk-stack/prividium/config/users](https://docs.zksync.io/zk-stack/prividium/config/users); [https://docs.zksync.io/zk-stack/prividium/architecture](https://docs.zksync.io/zk-stack/prividium/architecture)\]

### 3.11 Assessment of reference value for Mantle

A Zones-like layer is strategically relevant to Mantle only if Mantle wants to serve enterprise stablecoin/payment workflows where public transaction visibility is a blocker. That demand hypothesis is \[NEEDS VERIFICATION\]. The architectural idea is worth tracking because it packages privacy, liquidity access, and issuer policy enforcement into a coherent product surface rather than treating privacy as a standalone cryptography feature.

For Mantle, the highest-value lesson is not necessarily "copy Tempo Zones." It is the separation of concerns:

* Public settlement and liquidity stay on the main chain/L2.
* Private business workflows run in isolated execution domains.
* A portal contract handles escrow, exits, proofs, and callbacks.
* RPC/access control is part of the privacy boundary, not an afterthought.
* Issuer/compliance policy travels with the token.

A "Mantle Zone" concept would likely require a Mantle-hosted portal/settlement contract, an independent private execution chain or appchain, a sequencer/operator model, a validity/TEE attestation verifier, a bridge/router into Mantle liquidity, and an issuer/compliance framework. Every Mantle-specific component in that sentence is \[NEEDS VERIFICATION\], especially OP Stack compatibility, available stablecoin liquidity routes, compliance primitives, and operator/governance assumptions.

## Section 4: Mantle Relevance Notes

### Is enterprise-grade privacy a strategic need for Mantle?

\[NEEDS VERIFICATION\] The research supports that enterprise-grade privacy is a strategic need for Tempo's target payment workflows, especially payroll, payment processing, tokenized deposits, treasury, and settlement. It does not prove the same demand exists for Mantle. WHI-316 should validate Mantle's target customer segments, stablecoin payment ambitions, and whether public transaction visibility blocks actual prospects.

If Mantle is pursuing enterprise stablecoin, treasury, or payment-platform adoption \[NEEDS VERIFICATION\], a Zones-like privacy product could be a high-leverage differentiator. If Mantle's near-term strategy is DeFi/community liquidity rather than regulated enterprise flows \[NEEDS VERIFICATION\], this may be lower priority than stablecoin fee payment, memos, virtual addresses, ramps, and liquidity improvements.

### What would a "Mantle Zone" look like architecturally?

A plausible Mantle adaptation would look like this, with all Mantle-specific feasibility assumptions marked \[NEEDS VERIFICATION\]:

* A `MantleZonePortal` on Mantle L2 escrows whitelisted stablecoins and tracks deposits, proofs/attestations, and withdrawals. \[NEEDS VERIFICATION\]
* A private execution chain/appchain uses a separate chain ID, independent sequencer/operator, and scoped RPC. \[NEEDS VERIFICATION\]
* Zone-side token contracts mirror canonical Mantle token addresses where possible, with private balance/allowance semantics. \[NEEDS VERIFICATION\]
* A verifier contract on Mantle accepts ZK proof or TEE attestation for state transitions. \[NEEDS VERIFICATION\]
* Withdrawals can call Mantle liquidity venues or bridge routers before depositing into another zone-like environment. \[NEEDS VERIFICATION\]
* A token-policy layer equivalent to TIP-403 would be needed if Mantle wants issuer-defined compliance controls to travel into zones. \[NEEDS VERIFICATION\]

### Notes for WHI-315 Comparison Matrix

* Compare Tempo Zones as a private validium/appchain model, not as an ordinary L2 rollup.
* Separate privacy guarantees by observer: public observers vs RPC users vs zone sequencer/operator vs token issuer/regulator.
* Include "prover not live" as a maturity/risk row.
* Include data availability/operator recovery as a major downside row.
* Include composable withdrawals as a differentiated interoperability feature, especially route: Zone A -> Mainnet DEX -> Zone B.
* Include token policy mirroring/TIP-403 as part of the feature, not a side note.

### Notes for WHI-316 Strategy Recommendations

* Do not recommend a Mantle privacy layer without validating enterprise demand. Mark demand as \[NEEDS VERIFICATION\].
* If recommending a privacy layer, rank it against simpler payment primitives first: fee payment in stablecoins, transfer memos, virtual addresses, stablecoin onboarding, and liquidity/ramp improvements.
* Treat Tempo Zones as a design pattern: private execution domain + public liquidity/settlement + scoped RPC + issuer policy controls.
* A near-term Mantle recommendation may be "run a discovery/PoC for enterprise privacy" rather than "build Zones now," unless WHI-318/319 prove strong payment-workload demand and liquidity readiness.

## Section 5: Source Registry

| \# | URL | Description | Key Data Extracted |
| -- | -- | -- | -- |
| 1 | [https://docs.tempo.xyz/llms.txt](https://docs.tempo.xyz/llms.txt) | Official docs index used to identify relevant Tempo pages. | Zones overview, architecture, accounts, bridging, execution, proving, RPC, TIP-20/TIP-403 pages. |
| 2 | [https://docs.tempo.xyz/protocol/zones.md](https://docs.tempo.xyz/protocol/zones.md) | Tempo Zones overview. | Testnet/early-development status, private execution environment, portal escrow, sequencer trust, compliance, interoperability. |
| 3 | [https://docs.tempo.xyz/protocol/zones/architecture.md](https://docs.tempo.xyz/protocol/zones/architecture.md) | Zones architecture spec. | Validium model, no zone data on mainnet, contract architecture, chain ID derivation, trust model, DA/liveness caveats. |
| 4 | [https://docs.tempo.xyz/protocol/zones/accounts.md](https://docs.tempo.xyz/protocol/zones/accounts.md) | Account privacy spec. | Contract-level balance/allowance restrictions and why execution+RPC privacy are both required. |
| 5 | [https://docs.tempo.xyz/protocol/zones/rpc.md](https://docs.tempo.xyz/protocol/zones/rpc.md) | RPC privacy spec. | Auth tokens, method scoping, restricted/disabled methods, timing side-channel mitigation, event filtering. |
| 6 | [https://docs.tempo.xyz/protocol/zones/bridging.md](https://docs.tempo.xyz/protocol/zones/bridging.md) | Deposit/withdrawal/composability spec. | Encrypted deposits, withdrawal queue, composable callbacks, bounce-back, sender commitments. |
| 7 | [https://docs.tempo.xyz/protocol/zones/proving.md](https://docs.tempo.xyz/protocol/zones/proving.md) | Zone proving spec. | Prover not live, batch fields, verifier interface, state transition function, ZKVM/TEE modes, ancestry proofs. |
| 8 | [https://docs.tempo.xyz/protocol/zones/execution.md](https://docs.tempo.xyz/protocol/zones/execution.md) | Execution and gas spec. | Fee token mechanics, deposit/withdrawal fees, fixed 100,000 gas for TIP-20 user operations, disabled contract creation. |
| 9 | [https://docs.tempo.xyz/protocol/tip403/spec.md](https://docs.tempo.xyz/protocol/tip403/spec.md) | TIP-403 policy registry spec. | Whitelist/blacklist policy registry, token transfer authorization, issuer policy mechanics. |
| 10 | [https://tips.sh/](https://tips.sh/) | Official Tempo Improvement Proposal index. | TIP status surface; useful for confirming related protocol proposals and current testnet/mainnet/draft statuses. |
| 11 | [https://tips.sh/1011](https://tips.sh/1011) | TIP-1011 Access Key permissions. | Access keys can carry spending/call scopes; relevant to RPC authentication/access-key assumptions. |
| 12 | [https://tempo.xyz/blog/introducing-tempo-zones](https://tempo.xyz/blog/introducing-tempo-zones) | Official Zones launch blog. | EVM-compatible private chains, horizontal scaling, operator trust, testnet availability, FAQ visibility/trust notes. |
| 13 | [https://tempo.xyz/blog/privacy-on-tempo](https://tempo.xyz/blog/privacy-on-tempo) | Official privacy strategy blog. | Enterprise use cases, payroll example, operator/non-custody framing, phased production plan. |
| 14 | [https://github.com/tempoxyz/zones](https://github.com/tempoxyz/zones) | Official Zones source repository. | Public source tree for node, RPC, precompiles, and Solidity reference implementation. |
| 15 | [https://github.com/tempoxyz/zones/blob/main/specs/ref-impls/src/zone/ZonePortal.sol](https://github.com/tempoxyz/zones/blob/main/specs/ref-impls/src/zone/ZonePortal.sol) | Zone Portal reference contract. | Encrypted deposit key handling, processWithdrawal bounce-back, submitBatch verification flow. |
| 16 | [https://github.com/tempoxyz/zones/blob/main/specs/ref-impls/src/zone/PrivateZoneToken.sol](https://github.com/tempoxyz/zones/blob/main/specs/ref-impls/src/zone/PrivateZoneToken.sol) | Private token reference contract. | `balanceOf`/`allowance` access restrictions and fixed-gas transfer/approval wrappers. |
| 17 | [https://github.com/tempoxyz/zones/blob/main/crates/rpc/src/auth/token.rs](https://github.com/tempoxyz/zones/blob/main/crates/rpc/src/auth/token.rs) | RPC auth token source. | `TempoZoneRPC` token fields, zone/chain replay protection, issuance/expiry validation. |
| 18 | [https://docs.tempo.xyz/learn/tempo/privacy.md](https://docs.tempo.xyz/learn/tempo/privacy.md) | Tempo privacy overview. | Opt-in privacy positioning and Zones as native validium chains anchored to Tempo. |
| 19 | [https://docs.aztec.network/developers/docs/foundational-topics/state_management](https://docs.aztec.network/developers/docs/foundational-topics/state_management) | Aztec official docs. | Hybrid public/private state model, encrypted private state. |
| 20 | [https://docs.aztec.network/developers/docs/aztec-nr/framework-description/functions/how_to_define_functions](https://docs.aztec.network/developers/docs/aztec-nr/framework-description/functions/how_to_define_functions) | Aztec official docs. | Private functions execute on user devices; public functions execute on sequencer. |
| 21 | [https://docs.zksync.io/zk-stack/prividium/config/users](https://docs.zksync.io/zk-stack/prividium/config/users) | ZKsync Prividium official docs. | Private permissioned Validium, sensitive data off public chain, ZK proofs/state roots on Ethereum, licensed product. |
| 22 | [https://docs.zksync.io/zk-stack/prividium/architecture](https://docs.zksync.io/zk-stack/prividium/architecture) | ZKsync Prividium architecture docs. | Private ZKsync Chain, own sequencer/prover, Proxy RPC, permissioning, Ethereum finalization via ZKsync Gateway. |

## Section 6: Confidence Assessment

* ✅ **Verified** — Tempo Zones are early-development/testnet-only; this is directly stated in official docs. \[Source: [https://docs.tempo.xyz/protocol/zones.md](https://docs.tempo.xyz/protocol/zones.md)\]
* ✅ **Verified** — Zones are private validium-style chains with separate sequencers and no zone transaction data published on Tempo Mainnet. \[Source: [https://docs.tempo.xyz/protocol/zones/architecture.md](https://docs.tempo.xyz/protocol/zones/architecture.md)\]
* ✅ **Verified** — Sequencer/operator sees all zone activity and is trusted for privacy, liveness, ordering, inclusion, and data availability. \[Source: [https://docs.tempo.xyz/protocol/zones/architecture.md](https://docs.tempo.xyz/protocol/zones/architecture.md)\]
* ✅ **Verified** — Zone Portal locks mainnet funds, processes deposits/withdrawals, and verifies batches in the reference implementation. \[Source: [https://docs.tempo.xyz/protocol/zones/architecture.md](https://docs.tempo.xyz/protocol/zones/architecture.md); [https://github.com/tempoxyz/zones/blob/main/specs/ref-impls/src/zone/ZonePortal.sol](https://github.com/tempoxyz/zones/blob/main/specs/ref-impls/src/zone/ZonePortal.sol)\]
* ✅ **Verified** — Contract-level private balances/allowances and RPC-level scoping are official design requirements. \[Source: [https://docs.tempo.xyz/protocol/zones/accounts.md](https://docs.tempo.xyz/protocol/zones/accounts.md); [https://docs.tempo.xyz/protocol/zones/rpc.md](https://docs.tempo.xyz/protocol/zones/rpc.md)\]
* ✅ **Verified** — Encrypted deposits and sender-tagged withdrawals are specified in official docs and partly reflected in source. \[Source: [https://docs.tempo.xyz/protocol/zones/bridging.md](https://docs.tempo.xyz/protocol/zones/bridging.md); [https://github.com/tempoxyz/zones/blob/main/specs/ref-impls/src/zone/ZonePortal.sol](https://github.com/tempoxyz/zones/blob/main/specs/ref-impls/src/zone/ZonePortal.sol)\]
* ✅ **Verified** — Fixed 100,000 gas for user-facing TIP-20 operations and disabled contract creation are official zone execution rules. \[Source: [https://docs.tempo.xyz/protocol/zones/execution.md](https://docs.tempo.xyz/protocol/zones/execution.md)\]
* ✅ **Verified** — Zone prover is not yet live; the ZKVM/TEE state transition function is planned design. \[Source: [https://docs.tempo.xyz/protocol/zones/proving.md](https://docs.tempo.xyz/protocol/zones/proving.md)\]
* ✅ **Verified** — Tempo's official blog positions Zones around enterprise privacy and stablecoin workflows. \[Source: [https://tempo.xyz/blog/privacy-on-tempo](https://tempo.xyz/blog/privacy-on-tempo)\]
* ⚠️ **Inferred** — Tempo Zones are a strong reference design for enterprise stablecoin privacy because they combine privacy, compliance, liquidity access, and UX. This synthesizes multiple official sources rather than quoting one direct claim.
* ⚠️ **Inferred** — ZKsync Prividium is the closest comparison among the listed alternatives because it is also a permissioned private Validium with restricted RPC and proofs/state roots. This is based on official ZKsync docs, but product maturity/licensing details need separate strategy review.
* ❓ **Uncertain** — Mantle has enough enterprise stablecoin/privacy demand to justify a Zones-like product. \[NEEDS VERIFICATION\]
* ❓ **Uncertain** — A Mantle implementation can fit cleanly into OP Stack, Mantle's DA/security model, and current stablecoin/liquidity architecture. \[NEEDS VERIFICATION\]
* ❓ **Uncertain** — Tempo's production prover/audit/security posture after launch; the official docs only describe planned proving and current testnet status. \[NEEDS VERIFICATION\]

## Section 7: Open Questions

1. What is Tempo's production timeline for the zone prover, and will the first production deployment use SP1, SGX/TDX, or both? \[NEEDS VERIFICATION\]
2. What is the audited escape/recovery story if a zone sequencer disappears, withholds data, or refuses to include withdrawals? \[NEEDS VERIFICATION\]
3. How will Tempo expose or certify operator behavior for enterprise customers, auditors, and regulators without weakening privacy? \[NEEDS VERIFICATION\]
4. What exact metadata leakage remains for cross-zone swaps/transfers: token, amount, source zone, destination zone, timing, fee, and operator-level logs? \[NEEDS VERIFICATION\]
5. Can issuer TIP-403 policy updates always be mirrored into zones without race conditions, stale state risk, or withdrawal griefing? \[NEEDS VERIFICATION\]
6. For WHI-315: how should the comparison matrix score Tempo Zones against Mantle if the feature is testnet-only and prover-not-live? \[NEEDS VERIFICATION\]
7. For WHI-316: is enterprise privacy actually a top Mantle customer need, or would stablecoin-native fees/memos/virtual addresses/liquidity deliver more value first? \[NEEDS VERIFICATION\]
8. What would the minimum Mantle PoC include: portal contract, scoped RPC, private token contract, TEE verifier, ZK proof, or just an enterprise discovery prototype? \[NEEDS VERIFICATION\]
9. Does Mantle have or want a TIP-403-equivalent issuer policy registry for stablecoins? \[NEEDS VERIFICATION\]
10. Would Mantle be better served by partnering with an existing privacy stack such as Aztec/ZKsync Prividium rather than building a native Zones-like layer? \[NEEDS VERIFICATION\]
