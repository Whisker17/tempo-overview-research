## 第一节：勘误摘要

* 输入来源：WHI-300 `[Review] Chapter-by-Chapter Accuracy Verification`，以及于 2026-05-04 查阅的当前 Tempo 官方文档索引和协议页面。
* 勘误条目总数：13
* 分布：🔴 严重 3 / 🟡 中度 8 / 🟢 轻微 2
* 类型分布：事实错误 3 / 过时信息 7 / 描述不完整 3
* 总体判断：一月份报告作为叙事基准仍有参考价值，但在未经修正的情况下不应作为技术事实来源重复使用。最危险的过时领域是 Default Delegation、`systemTransferFrom` 的面向用户解释，以及 Dual Mempools，因为当前公开文档要么与这些声明相矛盾，要么已不再对其进行记录。

## 第二节：勘误表

| \# | 旧报告声明 | 修正内容 | 严重程度 | 验证来源 |
| -- | -- | -- | -- | -- |
| 1 | 旧版 PDF 未明确描述 Tempo 共识机制。 | 补充当前共识内容：Tempo 通过 Commonware 使用 Simplex BFT，具有确定性亚秒级终局性、VRF 提案者选取，以及启动时的许可验证者集合。 | 🟡 中度 | [Consensus and Finality](<https://docs.tempo.xyz/protocol/blockspace/consensus.md>)&#10;[EVM Differences](<https://docs.tempo.xyz/quickstart/evm-compatibility.md>) |
| 2 | Default Delegation 通过 `DEFAULT_7702_IMPL` 和 `DefaultAccountRegistrar` 自动将 EOA 升级为 SCA。 | 在公开文档基准中视为无效。当前文档不再列出 Default Delegation 或 `spec-default-delegation`；EIP-7702 行为现在通过 Tempo Transactions 和授权列表来解释，而非自动默认委托。 | 🔴 严重 | [EIP-7702 Comparison](<https://docs.tempo.xyz/protocol/transactions/eip-7702.md>)&#10;[Docs registry](<https://docs.tempo.xyz/llms.txt>) |
| 3 | 费用代币偏好顺序为：交易 `fee_token`、账户偏好、TIP-20 目标、DEX 兑换 `tokenIn`，最后是 pathUSD 回退。 | 方向基本正确，但不完整：当前文档新增了 USD TIP-20 资格要求、检查失败时的交易无效化、TempoTransactions 顶层 TIP-20 同一代币限制，以及更严格的 DEX 默认规则。 | 🟡 中度 | [Fee Specification](<https://docs.tempo.xyz/protocol/fees/spec-fee.md>) |
| 4 | Root Keys 授权 Access Keys，带有过期时间和 TIP-20 消费限额；Access Keys 不能修改 keychain 状态。 | 核心层级关系正确，但当前文档新增了周期性消费限额、调用范围、收款方范围、Access Key 签名交易不得创建合约、更新后的编码，以及永不过期密钥的语义。 | 🟡 中度 | [Account Keychain](<https://docs.tempo.xyz/protocol/transactions/AccountKeychain.md>)&#10;[TIP-1011](<https://docs.tempo.xyz/protocol/tips/tip-1011.md>) |
| 5 | `nonce_key` 加 `nonce` 创建独立 nonce 通道；密钥 `0` 为协议 nonce；旧报告包含过时的 nonce-key 燃料公式。 | 2D nonce 仍然有效，但旧燃料模型已过时。当前文档还引入了 Expiring Nonces 作为独立模式，使用 `nonceKey = uint256.max`、基于交易哈希的重放保护、`nonce = 0`，以及有界 `validBefore` 窗口。 | 🟡 中度 | [Tempo Transaction](<https://docs.tempo.xyz/protocol/transactions/spec-tempo-transaction.md>)&#10;[TIP-1009](<https://docs.tempo.xyz/protocol/tips/tip-1009.md>) |
| 6 | 验证者使用保留序列密钥命名空间提交已签名的 sub-block，提案者因包含而获得燃料激励。 | 保留验证者序列密钥仍出现在交易规范中，但当前公开文档不再公开旧版 Sub-block 规范或详细的提案者返佣机制。在源码确认旧有细节之前，仅保留 shared-gas/validator-subblock 的框架描述。 | 🟡 中度 | [Tempo Transaction](<https://docs.tempo.xyz/protocol/transactions/spec-tempo-transaction.md>)&#10;[Blockspace Overview](<https://docs.tempo.xyz/protocol/blockspace/overview.md>)&#10;[TIP-1010](<https://docs.tempo.xyz/protocol/tips/tip-1010.md>) |
| 7 | Payment Lane 燃料模型仅通过 `gas_limit` 和 `general_gas_limit` 描述，加上 90% 提案者通道和 sub-block 协同效应。 | 当前区块文档新增了 `shared_gas_limit` 和 `timestamp_millis_part`；Payment Lane 文档表明支付与非支付交易可以混合排列，不要求旧有的严格排序方式。 | 🟡 中度 | [Blockspace Overview](<https://docs.tempo.xyz/protocol/blockspace/overview.md>)&#10;[Payment Lane Specification](<https://docs.tempo.xyz/protocol/blockspace/payment-lane-specification.md>) |
| 8 | TIP-20 是类似 ERC-20 的预编译套件，具有备注、RBAC、供应上限、暂停/恢复、TIP-403 策略、奖励以及系统函数。 | 方向正确但不完整。当前文档新增了确定性 TIP-20 Factory 部署、货币和报价代币规则、EIP-2612 permit、虚拟地址收款方、无效收款方保护，以及仅限 USD 的费用资格。 | 🟡 中度 | [TIP-20 Overview](<https://docs.tempo.xyz/protocol/tip20/overview.md>)&#10;[TIP-20 Spec](<https://docs.tempo.xyz/protocol/tip20/spec.md>)&#10;[TIP-1004](<https://docs.tempo.xyz/protocol/tips/tip-1004.md>)&#10;[TIP-1022](<https://docs.tempo.xyz/protocol/tips/tip-1022.md>) |
| 9 | `systemTransferFrom` 意味着用户交易走 Payment Lane 并绕过标准授权检查。 | 无效。Payment Lane 分类基于收款方/调用目标的 TIP-20 前缀，而非 `systemTransferFrom`。TIP-20 系统函数仅供协议预编译使用，代币流转仍需通过策略检查。 | 🔴 严重 | [TIP-20 Spec](<https://docs.tempo.xyz/protocol/tip20/spec.md>)&#10;[Payment Lane Specification](<https://docs.tempo.xyz/protocol/blockspace/payment-lane-specification.md>) |
| 10 | TIP-20 奖励使用选择性加入的每代币奖励累计器、委托奖励收款方以及 TIP-403 检查。 | 机制准确，但 ABI/示例需要整理：标准奖励文档使用 `distributeReward(uint256)`、`setRewardRecipient` 和 `claimRewards`；虚拟地址被拒绝作为奖励收款方。旧版 `startReward` 引用需要 ABI 确认。 | 🟢 轻微 | [TIP-20 Rewards Spec](<https://docs.tempo.xyz/protocol/tip20-rewards/spec.md>)&#10;[Fee Specification](<https://docs.tempo.xyz/protocol/fees/spec-fee.md>) |
| 11 | TIP-403 是位于 `0x403c...` 的共享注册表，提供可复用的白名单/黑名单策略，由 TIP-20 代币检查调用。 | 基本声明正确，但需补充内置策略 `0` 和 `1`，以及 TIP-1015 复合策略，后者可对发送方、收款方和铸币收款方授权应用不同规则。 | 🟡 中度 | [TIP-403 Spec](<https://docs.tempo.xyz/protocol/tip403/spec.md>)&#10;[TIP-1015](<https://docs.tempo.xyz/protocol/tips/tip-1015.md>) |
| 12 | 交易根据 `nonce_key` 路由至 `aa_2d_pool` 或 `protocol_pool`，按池类型实现并行处理。 | 在公开文档范围内视为无效。当前文档未记录 Dual Mempools；当前交易规范改为讨论通用交易池预执行检查和有界 DoS 成本。 | 🔴 严重 | [Tempo Transaction](<https://docs.tempo.xyz/protocol/transactions/spec-tempo-transaction.md>)&#10;[Docs registry](<https://docs.tempo.xyz/llms.txt>) |
| 13 | Tempo 暗示未来执行层可以按应用类型分段，Mantle 可以复制这一结构。 | 仅作为分析内容保留，而非 Tempo 协议事实。更新后的报告应将 Mantle 推演与已验证的 Tempo 架构明确区分。 | 🟢 轻微 | [Tempo Overview](<https://docs.tempo.xyz/learn/tempo.md>)&#10;[Payment Lane Specification](<https://docs.tempo.xyz/protocol/blockspace/payment-lane-specification.md>) |

## 第三节：知识缺口清单

| \# | 缺失特性/主题 | 优先级 | 分配研究 Issue | 简要说明 |
| -- | -- | -- | -- | -- |
| 1 | Tempo Zones 私有执行环境 | 高 | [WHI-308](<https://linear.app/whisker-personal/issue/WHI-308/new-feature-research-tempo-zones-private-execution-environment>) | 附属于 Tempo Mainnet 的私有执行环境。文档描述了私有余额/转账/历史记录、独立 zone 排序器、Zone Portal 锁定、有效性证明、跨 zone 流程，以及仅限测试网的早期状态。来源：[Tempo Zones](<https://docs.tempo.xyz/protocol/zones.md>)。 |
| 2 | Machine Payments Protocol (MPP) 与 agentic payments | 高 | [WHI-309](<https://linear.app/whisker-personal/issue/WHI-309/new-feature-research-machine-payments-protocol-mpp-and-ai-agent>) | 由 Stripe 和 Tempo 联合制定的开放式 HTTP 402 支付标准，提供 CLI、客户端/服务端指南、一次性支付、按需付费会话、流式支付以及 agent 使用场景。来源：[Agentic Payments](<https://docs.tempo.xyz/guide/machine-payments.md>)。 |
| 3 | Virtual Addresses / TIP-1022 | 高 | [WHI-310](<https://linear.app/whisker-personal/issue/WHI-310/new-feature-research-virtual-addresses-subscription-pattern-and>) | 预编译原生虚拟存款地址，自动将 TIP-20 存款转发至已注册的主钱包，消除归集交易并改善交易所/支付处理商的对账流程。来源：[TIP-1022](<https://docs.tempo.xyz/protocol/tips/tip-1022.md>)。 |
| 4 | 订阅与周期性支付模式 | 高 | [WHI-310](<https://linear.app/whisker-personal/issue/WHI-310/new-feature-research-virtual-addresses-subscription-pattern-and>) | 当前文档将订阅功能定位为由定时交易和周期性消费预算共同实现。除非后续来源将其定义为独立协议原语，否则应视为基于 Tempo 原语组装而成的产品模式。来源：[Modern Transactions](<https://docs.tempo.xyz/learn/tempo/modern-transactions.md>)，[TIP-1011](<https://docs.tempo.xyz/protocol/tips/tip-1011.md>)。 |
| 5 | Enhanced Access Keys / TIP-1011 | 高 | [WHI-310](<https://linear.app/whisker-personal/issue/WHI-310/new-feature-research-virtual-addresses-subscription-pattern-and>) | Access Keys 现在支持周期性代币限额、目标/函数调用范围以及收款方绑定的代币调用，使其与连接应用、订阅以及受控 agent/会话消费高度相关。来源：[TIP-1011](<https://docs.tempo.xyz/protocol/tips/tip-1011.md>)。 |
| 6 | Expiring Nonces / TIP-1009 | 高 | [WHI-302](<https://linear.app/whisker-personal/issue/WHI-302/protocol-research-tempo-transaction-type-and-native-account>) | 使用交易哈希而非顺序 nonce 变更的有时限重放保护；专为高并发交易提交设计，具有有界临时状态。来源：[TIP-1009](<https://docs.tempo.xyz/protocol/tips/tip-1009.md>)。 |
| 7 | 企业级稳定币发行/编排与 Stablecoin Advisory | 中 | [WHI-311](<https://linear.app/whisker-personal/issue/WHI-311/new-feature-research-enterprise-features-compliance-controls-and>) | 官方文档现已涵盖稳定币发行指南及 Brale、Bridge 等编排合作伙伴。"Stablecoin Advisory"的具体定位在最终报告使用前需要非文档来源的验证。来源：[Stablecoin Issuance](<https://docs.tempo.xyz/guide/issuance.md>)，[Issuance & Orchestration](<https://docs.tempo.xyz/ecosystem/orchestration.md>)。 |
| 8 | 企业级合规控制 | 高 | [WHI-311](<https://linear.app/whisker-personal/issue/WHI-311/new-feature-research-enterprise-features-compliance-controls-and>) | TIP-20、TIP-403、TIP-1015 以及 Zone 策略镜像共同构成了比旧报告更为丰富的企业/合规层。来源：[TIP-20](<https://docs.tempo.xyz/protocol/tip20/spec.md>)，[TIP-403](<https://docs.tempo.xyz/protocol/tip403/spec.md>)，[TIP-1015](<https://docs.tempo.xyz/protocol/tips/tip-1015.md>)。 |
| 9 | 企业合作伙伴关系与验证者/生态系统网络 | 中 | [WHI-312](<https://linear.app/whisker-personal/issue/WHI-312/ecosystem-map-tempos-enterprise-partnerships-and-validator-network>) | 当前文档强调了涵盖发行、钱包/托管、合规、欺诈监控、互操作性、分析、编排和出入金通道的生态伙伴。关于 Stripe、DoorDash、Visa 或验证者参与的声明应在 WHI-312 中通过当前官方/合作伙伴公告进行验证。来源：[Partners](<https://docs.tempo.xyz/learn/partners.md>)。 |
| 10 | 链上内嵌稳定币 DEX | 高 | [WHI-306](<https://linear.app/whisker-personal/issue/WHI-306/protocol-research-enshrined-stablecoin-dex-orderbook-flip-orders-and>) | 旧报告涵盖了 Fee AMM，但未完整覆盖独立的协议内嵌稳定币 DEX：订单簿、价格时间优先、报价代币、flip orders 以及多跳路由。来源：[Stablecoin DEX](<https://docs.tempo.xyz/protocol/exchange/spec.md>)。 |
| 11 | 跨链桥、出入金通道、代币注册表与流动性引导 | 中 | [WHI-319](<https://linear.app/whisker-personal/issue/WHI-319/infrastructure-research-bridges-ramps-token-registry-and-liquidity>) | 旧报告遗漏的运营采用层：LayerZero/Relay 跨链桥、代币注册表、桥/出入金合作伙伴、DEX 和 Fee AMM 流动性配置。来源：[Bridge via LayerZero](<https://docs.tempo.xyz/guide/bridge-layerzero.md>)，[Bridge via Relay](<https://docs.tempo.xyz/guide/bridge-relay.md>)，[Token List Registry](<https://docs.tempo.xyz/quickstart/tokenlist.md>)。 |
| 12 | Accounts SDK、Tempo Wallet 与 passkey 账户体验 | 中 | [WHI-314](<https://linear.app/whisker-personal/issue/WHI-314/devex-evaluate-tempos-sdk-ecosystem-cli-tools-and-documentation>) | 当前文档包含了 Accounts SDK、通用 Tempo Wallet、域名绑定 passkey 账户、钱包 RPC 以及嵌入式钱包流程，这些内容在旧版以协议为核心的报告中均未体现。来源：[Accounts SDK](<https://docs.tempo.xyz/accounts.md>)。 |
| 13 | TIP 流程、网络升级与工程迭代速度 | 低 | [WHI-313](<https://linear.app/whisker-personal/issue/WHI-313/governance-analyze-tip-process-network-upgrades-and-engineering>) | 旧报告未涵盖 TIP 生命周期或硬分叉升级节奏。与协议特性相比，可直接迁移性较低，但对评估 Tempo 的工程治理有参考价值。来源：[TIP-0000](<https://docs.tempo.xyz/protocol/tips/tip-0000.md>)，[T3 Network Upgrade](<https://docs.tempo.xyz/protocol/upgrades/t3.md>)。 |

## 第四节：Mantle 相关性说明

| 主题 | 实现层 | Mantle 相关性 | Mantle 侧验证状态 | 下游用途 |
| -- | -- | -- | -- | -- |
| 无原生燃料代币、多稳定币费用支付、Fee AMM | 协议 / 中间件 | 对以稳定币为原生的用户体验以及 WHI-316 Tier 1 费用支付建议具有高度战略参考价值。 | \[待验证\] 在提出建议前，需验证 Mantle 的费用代币路径、OP Stack 限制以及稳定币燃料能否与 MNT 共存。 | WHI-315 费用模型；WHI-316 Tier 1 |
| Payment Lane 与共享区块空间模型 | 协议 / 排序器 | 对比支付专属吞吐量保证与通用区块空间的重要参照。 | \[待验证\] 需从 Mantle 来源验证 Mantle 排序器、OP Stack 区块构建以及优先通道的可行性。 | WHI-315 链/支付基础设施；WHI-316 Tier 1 |
| Tempo Transaction、Access Keys、定时交易、Expiring Nonces | 协议 / 钱包中间件 | 对账户抽象、passkey 用户体验、订阅以及高并发支付工作负载具有高价值。 | \[待验证\] 需验证 Mantle 当前的 EIP-4337/paymaster/账户抽象堆栈及 nonce 模型。 | WHI-315 AA/支付基础设施；WHI-316 Tier 2 |
| TIP-20 备注、permit、虚拟地址、奖励、合规钩子 | 协议 / 合约 | 可能作为合约标准、预编译、SDK 规范或代币注册要求被采纳。 | \[待验证\] 需验证 Mantle ERC-20 生态、稳定币发行方要求以及对预编译的接受度。 | WHI-315 代币标准；WHI-316 Tier 1/2 |
| `systemTransferFrom` 更正 | 仅限报告 / 协议防护 | 关键负面发现：不得将 Tempo 描述为允许用户支付绕过授权。 | \[待验证\] 无 Mantle 侧声明；仅用于防止错误的对比论点。 | WHI-315 来源规范；WHI-317 变更日志 |
| Default Delegation 和 Dual Mempools 的移除/缺失 | 仅限报告 / 来源规范 | 关键负面发现：在源码确认之前，不得将这些旧报告机制引入 v2。 | \[待验证\] 无 Mantle 侧声明；若这些机制在后续仍重要，也需验证 Tempo 实现。 | WHI-315/317 注意事项 |
| Tempo Zones | 协议 / 隐私环境 | 在企业隐私、私有余额和机密支付流程方面具有高价值的对比维度。 | \[待验证\] 需验证 Mantle 原生/生态隐私特性及实际企业隐私需求。 | WHI-315 隐私；WHI-316 Tier 2 |
| MPP / agentic payments | 中间件 / 生态 | 强大的生态和应用层机会；若 Mantle 能支持稳定币结算和工具链，可能比协议变更更易落地。 | \[待验证\] 需验证 Mantle 生态系统成熟度、钱包用户体验以及服务提供商需求。 | WHI-315 支付基础设施；WHI-316 Tier 2 |
| 链上内嵌稳定币 DEX | 协议 / 合约 / 生态流动性 | 稳定币兑换用户体验和流动性路由的重要参照；即使不内嵌，也可为 Mantle 稳定币流动性策略提供参考。 | \[待验证\] 需验证 Mantle DEX/流动性格局，以及内嵌是否与 Mantle 治理/架构兼容。 | WHI-315 DEX/流动性；WHI-316 Tier 2 |
| 跨链桥、出入金通道、代币注册表、发行/编排合作伙伴 | 生态 / 中间件 | 稳定币支付的实际采用层；可能无需深层协议变更即可落地。 | \[待验证\] 需验证 Mantle 当前的跨链桥、出入金通道、代币注册表、稳定币引导以及合作伙伴覆盖情况。 | WHI-315 资产引导；WHI-316 Tier 1 |
| 企业合作伙伴关系 / 验证者网络 / Stablecoin Advisory | 生态 / 仅限报告 | 对市场策略分析有参考价值，但在独立来源验证之前，不宜作为技术声明。 | \[待验证\] Stripe、DoorDash、Visa、验证者参与以及 Stablecoin Advisory 标签需要当前官方或合作伙伴来源确认。 | WHI-312，WHI-316 Tier 3，WHI-317 生态章节 |
| TIP 流程与网络升级 | 治理 / 仅限报告 | 对工程成熟度比较及最终报告附录有参考价值。 | \[待验证\] 需验证 Mantle 治理、升级节奏及当前路线图。 | WHI-313，WHI-315 治理/DX |

## 第五节：置信度评估

* ✅ **已验证** — 以上 13 条勘误均以 WHI-300 和当前 Tempo 官方文档为依据。与官方文档相比存在的协议空白包括：Tempo Zones、MPP、Virtual Addresses/TIP-1022、Enhanced Access Keys/TIP-1011、Expiring Nonces/TIP-1009、Stablecoin DEX、Accounts SDK、跨链桥、代币注册表、TIP 流程以及网络升级。
* ⚠️ **推断** — 订阅支持最好视为由定时交易、Access Keys 和周期性预算共同构建的产品模式，而非独立协议原语。Stablecoin Advisory 因 WHI-301 有所要求而纳入，但当前文档主要验证稳定币发行/编排，而非专门的 advisory 产品页面。企业合作伙伴优先级基于 Mantle 参考价值推断，而非来自协议需求。
* ❓ **不确定** — 公开文档的缺失不能证明 Default Delegation、旧版 Sub-block 规范或 Dual Mempools 在实现层面已被移除。DoorDash/Visa/验证者网络声明以及 Stablecoin Advisory 标签在发布前需要直接的官方或合作伙伴来源确认。TIP-20 奖励 ABI 命名也需要代码或 ABI 确认，因为文档引用存在不一致。

## 第六节：待解问题

* 当前 Tempo 源码中是否仍包含 Default Delegation（`DEFAULT_7702_IMPL`、`DefaultAccountRegistrar`），即使公开文档不再公开？
* 旧版签名 sub-block/提案者返佣机制在当前 `shared_gas_limit` / validator-subblock 模型下是否存续，还是已被重新设计？
* `aa_2d_pool` 和 `protocol_pool` 实现细节是否仍然存在、已被重命名，还是已被移除？
* 下游报告应如何调和旧版交易规范中"无 Nonce 过期"的说明与 TIP-1009 Expiring Nonces 及当前使用 expiring nonce 术语的指南之间的矛盾？
* 哪个 TIP-20 奖励 ABI 是标准的：`distributeReward`/`claimRewards` 还是旧版 `startReward` 引用？
* Stablecoin Advisory、DoorDash、Visa 以及验证者网络参与声明的权威来源是什么？
* 在最终 Tempo v2 报告发布前，立即重新核查网络运营状态、验证者集合、主网/测试网状态以及合作伙伴名单。

## 第七节：来源注册表

| \# | URL | 说明 | 提取的关键数据 |
| -- | -- | -- | -- |
| 1 | [WHI-300 review document](<https://linear.app/whisker-personal/document/review-chapter-by-chapter-accuracy-verification-cbae8f0f55f1>) | 上游逐章审查。 | 已审查 20 个声明组；10 个 ⚠️ 和 3 个 ❌ 条目汇总至本文档。 |
| 2 | [https://docs.tempo.xyz/llms.txt](<https://docs.tempo.xyz/llms.txt>) | 官方文档页面注册表。 | 确认当前标准公开页面及旧版 Default Delegation/Sub-block/Dual Mempool 文档的缺失。 |
| 3 | [https://docs.tempo.xyz/learn/tempo.md](<https://docs.tempo.xyz/learn/tempo.md>) | Tempo 定位。 | 针对支付优化的通用区块链；以稳定币为原生的用户体验及确定性结算框架。 |
| 4 | [https://docs.tempo.xyz/quickstart/evm-compatibility.md](<https://docs.tempo.xyz/quickstart/evm-compatibility.md>) | EVM 差异。 | 无原生燃料代币、费用代币行为、钱包可见差异以及快速终局性摘要。 |
| 5 | [https://docs.tempo.xyz/protocol/blockspace/consensus.md](<https://docs.tempo.xyz/protocol/blockspace/consensus.md>) | 共识与终局性。 | 通过 Commonware 实现的 Simplex BFT、确定性亚秒级终局性、VRF 提案者选取、启动时许可验证者集合。 |
| 6 | [https://docs.tempo.xyz/protocol/transactions/spec-tempo-transaction.md](<https://docs.tempo.xyz/protocol/transactions/spec-tempo-transaction.md>) | Tempo Transaction 规范。 | 类型 `0x76`、费用支付方、费用代币、批量处理、WebAuthn/P256、nonce key、验证者序列命名空间、交易池检查。 |
| 7 | [https://docs.tempo.xyz/protocol/transactions/eip-7702.md](<https://docs.tempo.xyz/protocol/transactions/eip-7702.md>) | EIP-7702 对比。 | 当前公开文档通过 Tempo Transactions 和授权列表来框架化 EIP-7702，而非自动默认委托。 |
| 8 | [https://docs.tempo.xyz/protocol/transactions/AccountKeychain.md](<https://docs.tempo.xyz/protocol/transactions/AccountKeychain.md>) | Account Keychain 规范。 | Root/access key 层级、限制、存储模型及接口。 |
| 9 | [https://docs.tempo.xyz/protocol/tips/tip-1011.md](<https://docs.tempo.xyz/protocol/tips/tip-1011.md>) | Enhanced Access Key Permissions。 | 周期性消费限额、调用范围、收款方绑定代币调用范围、订阅/会话密钥相关性。 |
| 10 | [https://docs.tempo.xyz/protocol/tips/tip-1009.md](<https://docs.tempo.xyz/protocol/tips/tip-1009.md>) | Expiring Nonces。 | `nonceKey = uint256.max`、`nonce = 0`、基于交易哈希的重放保护、有界 `validBefore`、临时存储。 |
| 11 | [https://docs.tempo.xyz/protocol/fees/spec-fee.md](<https://docs.tempo.xyz/protocol/fees/spec-fee.md>) | 费用系统。 | 多代币费用、USD TIP-20 资格、费用代币偏好规则、代付、费用生命周期、验证者收益。 |
| 12 | [https://docs.tempo.xyz/protocol/fees/spec-fee-amm.md](<https://docs.tempo.xyz/protocol/fees/spec-fee-amm.md>) | Fee AMM。 | 协议费率兑换、公开再平衡兑换、固定费率、FeeManager 收取/退款路径。 |
| 13 | [https://docs.tempo.xyz/protocol/blockspace/overview.md](<https://docs.tempo.xyz/protocol/blockspace/overview.md>) | 区块空间概览。 | 当前区块头/体字段，包括 `general_gas_limit`、`shared_gas_limit` 以及交易排序模型。 |
| 14 | [https://docs.tempo.xyz/protocol/blockspace/payment-lane-specification.md](<https://docs.tempo.xyz/protocol/blockspace/payment-lane-specification.md>) | Payment Lane 规范。 | 通过 TIP-20 收款方/调用目标前缀进行支付交易分类；与非支付交易的混合排列。 |
| 15 | [https://docs.tempo.xyz/protocol/tips/tip-1010.md](<https://docs.tempo.xyz/protocol/tips/tip-1010.md>) | 主网燃料参数。 | 基础费目标、总/共享/通用燃料限制、Payment Lane 容量原理。 |
| 16 | [https://docs.tempo.xyz/protocol/tip20/overview.md](<https://docs.tempo.xyz/protocol/tip20/overview.md>) | TIP-20 概览。 | 以稳定币为原生的代币标准、备注、payment lane 及稳定费用定位。 |
| 17 | [https://docs.tempo.xyz/protocol/tip20/spec.md](<https://docs.tempo.xyz/protocol/tip20/spec.md>) | TIP-20 规范。 | 接口、备注、系统函数、角色、factory、货币、报价代币、虚拟收款方、授权检查。 |
| 18 | [https://docs.tempo.xyz/protocol/tips/tip-1004.md](<https://docs.tempo.xyz/protocol/tips/tip-1004.md>) | TIP-20 permit。 | 向 TIP-20 新增 EIP-2612 permit。 |
| 19 | [https://docs.tempo.xyz/protocol/tip20-rewards/spec.md](<https://docs.tempo.xyz/protocol/tip20-rewards/spec.md>) | TIP-20 奖励。 | 每代币奖励累计器、选择性加入领取路径、`distributeReward`、奖励收款方虚拟地址拒绝。 |
| 20 | [https://docs.tempo.xyz/protocol/tip403/spec.md](<https://docs.tempo.xyz/protocol/tip403/spec.md>) | TIP-403 策略注册表。 | 共享白名单/黑名单策略注册表、内置策略 ID、注册表地址。 |
| 21 | [https://docs.tempo.xyz/protocol/tips/tip-1015.md](<https://docs.tempo.xyz/protocol/tips/tip-1015.md>) | 复合转账策略。 | 发送方、收款方和铸币收款方的独立授权规则。 |
| 22 | [https://docs.tempo.xyz/protocol/tips/tip-1022.md](<https://docs.tempo.xyz/protocol/tips/tip-1022.md>) | Virtual Addresses。 | 用于 TIP-20 存款的预编译原生转发别名；消除存款归因的归集交易。 |
| 23 | [https://docs.tempo.xyz/protocol/zones.md](<https://docs.tempo.xyz/protocol/zones.md>) | Tempo Zones 概览。 | 附属于 Tempo Mainnet 的私有执行环境；私有余额/转账/历史记录；有效性证明；早期测试网状态。 |
| 24 | [https://docs.tempo.xyz/protocol/zones/architecture.md](<https://docs.tempo.xyz/protocol/zones/architecture.md>) | Tempo Zone 架构。 | 独立 chain ID、排序器模型、ZoneFactory、ZonePortal、ZoneMessenger、信任模型。 |
| 25 | [https://docs.tempo.xyz/protocol/zones/proving.md](<https://docs.tempo.xyz/protocol/zones/proving.md>) | Zone 证明。 | 批量提交、证明验证、状态转换函数、ZK/TEE 部署模式。 |
| 26 | [https://docs.tempo.xyz/guide/machine-payments.md](<https://docs.tempo.xyz/guide/machine-payments.md>) | MPP 指南。 | HTTP 402 支付流程、客户端/服务端集成、一次性支付、会话、流式支付。 |
| 27 | [https://docs.tempo.xyz/learn/tempo/machine-payments.md](<https://docs.tempo.xyz/learn/tempo/machine-payments.md>) | Agentic payments 概览。 | MPP 被描述为由 Stripe 和 Tempo 联合制定的机器间支付开放标准。 |
| 28 | [https://docs.tempo.xyz/learn/tempo/modern-transactions.md](<https://docs.tempo.xyz/learn/tempo/modern-transactions.md>) | 现代交易概览。 | 原生燃料代付、批量处理、定时支付、订阅、passkey 身份验证。 |
| 29 | [https://docs.tempo.xyz/guide/issuance.md](<https://docs.tempo.xyz/guide/issuance.md>) | 稳定币发行指南。 | 创建/管理稳定币、供应管理、合规策略、费用启用。 |
| 30 | [https://docs.tempo.xyz/ecosystem/orchestration.md](<https://docs.tempo.xyz/ecosystem/orchestration.md>) | 发行与编排生态。 | Brale 和 Bridge 对发行、钱包、跨境转账、编排的支持。 |
| 31 | [https://docs.tempo.xyz/learn/partners.md](<https://docs.tempo.xyz/learn/partners.md>) | 合作伙伴生态概览。 | 涵盖发行、钱包/托管、合规、欺诈监控、互操作性、分析、出入金通道的合作伙伴分类。 |
| 32 | [https://docs.tempo.xyz/protocol/exchange/spec.md](<https://docs.tempo.xyz/protocol/exchange/spec.md>) | 稳定币 DEX 规范。 | 链上内嵌 DEX、订单簿、报价代币、flip orders、多跳路由。 |
| 33 | [https://docs.tempo.xyz/guide/bridge-layerzero.md](<https://docs.tempo.xyz/guide/bridge-layerzero.md>) | LayerZero 跨链桥指南。 | 跨链路径及 OFT/Stargate 式引导流程。 |
| 34 | [https://docs.tempo.xyz/guide/bridge-relay.md](<https://docs.tempo.xyz/guide/bridge-relay.md>) | Relay 跨链桥指南。 | 桥接代币发现、转账/状态流程。 |
| 35 | [https://docs.tempo.xyz/quickstart/tokenlist.md](<https://docs.tempo.xyz/quickstart/tokenlist.md>) | 代币列表注册表。 | 代币元数据、图标、价格、注册提交流程。 |
| 36 | [https://docs.tempo.xyz/accounts.md](<https://docs.tempo.xyz/accounts.md>) | Accounts SDK。 | Tempo Accounts SDK、账户管理、钱包集成、passkey 相关账户用户体验。 |
| 37 | [https://docs.tempo.xyz/protocol/tips/tip-0000.md](<https://docs.tempo.xyz/protocol/tips/tip-0000.md>) | TIP 流程。 | TIP 生命周期和治理流程基线。 |
| 38 | [https://docs.tempo.xyz/protocol/upgrades/t3.md](<https://docs.tempo.xyz/protocol/upgrades/t3.md>) | T3 网络升级。 | Enhanced access keys、签名验证、虚拟地址、升级打包。 |

## 第八节：M5 关键发现

1. 一月份报告应视为叙事基准，而非技术事实来源。WHI-315/317 必须明确移除或注明 Default Delegation、`systemTransferFrom` 授权绕过框架以及 Dual Mempools，除非后续 Tempo 源码研究重新验证这些内容。来源：[EIP-7702 Comparison](<https://docs.tempo.xyz/protocol/transactions/eip-7702.md>)，[TIP-20 Spec](<https://docs.tempo.xyz/protocol/tip20/spec.md>)，[Payment Lane Specification](<https://docs.tempo.xyz/protocol/blockspace/payment-lane-specification.md>)，[Tempo Transaction](<https://docs.tempo.xyz/protocol/transactions/spec-tempo-transaction.md>)。
2. 最强的 Tempo 对比 Mantle 维度为：以稳定币为原生的费用、Payment Lane 区块空间、TIP-20 代币语义、原生账户抽象特性、链上内嵌稳定币流动性以及通过 Zones 实现的隐私保护。每个维度的 Mantle 侧条目必须保持 `[待验证]` 状态，直至 WHI-315 从 Mantle 来源验证当前 Mantle 架构。来源：[Fee Specification](<https://docs.tempo.xyz/protocol/fees/spec-fee.md>)，[Payment Lane Specification](<https://docs.tempo.xyz/protocol/blockspace/payment-lane-specification.md>)，[TIP-20 Spec](<https://docs.tempo.xyz/protocol/tip20/spec.md>)，[Tempo Transaction](<https://docs.tempo.xyz/protocol/transactions/spec-tempo-transaction.md>)，[Stablecoin DEX](<https://docs.tempo.xyz/protocol/exchange/spec.md>)，[Tempo Zones](<https://docs.tempo.xyz/protocol/zones.md>)。
3. 自旧报告以来最具战略意义的新特性是：Tempo Zones、MPP、Virtual Addresses/TIP-1022、Enhanced Access Keys/TIP-1011、Expiring Nonces/TIP-1009 以及订阅/周期性支付模式。这些是 WHI-317"2026 年 1 月以来的新变化"章节的高优先级输入。来源：[Tempo Zones](<https://docs.tempo.xyz/protocol/zones.md>)，[MPP Guide](<https://docs.tempo.xyz/guide/machine-payments.md>)，[TIP-1022](<https://docs.tempo.xyz/protocol/tips/tip-1022.md>)，[TIP-1011](<https://docs.tempo.xyz/protocol/tips/tip-1011.md>)，[TIP-1009](<https://docs.tempo.xyz/protocol/tips/tip-1009.md>)，[Modern Transactions](<https://docs.tempo.xyz/learn/tempo/modern-transactions.md>)。
4. 最具可操作性的 Mantle 建议候选项可能按层划分：生态/中间件改进（如跨链桥、代币注册表、MPP 类工具链、支付对账）影响面可能较小；协议/排序器变更（如稳定币燃料、Payment Lane、原生 AA、Zones 类隐私）需要明确的可行性验证。这是优先级提示，而非 Mantle 事实。来源：[Bridge via LayerZero](<https://docs.tempo.xyz/guide/bridge-layerzero.md>)，[Bridge via Relay](<https://docs.tempo.xyz/guide/bridge-relay.md>)，[Token List Registry](<https://docs.tempo.xyz/quickstart/tokenlist.md>)，[Fee Specification](<https://docs.tempo.xyz/protocol/fees/spec-fee.md>)，[Consensus and Finality](<https://docs.tempo.xyz/protocol/blockspace/consensus.md>)，[Tempo Zones](<https://docs.tempo.xyz/protocol/zones.md>)。
5. 企业合作伙伴关系和 Stablecoin Advisory 声明目前尚不具备作为 M5 已验证事实的条件。在获得当前官方或合作伙伴公告支持之前，将其作为 WHI-312/311 的研究提示，并将下游声明标注为 `[待验证]`。来源：[Partners](<https://docs.tempo.xyz/learn/partners.md>)，[Issuance & Orchestration](<https://docs.tempo.xyz/ecosystem/orchestration.md>)，[Stablecoin Issuance](<https://docs.tempo.xyz/guide/issuance.md>)。
