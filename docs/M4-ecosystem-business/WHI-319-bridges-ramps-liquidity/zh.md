# [章节] Bridges、Ramps、Token Registry 与流动性启动

## 执行摘要

Tempo 的资产引入架构是一个分层的运营体系：bridges/exchanges 负责将稳定币库存引入，Token List 和合约验证服务使资产与合约对钱包及应用可读，嵌入式 Stablecoin DEX 通过报价代币路径集中跨稳定币流动性，而 Fee AMM 则在验证者代币流动性存在的情况下使稳定币可用于支付交易手续费。最核心的设计亮点在于：流动性引入不仅仅是生态系统层面的工作——部分机制已在协议层面成形，包括 TIP-20 费用资格认定、报价代币路由、稳定币原生 gas，以及 Fee AMM 储备检查。[来源：Bridges & Exchanges](https://docs.tempo.xyz/ecosystem/bridges.md)；[来源：Token List Registry](https://docs.tempo.xyz/quickstart/tokenlist.md)；[来源：Stablecoin DEX spec](https://docs.tempo.xyz/protocol/exchange/spec.md)；[来源：Fee spec](https://docs.tempo.xyz/protocol/fees/spec-fee.md)

## 来源索引

| # | URL | 描述 | 提取的关键数据 |
| -- | -- | -- | -- |
| 1 | [https://docs.tempo.xyz/llms.txt](https://docs.tempo.xyz/llms.txt) | Tempo 官方文档索引 | 确认了与 bridges、token registry、验证、fees、DEX、EVM 兼容性相关的 Tempo 页面。 |
| 2 | [https://docs.tempo.xyz/ecosystem/bridges.md](https://docs.tempo.xyz/ecosystem/bridges.md) | Bridges & Exchanges 生态页面 | Across、Bungee、LayerZero/Stargate、Relay、Squid、Uniswap 和 0x 的生态角色。 |
| 3 | [https://docs.tempo.xyz/guide/getting-funds.md](https://docs.tempo.xyz/guide/getting-funds.md) | 在 Tempo 上获取资金 | Tempo Wallet 法币/bridge 充值，CLI `tempo wallet fund`，支持的 bridge 选项，测试网水龙头。 |
| 4 | [https://docs.tempo.xyz/guide/bridge-layerzero.md](https://docs.tempo.xyz/guide/bridge-layerzero.md) | LayerZero bridge 指南 | Stargate 和标准 OFT 流程；bridged token 表格；Tempo Endpoint ID `30410`；LZEndpointDollar 稳定币手续费适配器。 |
| 5 | [https://docs.tempo.xyz/guide/bridge-relay.md](https://docs.tempo.xyz/guide/bridge-relay.md) | Relay bridge 指南 | Relay chain ID `4217`，ERC20Router/ApprovalProxy 地址，quote/execute/fill/status 流程，动态支持代币发现。 |
| 6 | [https://tempo.xyz/blog/okx-launches-as-tempos-first-international-exchange-partner](https://tempo.xyz/blog/okx-launches-as-tempos-first-international-exchange-partner) | OKX 公告，2026 年 4 月 24 日 | OKX 成为首个国际交易所合作伙伴；USDT0 充提款；OKX Wallet 支持。 |
| 7 | [https://docs.tempo.xyz/quickstart/tokenlist.md](https://docs.tempo.xyz/quickstart/tokenlist.md) | Tempo Token List Registry | 兼容 Uniswap Token Lists；端点说明；新增代币 PR 流程；`bridgeInfo`、图标、CoinGecko 映射。 |
| 8 | [https://tokenlist.tempo.xyz/list/4217](https://tokenlist.tempo.xyz/list/4217) | Tempo tokenlist API 实时数据 | 查询时证据：Tempo Mainnet Presto 代币列表，时间戳 `2026-04-14T17:12:36Z`，2026-05-04 观察到 17 个代币。 |
| 9 | [https://docs.tempo.xyz/quickstart/verify-contracts.md](https://docs.tempo.xyz/quickstart/verify-contracts.md) | 合约验证 | `contracts.tempo.xyz` 兼容 Sourcify，支持 Foundry、Hardhat、REST API 验证；Explorer 显示源码/ABI。 |
| 10 | [https://docs.tempo.xyz/protocol/exchange/spec.md](https://docs.tempo.xyz/protocol/exchange/spec.md) | Stablecoin DEX 规范 | 嵌入式 DEX，价格-时间优先，内部余额，flip orders，报价代币树，仅限 USD。 |
| 11 | [https://docs.tempo.xyz/protocol/exchange/quote-tokens.md](https://docs.tempo.xyz/protocol/exchange/quote-tokens.md) | Quote Tokens | 每个 USD TIP-20 选择一个报价代币；pathUSD 作为可选的中性报价代币和后备 gas 代币。 |
| 12 | [https://docs.tempo.xyz/protocol/exchange/exchange-balance.md](https://docs.tempo.xyz/protocol/exchange/exchange-balance.md) | DEX 余额 | 内部 DEX 余额减少重复转账/gas；做市商收益在内部结算。 |
| 13 | [https://docs.tempo.xyz/guide/stablecoin-dex/providing-liquidity.md](https://docs.tempo.xyz/guide/stablecoin-dex/providing-liquidity.md) | 提供流动性 | 限价单/flip orders，授权，下单，做市商操作。 |
| 14 | [https://docs.tempo.xyz/protocol/fees/spec-fee.md](https://docs.tempo.xyz/protocol/fees/spec-fee.md) | Fee 规范 | 无原生代币；费用以 USD 稳定币支付；费用偏好层级；验证者首选费用代币；储备/流动性检查。 |
| 15 | [https://docs.tempo.xyz/protocol/fees/fee-amm.md](https://docs.tempo.xyz/protocol/fees/fee-amm.md) | Fee AMM 概述 | 自动稳定币费用转换；验证者代币输出 0.9970；LP 0.3% 手续费；区块末批量处理框架。 |
| 16 | [https://docs.tempo.xyz/protocol/fees/spec-fee-amm.md](https://docs.tempo.xyz/protocol/fees/spec-fee-amm.md) | Fee AMM 规范 | 定向流动池；固定费用兑换 0.9970；再平衡价格；仅限协议的费用兑换；验证者费用分配。 |
| 17 | [https://docs.tempo.xyz/guide/issuance/use-for-fees.md](https://docs.tempo.xyz/guide/issuance/use-for-fees.md) | 将稳定币用于手续费 | 稳定币发行方必须添加针对验证者接受代币的 Fee AMM 流动性；监控储备。 |
| 18 | [https://docs.tempo.xyz/guide/stablecoin-dex/managing-fee-liquidity.md](https://docs.tempo.xyz/guide/stablecoin-dex/managing-fee-liquidity.md) | 管理 Fee 流动性 | 流动池储备，LP 余额，添加/移除 Fee AMM 流动性工作流程。 |
| 19 | [https://docs.tempo.xyz/quickstart/evm-compatibility.md](https://docs.tempo.xyz/quickstart/evm-compatibility.md) | EVM 差异 | EVM 兼容性，无原生 gas 代币，`eth_getBalance` 兼容处理，`BALANCE`/`SELFBALANCE` 返回零，pathUSD 后备。 |
| 20 | [https://api.relay.link/chains](https://api.relay.link/chains) | Relay chains API | 2026-05-04 查询时证据：Tempo chain `4217`；当时观察到可跨链代币为 USDC。属动态数据，非永久路由列表。 |
| 21 | [https://token-list.mantle.xyz/](https://token-list.mantle.xyz/) | Mantle 官方 token list | Mantle Bridge 代币可用性的权威来源；PR/审核代币列表流程。 |
| 22 | [https://www.mantle.xyz/blog/ecosystem/building-the-liquidity-chain-one-block-at-a-time](https://www.mantle.xyz/blog/ecosystem/building-the-liquidity-chain-one-block-at-a-time) | Mantle 官方博客，2025 年 5 月 26 日 | Mantle 定位为 Liquidity Chain；原生收益资产；EigenDA/SP1 路线图；Bungee/SOCKET 链抽象。 |

## 详细发现

### 核心发现

* Tempo 官方 bridge/exchange 生态系统包括 Across、Bungee、LayerZero/Stargate、Relay、Squid、Uniswap 和 0x；这些被定位为资产转移、路由聚合、DEX 聚合以及交易所/流动性访问基础设施，而非协议原语。[来源：Bridges & Exchanges](https://docs.tempo.xyz/ecosystem/bridges.md)
* 用户可通过 Tempo Wallet 的充值流程、CLI `tempo wallet fund`、bridges 或测试网水龙头为 Tempo 账户充值；Tempo Wallet 明确支持法币入金和直接在应用内 bridge。[来源：Getting Funds](https://docs.tempo.xyz/guide/getting-funds.md)
* Tempo 上的 LayerZero bridging 对 USDC.e/EURC.e 使用 Stargate，对发行方部署的 OFT 代币（如 USDT0、frxUSD、cUSD、stcUSD、GUSD、rUSD 和 wsrUSD）使用标准 OFT 适配器；Tempo 的 LayerZero Endpoint ID 为 `30410`。[来源：LayerZero guide](https://docs.tempo.xyz/guide/bridge-layerzero.md)
* 由于 Tempo 没有原生 gas 代币，LayerZero 的 LZEndpointDollar 在从 Tempo 向外 bridge 时，通过 TIP-20 稳定币路由 LayerZero 消息传递费用，因此在 Tempo 上无需 `msg.value`/原生价值。[来源：LayerZero EndpointDollar 章节](https://docs.tempo.xyz/guide/bridge-layerzero.md#endpointdollar)；[来源：EVM Differences](https://docs.tempo.xyz/quickstart/evm-compatibility.md)
* Relay 采用意图/求解器（intent/solver）模型：从 API 获取报价，执行源链存款，求解器填充目标链资金，并通过请求 ID 追踪状态；Tempo 的 Relay chain ID 为 `4217`。[来源：Relay guide](https://docs.tempo.xyz/guide/bridge-relay.md)
* Relay 支持的代币是动态的；Tempo 官方指南要求开发者查询 `https://api.relay.link/chains` 以获取当前 bridging 可用性。2026-05-04 当天查询的 Relay API 响应显示 Tempo `4217` 仅可 bridge USDC；此为查询时证据，不代表永久路由列表。[来源：Relay guide](https://docs.tempo.xyz/guide/bridge-relay.md#supported-tokens)；[来源：Relay API](https://api.relay.link/chains)
* OKX 被宣布为 Tempo 的首个国际交易所合作伙伴，支持 Tempo 主网 USDT0 存提款以及 OKX Wallet 原生支持；这是独立于 bridge 聚合器的直接交易所/入金通道。[来源：OKX 公告，2026 年 4 月 24 日](https://tempo.xyz/blog/okx-launches-as-tempos-first-international-exchange-partner)
* Tempo 的 Token List Registry 兼容 Uniswap Token Lists，暴露 `/list/{chain_id}`、`/asset/{chain_id}/{id}` 和图标端点；新代币通过向 `tempoxyz/tempo-apps` 提交 PR 并附上元数据、图标和可选 `bridgeInfo` 的方式添加。[来源：Token List Registry](https://docs.tempo.xyz/quickstart/tokenlist.md)
* 主网 tokenlist API 在 2026-05-04 的查询中返回了 17 个代币，时间戳为 `2026-04-14T17:12:36Z`；此为查询时证据，最终发布前应刷新。[来源：Tempo tokenlist API](https://tokenlist.tempo.xyz/list/4217)
* 合约验证通过 `contracts.tempo.xyz` 处理，这是一个兼容 Sourcify 的服务，支持 Foundry、Hardhat 和 REST API 验证，验证后的源码/ABI 显示在 Tempo Explorer 中。[来源：Contract Verification](https://docs.tempo.xyz/quickstart/verify-contracts.md)
* Stablecoin DEX 作为 TIP-20 稳定币的单例链上订单簿被嵌入协议，具有价格-时间优先、内部余额、限价单、flip orders，以及稳定币间唯一报价代币路径，以减少流动性碎片化。[来源：Stablecoin DEX spec](https://docs.tempo.xyz/protocol/exchange/spec.md)
* pathUSD 是可选的中性 USD 报价代币和后备 gas 代币；报价代币关系构成一棵树，使任意两个 USD 稳定币之间存在唯一路径。[来源：Quote Tokens](https://docs.tempo.xyz/protocol/exchange/quote-tokens.md)
* Fee AMM 将用户支付的费用稳定币转换为当前验证者首选的费用代币；若 Fee AMM 流动性不足，使用该费用代币的交易在执行前即可能被判定为无效。[来源：Fee spec](https://docs.tempo.xyz/protocol/fees/spec-fee.md)；[来源：Fee AMM spec](https://docs.tempo.xyz/protocol/fees/spec-fee-amm.md)
* 稳定币发行方必须在其代币与验证者接受的代币之间添加 Fee AMM 流动性，以允许用户用该代币支付手续费，并应监控/再平衡流动池储备。[来源：Use Your Stablecoin for Fees](https://docs.tempo.xyz/guide/issuance/use-for-fees.md)；[来源：Managing Fee Liquidity](https://docs.tempo.xyz/guide/stablecoin-dex/managing-fee-liquidity.md)

### 资产引入流程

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

* Bridge/exchange/ramp 层：LayerZero/Stargate/OFT、Relay、Across、Bungee、Squid 和 OKX 负责将稳定币库存转移或引入 Tempo。[来源：Bridges & Exchanges](https://docs.tempo.xyz/ecosystem/bridges.md)；[来源：OKX 公告](https://tempo.xyz/blog/okx-launches-as-tempos-first-international-exchange-partner)
* 钱包/引入层：Tempo Wallet 支持法币充值和 bridge 路径；开发者也可使用 CLI `tempo wallet fund`；测试网开发者使用水龙头资金。[来源：Getting Funds](https://docs.tempo.xyz/guide/getting-funds.md)
* 可发现性层：tokenlist 元数据、图标、CoinGecko 映射和 `bridgeInfo` 帮助钱包/应用/索引器解析资产，并将 bridged token 映射到标准资产。[来源：Token List Registry](https://docs.tempo.xyz/quickstart/tokenlist.md)
* 执行/流动性层：Stablecoin DEX 通过报价代币路由提供跨稳定币流动性，Fee AMM 提供 gas 费用转换流动性。[来源：Stablecoin DEX spec](https://docs.tempo.xyz/protocol/exchange/spec.md)；[来源：Fee AMM spec](https://docs.tempo.xyz/protocol/fees/spec-fee-amm.md)
* 支付用例层：一旦资产存在、可被发现、可兑换并具备费用资格，应用即可在用户无需持有原生 gas 代币的情况下完成付款/汇款/商户支付结算。[来源：Fee spec](https://docs.tempo.xyz/protocol/fees/spec-fee.md)；[来源：EVM Differences](https://docs.tempo.xyz/quickstart/evm-compatibility.md)

### 能力矩阵

| 组件 | 主要角色 | Tempo 特有机制 | 运营注意事项 |
| -- | -- | -- | -- |
| LayerZero / Stargate | 兼容 OFT 资产的锁定/销毁/铸造 bridge 路径 | Stargate `sendToken()` 用于 USDC.e/EURC.e；OFT `send()` 用于发行方适配器；Endpoint ID `30410`；EndpointDollar 以 TIP-20 稳定币处理出站手续费。[来源](https://docs.tempo.xyz/guide/bridge-layerzero.md) | 路由可用性和源链适配器地址需持续验证；从 Tempo 出站时因无原生价值而有所不同。 |
| Relay | 基于意图的即时 bridge/填充网络 | 报价 API，授权/存款交易，求解器填充，状态轮询；Tempo chain ID `4217`；Tempo 上的 ERC20Router 和 ApprovalProxy。[来源](https://docs.tempo.xyz/guide/bridge-relay.md) | 支持的代币是动态的；文档要求查询 API 获取当前代币支持。[来源](https://docs.tempo.xyz/guide/bridge-relay.md#supported-tokens) |
| Across / Bungee / Squid | Bridge 或 swap+bridge 聚合 | 生态页面将其定位为快速/资本高效或基于意图的到/从 Tempo 的路由。[来源](https://docs.tempo.xyz/ecosystem/bridges.md) | 具体支持的路由、手续费、结算时间和风险模型需对每个提供商进行当前验证。\[需要验证\] |
| OKX | 交易所/入金及自托管钱包访问 | 上线时支持 Tempo 主网 USDT0 存提款和 OKX Wallet。[来源](https://tempo.xyz/blog/okx-launches-as-tempos-first-international-exchange-partner) | 按司法管辖区/用户群体的交易所可用性和支持资产扩展\[需要验证\]。 |
| Token List Registry | 资产元数据和可发现性 | 兼容 Uniswap Token Lists；提供链列表、资产查询、链图标、代币图标端点；`tempo-apps` 中的 PR 流程；`bridgeInfo` 用于 bridged token 映射。[来源](https://docs.tempo.xyz/quickstart/tokenlist.md) | 代币元数据质量、图标和来源映射成为钱包、浏览器和分析工具的运营依赖。 |
| Contract Verification | 合约源码/ABI 透明度 | 兼容 Sourcify 的 `contracts.tempo.xyz`；支持 Foundry/Hardhat/API 验证；Explorer 显示源码/ABI。[来源](https://docs.tempo.xyz/quickstart/verify-contracts.md) | 验证不能证明经济安全性；它改善了可读性和集成可信度。\[从来源范围推断\] |
| Stablecoin DEX | 跨稳定币流动性 | 嵌入式订单簿，内部余额，价格-时间优先，flip orders，报价代币树，稳定币间唯一路由。[来源](https://docs.tempo.xyz/protocol/exchange/spec.md) | 订单簿流动性不足会导致 swap/报价失败或执行质量下降；需要做市商运营。 |
| Fee AMM | 手续费代币转换流动性 | 定向流动池以 0.9970 将 userToken 转换为 validatorToken 并支持再平衡；FeeManager 累计验证者费用。[来源](https://docs.tempo.xyz/protocol/fees/spec-fee-amm.md) | 储备不足可能在执行前使交易无效；发行方必须注入并监控流动池。[来源](https://docs.tempo.xyz/protocol/fees/spec-fee.md) |

### 流动性架构图

| 流动性层 | 解决的问题 | 可能出现的故障 |
| -- | -- | -- |
| 外部 bridge/exchange 流动性 | 将资产转入/转出 Tempo，并将外部稳定币库存连接到 Tempo 余额。[来源](https://docs.tempo.xyz/ecosystem/bridges.md) | 路由中断、代币支持变更、bridge/求解器限额、交易所账户/司法管辖区限制。 |
| Token registry/可发现性 | 让钱包/应用/索引器识别资产、图标、标准 bridge 来源和价格标识符。[来源](https://docs.tempo.xyz/quickstart/tokenlist.md) | 错误元数据、过期 `bridgeInfo`、缺少图标或 PR 审核延迟会降低用户体验和分析质量。 |
| Stablecoin DEX 订单簿 | 允许用户/应用通过唯一报价代币路由在 USD TIP-20 稳定币之间兑换，减少交易对碎片化。[来源](https://docs.tempo.xyz/protocol/exchange/spec.md)；[来源](https://docs.tempo.xyz/protocol/exchange/quote-tokens.md) | 薄订单簿、过期订单、做市商授权变更，以及报价代币树的路径依赖。 |
| DEX 内部余额 | 减少活跃交易者重复钱包/DEX 代币转账，并在内部结算做市商收益。[来源](https://docs.tempo.xyz/protocol/exchange/exchange-balance.md) | 用户/做市商必须管理提款并监控余额；内部余额不足可能阻止 flip 订单重新下单。[来源](https://docs.tempo.xyz/protocol/exchange/spec.md) |
| Fee AMM 流动池 | 允许费用支付者使用一种 USD TIP-20，同时验证者收到另一种首选代币。[来源](https://docs.tempo.xyz/protocol/fees/spec-fee-amm.md) | 流动池储备耗尽可能使交易无效；再平衡激励/监控在运营上至关重要。[来源](https://docs.tempo.xyz/protocol/fees/spec-fee.md) |

### 风险分析

* Bridge 信任/适配器风险：LayerZero/Stargate/OFT 流程依赖源链合约、端点配置和发行方/适配器部署；路由和适配器地址应持续监控，而非假定为静态。\[从 LayerZero 机制推断；来源：[LayerZero guide](https://docs.tempo.xyz/guide/bridge-layerzero.md)\]
* Relay 求解器/API 依赖：Relay bridging 依赖报价 API 结果、交易步骤、求解器填充和状态轮询；支持的代币随时间变化，必须通过查询获取。[来源：Relay guide](https://docs.tempo.xyz/guide/bridge-relay.md)
* 代币支持漂移：实时 tokenlist 和 Relay API 数据均为时间点数据；最终报告应在发布前刷新 `tokenlist.tempo.xyz/list/4217` 和 Relay 路由。[来源：Tokenlist API](https://tokenlist.tempo.xyz/list/4217)；[来源：Relay API](https://api.relay.link/chains)
* Fee AMM 储备风险：若所选用户费用代币对验证者首选代币的 Fee AMM 流动性不足，交易在执行前即为无效。[来源：Fee spec](https://docs.tempo.xyz/protocol/fees/spec-fee.md)
* Stablecoin DEX 流动性风险：swap 可能因流动性不足而回滚，且唯一路径的报价代币树将路由依赖集中在所选报价代币图中。[来源：Stablecoin DEX spec](https://docs.tempo.xyz/protocol/exchange/spec.md)；[来源：Quote Tokens](https://docs.tempo.xyz/protocol/exchange/quote-tokens.md)
* 合规/政策风险：DEX 做市商和 DEX 合约使用可能受 TIP-403 转账政策约束；代币发行方可以阻止未授权交易或过期订单，这对合规有利但会为流动性创造运营边界情况。[来源：Stablecoin DEX spec](https://docs.tempo.xyz/protocol/exchange/spec.md)
* 交易所/入金集中风险：OKX 提供直接的 USDT0 访问和钱包支持，但 Tempo 公告中未说明司法管辖区支持、托管模式、限额和运营 SLA。\[需要验证\] [来源：OKX 公告](https://tempo.xyz/blog/okx-launches-as-tempos-first-international-exchange-partner)

### 置信度评估

* ✅ 已验证：Tempo 文档在 bridges/exchanges 生态系统中列出了 LayerZero/Stargate、Relay、Across、Bungee、Squid、Uniswap 和 0x。[来源](https://docs.tempo.xyz/ecosystem/bridges.md)
* ✅ 已验证：LayerZero 在 Tempo 上使用 Stargate 和 OFT 路径，Endpoint ID 为 `30410`，LZEndpointDollar 用于无原生代币出站费用。[来源](https://docs.tempo.xyz/guide/bridge-layerzero.md)
* ✅ 已验证：Relay 使用 chain ID `4217` 和 quote/execute/fill/status 模型。[来源](https://docs.tempo.xyz/guide/bridge-relay.md)
* ✅ 已验证：Token registry 兼容 Uniswap Token Lists，并对新代币/图标/元数据使用 PR 流程。[来源](https://docs.tempo.xyz/quickstart/tokenlist.md)
* ✅ 已验证：Stablecoin DEX 和 Fee AMM 是协议层面的流动性组件。[来源](https://docs.tempo.xyz/protocol/exchange/spec.md)；[来源](https://docs.tempo.xyz/protocol/fees/spec-fee-amm.md)
* ⚠️ 推断：Tempo 的流动性引入体系有意覆盖全栈，横跨生态伙伴和协议层流动性原语。\[上方来源集\]
* ❓ 不确定：当前完整 bridge 路由可用性、交易所按司法管辖区的支持情况、提供商特定 SLA，以及 Mantle 当前 bridge 合约/用户体验。\[需要验证\]

## Tempo 设计精髓

Tempo 将稳定币流动性引入视为产品界面，而非仅仅提供 bridge 可用性。Bridge/exchange 层解决库存进出问题；token registry 和验证解决资产/应用可读性；Stablecoin DEX 解决跨稳定币执行；Fee AMM 解决 gas 代币资格认定；TIP-20/费用规则将这些层面串联回支付用户体验。[来源：Bridges & Exchanges](https://docs.tempo.xyz/ecosystem/bridges.md)；[来源：Token List Registry](https://docs.tempo.xyz/quickstart/tokenlist.md)；[来源：Stablecoin DEX spec](https://docs.tempo.xyz/protocol/exchange/spec.md)；[来源：Fee spec](https://docs.tempo.xyz/protocol/fees/spec-fee.md)

核心设计启示在于："稳定币支持"具有多个流动性界面：标准存提款、钱包充值、代币元数据、DEX 兑换和费用代币转换。Tempo 分别暴露或文档化了每个界面，使发行方和支付应用的运营更具可操作性。\[从官方文档推断；来源：[Getting Funds](https://docs.tempo.xyz/guide/getting-funds.md)；来源：[Use for Fees](https://docs.tempo.xyz/guide/issuance/use-for-fees.md)\]

## EVM / Mantle 影响

Tempo 与 EVM 兼容，但在原生代币假设上有意偏离：无原生 gas 代币、费用以 USD 稳定币支付、`eth_getBalance` 返回较大的兼容值、`BALANCE`/`SELFBALANCE` 返回零，以及出站 LayerZero 费用通过 TIP-20 稳定币而非 `msg.value` 路由。[来源：EVM Differences](https://docs.tempo.xyz/quickstart/evm-compatibility.md)；[来源：LayerZero guide](https://docs.tempo.xyz/guide/bridge-layerzero.md#endpointdollar)

就 Mantle 对比而言，经重新验证的官方事实有限：Mantle 将自身定位为具有原生收益资产、EigenDA 集成、计划中的 SP1 ZK 有效性 rollup 迁移以及通过 Bungee/SOCKET 实现链抽象访问的 Liquidity Chain。[来源：Mantle Liquidity Chain blog](https://www.mantle.xyz/blog/ecosystem/building-the-liquidity-chain-one-block-at-a-time)

Mantle 也有官方 token list，其描述是 Mantle Bridge 代币可用性的权威来源，并对代币变更使用 PR/审核流程。这与 Tempo 的 token registry 规范直接可比，但 Mantle 当前的 bridge 合约、代币支持、排序器/gas 模型以及稳定币支付流动性路径需要在用于 WHI-315/WHI-316 之前进行全新验证。[来源：Mantle token list](https://token-list.mantle.xyz/)；\[需要验证\]

## 待解问题 / 需要验证

* 最终报告前刷新动态支持：Relay 支持的代币/路由、tokenlist 条目、OKX 支持的 Tempo 资产以及 bridge 提供商路由均可能发生变化。[来源：Relay guide](https://docs.tempo.xyz/guide/bridge-relay.md#supported-tokens)；[来源：Tokenlist API](https://tokenlist.tempo.xyz/list/4217)
* 若最终报告对提供商安全性作出具体声明，须从 Across、Bungee、Squid、Uniswap、0x、LayerZero、Relay 和 OKX 的官方文档/安全页面验证各提供商的风险假设。\[需要验证\]
* 验证 tokenlist PR 审核是否有明确的接受标准、维护者 SLA、法律/合规审查或发行方身份核查。Tempo 文档仅说明提交包含有用审核信息的 PR。[来源：Token List Registry](https://docs.tempo.xyz/quickstart/tokenlist.md)
* 验证主网 Fee AMM 流动池深度、验证者首选代币以及实际储备监控要求。文档仅解释机制，不涉及实时储备水平。[来源：Fee spec](https://docs.tempo.xyz/protocol/fees/spec-fee.md)
* 在作出采用就绪性声明前，验证当前 Stablecoin DEX 订单簿深度、价差、活跃做市商和 pathUSD 流动性。[来源：Stablecoin DEX spec](https://docs.tempo.xyz/protocol/exchange/spec.md)
* 在最终比较前，从官方来源验证 Mantle 当前的 bridge/token registry/gas 代币/排序器架构。\[需要验证\]

## WHI-315 / WHI-316 输入项

* WHI-315 比较维度：将资产引入分为 bridge/exchange 访问、代币元数据、合约验证、swap 流动性和费用流动性。Tempo 对每项都有明确的官方文档；Mantle 对应的界面需要基于新来源的完整映射。[来源：Tempo tokenlist](https://docs.tempo.xyz/quickstart/tokenlist.md)；[来源：Tempo contract verification](https://docs.tempo.xyz/quickstart/verify-contracts.md)；[来源：Mantle token list](https://token-list.mantle.xyz/)
* WHI-315 比较维度：将"协议层流动性原语"与生态系统流动性分开比较。Tempo 的 Stablecoin DEX 和 Fee AMM 属于协议层；bridges/exchanges 属于生态系统层。[来源：Stablecoin DEX spec](https://docs.tempo.xyz/protocol/exchange/spec.md)；[来源：Fee AMM spec](https://docs.tempo.xyz/protocol/fees/spec-fee-amm.md)
* WHI-315 比较维度：EVM 兼容性应包含无原生 gas 的影响。Tempo 的 LZEndpointDollar 和 `eth_getBalance` 行为是针对支付的 EVM 适配的直接示例。[来源：EVM Differences](https://docs.tempo.xyz/quickstart/evm-compatibility.md)；[来源：LayerZero EndpointDollar](https://docs.tempo.xyz/guide/bridge-layerzero.md#endpointdollar)
* WHI-316 建议：若 Mantle 希望实现支付级别的用户体验，应考虑包含明确 bridge 来源映射、代币图标、价格标识符和应用/钱包集成期望的稳定币资产可发现性策略。这从 Tempo 的 tokenlist 设计和 Mantle 官方 token-list 权威来源模式中推断得出。[来源：Tempo Token List Registry](https://docs.tempo.xyz/quickstart/tokenlist.md)；[来源：Mantle token list](https://token-list.mantle.xyz/)
* WHI-316 建议：为促进支付落地，Mantle 应区分"用户可以 bridge 资产"与"发行方/应用可使稳定币持续可用于手续费、swap、结算、对账和支持运营"。Tempo 通过 bridge、DEX、Fee AMM 和验证流程明确记录了这一体系。[来源：Getting Funds](https://docs.tempo.xyz/guide/getting-funds.md)；[来源：Use Your Stablecoin for Fees](https://docs.tempo.xyz/guide/issuance/use-for-fees.md)；[来源：Stablecoin DEX spec](https://docs.tempo.xyz/protocol/exchange/spec.md)
* WHI-316 建议：在建议 Mantle 复制任何 Tempo 要素之前，须验证 Mantle 当前的战略优先级是 DeFi 流动性/收益、支付结算，还是两者兼顾；官方 Mantle 证据目前更强调 Liquidity Chain 定位，而非企业支付结算工作流。[来源：Mantle Liquidity Chain blog](https://www.mantle.xyz/blog/ecosystem/building-the-liquidity-chain-one-block-at-a-time)
