# [章节] 企业功能、合规控制与稳定币发行

## 执行摘要

Tempo 的企业方案将支付特定的协议原语与面向企业的市场推广层相结合：enhanced access keys 和 virtual addresses 支持循环计费与对账，TIP-20/TIP-403/RBAC 支持受监管的稳定币发行和合规控制，而 Stablecoin Advisory 是面向企业采用的服务层，而非协议原语。Onchain FX 和非 USD 手续费支付在文档中被明确标注为未来/开发中的功能，在未经进一步核实之前，不应将其作为已上线的协议能力进行介绍。\[来源：[Enterprise payments blog](https://tempo.xyz/blog/new-features-for-enterprise-payments)、[Compliance controls blog](https://tempo.xyz/blog/compliance-controls)、[Stablecoin issuance blog](https://tempo.xyz/blog/stablecoin-issuance)、[Onchain FX docs](https://docs.tempo.xyz/learn/tempo/fx.md)\]

## 来源索引

| \# | 来源 | 描述 | 提取的关键数据 | 可信度 |
| -- | -- | -- | -- | -- |
| 1 | [docs llms.txt](https://docs.tempo.xyz/llms.txt) | 官方文档索引 | 确认发行、TIP-20、TIP-403、手续费、FX 及企业相关文档为 Tempo 官方页面。 | 已验证 |
| 2 | [Enterprise payments blog](https://tempo.xyz/blog/new-features-for-enterprise-payments) | 2026 年 4 月 27 日产品发布文章 | 企业功能：通过 enhanced access keys 实现订阅计费/自动付款/按量计费；通过 virtual addresses 实现存款归因/发票对账/多租户钱包结构；博客称已在主网上线。 | 已验证（Tempo 声明），激活状态需核实 |
| 3 | [Enterprise / Stablecoin Advisory blog](https://tempo.xyz/blog/enterprise) | 2026 年 4 月 21 日顾问服务发布 | Stablecoin Advisory 是一项实操服务，涵盖用例梳理、架构设计、前置工程师支持和基础设施合作伙伴接入。 | 已验证 |
| 4 | [Compliance controls blog](https://tempo.xyz/blog/compliance-controls) | 2026 年 2 月 19 日合规文章 | 原生合规控制：TIP-20 暂停/恢复/销毁，TIP-403 白名单/黑名单策略，转账备注；账户层面策略描述为未来功能。 | 已验证，含未来功能保留 |
| 5 | [Issuing Stablecoins blog](https://tempo.xyz/blog/stablecoin-issuance) | 2026 年 3 月 10 日发行方定位文章 | 发行方价值主张：接入支付流、手续费驱动需求、协议层合规、RBAC、奖励分发、Stablecoin DEX、Onchain FX 路线图。 | 已验证（Tempo 声明） |
| 6 | [Stablecoin Issuance guide](https://docs.tempo.xyz/guide/issuance.md) | 发行文档中心 | 创建、铸造、手续费资格、角色、策略管理、奖励等工作流页面。 | 已验证 |
| 7 | [Create a Stablecoin](https://docs.tempo.xyz/guide/issuance/create-a-stablecoin.md) | 开发者指南 | TIP-20 稳定币内置合规功能、基于角色的权限和不可变货币类型；目前只有 USD 稳定币可用于支付手续费。 | 已验证 |
| 8 | [Manage Your Stablecoin](https://docs.tempo.xyz/guide/issuance/manage-stablecoin.md) | 开发者指南 | 授予/撤销角色；设置供应上限；配置转账策略；暂停/恢复。 | 已验证 |
| 9 | [Mint Stablecoins](https://docs.tempo.xyz/guide/issuance/mint-stablecoins.md) | 开发者指南 | 铸造需要 `ISSUER_ROLE`；mint/mintWithMemo 示例。 | 已验证 |
| 10 | [Use Your Stablecoin for Fees](https://docs.tempo.xyz/guide/issuance/use-for-fees.md) | 开发者指南 | 发行方在已发行代币与验证者接受代币之间添加 Fee AMM 流动性；验证者代币组合随环境变化。 | 已验证 |
| 11 | [Distribute Rewards](https://docs.tempo.xyz/guide/issuance/distribute-rewards.md) | 开发者指南 | 持有者通过设置奖励接收方选择加入；任何人均可按比例向已选择加入的持有者分发奖励。 | 已验证 |
| 12 | [Onchain FX docs](https://docs.tempo.xyz/learn/tempo/fx.md) | FX 路线图文档 | Onchain FX 和多货币手续费处于开发中/未来发布；设计涉及受监管的非 USD 稳定币发行方。 | 已验证 |
| 13 | [TIP-20 spec](https://docs.tempo.xyz/protocol/tip20/spec.md) | 代币标准规范 | TIP-20 在 ERC-20 基础上扩展了备注、奖励、转账策略、基于角色的控制、暂停/恢复、手续费系统函数和工厂部署。 | 已验证 |
| 14 | [TIP-403 spec](https://docs.tempo.xyz/protocol/tip403/spec.md) | 策略注册表规范 | 白名单/黑名单策略注册表；策略跨代币共享；代币转账时检查策略 ID；T3 起策略成员资格中拒绝 virtual addresses。 | 已验证 |
| 15 | [tips.sh/1015](https://tips.sh/1015) | TIP 注册表 | 复合转账策略列为主网状态。 | 已验证 |
| 16 | [tips.sh 首页](https://tips.sh/) | TIP 注册表列表 | 地址层面的接收策略 TIP-1028 为草案状态；对账户层面合规状态的说明很有参考价值。 | 已验证 |
| 17 | [本地代码：TIP20Factory](https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/precompiles/src/tip20_factory/mod.rs#L43-L154) | Tempo 源码 | 确定性代币地址、报价代币验证、初始化代币、发出 `TokenCreated` 事件。 | 已在 commit `496fbbd` 验证 |
| 18 | [本地代码：TIP-20 token](https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/precompiles/src/tip20/mod.rs#L119-L125) 和 [initialize](https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/precompiles/src/tip20/mod.rs#L856-L883) | Tempo 源码 | 角色常量；默认转账策略、供应上限、paused=false、totalSupply=0、角色初始化。 | 已在 commit `496fbbd` 验证 |
| 19 | [本地代码：TIP-403 registry](https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/precompiles/src/tip403_registry/mod.rs#L238-L357) 和 [复合策略](https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/precompiles/src/tip403_registry/mod.rs#L484-L574) | Tempo 源码 | 创建/修改白名单和黑名单策略；复合发送方/接收方/铸造接收方策略。 | 已在 commit `496fbbd` 验证 |
| 20 | [本地代码：TIP-20 rewards](https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/precompiles/src/tip20/rewards.rs#L23-L74) | Tempo 源码 | 奖励分发使用每代币奖励累加器，面向已选择加入的持有者。 | 已在 commit `496fbbd` 验证 |

## 详细发现

### 核心发现

* 4 月 27 日产品文章中的企业功能对应两个原语族：通过 enhanced access keys 实现循环计费/自动付款/按量计费，以及通过 virtual addresses 实现存款归因/发票对账/多租户钱包结构。\[来源：[Enterprise payments blog](https://tempo.xyz/blog/new-features-for-enterprise-payments)\]
* Tempo 的企业定位强调规模、可靠性、合规性、隐私和成本可预测性，功能包括支付通道、固定美元计价手续费、virtual addresses、可编程账户控制、私有 Tempo Zones、元数据、批处理、手续费代付和 passkey 认证。\[来源：[Enterprise / Advisory blog](https://tempo.xyz/blog/enterprise)\]
* 合规控制原生于 TIP-20/TIP-403，而非仅限于应用层合约：TIP-20 支持暂停/恢复、burn/burnBlocked、备注、RBAC 和转账策略集成；TIP-403 提供跨代币共享的白名单/黑名单策略注册表。\[来源：[Compliance controls blog](https://tempo.xyz/blog/compliance-controls)、[TIP-20 spec](https://docs.tempo.xyz/protocol/tip20/spec.md)、[TIP-403 spec](https://docs.tempo.xyz/protocol/tip403/spec.md)\]
* 稳定币发行通过 TIP-20 Factory 部署、角色管理、铸造/销毁流程、供应上限、转账策略、通过流动性获得手续费资格以及奖励分发与协议深度集成。\[来源：[Stablecoin Issuance guide](https://docs.tempo.xyz/guide/issuance.md)、[TIP-20 spec](https://docs.tempo.xyz/protocol/tip20/spec.md)、[TIP20Factory 源码](https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/precompiles/src/tip20_factory/mod.rs#L43-L154)\]
* 在 TIP-20 规范和创建指南中，当前手续费代币资格似乎仅限于 USD；Onchain FX 和多货币手续费支付被描述为未来/开发中的功能，因此对于任何当前状态的声明，非 USD 稳定币手续费支持均属于 \[需要核实\]。\[来源：[TIP-20 spec](https://docs.tempo.xyz/protocol/tip20/spec.md)、[Create a Stablecoin](https://docs.tempo.xyz/guide/issuance/create-a-stablecoin.md)、[Onchain FX docs](https://docs.tempo.xyz/learn/tempo/fx.md)\]
* Stablecoin Advisory 是商业/服务层：提供用例梳理、架构设计、前置工程师支持和合作伙伴接入；它本身不是协议功能。\[来源：[Enterprise / Advisory blog](https://tempo.xyz/blog/enterprise)\]
* 账户层面策略未验证为已上线：合规博客称即将支持托管账户限制，而 [tips.sh](http://tips.sh) 将地址层面的接收策略 TIP-1028 列为草案状态。\[来源：[Compliance controls blog](https://tempo.xyz/blog/compliance-controls)、[tips.sh 首页](https://tips.sh/)\]

### 企业支付功能清单

| 企业需求 | Tempo 能力 | 层级 | 证据 |
| -- | -- | -- | -- |
| 订阅计费 | 用户一次性授权每周期消费上限；服务方在上限内扣款。 | 账户/协议原语加应用计费流 | [Enterprise payments blog](https://tempo.xyz/blog/new-features-for-enterprise-payments)、[TIP-1011](https://docs.tempo.xyz/protocol/tips/tip-1011.md) |
| 自动付款 | 相同的 access key 原语支持带撤销和服务范围的循环义务。 | 账户/协议原语加应用计费流 | [Enterprise payments blog](https://tempo.xyz/blog/new-features-for-enterprise-payments) |
| 按量/用量计费 | 客户授予每周期最大额度；服务方根据上限内的实际用量扣款。 | 基于 enhanced access keys 的应用计费模式 | [Enterprise payments blog](https://tempo.xyz/blog/new-features-for-enterprise-payments)、[Authorize access keys guide](https://docs.tempo.xyz/guide/use-accounts/authorize-access-keys.md) |
| 每客户存款归因 | 注册一个主钱包并在链下推导 virtual addresses；存款记入主钱包同时保留事件归因。 | TIP-1022 / TIP-20 预编译合约 | [Virtual addresses docs](https://docs.tempo.xyz/protocol/tip20/virtual-addresses.md)、[Enterprise payments blog](https://tempo.xyz/blog/new-features-for-enterprise-payments) |
| 发票级对账 | 为每张发票创建一个 virtual address，使入账款项自动匹配财务记录。 | 基于 virtual addresses 的产品模式 | [Enterprise payments blog](https://tempo.xyz/blog/new-features-for-enterprise-payments) |
| 多租户钱包结构 | 一个主钱包搭配多个面向用户的 virtual addresses，类似虚拟账户。 | 基于 virtual addresses 的产品模式 | [Enterprise payments blog](https://tempo.xyz/blog/new-features-for-enterprise-payments)、[Virtual addresses blog](https://tempo.xyz/blog/virtual-addresses) |
| 批量付款 | Tempo Transactions 在单笔交易中支持原子批量操作。 | Tempo 交易类型 | [Modern transactions docs](https://docs.tempo.xyz/learn/tempo/modern-transactions.md) |
| 手续费代付 | 独立的赞助方可为用户交易支付手续费。 | Tempo 交易/手续费系统 | [Modern transactions docs](https://docs.tempo.xyz/learn/tempo/modern-transactions.md) |
| 支付元数据 | TIP-20 备注在转账/铸造/销毁时附加固定 32 字节的引用信息。 | TIP-20 代币标准 | [TIP-20 spec](https://docs.tempo.xyz/protocol/tip20/spec.md)、[Compliance controls blog](https://tempo.xyz/blog/compliance-controls) |
| 企业顾问服务 | 用例梳理、技术架构、前置工程师（FDE）、基础设施合作伙伴接入。 | 商业/服务层 | [Enterprise / Advisory blog](https://tempo.xyz/blog/enterprise) |

### 合规控制能力矩阵

| 需求 / 场景 | Tempo 机制 | 已验证内容 | 说明 |
| -- | -- | -- | -- |
| 制裁 / 反洗钱拦截 | TIP-403 黑名单策略 | 黑名单地址被禁止转账；合规博客将此描述为就地冻结资金。\[来源：[TIP-403 spec](https://docs.tempo.xyz/protocol/tip403/spec.md)、[Compliance controls blog](https://tempo.xyz/blog/compliance-controls)\] | 适用于代币层面策略，除非未来账户层面控制得到验证。 |
| KYC 门控流通 | TIP-403 白名单策略 | 只有白名单地址才能转移代币；合规博客将此映射为 KYC 门控。\[来源：[TIP-403 spec](https://docs.tempo.xyz/protocol/tip403/spec.md)、[Compliance controls blog](https://tempo.xyz/blog/compliance-controls)\] | 白名单操作设计必须由发行方/管理员维护。 |
| 紧急暂停 | TIP-20 `pause` / `unpause` | 暂停控制可停止转账及相关流程；暂停/恢复需要独立角色。\[来源：[TIP-20 spec](https://docs.tempo.xyz/protocol/tip20/spec.md)、[TIP-20 源码](https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/precompiles/src/tip20/mod.rs#L280-L296)\] | 何时暂停的运营策略属于链下治理/合规事务。 |
| 法律扣押 / 资产追回 | 黑名单加 `burnBlocked` | 合规博客称发行方可先拉黑再销毁；TIP-20 设有 `BURN_BLOCKED_ROLE`。\[来源：[Compliance controls blog](https://tempo.xyz/blog/compliance-controls)、[TIP-20 spec](https://docs.tempo.xyz/protocol/tip20/spec.md)、[TIP-20 源码](https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/precompiles/src/tip20/mod.rs#L502-L522)\] | 需要正确的法律程序和角色分配；法律工作流未在此处验证。 |
| 职责分离 | TIP-20 RBAC | 角色包括发行方、暂停、恢复、burn-blocked 和管理员；角色可授予/撤销。\[来源：[Manage guide](https://docs.tempo.xyz/guide/issuance/manage-stablecoin.md)、[TIP-20 spec](https://docs.tempo.xyz/protocol/tip20/spec.md)、[角色源码](https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/precompiles/src/tip20/mod.rs#L119-L125)\] | 角色治理模型由发行方自定义。 |
| 可审计性 | 事件及链上角色/策略操作 | TIP-403 和 TIP-20 规范定义了策略更新、角色变更、暂停状态、供应上限、带备注转账、铸造/销毁等事件。\[来源：[TIP-403 spec](https://docs.tempo.xyz/protocol/tip403/spec.md)、[TIP-20 spec](https://docs.tempo.xyz/protocol/tip20/spec.md)\] | 外部报告管道是应用/机构的责任。 |
| 旅行规则 / 对账引用 | 32 字节 TIP-20 转账备注 | 合规博客称备注可引用 IVMS101 或 SWIFT 消息；TIP-20 规范定义了固定 32 字节备注字段。\[来源：[Compliance controls blog](https://tempo.xyz/blog/compliance-controls)、[TIP-20 spec](https://docs.tempo.xyz/protocol/tip20/spec.md)\] | Tempo 存储备注引用，而非完整的链下合规载荷。 |
| 托管账户层面限制 | 未来账户层面策略 | 合规博客称账户层面策略即将支持发送/接收/代币控制；[tips.sh](http://tips.sh) 将地址层面接收策略列为草案。\[来源：[Compliance controls blog](https://tempo.xyz/blog/compliance-controls)、[tips.sh 首页](https://tips.sh/)\] | 在视为已上线之前需 \[核实\]。 |

### 稳定币发行完整流程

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

创建流程在发行指南中得到官方支持，并在 TIP20Factory 预编译合约中实现：工厂计算确定性 TIP-20 地址、验证报价代币、初始化代币元数据/货币类型/报价代币，并发出 `TokenCreated` 事件。\[来源：[Create a Stablecoin](https://docs.tempo.xyz/guide/issuance/create-a-stablecoin.md)、[TIP-20 spec](https://docs.tempo.xyz/protocol/tip20/spec.md)、[TIP20Factory 源码](https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/precompiles/src/tip20_factory/mod.rs#L43-L154)\]

新 TIP-20 代币默认设置为 `transferPolicyId = 1`（始终允许）、`supplyCap = type(uint128).max`、`paused = false` 和 `totalSupply = 0`，所提供的管理员获得默认管理员角色。\[来源：[TIP-20 spec](https://docs.tempo.xyz/protocol/tip20/spec.md)、[TIP-20 初始化源码](https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/precompiles/src/tip20/mod.rs#L856-L883)\]

铸造需要 `ISSUER_ROLE`，并可附带可选备注用于追踪。\[来源：[Mint Stablecoins](https://docs.tempo.xyz/guide/issuance/mint-stablecoins.md)、[TIP-20 spec](https://docs.tempo.xyz/protocol/tip20/spec.md)、[TIP-20 源码](https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/precompiles/src/tip20/mod.rs#L390-L452)\]

手续费资格要求在已发行代币与验证者接受代币之间提供 Fee AMM 流动性，文档提示验证者代币组合随环境变化。\[来源：[Use Your Stablecoin for Fees](https://docs.tempo.xyz/guide/issuance/use-for-fees.md)\]

奖励对持有者为选择加入制：用户设置奖励接收方，奖励分发通过源码中的每代币奖励累加器按比例分配给已选择加入的持有者。\[来源：[Distribute Rewards](https://docs.tempo.xyz/guide/issuance/distribute-rewards.md)、[奖励源码](https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/precompiles/src/tip20/rewards.rs#L23-L74)\]

### Onchain FX 与多货币手续费

Onchain FX 目前未验证为已上线。FX 文档指出，Tempo 正在探索与受监管的非 USD 稳定币发行方合作实现直接链上 FX 流动性的设计，Onchain FX 目前处于开发中，将在未来版本发布。\[来源：[Onchain FX docs](https://docs.tempo.xyz/learn/tempo/fx.md)\]

当前 TIP-20 规范和创建指南指出，只有 `currency == "USD"` 的代币才有资格支付交易手续费，因此任何关于非 USD 稳定币当前可支付网络手续费的声明均应标注为 \[需要核实\]。\[来源：[TIP-20 spec](https://docs.tempo.xyz/protocol/tip20/spec.md)、[Create a Stablecoin](https://docs.tempo.xyz/guide/issuance/create-a-stablecoin.md)\]

## Tempo 设计本质

Tempo 的企业设计以发行方为中心：它在代币/预编译合约层标准化稳定币发行、控制和支付操作，而非依赖每个发行方自行开发定制化的 ERC-20 扩展。TIP-20 标准化了备注、转账策略、奖励、角色和手续费系统钩子；TIP-403 标准化了白名单/黑名单执行；发行指南将这些功能整合为一套可操作的工作流。\[来源：[TIP-20 spec](https://docs.tempo.xyz/protocol/tip20/spec.md)、[TIP-403 spec](https://docs.tempo.xyz/protocol/tip403/spec.md)、[Stablecoin Issuance guide](https://docs.tempo.xyz/guide/issuance.md)\]

市场推广层与协议相辅相成，而非相互替代。Stablecoin Advisory 帮助企业梳理用例、设计架构、配置工程和选择合作伙伴，而协议提供稳定币原生原语，由顾问服务将其组装为生产级支付流程。\[来源：[Enterprise / Advisory blog](https://tempo.xyz/blog/enterprise)、[Stablecoin issuance blog](https://tempo.xyz/blog/stablecoin-issuance)\]

主要制约在于当前与未来的框架区分。TIP-20/TIP-403 等合规原语已有文档记录并已实现，而账户层面策略和 Onchain FX 根据本文档审阅的来源被明确标注为未来/草案/开发中。\[来源：[Compliance controls blog](https://tempo.xyz/blog/compliance-controls)、[tips.sh 首页](https://tips.sh/)、[Onchain FX docs](https://docs.tempo.xyz/learn/tempo/fx.md)\]

## EVM / Mantle 启示

* Mantle 的稳定币发行方平台可通过 ERC-20 扩展和合约来模仿部分功能，但 Tempo 的差异化在于通过预编译合约和原生代币语义实现标准化；Mantle 现有的发行方/合规模块未在此处重新验证，必须标注为 \[需要核实\]。\[来源：[TIP-20 spec](https://docs.tempo.xyz/protocol/tip20/spec.md)、[TIP-403 spec](https://docs.tempo.xyz/protocol/tip403/spec.md)\]
* 为吸引企业级发行方，Mantle 应对比自身能否提供一套完整的发行方案：确定性部署/工厂、RBAC、策略注册表、暂停/burn-blocked、备注、手续费代币资格、奖励、流动性、合作伙伴/顾问支持。这是从 Tempo 的文档化方案推断出的建议，而非已验证的 Mantle 事实。\[来源：[Stablecoin Issuance guide](https://docs.tempo.xyz/guide/issuance.md)、[Enterprise / Advisory blog](https://tempo.xyz/blog/enterprise)\]
* 合规优先的设计对机构用户可能至关重要，因为 Tempo 的合规博客将合规定义为稳定币机构采用的前提条件；Mantle 的目标客户是否需要相同的原生控制属于 \[需要核实\]。\[来源：[Compliance controls blog](https://tempo.xyz/blog/compliance-controls)\]
* 如果 Mantle 希望在不修改协议的情况下构建类似平台，可从合约/工具层入手：经审计的 ERC-20 模板、策略注册表、发行方仪表板、角色治理和合规合作方集成。与 Tempo 的手续费系统、代币预编译或原生策略执行完全对等，则可能需要更深层的协议集成。\[来源：[TIP-20 spec](https://docs.tempo.xyz/protocol/tip20/spec.md)、[TIP-403 spec](https://docs.tempo.xyz/protocol/tip403/spec.md)\]
* Mantle 不应以类比 Tempo 路线图的方式声称非 USD 手续费支持，除非经过独立验证，因为 Tempo 自身将 Onchain FX 记录为未来版本功能，当前 TIP-20 手续费资格仅限于 USD。\[来源：[Onchain FX docs](https://docs.tempo.xyz/learn/tempo/fx.md)、[TIP-20 spec](https://docs.tempo.xyz/protocol/tip20/spec.md)\]

## 待解问题 / 需要核实

| 声明 / 问题 | 状态 | 重要性 | 来源 |
| -- | -- | -- | -- |
| 鉴于 TIP-1011/TIP-1022 被列为 Testnet，4 月 27 日的企业功能是否已在主网上线？ | \[需要核实\] | WHI-315 不应夸大生产就绪性。 | [Enterprise payments blog](https://tempo.xyz/blog/new-features-for-enterprise-payments)、[tips.sh/1011](https://tips.sh/1011)、[tips.sh/1022](https://tips.sh/1022) |
| 账户层面策略是否已上线？ | \[需要核实\] | 合规博客称即将推出；[tips.sh](http://tips.sh) 将相关地址层面接收策略 TIP 列为草案状态。 | [Compliance controls blog](https://tempo.xyz/blog/compliance-controls)、[tips.sh 首页](https://tips.sh/) |
| Onchain FX 是否已上线？ | \[需要核实\] | 文档称目前处于开发中/未来版本发布。 | [Onchain FX docs](https://docs.tempo.xyz/learn/tempo/fx.md) |
| 非 USD 稳定币目前是否有资格支付网络手续费？ | \[需要核实\] | TIP-20 规范称目前只有 USD 代币有资格；FX 文档描述了未来的多货币手续费支持。 | [TIP-20 spec](https://docs.tempo.xyz/protocol/tip20/spec.md)、[Onchain FX docs](https://docs.tempo.xyz/learn/tempo/fx.md) |
| Mantle 现有的合规/发行方/paymaster 能力 | \[需要核实\] | 用户要求重新验证 Mantle 的事实；本 issue 有意未研究 Mantle 文档/源码。 | 本 issue 中 Mantle 部分无适用来源 |
| 黑名单/销毁/暂停在特定司法管辖区的法律充分性 | \[需要核实\] | Tempo 提供技术控制，但特定司法管辖区的法律合规需要法律审查。 | [Compliance controls blog](https://tempo.xyz/blog/compliance-controls) |

可信度评估：

| 主要声明 | 评级 | 依据 |
| -- | -- | -- |
| TIP-20/TIP-403 提供原生发行方/合规原语。 | 已验证 | 文档、规范和本地源码。 |
| 稳定币发行使用 TIP-20 Factory 和角色/策略管理。 | 已验证 | 发行文档、TIP-20 规范、TIP20Factory 源码。 |
| Stablecoin Advisory 是服务/商业层。 | 已验证 | 企业顾问服务博客。 |
| 账户层面策略为未来/未验证状态。 | 已验证为未来/未验证 | 合规博客和 [tips.sh](http://tips.sh) 草案状态。 |
| Onchain FX 为未来/开发中状态。 | 已验证 | FX 文档。 |
| Mantle 对等性或差距。 | 不确定 | 本文档未研究；必须单独重新验证。 |

## WHI-315 / WHI-316 的输入

| 输入 | 对下游工作的重要性 | 来源 |
| -- | -- | -- |
| 对比原生稳定币发行堆栈，而非仅对比交易速度：TIP-20 Factory、RBAC、TIP-403、备注、奖励、手续费流动性和顾问支持。 | 这很可能是企业发行方吸引力的正确对比维度。 | [Stablecoin Issuance guide](https://docs.tempo.xyz/guide/issuance.md)、[TIP-20 spec](https://docs.tempo.xyz/protocol/tip20/spec.md)、[TIP-403 spec](https://docs.tempo.xyz/protocol/tip403/spec.md) |
| 将 Onchain FX 标注为路线图/未来功能，除非协调员核实当前发布状态。 | 防止最终报告夸大非 USD 功能。 | [Onchain FX docs](https://docs.tempo.xyz/learn/tempo/fx.md) |
| 将协议与 GTM 分离：Stablecoin Advisory 是有价值的企业包装，而非协议原语。 | WHI-316 应区分技术架构与商业动作。 | [Enterprise / Advisory blog](https://tempo.xyz/blog/enterprise) |
| 在 Tempo vs Mantle 对比中加入合规矩阵：白名单/黑名单、暂停、burn-blocked、RBAC、备注、账户层面策略状态、审计事件。 | 这与机构稳定币发行方直接相关。 | [Compliance controls blog](https://tempo.xyz/blog/compliance-controls)、[TIP-20 spec](https://docs.tempo.xyz/protocol/tip20/spec.md)、[TIP-403 spec](https://docs.tempo.xyz/protocol/tip403/spec.md) |
| 为账户层面策略和 TIP-1028 添加当前状态说明。 | 避免将草案/未来控制转化为当前声明。 | [tips.sh 首页](https://tips.sh/)、[Compliance controls blog](https://tempo.xyz/blog/compliance-controls) |
| Mantle 侧的行应保持空白或 \[需要核实\]，直到独立的 Mantle 来源核实完成。 | 用户明确要求重新验证 Mantle 侧的事实。 | 本 issue 未进行 Mantle 来源验证。 |
