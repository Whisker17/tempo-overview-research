# [章节] Machine Payments Protocol (MPP) 与 AI Agent 支付

## 第一节：执行摘要

MPP 的重要性在于，它将 HTTP `402 Payment Required` 转变为可编程的支付握手，使 agent 无需 API key、注册流程或独立计费账户即可完成支付。Tempo 的实现将一次性链上稳定币支付与 Session 通道和 SSE voucher 续签相结合，对于按调用次数、按 token 数或按流式传输块定价的 AI 工作负载尤为相关。

最大的研究注意事项：官方文档和源代码验证了支付通道 escrow 合约的存在，但我无法在 `tips.sh` 或文档中核实问题描述中的"Channel Escrow Precompile (TIP-1034)"这一说法。在找到规范的 TIP 或源代码路径之前，请将 TIP-1034/precompile 标签视为 `[需要核实]`。

## 第二节：核心发现

* MPP 被 Tempo 定位为由 Stripe 和 Tempo 共同起草的开放式机器对机器支付标准，通过内联 HTTP 支付，使 agent、应用或人类在无需 API key、计费账户或注册流程的情况下即可在请求过程中完成支付。\[来源：[https://docs.tempo.xyz/learn/tempo/machine-payments.md](https://docs.tempo.xyz/learn/tempo/machine-payments.md)\]
* 核心流程是标准的 HTTP 402 循环：请求 → `WWW-Authenticate: Payment` 挑战 → 客户端支付/凭证 → 携带 `Authorization: Payment` 重试 → `200 OK` 加 `Payment-Receipt`。\[来源：[https://docs.tempo.xyz/guide/machine-payments.md](https://docs.tempo.xyz/guide/machine-payments.md)；[https://paymentauth.org/draft-httpauth-payment-00.txt](https://paymentauth.org/draft-httpauth-payment-00.txt)\]
* Tempo 提供两种基础支付意图：Charge 用于一次性单请求支付，Session 用于持续的按量付费使用。Tempo 文档将 Charge 定位为约 500 毫秒的链上确认，将 Session 通过链下 voucher 定位为近乎零的增量延迟。\[来源：[https://docs.tempo.xyz/guide/machine-payments.md](https://docs.tempo.xyz/guide/machine-payments.md)\]
* Session 是 MPP 面向 AI agent 的关键原语：客户端一次性存款到 escrow，随着使用量累积在链下签署 EIP-712 累积 voucher，服务端定期在链上结算。\[来源：[https://docs.tempo.xyz/guide/machine-payments/pay-as-you-go.md](https://docs.tempo.xyz/guide/machine-payments/pay-as-you-go.md)；[https://tempo.xyz/blog/mpp-sessions](https://tempo.xyz/blog/mpp-sessions)\]
* 流式支付将 Session 扩展至 SSE 场景。服务端可按 token 或块计费，当通道余额不足时发出 `payment-need-voucher`，客户端签署新 voucher 后继续。\[来源：[https://docs.tempo.xyz/guide/machine-payments/streamed-payments.md](https://docs.tempo.xyz/guide/machine-payments/streamed-payments.md)；[https://github.com/wevm/mppx/blob/1d40cb247546316c4dc884de9ae6f239b0f40789/src/tempo/session/Sse.ts#L1-L130](https://github.com/wevm/mppx/blob/1d40cb247546316c4dc884de9ae6f239b0f40789/src/tempo/session/Sse.ts#L1-L130)\]
* `mppx` 支持客户端 fetch polyfill 以及面向 Next.js、Hono、Express 和 Fetch API 路由的服务端支付中间件，因此对于普通 HTTP 服务而言，集成成本较低。\[来源：[https://docs.tempo.xyz/guide/machine-payments/client.md](https://docs.tempo.xyz/guide/machine-payments/client.md)；[https://docs.tempo.xyz/guide/machine-payments/server.md](https://docs.tempo.xyz/guide/machine-payments/server.md)\]
* 生态系统已围绕 agent 服务采购进行定位：官方页面列出了 LLM、网络搜索、计算/代码执行、浏览器自动化、金融数据、存储、媒体生成、翻译和 agent 间服务的 MPP 服务。\[来源：[https://docs.tempo.xyz/guide/machine-payments/use-cases/ai-model-access.md](https://docs.tempo.xyz/guide/machine-payments/use-cases/ai-model-access.md)；[https://docs.tempo.xyz/guide/machine-payments/use-cases/web-search-and-research.md](https://docs.tempo.xyz/guide/machine-payments/use-cases/web-search-and-research.md)；[https://docs.tempo.xyz/guide/machine-payments/use-cases/agent-to-agent.md](https://docs.tempo.xyz/guide/machine-payments/use-cases/agent-to-agent.md)\]
* 官方 TIP 注册表目前未列出 TIP-1034，`https://tips.sh/1034` 返回未找到状态。源代码验证了默认 escrow 合约地址和 escrow ABI 方法，但未验证 TIP-1034 标签或 precompile 分类。\[来源：[https://tips.sh/](https://tips.sh/)；[https://tips.sh/1034](https://tips.sh/1034)；[https://github.com/wevm/mppx/blob/1d40cb247546316c4dc884de9ae6f239b0f40789/src/tempo/internal/defaults.ts#L32-L42](https://github.com/wevm/mppx/blob/1d40cb247546316c4dc884de9ae6f239b0f40789/src/tempo/internal/defaults.ts#L32-L42)；[https://github.com/wevm/mppx/blob/1d40cb247546316c4dc884de9ae6f239b0f40789/src/tempo/session/escrow.abi.ts#L346-L450](https://github.com/wevm/mppx/blob/1d40cb247546316c4dc884de9ae6f239b0f40789/src/tempo/session/escrow.abi.ts#L346-L450)\]

## 第三节：技术深入分析

### MPP 协议架构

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

该协议分为传输/认证层和支付方法。传输层定义挑战、凭证和收据如何通过 HTTP 头传递；支付方法定义凭证是 Tempo 稳定币转账、Tempo Session voucher、Stripe 信用卡支付、Lightning 还是其他通道。Tempo 的文档将 MPP 描述为通道无关，支持 Tempo 上的稳定币、通过 Stripe 的信用卡、通过 Lightning 的 Bitcoin 以及自定义方法。\[来源：[https://docs.tempo.xyz/learn/tempo/machine-payments.md](https://docs.tempo.xyz/learn/tempo/machine-payments.md)；[https://paymentauth.org/draft-httpauth-payment-00.txt](https://paymentauth.org/draft-httpauth-payment-00.txt)\]

### 客户端实现

客户端集成围绕自动处理 `402` 响应设计。在 TypeScript 中，`Mppx.create({ methods: [tempo({ account })] })` 可以 polyfill `fetch`，使现有的 `fetch()` 调用在后台触发支付流程。非 polyfill 模式提供 `mppx.fetch()` 和手动 `createCredential()`，用于显式支付 UI 或重试处理。\[来源：[https://docs.tempo.xyz/guide/machine-payments/client.md](https://docs.tempo.xyz/guide/machine-payments/client.md)\]

对于终端和 agent 使用，`tempo request` 行为类似于带有自动 MPP 处理的 curl：读取 402 挑战、签署/提交支付，并携带凭证重试。`tempo wallet services` 是服务发现路径，暴露端点 URL、方法、定价和 schema。\[来源：[https://docs.tempo.xyz/cli/request.md](https://docs.tempo.xyz/cli/request.md)；[https://docs.tempo.xyz/wallet/reference.md](https://docs.tempo.xyz/wallet/reference.md)\]

### 服务端实现

服务端在普通路由周围使用 `mppx` 中间件。官方示例涵盖 Next.js、Hono、Express 和原生 Fetch API。受支付保护的处理器仅在支付验证通过后执行；否则中间件返回 402 挑战。服务端配置包括 TIP-20 `currency`、`recipient`、可选的 `realm` 以及用于拉取模式 gas 赞助的可选 `feePayer`。\[来源：[https://docs.tempo.xyz/guide/machine-payments/server.md](https://docs.tempo.xyz/guide/machine-payments/server.md)\]

### 支付模式对比

| 模式 | 支付原语 | 最适用场景 | 延迟特征 | 链上成本模式 | 技术说明 |
| -- | -- | -- | -- | -- | -- |
| 一次性支付 / Tempo Charge | 编码为 `mppx.charge` 凭证的单请求 TIP-20 转账 | 搜索查询、内容访问、独立 API 调用 | Tempo 文档引用约 500 毫秒链上确认 | 每次付费请求一次结算 | 支持拉取模式（客户端签署，服务端广播）和推送模式（客户端广播后发送交易哈希）。拉取模式支持手续费赞助。\[来源：[https://docs.tempo.xyz/guide/machine-payments/one-time-payments.md](https://docs.tempo.xyz/guide/machine-payments/one-time-payments.md)；[https://docs.tempo.xyz/guide/machine-payments/server.md](https://docs.tempo.xyz/guide/machine-payments/server.md)\] |
| 按量付费 / Tempo Session | 链上存款到 escrow 加链下累积 voucher | LLM API、计量服务、重复调用 | 首次通道开启有链上成本；后续 voucher 避免单次请求的链延迟 | 分摊至多次请求，定期结算 | 文档描述了存款、通道创建、EIP-712 voucher、充值、关闭、退还未用存款。源码确认 escrow 的 `open`、`topUp`、`settle`、`close`、`requestClose` 和 `withdraw` ABI 方法。\[来源：[https://docs.tempo.xyz/guide/machine-payments/pay-as-you-go.md](https://docs.tempo.xyz/guide/machine-payments/pay-as-you-go.md)；[https://github.com/wevm/mppx/blob/1d40cb247546316c4dc884de9ae6f239b0f40789/src/tempo/session/escrow.abi.ts#L346-L450](https://github.com/wevm/mppx/blob/1d40cb247546316c4dc884de9ae6f239b0f40789/src/tempo/session/escrow.abi.ts#L346-L450)\] |
| 流式支付 | 随 Server-Sent Events 传递的 Session voucher | 按 token 的 LLM 输出、分块媒体/数据流 | 流式传输可在请求 voucher 更新期间继续进行 | 与 Session 相同，在流式传输过程中续签余额 | 服务端按输出块或手动调用 `stream.charge()` 计费；余额不足时发出 `payment-need-voucher`，收到新 voucher 后恢复。\[来源：[https://docs.tempo.xyz/guide/machine-payments/streamed-payments.md](https://docs.tempo.xyz/guide/machine-payments/streamed-payments.md)；[https://github.com/wevm/mppx/blob/1d40cb247546316c4dc884de9ae6f239b0f40789/src/tempo/session/Sse.ts#L1-L130](https://github.com/wevm/mppx/blob/1d40cb247546316c4dc884de9ae6f239b0f40789/src/tempo/session/Sse.ts#L1-L130)\] |

### Session 源代码说明

`mppx` 源码暴露了默认 Tempo 链 ID、默认货币以及主网和测试网的 escrow 合约地址。默认 escrow 地址是 SDK 源码中的普通地址常量；这支持 escrow 合约的存在，但未验证"precompile"的说法。\[来源：[https://github.com/wevm/mppx/blob/1d40cb247546316c4dc884de9ae6f239b0f40789/src/tempo/internal/defaults.ts#L3-L42](https://github.com/wevm/mppx/blob/1d40cb247546316c4dc884de9ae6f239b0f40789/src/tempo/internal/defaults.ts#L3-L42)\]

钱包源码将 Session 的开启和充值操作构建为两步调用序列：代币 `approve` 后跟 escrow `open`，或代币 `approve` 后跟 escrow `topUp`。这再次表明是合约介导的 escrow 流程，而非已验证的 precompile。\[来源：[https://github.com/tempoxyz/wallet/blob/fcf2afd10db4d936fa2118dd7cd06654ebca5435/crates/tempo-common/src/payment/session/tx.rs#L265-L334](https://github.com/tempoxyz/wallet/blob/fcf2afd10db4d936fa2118dd7cd06654ebca5435/crates/tempo-common/src/payment/session/tx.rs#L265-L334)\]

钱包架构文档将 Session 编排描述为挑战、存款、复用、开启和请求阶段，本地 SQLite 通道持久化，以及显式的通道关闭生命周期。\[来源：[https://github.com/tempoxyz/wallet/blob/fcf2afd10db4d936fa2118dd7cd06654ebca5435/ARCHITECTURE.md#L177-L215](https://github.com/tempoxyz/wallet/blob/fcf2afd10db4d936fa2118dd7cd06654ebca5435/ARCHITECTURE.md#L177-L215)\]

### MPP 生态系统图谱

| 使用场景 | 官方列出的服务 | 支付模式适配 | 说明 |
| -- | -- | -- | -- |
| AI 模型 | OpenAI、Anthropic、Google Gemini、DeepSeek、Mistral、OpenRouter、Grok、Perplexity | Session 和流式支付 | 文档明确指出 Session 是理想选择，因为提供商可以在推理期间无需区块链调用即可验证 voucher。\[来源：[https://docs.tempo.xyz/guide/machine-payments/use-cases/ai-model-access.md](https://docs.tempo.xyz/guide/machine-payments/use-cases/ai-model-access.md)\] |
| 网络搜索与研究 | Parallel、Exa、Brave、Firecrawl、Diffbot、Oxylabs | Charge | 每次搜索查询的价格已知，因此一次性支付是自然选择。\[来源：[https://docs.tempo.xyz/guide/machine-payments/use-cases/web-search-and-research.md](https://docs.tempo.xyz/guide/machine-payments/use-cases/web-search-and-research.md)\] |
| 计算与代码执行 | Modal、Judge0、Build With Locus | 短任务用 Charge；计量计算用 Session | 文档区分了独立代码执行和更长的计量工作负载。\[来源：[https://docs.tempo.xyz/guide/machine-payments/use-cases/compute-and-code-execution.md](https://docs.tempo.xyz/guide/machine-payments/use-cases/compute-and-code-execution.md)\] |
| 浏览器自动化与爬取 | Browserbase、2Captcha、Oxylabs、Firecrawl、Diffbot | Charge | 按浏览器 session、爬取任务或 CAPTCHA 任务计费。\[来源：[https://docs.tempo.xyz/guide/machine-payments/use-cases/browser-automation.md](https://docs.tempo.xyz/guide/machine-payments/use-cases/browser-automation.md)\] |
| 金融与市场数据 | Alpha Vantage、CoinGecko、EDGAR、EDGAR Full-Text、Exchange Rates | Charge | 文档将这些定位为通过 402 价格发现的按数据请求支付。\[来源：[https://docs.tempo.xyz/guide/machine-payments/use-cases/financial-data.md](https://docs.tempo.xyz/guide/machine-payments/use-cases/financial-data.md)\] |
| Agent 间服务 | Auto.exchange、AgentMail | 初期用 Charge；长期工作可用 Session | 官方文档将 MPP 定位为 agent 雇用 agent 的支付层。\[来源：[https://docs.tempo.xyz/guide/machine-payments/use-cases/agent-to-agent.md](https://docs.tempo.xyz/guide/machine-payments/use-cases/agent-to-agent.md)\] |
| 付费开发者 RPC | MPP 门控 Tempo RPC、Foundry `cast`、`forge`、`anvil`、`chisel` | Session | Foundry 跨调用复用通道并自动充值。\[来源：[https://docs.tempo.xyz/sdk/foundry/mpp.md](https://docs.tempo.xyz/sdk/foundry/mpp.md)\] |

### 对比分析

**MPP 与 Lightning Network 对比。** Lightning 是用于链下 BTC 微支付的 Bitcoin 支付通道网络。MPP 是一种 HTTP 认证/支付协商标准，可将 Lightning 作为其中一种支付方法。关键区别在于层级：Lightning 路由价值，而 MPP 标准化了 HTTP 服务如何请求和验证支付。\[来源：[https://docs.tempo.xyz/learn/tempo/machine-payments.md](https://docs.tempo.xyz/learn/tempo/machine-payments.md)；[https://lightning.network/lightning-network-paper.pdf](https://lightning.network/lightning-network-paper.pdf)\]

**MPP 与 API key 计费对比。** API key 计费需要账户创建、凭证、发票、使用限制和提供商特定的入驻流程。MPP 将价格发现和支付内嵌到 HTTP 请求中，允许 agent 通过 URL 切换提供商，并按请求或按 session 付费。\[来源：[https://docs.tempo.xyz/guide/machine-payments/use-cases/web-search-and-research.md](https://docs.tempo.xyz/guide/machine-payments/use-cases/web-search-and-research.md)；[https://docs.tempo.xyz/guide/machine-payments/use-cases/ai-model-access.md](https://docs.tempo.xyz/guide/machine-payments/use-cases/ai-model-access.md)\]

**MPP 与 Stripe Connect 对比。** Stripe Connect 面向平台和市场，用于入驻关联账户、创建/拆分收费、管理余额并向关联账户付款。MPP 则面向机器可读的请求时支付。两者并非严格的替代关系：Connect 处理平台支付操作，而 MPP 是 agent/API 访问协议，可通过 Stripe 引入信用卡支付通道。\[来源：[https://docs.stripe.com/connect](https://docs.stripe.com/connect)；[https://docs.tempo.xyz/learn/tempo/machine-payments.md](https://docs.tempo.xyz/learn/tempo/machine-payments.md)\]

### 对 Mantle 的影响：AI Agent 经济机会分析

MPP 的理论在 agent 需要购买少量数字能力时最为适用：模型 token、搜索结果、代码执行、数据丰富、浏览器自动化和 agent 劳务。对 Mantle 而言，相关的战略问题是：在支付通道层、HTTP 支付方法层还是服务目录/开发者体验层展开竞争。

Mantle 兼容的 MPP 方案可能需要四个层次：稳定币结算原语、客户端/服务端 SDK 支持、钱包/agent 消费控制以及服务发现。任何声称 Mantle 今天可以提供这些能力的说法均为 `[需要核实]`；本文档仅证明 Tempo 的版本使用了这些层次，以及 MPP 本身是通道无关的。

## 第四节：Mantle 相关性说明

### Mantle 是否应该将自身定位于 AI agent 经济？

是的，作为值得评估的战略假设，而非已定论的结论。官方 Tempo 资料展示了一个连贯的 agentic 商务切入点：agent 需要网络服务，服务提供商需要按请求变现，而稳定币微支付消除了账户/API key 的摩擦。Mantle 应评估这是否与其目标开发者和流动性基础相匹配。Mantle 的需求、当前稳定币流动性、gas 用户体验、RPC 延迟和钱包自动化成熟度均为 `[需要核实]`。

### MPP 或类似标准是否可以在 Mantle 上采用？

从技术上看，在协议相邻的应用层是可行的，因为 MPP 是通道无关的，将 HTTP 支付协商与支付方法分离。Mantle 实现可以为 ERC-20/稳定币转账定义 Mantle 支付方法，或部署 Session escrow 合约/通道管理器。然而，生产竞争力将取决于最终确定性、手续费、钱包签署流程、手续费赞助或 gas 抽象、服务发现、SDK 和安全审查。每项 Mantle 特定的可行性声明均为 `[需要核实]`。

### WHI-315 对比矩阵说明

* 将 MPP 作为技术栈而非单一链功能进行对比：HTTP 认证标准、支付方法、escrow/Session 原语、钱包/CLI、SDK、服务目录。
* 不要将"Channel Escrow Precompile (TIP-1034)"归类为已验证内容。目前的证据支持 escrow 合约地址和 ABI，但不支持已发布的 TIP-1034 或 precompile 分类。
* 为 Charge、Session 和流式支付分别设置行；它们解决不同的工作负载形态。
* 区分 Tempo 原生功能和外部生态集成。OpenAI/Anthropic/Gemini 服务被列为 MPP 端点，但在未经进一步核实的情况下，不能证明这些公司已原生采用。

### WHI-316 战略建议说明

* 对 Mantle 的高价值建议不是孤立地"复制 MPP"，而是测试 Mantle 是否能占据可重复的 agent 支付通道：稳定币支付、支出范围限定的 agent 钱包、MPP 兼容的 HTTP 中间件以及付费服务目录。
* 较低风险的第一步可能是 SDK/服务目录实验，而非协议变更。链上 Session escrow 可以先作为合约进行原型验证，再论证 precompile/协议级处理的必要性。`[需要核实]`
* 如果 Mantle 希望在协议层面实现差异化，应评估 gas 抽象、手续费赞助、支付优先级和稳定币原生用户体验是否比 MPP 本身更为基础。`[需要核实]`

## 第五节：来源注册表

| \# | URL | 描述 | 提取的关键数据 |
| -- | -- | -- | -- |
| 1 | [https://docs.tempo.xyz/llms.txt](https://docs.tempo.xyz/llms.txt) | 官方文档索引 | 确认 MPP 页面集和用例页面。 |
| 2 | [https://docs.tempo.xyz/learn/tempo/machine-payments.md](https://docs.tempo.xyz/learn/tempo/machine-payments.md) | Tempo 学习页 | MPP 由 Stripe 和 Tempo 共同起草；通道无关方法；Tempo 的理由。 |
| 3 | [https://docs.tempo.xyz/guide/machine-payments.md](https://docs.tempo.xyz/guide/machine-payments.md) | MPP 概述指南 | 402 挑战/凭证/收据流程；Charge 与 Session 对比。 |
| 4 | [https://docs.tempo.xyz/guide/machine-payments/client.md](https://docs.tempo.xyz/guide/machine-payments/client.md) | 客户端快速入门 | `fetch` polyfill、`mppx.fetch`、手动凭证处理、收据。 |
| 5 | [https://docs.tempo.xyz/guide/machine-payments/server.md](https://docs.tempo.xyz/guide/machine-payments/server.md) | 服务端快速入门 | Next.js/Hono/Express/Fetch 中间件、realm、推送/拉取、手续费赞助。 |
| 6 | [https://docs.tempo.xyz/guide/machine-payments/one-time-payments.md](https://docs.tempo.xyz/guide/machine-payments/one-time-payments.md) | Charge 指南 | `mppx.charge`、单请求 TIP-20 支付、框架示例。 |
| 7 | [https://docs.tempo.xyz/guide/machine-payments/pay-as-you-go.md](https://docs.tempo.xyz/guide/machine-payments/pay-as-you-go.md) | Session 指南 | 存款、escrow 通道、EIP-712 累积 voucher、充值、关闭、退款。 |
| 8 | [https://docs.tempo.xyz/guide/machine-payments/streamed-payments.md](https://docs.tempo.xyz/guide/machine-payments/streamed-payments.md) | 流式支付指南 | SSE 计费、按 token 收费、`payment-need-voucher`、恢复行为。 |
| 9 | [https://docs.tempo.xyz/guide/machine-payments/agent.md](https://docs.tempo.xyz/guide/machine-payments/agent.md) | Agent 快速入门 | CLI 服务发现、试运行成本预览、`tempo request` 流程。 |
| 10 | [https://docs.tempo.xyz/cli/request.md](https://docs.tempo.xyz/cli/request.md) 和 [https://docs.tempo.xyz/wallet/reference.md](https://docs.tempo.xyz/wallet/reference.md) | CLI 参考 | `tempo request` 自动 402 流程、服务目录、Session 命令。 |
| 11 | [https://tempo.xyz/blog/mpp-sessions](https://tempo.xyz/blog/mpp-sessions) | 官方博客，2026 年 4 月 2 日 | Session 理由、两笔链上交易模型、累积 voucher、Web 规模框架。 |
| 12 | [https://tips.sh/](https://tips.sh/) 和 [https://tips.sh/1034](https://tips.sh/1034) | 官方 TIP 注册表 | TIP-1034 未列出；`/1034` 未找到。 |
| 13 | [https://docs.tempo.xyz/protocol/tips/tip-1035.md](https://docs.tempo.xyz/protocol/tips/tip-1035.md) | TIP-1035 | 邻近 TIP 验证了隐式授权列表，但未验证 Channel Escrow/TIP-1034。 |
| 14 | [https://paymentauth.org/draft-httpauth-payment-00.txt](https://paymentauth.org/draft-httpauth-payment-00.txt) | Payment HTTP Authentication 草案 | 传输层 402 认证方案。 |
| 15 | [https://paymentauth.org/draft-tempo-session-00.txt](https://paymentauth.org/draft-tempo-session-00.txt) | Tempo Session 方法草案 | Tempo Session 方法和通道/voucher 框架。 |
| 16 | [https://github.com/wevm/mppx/blob/1d40cb247546316c4dc884de9ae6f239b0f40789/src/tempo/session/escrow.abi.ts#L346-L450](https://github.com/wevm/mppx/blob/1d40cb247546316c4dc884de9ae6f239b0f40789/src/tempo/session/escrow.abi.ts#L346-L450) | `mppx` 源码 | Escrow ABI 包括 open、requestClose、settle、topUp、withdraw。 |
| 17 | [https://github.com/wevm/mppx/blob/1d40cb247546316c4dc884de9ae6f239b0f40789/src/tempo/internal/defaults.ts#L3-L42](https://github.com/wevm/mppx/blob/1d40cb247546316c4dc884de9ae6f239b0f40789/src/tempo/internal/defaults.ts#L3-L42) | `mppx` 源码 | 链 ID、代币默认值、默认 escrow 合约地址。 |
| 18 | [https://github.com/tempoxyz/wallet/blob/fcf2afd10db4d936fa2118dd7cd06654ebca5435/README.md#L17-L106](https://github.com/tempoxyz/wallet/blob/fcf2afd10db4d936fa2118dd7cd06654ebca5435/README.md#L17-L106) | Tempo Wallet 源码 | CLI MPP 支持、零配置 402 流程、Session 支付。 |
| 19 | [https://github.com/tempoxyz/wallet/blob/fcf2afd10db4d936fa2118dd7cd06654ebca5435/ARCHITECTURE.md#L177-L215](https://github.com/tempoxyz/wallet/blob/fcf2afd10db4d936fa2118dd7cd06654ebca5435/ARCHITECTURE.md#L177-L215) | Tempo Wallet 架构 | Session 阶段、voucher 传输、通道生命周期、关闭时机。 |
| 20 | [https://github.com/tempoxyz/wallet/blob/fcf2afd10db4d936fa2118dd7cd06654ebca5435/crates/tempo-common/src/payment/session/tx.rs#L265-L334](https://github.com/tempoxyz/wallet/blob/fcf2afd10db4d936fa2118dd7cd06654ebca5435/crates/tempo-common/src/payment/session/tx.rs#L265-L334) | Tempo Wallet 源码 | Escrow 开启/充值交易构建。 |
| 21 | [https://docs.tempo.xyz/guide/machine-payments/use-cases/ai-model-access.md](https://docs.tempo.xyz/guide/machine-payments/use-cases/ai-model-access.md) | 用例页面 | LLM 提供商端点和按 token/Session 的理由。 |
| 22 | [https://docs.tempo.xyz/guide/machine-payments/use-cases/web-search-and-research.md](https://docs.tempo.xyz/guide/machine-payments/use-cases/web-search-and-research.md) | 用例页面 | 搜索/研究提供商端点和 Charge 适配性。 |
| 23 | [https://docs.tempo.xyz/guide/machine-payments/use-cases/compute-and-code-execution.md](https://docs.tempo.xyz/guide/machine-payments/use-cases/compute-and-code-execution.md) | 用例页面 | 计算/代码执行服务和模式适配性。 |
| 24 | [https://docs.tempo.xyz/guide/machine-payments/use-cases/browser-automation.md](https://docs.tempo.xyz/guide/machine-payments/use-cases/browser-automation.md) | 用例页面 | 浏览器自动化和爬取服务。 |
| 25 | [https://docs.tempo.xyz/guide/machine-payments/use-cases/financial-data.md](https://docs.tempo.xyz/guide/machine-payments/use-cases/financial-data.md) | 用例页面 | 金融数据服务。 |
| 26 | [https://docs.tempo.xyz/guide/machine-payments/use-cases/agent-to-agent.md](https://docs.tempo.xyz/guide/machine-payments/use-cases/agent-to-agent.md) | 用例页面 | Auto.exchange 和 AgentMail agent 间服务。 |
| 27 | [https://docs.tempo.xyz/sdk/foundry/mpp.md](https://docs.tempo.xyz/sdk/foundry/mpp.md) | Foundry MPP 页面 | Foundry 自动 402 处理、通道复用、充值。 |
| 28 | [https://docs.stripe.com/connect](https://docs.stripe.com/connect) | Stripe 官方文档 | Connect 市场/平台支付管理对比。 |
| 29 | [https://lightning.network/lightning-network-paper.pdf](https://lightning.network/lightning-network-paper.pdf) | Lightning Network 论文 | Lightning 作为 Bitcoin 链下微支付通道网络。 |

## 第六节：可信度评估

* ✅ **已核实** — MPP 的 402 挑战、凭证和收据模型在 Tempo 文档和 Payment HTTP Authentication 草案中均有记录。
* ✅ **已核实** — Tempo 文档区分了 Charge 和 Session，源码验证了 escrow ABI 方法和默认 escrow 合约地址。
* ✅ **已核实** — 流式支付使用带有 voucher 续签事件的 SSE；文档和 `mppx` 源码均确认了这一点。
* ✅ **已核实** — `mppx` 支持 Next.js、Hono、Express 和 Fetch API 的客户端 fetch 处理和服务端中间件。
* ✅ **已核实** — 官方文档列出了跨 LLM、搜索、计算、浏览器自动化、金融数据和 agent 间服务的 MPP 服务类别和示例端点。
* ⚠️ **推断** — MPP 在 Mantle 上的最佳路径可能是在协议变更之前先采取应用/SDK/服务目录策略。这源于 MPP 的通道无关架构，但需要 Mantle 特定的可行性审查。
* ⚠️ **推断** — Mantle 的 Session 实现在 precompile 之前可以基于合约。源码验证 Tempo 当前 SDK 指向 escrow 合约地址，但 Mantle 的可行性尚未经过测试。
* ❓ **不确定** — 问题描述中的"Channel Escrow Precompile (TIP-1034)"说法未经验证。官方 TIP 注册表未列出 TIP-1034，`/1034` 返回未找到，源码证据指向 escrow 合约/ABI 而非已验证的 precompile。
* ❓ **不确定** — 服务目录的确切数量。一个官方页面称上线时超过 100 个服务，而多个用例页面称 85+ 个服务。确切数量视为 `[需要核实]`。
* ❓ **不确定** — 所列 MPP 服务的生产量、收入和采用质量。官方文档列出了端点，但在官方来源中未找到使用指标。

## 第七节：待解问题

1. TIP-1034 的规范文本在哪里（如果存在的话）？`tips.sh`、文档和已检查的源代码路径均未核实。这应在 WHI-317 中标注为 `[需要核实]`，且不应作为已确认的对比行用于 WHI-315。
2. 支付通道 escrow 是已部署的合约、precompile，还是在不同 Tempo 网络版本中两者兼有？当前 `mppx` 默认值为合约地址；"precompile"说法仍未经验证。
3. 截至 2026 年 5 月 4 日，MPP 服务目录的规范数量是多少：85+、100+ 还是其他数字？
4. 哪些列出的端点由一方提供商运营，哪些是封装器/代理？示例：OpenAI/Anthropic/Gemini 端点由 Tempo 文档列出，但提供商原生的商业关系仍为 `[需要核实]`。
5. 对于 Mantle，当前的最终确定性、手续费、稳定币流动性、手续费赞助和账户抽象约束是什么？在未经 WHI-315/316 验证的情况下，不应推进任何 Mantle 特定的可行性声明。
6. Mantle 应优先追求 MPP 兼容的支付方法、更广泛的 agent 服务目录，还是底层稳定币支付用户体验？这属于 WHI-316 的战略评分范畴。
7. 对于 Mantle 上的自主 agent，合规性、消费上限、密钥管理和退款/结算争议应如何处理？Tempo Wallet 展示了限定范围的密钥和本地 Session 状态，但 Mantle 的等效方案为 `[需要核实]`。
