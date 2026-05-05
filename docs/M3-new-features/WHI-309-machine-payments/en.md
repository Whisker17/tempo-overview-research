# [Section] Machine Payments Protocol (MPP) & AI Agent Payments

## Section 1: Executive Summary

MPP matters because it turns HTTP `402 Payment Required` into a programmable payment handshake that agents can execute without API keys, signup flows, or separate billing accounts. Tempo's implementation combines one-shot onchain stablecoin payments with session channels and SSE voucher renewal, making it especially relevant to AI workloads where pricing is per call, per token, or per streamed chunk.

The biggest research caveat: official docs and source verify a payment-channel escrow contract, but I could not verify the issue's phrase "Channel Escrow Precompile (TIP-1034)" in `tips.sh` or docs. Treat the TIP-1034/precompile label as `[NEEDS VERIFICATION]` until a canonical TIP or source path is found.

## Section 2: Key Findings

* MPP is presented by Tempo as an open machine-to-machine payment standard co-authored by Stripe and Tempo, using inline HTTP payments so agents, apps, or humans can pay during a request without API keys, billing accounts, or signup flows. \[Source: [https://docs.tempo.xyz/learn/tempo/machine-payments.md](https://docs.tempo.xyz/learn/tempo/machine-payments.md)\]
* The core flow is a standard HTTP 402 loop: request, `WWW-Authenticate: Payment` challenge, client payment/credential, retry with `Authorization: Payment`, then `200 OK` plus `Payment-Receipt`. \[Source: [https://docs.tempo.xyz/guide/machine-payments.md](https://docs.tempo.xyz/guide/machine-payments.md); [https://paymentauth.org/draft-httpauth-payment-00.txt](https://paymentauth.org/draft-httpauth-payment-00.txt)\]
* Tempo exposes two base payment intents: Charge for one-time per-request payments and Session for continuous pay-as-you-go usage. Tempo docs position Charge at \~500ms onchain confirmation and Session at near-zero incremental latency through offchain vouchers. \[Source: [https://docs.tempo.xyz/guide/machine-payments.md](https://docs.tempo.xyz/guide/machine-payments.md)\]
* Sessions are the critical MPP primitive for AI agents: the client deposits into escrow once, signs EIP-712 cumulative vouchers offchain as usage accrues, and the server settles periodically onchain. \[Source: [https://docs.tempo.xyz/guide/machine-payments/pay-as-you-go.md](https://docs.tempo.xyz/guide/machine-payments/pay-as-you-go.md); [https://tempo.xyz/blog/mpp-sessions](https://tempo.xyz/blog/mpp-sessions)\]
* Streamed payments extend sessions over SSE. The server can charge per token or chunk, emit `payment-need-voucher` when channel balance is low, and resume after the client signs a fresh voucher. \[Source: [https://docs.tempo.xyz/guide/machine-payments/streamed-payments.md](https://docs.tempo.xyz/guide/machine-payments/streamed-payments.md); [https://github.com/wevm/mppx/blob/1d40cb247546316c4dc884de9ae6f239b0f40789/src/tempo/session/Sse.ts#L1-L130](https://github.com/wevm/mppx/blob/1d40cb247546316c4dc884de9ae6f239b0f40789/src/tempo/session/Sse.ts#L1-L130)\]
* `mppx` supports client-side fetch polyfilling and server-side payment middleware for Next.js, Hono, Express, and Fetch API routes, so integration is designed to be shallow for normal HTTP services. \[Source: [https://docs.tempo.xyz/guide/machine-payments/client.md](https://docs.tempo.xyz/guide/machine-payments/client.md); [https://docs.tempo.xyz/guide/machine-payments/server.md](https://docs.tempo.xyz/guide/machine-payments/server.md)\]
* The ecosystem is already framed around agent service procurement: official pages list MPP services for LLMs, web search, compute/code execution, browser automation, financial data, storage, media generation, translation, and agent-to-agent services. \[Source: [https://docs.tempo.xyz/guide/machine-payments/use-cases/ai-model-access.md](https://docs.tempo.xyz/guide/machine-payments/use-cases/ai-model-access.md); [https://docs.tempo.xyz/guide/machine-payments/use-cases/web-search-and-research.md](https://docs.tempo.xyz/guide/machine-payments/use-cases/web-search-and-research.md); [https://docs.tempo.xyz/guide/machine-payments/use-cases/agent-to-agent.md](https://docs.tempo.xyz/guide/machine-payments/use-cases/agent-to-agent.md)\]
* The official TIP registry currently does not list TIP-1034, and `https://tips.sh/1034` returns a not-found state. Source code verifies default escrow contract addresses and escrow ABI methods, but not the TIP-1034 label or a precompile classification. \[Source: [https://tips.sh/](https://tips.sh/); [https://tips.sh/1034](https://tips.sh/1034); [https://github.com/wevm/mppx/blob/1d40cb247546316c4dc884de9ae6f239b0f40789/src/tempo/internal/defaults.ts#L32-L42](https://github.com/wevm/mppx/blob/1d40cb247546316c4dc884de9ae6f239b0f40789/src/tempo/internal/defaults.ts#L32-L42); [https://github.com/wevm/mppx/blob/1d40cb247546316c4dc884de9ae6f239b0f40789/src/tempo/session/escrow.abi.ts#L346-L450](https://github.com/wevm/mppx/blob/1d40cb247546316c4dc884de9ae6f239b0f40789/src/tempo/session/escrow.abi.ts#L346-L450)\]

## Section 3: Technical Deep Dive

### MPP Protocol Architecture

```mermaid
sequenceDiagram
  participant Client as Client or Agent
  participant Server as MPP-enabled Server
  participant Rail as Payment Rail or Tempo

  Client->>Server: GET or POST /resource
  Server-->>Client: 402 Payment Required + WWW-Authenticate: Payment Challenge
  Client->>Rail: Fulfill payment or sign voucher
  Rail-->>Client: Transaction hash, channel state, or signed credential material
  Client->>Server: Retry request + Authorization: Payment Credential
  Server->>Rail: Verify transfer, channel, or voucher as needed
  Server-->>Client: 200 OK + Payment-Receipt
```

The protocol is split into a wire/auth layer and payment methods. The wire layer defines how challenges, credentials, and receipts travel through HTTP headers; the payment method defines whether the credential is a Tempo stablecoin transfer, a Tempo session voucher, a Stripe card payment, Lightning, or another rail. Tempo's docs describe MPP as rail-agnostic, with stablecoins on Tempo, cards via Stripe, Bitcoin via Lightning, and custom methods. \[Source: [https://docs.tempo.xyz/learn/tempo/machine-payments.md](https://docs.tempo.xyz/learn/tempo/machine-payments.md); [https://paymentauth.org/draft-httpauth-payment-00.txt](https://paymentauth.org/draft-httpauth-payment-00.txt)\]

### Client Implementation

Client integration is designed around automatic `402` handling. In TypeScript, `Mppx.create({ methods: [tempo({ account })] })` can polyfill `fetch`, so existing `fetch()` calls trigger the payment flow in the background. The non-polyfill mode exposes `mppx.fetch()` and manual `createCredential()` for explicit payment UI or retry handling. \[Source: [https://docs.tempo.xyz/guide/machine-payments/client.md](https://docs.tempo.xyz/guide/machine-payments/client.md)\]

For terminal and agent use, `tempo request` behaves like curl with automatic MPP handling: it reads the 402 challenge, signs/submits payment, and retries with the credential. `tempo wallet services` is the service discovery path, exposing endpoint URLs, methods, pricing, and schemas. \[Source: [https://docs.tempo.xyz/cli/request.md](https://docs.tempo.xyz/cli/request.md); [https://docs.tempo.xyz/wallet/reference.md](https://docs.tempo.xyz/wallet/reference.md)\]

### Server Implementation

Servers use `mppx` middleware around normal routes. Official examples cover Next.js, Hono, Express, and raw Fetch API. The payment-gated handler only runs after the payment is verified; otherwise the middleware returns the 402 challenge. Server configuration includes a TIP-20 `currency`, `recipient`, optional `realm`, and optional `feePayer` for pull-mode gas sponsorship. \[Source: [https://docs.tempo.xyz/guide/machine-payments/server.md](https://docs.tempo.xyz/guide/machine-payments/server.md)\]

### Payment Mode Comparison

| Mode | Payment primitive | Best fit | Latency profile | Onchain cost pattern | Technical notes |
| -- | -- | -- | -- | -- | -- |
| One-Time Payments / Tempo Charge | Per-request TIP-20 transfer encoded as `mppx.charge` credential | Search queries, content access, discrete API calls | Tempo docs cite \~500ms onchain confirmation | One settlement per paid request | Supports pull mode where client signs and server broadcasts, and push mode where client broadcasts then sends tx hash. Fee sponsorship is available for pull mode. \[Source: [https://docs.tempo.xyz/guide/machine-payments/one-time-payments.md](https://docs.tempo.xyz/guide/machine-payments/one-time-payments.md); [https://docs.tempo.xyz/guide/machine-payments/server.md](https://docs.tempo.xyz/guide/machine-payments/server.md)\] |
| Pay-As-You-Go / Tempo Session | Onchain deposit into escrow plus offchain cumulative vouchers | LLM APIs, metered services, repeated calls | First channel open has onchain cost; subsequent vouchers avoid per-request chain latency | Amortized across many requests, with periodic settlement | Docs describe deposit, channel creation, EIP-712 vouchers, top-up, close, refund of unused deposit. Source confirms escrow `open`, `topUp`, `settle`, `close`, `requestClose`, and `withdraw` ABI methods. \[Source: [https://docs.tempo.xyz/guide/machine-payments/pay-as-you-go.md](https://docs.tempo.xyz/guide/machine-payments/pay-as-you-go.md); [https://github.com/wevm/mppx/blob/1d40cb247546316c4dc884de9ae6f239b0f40789/src/tempo/session/escrow.abi.ts#L346-L450](https://github.com/wevm/mppx/blob/1d40cb247546316c4dc884de9ae6f239b0f40789/src/tempo/session/escrow.abi.ts#L346-L450)\] |
| Streamed Payments | Session vouchers carried alongside Server-Sent Events | Per-token LLM output, chunked media/data streaming | Stream can continue while voucher updates are requested mid-stream | Same as sessions, with balance renewal during stream | Server charges per yielded chunk or manual `stream.charge()` call; low balance emits `payment-need-voucher` and resumes after new voucher. \[Source: [https://docs.tempo.xyz/guide/machine-payments/streamed-payments.md](https://docs.tempo.xyz/guide/machine-payments/streamed-payments.md); [https://github.com/wevm/mppx/blob/1d40cb247546316c4dc884de9ae6f239b0f40789/src/tempo/session/Sse.ts#L1-L130](https://github.com/wevm/mppx/blob/1d40cb247546316c4dc884de9ae6f239b0f40789/src/tempo/session/Sse.ts#L1-L130)\] |

### Source-Code Notes On Sessions

`mppx` source exposes default Tempo chain IDs, default currencies, and escrow contract addresses for mainnet and testnet. The default escrow addresses are normal address constants in SDK source; this supports the existence of an escrow contract but does not verify the "precompile" wording. \[Source: [https://github.com/wevm/mppx/blob/1d40cb247546316c4dc884de9ae6f239b0f40789/src/tempo/internal/defaults.ts#L3-L42](https://github.com/wevm/mppx/blob/1d40cb247546316c4dc884de9ae6f239b0f40789/src/tempo/internal/defaults.ts#L3-L42)\]

The wallet source constructs session open and top-up operations as two-call sequences: token `approve` followed by escrow `open`, or token `approve` followed by escrow `topUp`. That again suggests contract-mediated escrow flow, not a verified precompile. \[Source: [https://github.com/tempoxyz/wallet/blob/fcf2afd10db4d936fa2118dd7cd06654ebca5435/crates/tempo-common/src/payment/session/tx.rs#L265-L334](https://github.com/tempoxyz/wallet/blob/fcf2afd10db4d936fa2118dd7cd06654ebca5435/crates/tempo-common/src/payment/session/tx.rs#L265-L334)\]

The wallet architecture document describes session orchestration as challenge, deposit, reuse, open, and request stages, with local SQLite channel persistence and explicit channel close lifecycle. \[Source: [https://github.com/tempoxyz/wallet/blob/fcf2afd10db4d936fa2118dd7cd06654ebca5435/ARCHITECTURE.md#L177-L215](https://github.com/tempoxyz/wallet/blob/fcf2afd10db4d936fa2118dd7cd06654ebca5435/ARCHITECTURE.md#L177-L215)\]

### MPP Ecosystem Map

| Use case | Officially listed services | Payment mode fit | Notes |
| -- | -- | -- | -- |
| AI models | OpenAI, Anthropic, Google Gemini, DeepSeek, Mistral, OpenRouter, Grok, Perplexity | Sessions and streamed payments | Docs explicitly call Sessions ideal because providers can verify vouchers without blockchain calls during inference. \[Source: [https://docs.tempo.xyz/guide/machine-payments/use-cases/ai-model-access.md](https://docs.tempo.xyz/guide/machine-payments/use-cases/ai-model-access.md)\] |
| Web search and research | Parallel, Exa, Brave, Firecrawl, Diffbot, Oxylabs | Charge | Search query price is known per request, so one-time payment is the natural fit. \[Source: [https://docs.tempo.xyz/guide/machine-payments/use-cases/web-search-and-research.md](https://docs.tempo.xyz/guide/machine-payments/use-cases/web-search-and-research.md)\] |
| Compute and code execution | Modal, Judge0, Build With Locus | Charge for short tasks; Sessions for metered compute | Docs split discrete code execution from longer metered workloads. \[Source: [https://docs.tempo.xyz/guide/machine-payments/use-cases/compute-and-code-execution.md](https://docs.tempo.xyz/guide/machine-payments/use-cases/compute-and-code-execution.md)\] |
| Browser automation and scraping | Browserbase, 2Captcha, Oxylabs, Firecrawl, Diffbot | Charge | Per browser session, scrape, or CAPTCHA task. \[Source: [https://docs.tempo.xyz/guide/machine-payments/use-cases/browser-automation.md](https://docs.tempo.xyz/guide/machine-payments/use-cases/browser-automation.md)\] |
| Financial and market data | Alpha Vantage, CoinGecko, EDGAR, EDGAR Full-Text, Exchange Rates | Charge | Docs frame these as per-data-request payments with 402 price discovery. \[Source: [https://docs.tempo.xyz/guide/machine-payments/use-cases/financial-data.md](https://docs.tempo.xyz/guide/machine-payments/use-cases/financial-data.md)\] |
| Agent-to-agent services | Auto.exchange, AgentMail | Charge initially; Sessions possible for long work | Official docs position MPP as the payment layer for agents hiring agents. \[Source: [https://docs.tempo.xyz/guide/machine-payments/use-cases/agent-to-agent.md](https://docs.tempo.xyz/guide/machine-payments/use-cases/agent-to-agent.md)\] |
| Paid developer RPC | MPP-gated Tempo RPC, Foundry `cast`, `forge`, `anvil`, `chisel` | Sessions | Foundry reuses channels across invocations and tops up automatically. \[Source: [https://docs.tempo.xyz/sdk/foundry/mpp.md](https://docs.tempo.xyz/sdk/foundry/mpp.md)\] |

### Comparative Analysis

**MPP vs Lightning Network.** Lightning is a Bitcoin payment-channel network for offchain BTC micropayments. MPP is an HTTP authentication/payment negotiation standard that can use Lightning as one payment method. The key difference is layer: Lightning routes value, while MPP standardizes how an HTTP service asks for and verifies payment. \[Source: [https://docs.tempo.xyz/learn/tempo/machine-payments.md](https://docs.tempo.xyz/learn/tempo/machine-payments.md); [https://lightning.network/lightning-network-paper.pdf](https://lightning.network/lightning-network-paper.pdf)\]

**MPP vs API key billing.** API-key billing requires account creation, credentials, invoices, usage limits, and provider-specific onboarding. MPP moves price discovery and payment into the HTTP request, allowing agents to switch providers by URL and pay per request or session. \[Source: [https://docs.tempo.xyz/guide/machine-payments/use-cases/web-search-and-research.md](https://docs.tempo.xyz/guide/machine-payments/use-cases/web-search-and-research.md); [https://docs.tempo.xyz/guide/machine-payments/use-cases/ai-model-access.md](https://docs.tempo.xyz/guide/machine-payments/use-cases/ai-model-access.md)\]

**MPP vs Stripe Connect.** Stripe Connect is for platforms and marketplaces that onboard connected accounts, create/split charges, manage balances, and pay out connected accounts. MPP instead targets machine-readable request-time payments. The two are not strict substitutes: Connect handles platform payment operations, while MPP is an agent/API access protocol that can include card rails via Stripe. \[Source: [https://docs.stripe.com/connect](https://docs.stripe.com/connect); [https://docs.tempo.xyz/learn/tempo/machine-payments.md](https://docs.tempo.xyz/learn/tempo/machine-payments.md)\]

### Implications For Mantle: AI Agent Economy Opportunity Analysis

MPP's thesis is strongest where agents need to buy small units of digital capability: model tokens, search results, code execution, data enrichment, browser automation, and agent labor. For Mantle, the relevant strategic question is whether to compete at the payment-rail layer, the HTTP payment-method layer, or the service-directory/DX layer.

A Mantle-compatible MPP approach would likely require four layers: a stablecoin settlement primitive, client/server SDK support, wallet/agent spending controls, and service discovery. Any claim that Mantle can provide these today is `[NEEDS VERIFICATION]`; this document only establishes that Tempo's version uses these layers and that MPP itself is rail-agnostic.

## Section 4: Mantle Relevance Notes

### Should Mantle position itself for the AI agent economy?

Yes, as a strategy hypothesis worth evaluating, not as a settled conclusion. The official Tempo material shows a coherent agentic commerce wedge: agents need web services, service providers need per-request monetization, and stablecoin micropayments remove account/API-key friction. Mantle should evaluate whether this matches its target developer and liquidity base. Mantle demand, current stablecoin liquidity, gas UX, RPC latency, and wallet automation maturity are all `[NEEDS VERIFICATION]`.

### Could MPP or a similar standard be adopted on Mantle?

Technically plausible at the protocol-adjacent application layer, because MPP is rail-agnostic and separates HTTP payment negotiation from the payment method. A Mantle implementation could define a Mantle payment method for ERC-20/stablecoin transfers or deploy a session escrow contract/channel manager. However, production competitiveness would depend on finality, fees, wallet signing flows, fee sponsorship or gas abstraction, service discovery, SDKs, and security review. Each Mantle-specific feasibility claim is `[NEEDS VERIFICATION]`.

### Notes For WHI-315 Comparison Matrix

* Compare MPP as a stack, not a single chain feature: HTTP auth standard, payment method, escrow/session primitive, wallet/CLI, SDK, service directory.
* Do not classify "Channel Escrow Precompile (TIP-1034)" as verified. Current evidence supports escrow contract addresses and ABI, not a published TIP-1034 or precompile.
* Include separate rows for Charge, Sessions, and Streamed Payments; they solve different workload shapes.
* Separate Tempo-native features from external ecosystem integrations. OpenAI/Anthropic/Gemini services are listed as MPP endpoints, but that does not prove provider-native adoption by those companies without further verification.

### Notes For WHI-316 Strategy Recommendations

* The high-value Mantle recommendation is not "copy MPP" in isolation. It is to test whether Mantle can own a repeatable agent payments lane: stablecoin payments, spending-scoped agent wallets, MPP-compatible HTTP middleware, and a directory of paid services.
* A lower-risk first step may be SDK/service-directory experimentation before any protocol changes. Onchain session escrow can be prototyped as a contract before arguing for precompile/protocol treatment. `[NEEDS VERIFICATION]`
* If Mantle wants protocol-level differentiation, evaluate whether gas abstraction, fee sponsorship, payment prioritization, and stablecoin-native UX are more foundational than MPP itself. `[NEEDS VERIFICATION]`

## Section 5: Source Registry

| \# | URL | Description | Key Data Extracted |
| -- | -- | -- | -- |
| 1 | [https://docs.tempo.xyz/llms.txt](https://docs.tempo.xyz/llms.txt) | Official docs index | Confirmed MPP page set and use-case pages. |
| 2 | [https://docs.tempo.xyz/learn/tempo/machine-payments.md](https://docs.tempo.xyz/learn/tempo/machine-payments.md) | Tempo learn page | MPP co-authored by Stripe and Tempo; rail-agnostic methods; Tempo rationale. |
| 3 | [https://docs.tempo.xyz/guide/machine-payments.md](https://docs.tempo.xyz/guide/machine-payments.md) | MPP overview guide | 402 challenge/credential/receipt flow; Charge vs Session comparison. |
| 4 | [https://docs.tempo.xyz/guide/machine-payments/client.md](https://docs.tempo.xyz/guide/machine-payments/client.md) | Client quickstart | `fetch` polyfill, `mppx.fetch`, manual credential handling, receipts. |
| 5 | [https://docs.tempo.xyz/guide/machine-payments/server.md](https://docs.tempo.xyz/guide/machine-payments/server.md) | Server quickstart | Next.js/Hono/Express/Fetch middleware, realm, push/pull, fee sponsorship. |
| 6 | [https://docs.tempo.xyz/guide/machine-payments/one-time-payments.md](https://docs.tempo.xyz/guide/machine-payments/one-time-payments.md) | Charge guide | `mppx.charge`, per-request TIP-20 payment, framework examples. |
| 7 | [https://docs.tempo.xyz/guide/machine-payments/pay-as-you-go.md](https://docs.tempo.xyz/guide/machine-payments/pay-as-you-go.md) | Session guide | Deposit, escrow channel, EIP-712 cumulative vouchers, top-up, close, refund. |
| 8 | [https://docs.tempo.xyz/guide/machine-payments/streamed-payments.md](https://docs.tempo.xyz/guide/machine-payments/streamed-payments.md) | Streaming guide | SSE billing, per-token charging, `payment-need-voucher`, resume behavior. |
| 9 | [https://docs.tempo.xyz/guide/machine-payments/agent.md](https://docs.tempo.xyz/guide/machine-payments/agent.md) | Agent quickstart | CLI service discovery, dry-run cost preview, `tempo request` flow. |
| 10 | [https://docs.tempo.xyz/cli/request.md](https://docs.tempo.xyz/cli/request.md) and [https://docs.tempo.xyz/wallet/reference.md](https://docs.tempo.xyz/wallet/reference.md) | CLI reference | `tempo request` automatic 402 flow, service directory, sessions commands. |
| 11 | [https://tempo.xyz/blog/mpp-sessions](https://tempo.xyz/blog/mpp-sessions) | Official blog, Apr 2 2026 | Sessions rationale, two onchain tx model, cumulative vouchers, web-scale framing. |
| 12 | [https://tips.sh/](https://tips.sh/) and [https://tips.sh/1034](https://tips.sh/1034) | Official TIP registry | TIP-1034 not listed; `/1034` not found. |
| 13 | [https://docs.tempo.xyz/protocol/tips/tip-1035.md](https://docs.tempo.xyz/protocol/tips/tip-1035.md) | TIP-1035 | Nearby TIP verifies implicit approval list, but not Channel Escrow/TIP-1034. |
| 14 | [https://paymentauth.org/draft-httpauth-payment-00.txt](https://paymentauth.org/draft-httpauth-payment-00.txt) | Payment HTTP Authentication draft | Wire-level 402 auth scheme. |
| 15 | [https://paymentauth.org/draft-tempo-session-00.txt](https://paymentauth.org/draft-tempo-session-00.txt) | Tempo session method draft | Tempo session method and channel/voucher framing. |
| 16 | [https://github.com/wevm/mppx/blob/1d40cb247546316c4dc884de9ae6f239b0f40789/src/tempo/session/escrow.abi.ts#L346-L450](https://github.com/wevm/mppx/blob/1d40cb247546316c4dc884de9ae6f239b0f40789/src/tempo/session/escrow.abi.ts#L346-L450) | `mppx` source | Escrow ABI includes open, requestClose, settle, topUp, withdraw. |
| 17 | [https://github.com/wevm/mppx/blob/1d40cb247546316c4dc884de9ae6f239b0f40789/src/tempo/internal/defaults.ts#L3-L42](https://github.com/wevm/mppx/blob/1d40cb247546316c4dc884de9ae6f239b0f40789/src/tempo/internal/defaults.ts#L3-L42) | `mppx` source | Chain IDs, token defaults, default escrow contract addresses. |
| 18 | [https://github.com/tempoxyz/wallet/blob/fcf2afd10db4d936fa2118dd7cd06654ebca5435/README.md#L17-L106](https://github.com/tempoxyz/wallet/blob/fcf2afd10db4d936fa2118dd7cd06654ebca5435/README.md#L17-L106) | Tempo Wallet source | CLI MPP support, zero-config 402 flow, session payments. |
| 19 | [https://github.com/tempoxyz/wallet/blob/fcf2afd10db4d936fa2118dd7cd06654ebca5435/ARCHITECTURE.md#L177-L215](https://github.com/tempoxyz/wallet/blob/fcf2afd10db4d936fa2118dd7cd06654ebca5435/ARCHITECTURE.md#L177-L215) | Tempo Wallet architecture | Session stages, voucher transport, channel lifecycle, close timing. |
| 20 | [https://github.com/tempoxyz/wallet/blob/fcf2afd10db4d936fa2118dd7cd06654ebca5435/crates/tempo-common/src/payment/session/tx.rs#L265-L334](https://github.com/tempoxyz/wallet/blob/fcf2afd10db4d936fa2118dd7cd06654ebca5435/crates/tempo-common/src/payment/session/tx.rs#L265-L334) | Tempo Wallet source | Escrow open/top-up transaction construction. |
| 21 | [https://docs.tempo.xyz/guide/machine-payments/use-cases/ai-model-access.md](https://docs.tempo.xyz/guide/machine-payments/use-cases/ai-model-access.md) | Use-case page | LLM provider endpoints and per-token/session rationale. |
| 22 | [https://docs.tempo.xyz/guide/machine-payments/use-cases/web-search-and-research.md](https://docs.tempo.xyz/guide/machine-payments/use-cases/web-search-and-research.md) | Use-case page | Search/research provider endpoints and Charge fit. |
| 23 | [https://docs.tempo.xyz/guide/machine-payments/use-cases/compute-and-code-execution.md](https://docs.tempo.xyz/guide/machine-payments/use-cases/compute-and-code-execution.md) | Use-case page | Compute/code execution services and mode fit. |
| 24 | [https://docs.tempo.xyz/guide/machine-payments/use-cases/browser-automation.md](https://docs.tempo.xyz/guide/machine-payments/use-cases/browser-automation.md) | Use-case page | Browser automation and scraping services. |
| 25 | [https://docs.tempo.xyz/guide/machine-payments/use-cases/financial-data.md](https://docs.tempo.xyz/guide/machine-payments/use-cases/financial-data.md) | Use-case page | Financial data services. |
| 26 | [https://docs.tempo.xyz/guide/machine-payments/use-cases/agent-to-agent.md](https://docs.tempo.xyz/guide/machine-payments/use-cases/agent-to-agent.md) | Use-case page | Auto.exchange and AgentMail agent-to-agent services. |
| 27 | [https://docs.tempo.xyz/sdk/foundry/mpp.md](https://docs.tempo.xyz/sdk/foundry/mpp.md) | Foundry MPP page | Foundry automatic 402 handling, channel reuse, top-up. |
| 28 | [https://docs.stripe.com/connect](https://docs.stripe.com/connect) | Stripe official docs | Connect marketplace/platform payment management comparison. |
| 29 | [https://lightning.network/lightning-network-paper.pdf](https://lightning.network/lightning-network-paper.pdf) | Lightning Network paper | Lightning as Bitcoin offchain micropayment channel network. |

## Section 6: Confidence Assessment

* ✅ **Verified** — MPP's 402 challenge, credential, and receipt model is documented in Tempo docs and Payment HTTP Authentication drafts.
* ✅ **Verified** — Tempo docs distinguish Charge and Session, and source verifies escrow ABI methods and default escrow contract addresses.
* ✅ **Verified** — Streamed payments use SSE with voucher renewal events; docs and `mppx` source both confirm this.
* ✅ **Verified** — `mppx` supports client fetch handling and server middleware across Next.js, Hono, Express, and Fetch API.
* ✅ **Verified** — Official docs list MPP service categories and example endpoints across LLMs, search, compute, browser automation, financial data, and agent-to-agent services.
* ⚠️ **Inferred** — MPP's best Mantle path is likely an application/SDK/service-directory strategy before protocol changes. This follows from MPP's rail-agnostic architecture but needs Mantle-specific feasibility review.
* ⚠️ **Inferred** — A Mantle session implementation could be contract-based before any precompile. Source verifies Tempo's current SDK points at escrow contract addresses, but Mantle feasibility is untested.
* ❓ **Uncertain** — The issue's "Channel Escrow Precompile (TIP-1034)" wording is not verified. Official TIP registry omits TIP-1034, `/1034` returns not found, and source evidence points to escrow contracts/ABI rather than a verified precompile.
* ❓ **Uncertain** — Exact service directory count. One official page says more than 100 services at launch, while several use-case pages say 85+ services. Treat exact count as `[NEEDS VERIFICATION]`.
* ❓ **Uncertain** — Production volume, revenue, and adoption quality for listed MPP services. Official docs list endpoints, but usage metrics were not found in official sources.

## Section 7: Open Questions

1. Where is the canonical TIP-1034 text, if it exists? `tips.sh`, docs, and checked source paths did not verify it. This should be `[NEEDS VERIFICATION]` in WHI-317 and should not be used as a confirmed comparison row in WHI-315.
2. Is the payment-channel escrow a deployed contract, a precompile, or both across Tempo network versions? Current `mppx` defaults are contract addresses; the "precompile" wording remains unverified.
3. What is the canonical MPP service directory count as of May 4, 2026: 85+, 100+, or another number?
4. Which listed endpoints are operated by first-party providers versus wrappers/proxies? Example: OpenAI/Anthropic/Gemini endpoints are listed by Tempo docs, but provider-native commercial relationship is `[NEEDS VERIFICATION]`.
5. For Mantle, what are current finality, fee, stablecoin liquidity, fee sponsorship, and account abstraction constraints? No Mantle-specific feasibility claim should be promoted without WHI-315/316 validation.
6. Should Mantle pursue an MPP-compatible payment method, a broader agent-service directory, or underlying stablecoin payment UX first? This belongs in WHI-316 strategy scoring.
7. How should compliance, spending caps, key management, and refund/settlement disputes be handled for autonomous agents on Mantle? Tempo Wallet shows scoped keys and local session state, but Mantle's equivalent is `[NEEDS VERIFICATION]`.
