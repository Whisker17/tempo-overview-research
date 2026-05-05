# [章节] 支付用例、工作负载需求与 Tempo 功能适配

## 第一节：执行摘要

Tempo 的技术设计是明确以工作负载为导向的：官方文档将全球支付、汇款、薪资发放、嵌入式金融、国库/代币化存款、微交易、Agentic Commerce 和稳定币发行映射到链的属性，包括快速最终性、可预测的稳定币费用、支付通道、备注字段、合规策略、批量处理、定时调度、费用赞助、虚拟地址、MPP 和 Zones。\[来源：https://docs.tempo.xyz/learn/use-cases/global-payouts.md；https://docs.tempo.xyz/learn/tempo/native-stablecoins.md；https://docs.tempo.xyz/learn/tempo/modern-transactions.md；https://docs.tempo.xyz/learn/tempo/machine-payments.md\]

对于 Mantle 而言，主要启示是通用 EVM 兼容性可以在合约/应用层支持支付应用，但经过审查的 Mantle 官方文档并未证实 Tempo 式的原生支付通道、TIP-20 备注/合规标准、稳定币计价的协议费用转换、MPP sessions 或协议级 Tempo Transactions；除非另行验证，否则这些应视为协议/技术栈/产品层面的差距。\[来源：https://docs.mantle.xyz/network/introduction/overviews.md；https://docs.tempo.xyz/protocol/blockspace/payment-lane-specification.md；https://docs.tempo.xyz/protocol/fees/spec-fee.md；https://docs.tempo.xyz/protocol/transactions/spec-tempo-transaction.md\]

## 第二节：信息来源汇总 / 关键发现

### 关键发现

- 全球支付和市场支付需要更低的跨境成本、更快的结算、更少的失败/人工对账路径，以及可追溯的链上记录；Tempo 指向 TIP-20 引用和 Tempo Transactions，用于结构化引用、批量处理和定时支付执行。\[来源：https://docs.tempo.xyz/learn/use-cases/global-payouts.md；https://tempo.xyz/blog/global-payouts\]
- 汇款围绕直接转账、编排支付和后端结算进行设计；Tempo 的文档强调近乎即时的稳定币转移、减少对代理银行的依赖以及实时链上对账。\[来源：https://docs.tempo.xyz/learn/use-cases/remittances.md\]
- 薪资发放需要快速到账、跨境支付经济性、薪资数据隐私、在网络拥堵时的可预期交付、原生备注字段、白名单/黑名单、无账户租金，以及用稳定币支付或赞助的费用。\[来源：https://docs.tempo.xyz/learn/use-cases/payroll.md\]
- 嵌入式金融和新银行流程需要全天候基于钱包的支付、消费者收款、即时退款、积分奖励、更低的受理成本以及统一的链上对账。\[来源：https://docs.tempo.xyz/learn/use-cases/embedded-finance.md\]
- 国库/代币化存款工作负载需要 7×24 小时的流动性移动、实时资金可见性、自动化对账、控制/审计能力，以及与 ERP/TMS 的集成；Tempo 文档还指出了一些限制，例如非美元流动性有限以及出金覆盖范围参差不齐。\[来源：https://docs.tempo.xyz/learn/use-cases/tokenized-deposits.md\]
- 微交易和 Agentic Commerce 需要分美分/更小单位的经济模型、实时结算、可编程消费控制以及规模化钱包配置；Tempo 将此映射到分美分以下的费用、约 500ms 最终性、MPP、sessions 和链下凭证。\[来源：https://docs.tempo.xyz/learn/use-cases/microtransactions.md；https://docs.tempo.xyz/learn/use-cases/agentic-commerce.md；https://docs.tempo.xyz/learn/tempo/machine-payments.md\]
- TIP-20 是核心支付代币标准：它在 ERC-20 基础上扩展了费用资格、专用支付通道、32 字节备注、奖励分发、货币标识符、基于角色的控制以及 TIP-403 转账策略。\[来源：https://docs.tempo.xyz/protocol/tip20/overview.md；https://docs.tempo.xyz/learn/tempo/native-stablecoins.md\]
- Tempo 的费用设计是稳定币原生的：费用以美元计价的 TIP-20 代币支付，固定基础费用核算使用 attodollars，TIP-20 转账目标成本约为 $0.001，Fee AMM 负责转换为验证者偏好的 fee token。\[来源：https://docs.tempo.xyz/protocol/fees/spec-fee.md\]
- 支付通道通过 `general_gas_limit` 限制非支付 gas 来为 TIP-20 支付交易预留区块空间，从而使支付吞吐量不会被通用应用活动挤占。\[来源：https://docs.tempo.xyz/protocol/blockspace/payment-lane-specification.md\]
- Tempo Transactions 是一种 EIP-2718 交易类型，具有 WebAuthn/P256 签名、可并行化的 nonces、gas 赞助、批量处理、定时交易窗口和作用域 access keys。\[来源：https://docs.tempo.xyz/protocol/transactions/spec-tempo-transaction.md\]
- 定时交易可实现周期性支付（如订阅产品流程），但经过审查的官方来源均未将"订阅"视为独立的协议原语；该原语是定时交易的有效期窗口。\[来源：https://docs.tempo.xyz/learn/tempo/modern-transactions.md；https://docs.tempo.xyz/protocol/transactions/spec-tempo-transaction.md\]
- 链上 FX 和多货币费用支付是未来/开发中的功能，尚未确认为上线功能；官方页面表示"目前正在开发中"和"可用时"。\[来源：https://docs.tempo.xyz/learn/tempo/fx.md\]

### 信息来源汇总

| 来源 | 重要性 |
| -- | -- |
| [https://docs.tempo.xyz/llms.txt](https://docs.tempo.xyz/llms.txt) | 相关 Learn 和 Protocol 页面的官方文档索引。 |
| 用例文档：全球支付、汇款、薪资、嵌入式金融、代币化存款、微交易、Agentic Commerce | 工作负载分类和支付需求。 |
| 协议文档：TIP-20、TIP-403、支付通道、费用、Tempo Transactions、虚拟地址、DEX、Zones | 具体功能适配和协议机制。 |
| 博客：https://tempo.xyz/blog/global-payouts，https://tempo.xyz/blog/tempo-transactions，https://tempo.xyz/blog/tip20，https://tempo.xyz/blog/mainnet | 官方市场叙事、公开主网和产品定位。 |
| Mantle 文档：治理/网络/架构/费用升级页面 | EVM 兼容性、rollup 架构、费用和治理事实的 Mantle 侧重新验证。 |

## 第三节：详细发现 / 技术深度分析

### 支付工作负载分类表

| 工作负载 | 记录的痛点 / 需求 | Tempo 功能适配 | Mantle 启示 | 来源 |
| -- | -- | -- | -- | -- |
| 全球支付 / 市场支付 | 综合成本高、3-5 个工作日结算、失败、对账开销、汇率波动。 | 稳定币转账、TIP-20 备注、支付通道、稳定币费用、用于批量处理/定时调度的 Tempo Transactions。 | 作为 EVM 兼容链，Mantle 可以托管支付合约，但经过审查的 Mantle 文档未证实原生支付通道、TIP-20 式备注或稳定币计价的协议费用转换。 | \[来源：https://docs.tempo.xyz/learn/use-cases/global-payouts.md；https://docs.tempo.xyz/learn/tempo/native-stablecoins.md；https://docs.mantle.xyz/network/introduction/overviews.md\] |
| 汇款 | 需要直接转账、编排的银行支付流程，或无需代理银行流动性陷阱的后端结算。 | 快速最终性、低费用、稳定币转账、链上对账。 | Mantle 可能支持通用稳定币转账，但支付特定的对账/费用保证需要应用/中间件或未验证的协议工作。 | \[来源：https://docs.tempo.xyz/learn/use-cases/remittances.md；https://docs.tempo.xyz/learn/tempo/performance.md；https://docs.mantle.xyz/network/introduction/overviews.md\] |
| 薪资发放 | ACH 到账延迟/退回风险、跨境汇率差价、敏感薪资数据、不能错过发薪周期。 | 用于选择性隐私的 Zones、支付通道、原生备注、通过 TIP-403 的白名单/黑名单、赞助/稳定币费用、无账户租金。 | Mantle 对于薪资/结算应用最具相关性，但薪资级别的隐私/支付通道/合规原语在经过审查的 Mantle 文档中未得到验证。 | \[来源：https://docs.tempo.xyz/learn/use-cases/payroll.md；https://docs.tempo.xyz/protocol/zones/architecture.md；https://docs.tempo.xyz/protocol/tip403/overview.md\] |
| 嵌入式金融 / 新银行 | 全天候合作伙伴/商户/创作者支付、消费者收款、退款、积分、更低的受理成本。 | 嵌入式钱包、费用赞助、passkeys、稳定币费用、TIP-20 备注、批量处理。 | Mantle 可以支持应用层钱包和合约，但原生 UX 原语（如通过 Tempo transaction 类型的稳定币费用赞助）在 Mantle 文档中未得到验证。 | \[来源：https://docs.tempo.xyz/learn/use-cases/embedded-finance.md；https://docs.tempo.xyz/learn/tempo/modern-transactions.md；https://docs.mantle.xyz/network/introduction/overviews.md\] |
| 机构资金流动 / 国库 / 代币化存款 | 银行/货币分散、流动性移动缓慢、可见性不完整、对账负担、控制/审计需求。 | TIP-20 备注、策略控制、Stablecoin DEX、ISO 20022 兼容消息声明、批量/定时国库移动。 | 如果存在流动性合作伙伴，Mantle 策略应聚焦于国库/代币化资产生态；非美元流动性/出金覆盖必须另行验证。 | \[来源：https://docs.tempo.xyz/learn/use-cases/tokenized-deposits.md；https://docs.tempo.xyz/protocol/exchange/spec.md\] |
| 微交易 / 按使用付费 | 卡片固定费用使低于 $1 的支付不具经济性；需要频繁的分美分结算和可编程计量。 | 分美分以下费用、约 500ms 最终性、MPP 单次收费、带链下凭证和摊销链上结算的 MPP sessions。 | Mantle 可以实现应用层预付余额，但经过审查的 Mantle 来源未证实 MPP 或原生分美分支付通道经济性。 | \[来源：https://docs.tempo.xyz/learn/use-cases/microtransactions.md；https://docs.tempo.xyz/learn/tempo/machine-payments.md；https://docs.tempo.xyz/protocol/fees/spec-fee.md\] |
| Agentic Commerce / 机器支付 | Agents 需要 7×24 小时即时可编程资金、频繁微交易、钱包配置、策略/消费限制。 | MPP、sessions、带消费限制的 access keys、费用赞助、并行 nonces。 | Mantle 在 AI/agent 服务方面的机会是真实存在的，但复制这一价值可能需要一个支付协议层和钱包工具，而不仅仅是 L2 EVM 兼容性。 | \[来源：https://docs.tempo.xyz/learn/use-cases/agentic-commerce.md；https://docs.tempo.xyz/learn/tempo/machine-payments.md；https://docs.tempo.xyz/protocol/transactions/spec-tempo-transaction.md\] |
| 稳定币发行 / 非美元 FX 结算 | 发行方需要合规控制、货币标识符、稳定币费用资格、流动性/路由、未来 FX。 | TIP-20 发行、TIP-403、DEX quote tokens、Fee AMM、未来链上 FX。 | Mantle 可以部署 ERC-20，但经过审查的 Mantle 官方文档未证实 TIP-20 类标准、原生稳定币费用或链上 FX。 | \[来源：https://docs.tempo.xyz/protocol/tip20/overview.md；https://docs.tempo.xyz/learn/tempo/fx.md；https://docs.mantle.xyz/network/introduction/overviews.md\] |

### 需求 -> Tempo 功能适配矩阵

| 需求 | Tempo 适配 | 来源 |
| -- | -- | -- |
| 结算延迟 / 最终性 | Tempo 文档报告测试网上通过 Simplex/Commonware BFT 实现约 0.5s 最终性，并将其定位为需要立即不可逆确认的支付的关键特性。 | \[来源：https://docs.tempo.xyz/learn/tempo/performance.md\] |
| 高吞吐量 | Tempo 报告测试网 20,000 TPS 基准测试，并表示薪资、市场结算和微交易等支付工作负载依赖于此容量。 | \[来源：https://docs.tempo.xyz/learn/tempo/performance.md\] |
| 费用可预测性 | 固定基础费用、美元计价的 attodollar gas 核算、TIP-20 转账成本目标低于 $0.001，以及防止通用拥堵影响支付吞吐量/费用的支付通道。 | \[来源：https://docs.tempo.xyz/protocol/fees/spec-fee.md；https://docs.tempo.xyz/protocol/blockspace/payment-lane-specification.md\] |
| Fee token 灵活性 | 如果 Fee AMM 有流动性，任何美元计价的 TIP-20 代币都可以支付 gas；验证者可以通过自动转换接收偏好的稳定币。 | \[来源：https://docs.tempo.xyz/protocol/fees/spec-fee.md；https://docs.tempo.xyz/protocol/fees/spec-fee-amm.md\] |
| 对账 | TIP-20 支持用于支付引用的 32 字节转账备注，并建议将较大或含 PII 的数据存储在链下，链上保存承诺/定位符。 | \[来源：https://docs.tempo.xyz/protocol/tip20/overview.md；https://docs.tempo.xyz/learn/tempo/native-stablecoins.md\] |
| 存款归因 | 虚拟地址为每个客户提供唯一的 TIP-20 存款别名，转发至主钱包，并通过事件/用户标签暴露归因信息，无需归集交易。 | \[来源：https://docs.tempo.xyz/protocol/tip20/virtual-addresses.md；https://docs.tempo.xyz/protocol/upgrades/t3.md\] |
| 合规控制 | TIP-403 策略注册表支持跨多个 TIP-20 代币共享的白名单/黑名单策略；TIP-20 包含 RBAC、暂停/恢复、铸造/销毁角色和运营控制。 | \[来源：https://docs.tempo.xyz/protocol/tip403/overview.md；https://docs.tempo.xyz/protocol/tip20/overview.md\] |
| 隐私需求 | Tempo Zones 是早期开发/仅限测试网的私有执行环境，存在有效性证明权衡和排序器信任假设。 | \[来源：https://docs.tempo.xyz/protocol/zones/architecture.md\] |
| FX / 多货币支持 | TIP-20 具有货币标识符和原生 DEX 设计，但链上 FX 和非美元费用支付明确为未来/开发中功能。 | \[来源：https://docs.tempo.xyz/protocol/tip20/overview.md；https://docs.tempo.xyz/learn/tempo/fx.md\] |
| 周期性支付 / 订阅产品模式 | Tempo Transactions 包含 `valid_after` 和 `valid_before` 调度窗口；官方 Learn 文档说定时交易可实现订阅等周期性支付。这是由定时交易实现的产品模式，而不是名为"订阅"的独立已验证协议原语。 | \[来源：https://docs.tempo.xyz/protocol/transactions/spec-tempo-transaction.md；https://docs.tempo.xyz/learn/tempo/modern-transactions.md\] |
| 批量支付吞吐量 | Tempo Transactions 原子性地批量处理多个调用，并支持可并行化的 nonces 以提高每账户吞吐量。 | \[来源：https://docs.tempo.xyz/protocol/transactions/spec-tempo-transaction.md；https://docs.tempo.xyz/learn/tempo/modern-transactions.md\] |
| 用户上手 / 无 gas UX | 协议级费用赞助允许独立的 fee payer 支付 gas；passkey/WebAuthn/P256 支持改善消费者钱包 UX。 | \[来源：https://docs.tempo.xyz/protocol/transactions/spec-tempo-transaction.md；https://docs.tempo.xyz/learn/tempo/modern-transactions.md\] |
| 机器支付 / 流式支付 | MPP 收费模式使用一次性链上支付；session 模式使用托管加上签名链下凭证，周期性链上结算，将许多小额支付折叠为一次结算。 | \[来源：https://docs.tempo.xyz/learn/tempo/machine-payments.md\] |
| 入金/出金与流动性 | Tempo 生态系统文档和用例文档指向 bridge/编排合作伙伴，但本地市场出金覆盖和非美元流动性参差不齐，需要针对具体走廊的单独验证。 | \[来源：https://docs.tempo.xyz/ecosystem/；https://docs.tempo.xyz/learn/use-cases/tokenized-deposits.md\] |

### Tempo 功能 -> Mantle 相关性映射

| Tempo 功能 | 解决的问题 | Mantle 相关性 | 来源 |
| -- | -- | -- | -- |
| TIP-20 备注 | 转账上的发票/客户/总账引用。 | 由于 EVM 兼容，Mantle 可以在自定义合约中发出应用层事件，但经过审查的 Mantle 来源未证实等同于 TIP-20 的网络级代币备注标准。 | \[来源：https://docs.tempo.xyz/protocol/tip20/overview.md；https://docs.mantle.xyz/network/introduction/overviews.md\] |
| TIP-403 策略 | 跨发行方代币的共享白名单/黑名单策略。 | Mantle 可以支持合约级合规模式，但在经过审查的 Mantle 官方文档中未验证等效的共享协议/原生策略注册表。 | \[来源：https://docs.tempo.xyz/protocol/tip403/overview.md；https://docs.mantle.xyz/network/introduction/overviews.md\] |
| 支付通道 | 在拥堵情况下预留区块空间和可预测的支付纳入。 | 这是一个协议/区块构建功能；经过审查的 Mantle 文档描述了费用模型和 rollup 架构，而不是预留支付通道。 | \[来源：https://docs.tempo.xyz/protocol/blockspace/payment-lane-specification.md；https://docs.mantle.xyz/network/introduction/updated-notices/arsia-upgrade-mantles-new-fee-model-and-op-stack-alignment.md\] |
| 稳定币费用 + Fee AMM | 用户用美元稳定币支付 gas；协议转换为验证者偏好。 | 经过审查的 Mantle 费用文档描述了 MNT/gas 和 Arsia 的 L2 执行/L1 数据/运营商费用，而不是稳定币计价的协议 gas。 | \[来源：https://docs.tempo.xyz/protocol/fees/spec-fee.md；https://docs.mantle.xyz/network/for-developers/optimize-your-transaction-fees.md；https://docs.mantle.xyz/network/introduction/updated-notices/arsia-upgrade-mantles-new-fee-model-and-op-stack-alignment.md\] |
| Tempo Transactions | 原生批量处理、定时调度、赞助、passkeys、并行 nonces、作用域 access keys。 | Mantle 可以支持智能账户/应用中间件，但经过审查的 Mantle 文档未证实等效的原生交易类型。 | \[来源：https://docs.tempo.xyz/protocol/transactions/spec-tempo-transaction.md；https://docs.mantle.xyz/network/introduction/overviews.md\] |
| 虚拟地址 | 无需归集交易的存款归因。 | Mantle 可以在应用层支持交易所/托管方存款系统，但经过审查的 Mantle 官方来源未证实 TIP-20 式协议转发别名。 | \[来源：https://docs.tempo.xyz/protocol/tip20/virtual-addresses.md\] |
| MPP | 机器支付 HTTP 402 流程和 session 凭证。 | 对 AI/agent 经济具有战略相关性，但经过审查的 Mantle 官方来源未证实 MPP 支持。 | \[来源：https://docs.tempo.xyz/learn/tempo/machine-payments.md\] |
| Zones | 用于支付/隐私工作负载的私有执行环境，仅限测试网且处于早期开发阶段。 | Mantle 本身是一个 EVM 兼容的 ZK Validity Rollup；隐私 zones 是不同的产品模式，不应在未经验证的情况下假定其在 Mantle 上可用。 | \[来源：https://docs.tempo.xyz/protocol/zones/architecture.md；https://docs.mantle.xyz/network/introduction/overviews.md\] |
| 链上 FX | 未来的直接稳定币 FX 和未来的多货币费用支付。 | Mantle 战略不应依赖于 Tempo 上线此功能；标记为未来能力，并单独验证非美元稳定币流动性。 | \[来源：https://docs.tempo.xyz/learn/tempo/fx.md\] |

### Mantle 差距分析：应用/合约层 vs 协议/技术栈变更

Mantle 可以合理地在应用/合约层支持通用支付应用，因为官方概览说 Mantle 与 EVM 兼容，以太坊合约/工具可以在很少修改的情况下使用。\[来源：https://docs.mantle.xyz/network/introduction/overviews.md\]

应用/合约层方法可能包括自定义 ERC-20 支付合约、基于事件的对账、自定义白名单/黑名单、智能账户 paymasters、托管存款账本或链下结算服务；然而，这些是从 EVM 兼容性推断出的实现可能性，在经过审查的官方文档中并未作为 Mantle 原生支付功能得到验证。\[来源：https://docs.mantle.xyz/network/introduction/overviews.md\]

协议/技术栈级别的变更将是以下功能所必需的：Tempo 式原生支付通道、链级稳定币 gas 核算、Fee AMM 费用转换、协议级支付分类、原生交易调度/并行 nonces/赞助/passkey 验证，以及 TIP-20 虚拟地址转发。\[来源：https://docs.tempo.xyz/protocol/blockspace/payment-lane-specification.md；https://docs.tempo.xyz/protocol/fees/spec-fee.md；https://docs.tempo.xyz/protocol/transactions/spec-tempo-transaction.md；https://docs.tempo.xyz/protocol/tip20/virtual-addresses.md\]

Mantle 的 Arsia 升级通过基于压缩的 L1 数据费用、运营商费用、动态 EIP-1559 参数、DA 足迹感知区块大小和 OP Stack 对齐来现代化费用计算；在经过审查的官方文档中，它并未建立支付特定的预留区块空间或稳定币计价的 gas。\[来源：https://docs.mantle.xyz/network/introduction/updated-notices/arsia-upgrade-mantles-new-fee-model-and-op-stack-alignment.md\]

## 第四节：Tempo 设计精髓

Tempo 的设计精髓是支付确定性：它试图使支付工作负载在纳入、成本、元数据、合规和 UX 方面可预测，而不是让每个产品团队将这些功能作为中间件重建。\[来源：https://docs.tempo.xyz/learn/tempo/native-stablecoins.md；https://docs.tempo.xyz/protocol/blockspace/payment-lane-specification.md；https://docs.tempo.xyz/protocol/fees/spec-fee.md\]

TIP-20 将稳定币转账从通用 ERC-20 调用转变为协议认可的支付路径，具有费用资格、支付通道访问、备注、策略钩子、货币标识符、奖励分发和 DEX 路由。\[来源：https://docs.tempo.xyz/protocol/tip20/overview.md\]

Tempo Transactions 将账户抽象类需求转换为原生交易格式：批量处理、赞助、调度窗口、passkey 签名、access keys 和并行 nonces 是协议类型的一部分，而不仅仅是钱包中间件。\[来源：https://docs.tempo.xyz/protocol/transactions/spec-tempo-transaction.md；https://tempo.xyz/blog/tempo-transactions\]

MPP 将设计延伸至互联网原生机器支付：HTTP 402 challenge/凭证/收据流程和 session 凭证模型为高频按使用付费交互创建了一条协议路径。\[来源：https://docs.tempo.xyz/learn/tempo/machine-payments.md\]

## 第五节：EVM / Mantle 启示 / Mantle 相关性说明

### 哪些工作负载对 Mantle 实际相关？

最相关：嵌入式金融/新银行支付、市场支付、国库/代币化资产流动、AI/agent 服务支付以及稳定币发行/流动性计划，因为这些与 Mantle 的 EVM 开发者接触面和更广泛的 dApp 基础设施目标一致。\[来源：https://docs.mantle.xyz/network/introduction/overviews.md；https://docs.tempo.xyz/learn/use-cases/embedded-finance.md；https://docs.tempo.xyz/learn/use-cases/tokenized-deposits.md；https://docs.tempo.xyz/learn/tempo/machine-payments.md\]

不那么立即可复制：薪资级别的隐私、协议预留支付通道、稳定币原生 gas 以及原生交易调度/passkeys，因为经过审查的 Mantle 文档未证实等效的协议原语。\[来源：https://docs.tempo.xyz/learn/use-cases/payroll.md；https://docs.tempo.xyz/protocol/zones/architecture.md；https://docs.tempo.xyz/protocol/blockspace/payment-lane-specification.md；https://docs.tempo.xyz/protocol/fees/spec-fee.md\]

### 哪些 Tempo 功能解决了真实需求 vs 产品叙事？

真实工作负载需求：支付通道解决拥堵风险，稳定币费用解决会计/gas-token 摩擦，备注/虚拟地址解决对账/存款归因，TIP-403 解决发行方合规，批量处理/并行 nonces 解决高量提交，MPP sessions 解决微交易经济性。\[来源：https://docs.tempo.xyz/protocol/blockspace/payment-lane-specification.md；https://docs.tempo.xyz/protocol/fees/spec-fee.md；https://docs.tempo.xyz/protocol/tip20/overview.md；https://docs.tempo.xyz/protocol/tip20/virtual-addresses.md；https://docs.tempo.xyz/protocol/transactions/spec-tempo-transaction.md；https://docs.tempo.xyz/learn/tempo/machine-payments.md\]

叙事性或未来状态功能：链上 FX 和多货币费用支付尚未验证为上线功能；Tempo 自己的 FX 页面说它们正在开发中，将在未来版本中推出。\[来源：https://docs.tempo.xyz/learn/tempo/fx.md\]

### 对 WHI-315 和 WHI-316 的输入

WHI-315 应按需求类别而非功能数量对比 Mantle 和 Tempo：延迟、费用可预测性、稳定 fee token、支付元数据、合规策略、私有执行、原生批量处理/调度/赞助、存款归因、MPP/微交易和 FX。\[来源：https://docs.tempo.xyz/learn/tempo/native-stablecoins.md；https://docs.tempo.xyz/learn/tempo/modern-transactions.md；https://docs.tempo.xyz/learn/tempo/machine-payments.md\]

WHI-316 应建议 Mantle 在 EVM 兼容性足够的地方优先进行应用层支付试点，然后仅对应用层中间件无法解决单位经济性、拥堵确定性或 UX 的工作负载评估协议变更。\[来源：https://docs.mantle.xyz/network/introduction/overviews.md；https://docs.tempo.xyz/protocol/blockspace/payment-lane-specification.md；https://docs.tempo.xyz/protocol/fees/spec-fee.md\]

## 第六节：信息来源注册表 / 置信度评估

### 信息来源注册表

| # | URL | 描述 | 提取的关键数据 |
| -- | -- | -- | -- |
| 1 | [https://docs.tempo.xyz/learn/use-cases/global-payouts.md](https://docs.tempo.xyz/learn/use-cases/global-payouts.md) | 全球支付用例 | 3-5 天结算、高费用/FX、失败/对账、稳定币成本/速度优势、TIP-20 和 Tempo Transactions 链接。 |
| 2 | [https://tempo.xyz/blog/global-payouts](https://tempo.xyz/blog/global-payouts) | 博客：稳定币用于全球支付 | 2026 年 1 月 14 日博客框架，稳定币 7×24 结算，60-80% 成本降低示例。 |
| 3 | [https://docs.tempo.xyz/learn/use-cases/remittances.md](https://docs.tempo.xyz/learn/use-cases/remittances.md) | 汇款用例 | 直接转账、编排支付、后端结算、减少代理银行依赖。 |
| 4 | [https://docs.tempo.xyz/learn/use-cases/payroll.md](https://docs.tempo.xyz/learn/use-cases/payroll.md) | 薪资用例 | 薪资到账延迟、跨境成本、隐私、支付通道、备注、白名单/黑名单、赞助/稳定币费用。 |
| 5 | [https://docs.tempo.xyz/learn/use-cases/embedded-finance.md](https://docs.tempo.xyz/learn/use-cases/embedded-finance.md) | 嵌入式金融用例 | 合作伙伴支付、收款、退款、积分、嵌入式钱包和链上对账需求。 |
| 6 | [https://docs.tempo.xyz/learn/use-cases/tokenized-deposits.md](https://docs.tempo.xyz/learn/use-cases/tokenized-deposits.md) | 国库/代币化存款 | 7×24 流动性、对账、闲置余额部署、当前限制、ISO 20022 兼容消息声明。 |
| 7 | [https://docs.tempo.xyz/learn/use-cases/microtransactions.md](https://docs.tempo.xyz/learn/use-cases/microtransactions.md) | 微交易 | 传统固定费用限制、分美分以下支付、按使用付费 APIs/内容/IoT。 |
| 8 | [https://docs.tempo.xyz/learn/use-cases/agentic-commerce.md](https://docs.tempo.xyz/learn/use-cases/agentic-commerce.md) | Agentic Commerce | 7×24 可编程资金、钱包配置、消费限制/策略。 |
| 9 | [https://docs.tempo.xyz/learn/tempo/machine-payments.md](https://docs.tempo.xyz/learn/tempo/machine-payments.md) | MPP 概览 | MPP 在 Tempo 主网上线，HTTP 402 流程，收费/session 模式，约 500ms 最终性，分美分以下费用，支付通道，赞助，并行 nonces。 |
| 10 | [https://docs.tempo.xyz/learn/tempo/modern-transactions.md](https://docs.tempo.xyz/learn/tempo/modern-transactions.md) | Tempo Transactions 概览 | Gas 赞助、批量交易、定时支付、可配置稳定币费用、passkeys；订阅作为产品模式。 |
| 11 | [https://tempo.xyz/blog/tempo-transactions](https://tempo.xyz/blog/tempo-transactions) | 博客：介绍 Tempo Transactions | 2025 年 12 月 17 日产品框架和原生交易功能的合作伙伴背景。 |
| 12 | [https://docs.tempo.xyz/learn/tempo/native-stablecoins.md](https://docs.tempo.xyz/learn/tempo/native-stablecoins.md) | TIP-20 概览 | 支付通道、费用目标、稳定币费用、备注、策略注册表、DEX、未来 FX。 |
| 13 | [https://tempo.xyz/blog/tip20](https://tempo.xyz/blog/tip20) | 博客：TIP-20 | 2026 年 1 月 6 日 TIP-20 功能和发行方需求的产品框架。 |
| 14 | [https://docs.tempo.xyz/protocol/tip20/overview.md](https://docs.tempo.xyz/protocol/tip20/overview.md) | TIP-20 协议概览 | 费用资格、支付通道、备注、RBAC、TIP-403、货币标识符、DEX quote tokens。 |
| 15 | [https://docs.tempo.xyz/protocol/tip403/overview.md](https://docs.tempo.xyz/protocol/tip403/overview.md) | 策略注册表概览 | 共享白名单/黑名单策略注册表。 |
| 16 | [https://docs.tempo.xyz/protocol/blockspace/payment-lane-specification.md](https://docs.tempo.xyz/protocol/blockspace/payment-lane-specification.md) | 支付通道规范 | 支付分类和通用 gas 限制机制。 |
| 17 | [https://docs.tempo.xyz/protocol/fees/spec-fee.md](https://docs.tempo.xyz/protocol/fees/spec-fee.md) | 费用规范 | USD 稳定币费用、固定基础费用、attodollar 单位、费用赞助、fee token 偏好、gas 参数。 |
| 18 | [https://docs.tempo.xyz/protocol/transactions/spec-tempo-transaction.md](https://docs.tempo.xyz/protocol/transactions/spec-tempo-transaction.md) | Tempo Transaction 规范 | EIP-2718 类型 `0x76`，批量处理，validAfter/validBefore，并行 nonces，fee payer，access keys。 |
| 19 | [https://docs.tempo.xyz/protocol/tip20/virtual-addresses.md](https://docs.tempo.xyz/protocol/tip20/virtual-addresses.md) | 虚拟地址 | 存款别名、转发、事件归因、无归集交易。 |
| 20 | [https://docs.tempo.xyz/protocol/exchange/spec.md](https://docs.tempo.xyz/protocol/exchange/spec.md) | Stablecoin DEX 规范 | 内嵌 DEX、quote-token 路由、稳定币订单簿、当前仅限美元范围。 |
| 21 | [https://docs.tempo.xyz/protocol/zones/architecture.md](https://docs.tempo.xyz/protocol/zones/architecture.md) | Zones 架构 | 私有 validium 式 zones，仅限测试网，信任模型，TIP-20 zone gas。 |
| 22 | [https://docs.tempo.xyz/learn/tempo/fx.md](https://docs.tempo.xyz/learn/tempo/fx.md) | 链上 FX | 开发中/未来版本；可用时支持多货币费用支付。 |
| 23 | [https://docs.tempo.xyz/learn/tempo/performance.md](https://docs.tempo.xyz/learn/tempo/performance.md) | 性能 | Reth SDK，20k TPS 基准测试，测试网约 0.5s 最终性。 |
| 24 | [https://tempo.xyz/blog/mainnet](https://tempo.xyz/blog/mainnet) | 主网博客 | 2026 年 3 月 18 日主网上线，引入 MPP，用例合作伙伴框架。 |
| 25 | [https://docs.mantle.xyz/network/introduction/overviews.md](https://docs.mantle.xyz/network/introduction/overviews.md) | Mantle 概览 | EVM 兼容 ZK Validity Rollup，模块化架构，以太坊安全性。 |
| 26 | [https://docs.mantle.xyz/network/system-information/architecture.md](https://docs.mantle.xyz/network/system-information/architecture.md) | Mantle 架构 | 排序器、op-batcher、ZK 证明、L1 blob 数据、交易池/私有交易池详情。 |
| 27 | [https://docs.mantle.xyz/network/for-developers/optimize-your-transaction-fees.md](https://docs.mantle.xyz/network/for-developers/optimize-your-transaction-fees.md) | Mantle 费用指南 | MNT/gas 费用优化，v2 Tectonic 最低 basefee，priorityfee 指导。 |
| 28 | [https://docs.mantle.xyz/network/introduction/updated-notices/arsia-upgrade-mantles-new-fee-model-and-op-stack-alignment.md](https://docs.mantle.xyz/network/introduction/updated-notices/arsia-upgrade-mantles-new-fee-model-and-op-stack-alignment.md) | Mantle Arsia 费用升级 | 基于压缩的 L1 数据费用、运营商费用、动态 EIP-1559 参数、DA 足迹感知区块大小。 |

### 置信度评估

- ✅ 已验证：Tempo 记录的支付工作负载分类及其映射的协议功能。\[来源：上方列出的 Tempo 官方用例和协议文档\]
- ✅ 已验证：来自 Tempo 官方文档的 TIP-20、支付通道、费用设计、Tempo Transactions、虚拟地址、MPP 和 Zones 核心声明。\[来源：https://docs.tempo.xyz/protocol/tip20/overview.md；https://docs.tempo.xyz/protocol/blockspace/payment-lane-specification.md；https://docs.tempo.xyz/protocol/fees/spec-fee.md；https://docs.tempo.xyz/protocol/transactions/spec-tempo-transaction.md；https://docs.tempo.xyz/learn/tempo/machine-payments.md；https://docs.tempo.xyz/protocol/zones/architecture.md\]
- ✅ 已验证：链上 FX 和非美元费用支付是未来/开发中功能，尚未确认为上线功能。\[来源：https://docs.tempo.xyz/learn/tempo/fx.md\]
- ✅ 已验证：Mantle 与 EVM 兼容，官方文档中描述了 rollup/费用架构。\[来源：https://docs.mantle.xyz/network/introduction/overviews.md；https://docs.mantle.xyz/network/introduction/updated-notices/arsia-upgrade-mantles-new-fee-model-and-op-stack-alignment.md\]
- ⚠️ 推断：由于 Mantle 与 EVM 兼容，它可以在应用/合约层实现某些支付功能；确切的产品可用性和生态系统支持需要单独验证。\[来源：https://docs.mantle.xyz/network/introduction/overviews.md\]
- ❓ 不确定：Mantle 生态系统合作伙伴是否已提供生产就绪的支付编排、出金覆盖或类似 MPP 的服务。\[待验证\]

## 第七节：待解问题 / 待验证事项

- \[待验证\] 哪些稳定币、bridges、交易所、出金提供商和法币走廊在 Tempo 主网上实际具有流动性，而不仅仅是列为生态系统/合作伙伴意向。\[来源：https://docs.tempo.xyz/ecosystem/；https://docs.tempo.xyz/learn/use-cases/tokenized-deposits.md\]
- \[待验证\] MPP 服务目录使用量和真实交易量是否在启动集成之外具有实质意义。\[来源：https://docs.tempo.xyz/learn/tempo/machine-payments.md；https://tempo.xyz/blog/mainnet\]
- \[待验证\] 在经过审查的文档快照之后，Tempo Zones 是否已超出仅限测试网/早期开发状态。\[来源：https://docs.tempo.xyz/protocol/zones/architecture.md\]
- \[待验证\] Mantle 在经过审查的文档之外是否拥有官方或生态系统支持的支付通道、TIP-20 式备注/合规、稳定币计价 gas、MPP 或协议调度的等效功能。\[来源：https://docs.mantle.xyz/network/introduction/overviews.md；https://docs.mantle.xyz/network/for-developers/optimize-your-transaction-fees.md\]
- \[待验证\] 哪些 Mantle 支付工作负载与当前 Mantle 市场需求、TVL、生态系统激励和合作伙伴基础战略对齐；这需要超出此处使用的官方网络文档的 Mantle 生态系统/业务研究。\[来源：https://docs.mantle.xyz/network/introduction/overviews.md\]
- \[待验证\] 用例文档中的监管声明（如 GENIUS Act/MiCA 引用）在最终报告使用前应经过法律/合规审查。\[来源：https://docs.tempo.xyz/learn/use-cases/global-payouts.md；https://docs.tempo.xyz/learn/use-cases/tokenized-deposits.md\]

## 对 WHI-315 / WHI-316 的输入

- WHI-315 应将 Tempo 的支付技术栈呈现为分层模型：共识/性能、支付通道、稳定币费用层、TIP-20/TIP-403 代币层、Tempo Transactions 账户/UX 层、虚拟地址运营层、MPP 互联网支付层和 Zones 隐私层。\[来源：https://docs.tempo.xyz/learn/tempo/performance.md；https://docs.tempo.xyz/protocol/blockspace/payment-lane-specification.md；https://docs.tempo.xyz/protocol/fees/spec-fee.md；https://docs.tempo.xyz/protocol/tip20/overview.md；https://docs.tempo.xyz/protocol/transactions/spec-tempo-transaction.md；https://docs.tempo.xyz/learn/tempo/machine-payments.md；https://docs.tempo.xyz/protocol/zones/architecture.md\]
- WHI-315 应将 Mantle 对 Tempo 式原生支付原语的支持标记为未经验证，除非单独的 Mantle 来源审查发现了它们。\[来源：https://docs.mantle.xyz/network/introduction/overviews.md；https://docs.mantle.xyz/network/introduction/updated-notices/arsia-upgrade-mantles-new-fee-model-and-op-stack-alignment.md\]
- WHI-316 应建议 Mantle 优先进行应用层试点：国库结算、市场支付、嵌入式钱包流程和 agent 服务支付可以在协议变更之前测试需求。\[来源：https://docs.mantle.xyz/network/introduction/overviews.md；https://docs.tempo.xyz/learn/use-cases/tokenized-deposits.md；https://docs.tempo.xyz/learn/use-cases/embedded-finance.md；https://docs.tempo.xyz/learn/tempo/machine-payments.md\]
- WHI-316 应将协议变更建议保留给直接影响支付经济性或确定性的功能：支付通道区块空间、稳定币计价费用、费用转换、原生交易调度/批量处理/赞助和存款归因。\[来源：https://docs.tempo.xyz/protocol/blockspace/payment-lane-specification.md；https://docs.tempo.xyz/protocol/fees/spec-fee.md；https://docs.tempo.xyz/protocol/transactions/spec-tempo-transaction.md；https://docs.tempo.xyz/protocol/tip20/virtual-addresses.md\]
