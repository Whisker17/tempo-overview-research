# [分析] Tempo vs Mantle 架构对比矩阵

## 执行摘要

Tempo 和 Mantle 在解决不同的基础问题。Tempo 是一条与 EVM 兼容的链，其协议变更集中于稳定币支付：原生账户抽象、USD 计价的 TIP-20 费用支付、支付通道（Payment Lanes）、备注（memos）、Stablecoin DEX、合规政策、虚拟地址、MPP 以及 Zones。\[U302\] \[U303\] \[U304\] \[U305\] \[U306\] \[U308\] \[U309\] \[U310\] \[U318\]

Mantle 最好理解为一个通用型以太坊 L2 和面向流动性的 rollup：当前官方文档将 Mantle v2 描述为基于 OP Stack 执行管道、以太坊 blob DA、ZK 证明结算、MNT 计价手续费、标准 EVM 工具链以及应用层 DeFi/流动性基础设施的 ZK Validity Rollup。凡 Mantle 来源仅宣布或计划某项变更的，本文档将主网实时状态视为验证风险，而非已确定的公开声明。\[M-OVERVIEW\] \[M-ARCH\] \[M-TXLIFE\] \[M-DA\] \[M-ARSIA\] \[M-NATIVE\] \[M-LIQUIDITY\]

因此，战略比较并非抽象地判断"哪条链更好"。在需要费用代币抽象、对账、发行方控制、周期性账单和智能代理/微支付流程的支付工作负载方面，Tempo 在结构上领先；在现有 EVM 应用、以太坊对齐的 rollup 结算、DeFi 可组合性、bridged 资产访问以及公共代币持有者治理方面，Mantle 具有结构性优势。\[U318\] \[U319\] \[M-BRIDGE\] \[M-DEV\] \[M-GOV-PARAMS\]

## 来源索引

### 上游 Tempo 深度研究输入

* \[U300\] [WHI-300 - 逐章准确性核实](https://linear.app/whisker-personal/document/review-chapter-by-chapter-accuracy-verification-cbae8f0f55f1)
* \[U301\] [WHI-301 - 勘误表与知识差距分析](https://linear.app/whisker-personal/document/review-errata-list-and-knowledge-gap-analysis-f5f1b57752d4)
* \[U302\] [WHI-302 - Tempo 交易类型与原生账户抽象](https://linear.app/whisker-personal/document/section-tempo-transaction-type-and-native-account-abstraction-cca2939673ee)
* \[U303\] [WHI-303 - TIP-20 代币标准与 TIP-403 合规政策](https://linear.app/whisker-personal/document/section-tip-20-token-standard-and-tip-403-compliance-policy-2027d91aa9ea)
* \[U304\] [WHI-304 - Tempo Fee 系统：多代币 Fees 与 Fee AMM](https://linear.app/whisker-personal/document/section-tempo-fee-system-multi-token-fees-and-fee-amm-ac8f348e8487)
* \[U305\] [WHI-305 - Simplex BFT 共识与支付通道区块空间](https://linear.app/whisker-personal/document/section-simplex-bft-consensus-and-payment-lane-blockspace-d10286ac90f2)
* \[U306\] [WHI-306 - 嵌入式 Stablecoin DEX](https://linear.app/whisker-personal/document/section-enshrined-stablecoin-dex-orderbook-flip-orders-and-routing-4cea2f0103b9)
* \[U307\] [WHI-307 - Tempo 与标准 EVM 差异清单](https://linear.app/whisker-personal/document/protocol-tempo-vs-standard-evm-complete-differences-inventory-05bcc0fb6863)
* \[U308\] [WHI-308 - Tempo Zones 私有执行环境](https://linear.app/whisker-personal/document/section-tempo-zones-private-execution-environment-f022f683e9ed)
* \[U309\] [WHI-309 - 机器支付协议（MPP）与 AI Agent 支付](https://linear.app/whisker-personal/document/section-machine-payments-protocol-mpp-and-ai-agent-payments-05e76ebe4e25)
* \[U310\] [WHI-310 - 虚拟地址、订阅模式与增强访问密钥](https://linear.app/whisker-personal/document/section-virtual-addresses-subscription-pattern-and-enhanced-access-b4aba7d31e2c)
* \[U311\] [WHI-311 - 企业功能、合规控制与稳定币发行](https://linear.app/whisker-personal/document/section-enterprise-features-compliance-controls-and-stablecoin-4ea4e3a173c2)
* \[U312\] [WHI-312 - 企业合作伙伴关系与验证者网络](https://linear.app/whisker-personal/document/section-enterprise-partnerships-and-validator-network-996b233bdece)
* \[U313\] [WHI-313 - TIP 治理、网络升级与工程速度](https://linear.app/whisker-personal/document/section-tip-governance-network-upgrades-and-engineering-velocity-630a8924ebf9)
* \[U314\] [WHI-314 - SDK 生态系统、CLI 工具与文档质量](https://linear.app/whisker-personal/document/devex-sdk-ecosystem-cli-tools-and-documentation-quality-ed5cd8495922)
* \[U318\] [WHI-318 - 支付用例、工作负载需求与 Tempo 功能契合度](https://linear.app/whisker-personal/document/section-payment-use-cases-workload-requirements-and-tempo-feature-fit-ab0b4f9c3a96)
* \[U319\] [WHI-319 - Bridges、Ramps、Token Registry 与流动性启动](https://linear.app/whisker-personal/document/section-bridges-ramps-token-registry-and-liquidity-bootstrapping-600f0448f4a0)

### 当前 Mantle 验证来源

Mantle 来源已于 2026-05-04 重新核实。本文未复用 WHI-315 的 Mantle 种子值。凡来源仅宣布或计划某项主网变更的，矩阵中会注明，并将实时状态确认推入待解问题。

* \[M-SITEMAP\] [Mantle 文档站点地图](https://docs.mantle.xyz/network/sitemap.md)
* \[M-OVERVIEW\] [Mantle Network 概览](https://docs.mantle.xyz/network/introduction/overviews.md)
* \[M-ARCH\] [Mantle 架构](https://docs.mantle.xyz/network/system-information/architecture.md)
* \[M-TXLIFE\] [Mantle 交易生命周期](https://docs.mantle.xyz/network/system-information/transaction-lifecycle.md)
* \[M-DA\] [数据可用性迁移至以太坊 Blobs](https://docs.mantle.xyz/network/introduction/updated-notices/migration-of-data-availability-to-ethereum-blobs.md)
* \[M-ZK\] [Mantle ZK 有效性证明风险管理](https://docs.mantle.xyz/network/system-information/risk-management/zk-validity-proof.md)
* \[M-FTI\] [Mantle 强制交易纳入](https://docs.mantle.xyz/network/system-information/risk-management/forced-transaction-inclusion.md)
* \[M-ROLES\] [Mantle 网络角色](https://docs.mantle.xyz/network/for-node-operators/network-roles.md)
* \[M-FEE\] [Mantle Fee 机制](https://docs.mantle.xyz/network/system-information/fee-mechanism.md)
* \[M-NATIVE\] [Mantle 原生代币迁移](https://docs.mantle.xyz/network/system-information/fee-mechanism/native-token-migration.md)
* \[M-ARSIA\] [Mantle v2 Arsia 新特性](https://docs.mantle.xyz/network/introduction/whats-new-in-mantle-v2-arsia.md)
* \[M-ARSIA-CHANGELOG\] [Mantle v2 v1.5.4 Arsia 升级](https://docs.mantle.xyz/network/for-node-operators/network-updates/changelogs/mantle-v2-v1.5.4-arsia-upgrade.md)
* \[M-ARSIA-GITHUB\] [mantle-v2 v1.5.4 GitHub 发布](https://github.com/mantlenetworkio/mantle-v2/releases/tag/v1.5.4)
* \[M-AA\] [Mantle 账户抽象](https://docs.mantle.xyz/network/for-developers/resources-and-tooling/account-abstraction.md)
* \[M-BRIDGE\] [Mantle 资产与数据跨链](https://docs.mantle.xyz/network/for-developers/common-use-cases/moving-assets-and-data.md)
* \[M-SDK\] [如何使用 Mantle SDK](https://docs.mantle.xyz/network/for-developers/how-to-guides/how-to-use-mantle-sdk.md)
* \[M-DEV\] [Mantle 开发框架](https://docs.mantle.xyz/network/for-developers/resources-and-tooling/development-framework.md)
* \[M-API\] [Mantle API](https://docs.mantle.xyz/network/for-developers/resources-and-tooling/mantle-api.md)
* \[M-TOKENLIST\] [Mantle Token List](https://token-list.mantle.xyz/)
* \[M-GOV-OVERVIEW\] [Mantle 治理概览](https://docs.mantle.xyz/governance/introduction/overview.md)
* \[M-GOV-PARAMS\] [Mantle 治理参数](https://docs.mantle.xyz/governance/parameters/governance.md)
* \[M-GOV-GUIDE\] [治理与核心贡献者团队](https://docs.mantle.xyz/governance/guidance/g0001.md)
* \[M-LIQUIDITY\] [Mantle Liquidity Chain 博客](https://www.mantle.xyz/blog/ecosystem/building-the-liquidity-chain-one-block-at-a-time)
* \[T-LLMS\] [Tempo 文档 llms.txt](https://docs.tempo.xyz/llms.txt)
* \[T-TIPS\] [Tempo TIP 索引](https://tips.sh/)

## 对比矩阵

| 维度 | Tempo | Mantle | 优势方 / 权衡 | 证据 |
| -- | -- | -- | -- | -- |
| 链定位 / 目标工作负载 | EVM 兼容的支付专用链，面向稳定币支付、付款、汇款、薪资、嵌入式金融、资金库转移、微支付和智能代理商务。 | EVM 兼容的以太坊扩展解决方案，当前文档描述为 ZK Validity Rollup；公开生态定位强调流动性、DeFi 可组合性、收益型资产和更广泛的链上金融。 | Tempo 在支付工作负载上更具针对性；Mantle 更通用，偏向 DeFi/流动性。 | \[U307\] \[U318\] \[M-OVERVIEW\] \[M-LIQUIDITY\] |
| 执行模型 | 目标是 EVM 兼容性，但为支付用例刻意改变了原生代币语义、费用代币选择和系统预编译行为。 | 用户通过 RPC 向排序器提交已签名交易；`op-geth` 执行 EVM 状态转换；`op-batcher` 将 rollup 数据发布到以太坊 blobs；ZK 证明提交至 L1。 | Mantle 对标准 EVM dApp 的迁移摩擦更低；Tempo 有更深入的支付专用协议变更。 | \[U307\] \[M-ARCH\] \[M-TXLIFE\] |
| 交易模型 / 账户抽象 | Tempo 交易类型 `0x76` 支持原生 `fee_token`、批量 `calls`、费用支付者签名、密钥授权、有效性窗口、P256/WebAuthn，以及无需 ERC-4337 bundler 的并行或过期 nonce。 | 已审阅的 Mantle 文档将 AA 开发者引向 Etherspot ERC-4337 和 Particle 智能钱包/社交登录工具；未验证到原生协议级 AA 等价物。 | Tempo 在钱包用户体验、赞助、批处理、passkey 以及周期性/代理支付流程上具有结构性优势。 | \[U302\] \[U310\] \[M-AA\] |
| 费用模型 / Gas 代币设计 | 无需波动性原生 gas 代币；费用以 USD 计价，通过符合资格的 USD TIP-20 稳定币支付，包含费用代币解析、最高费用收取、退款以及 Fee AMM 转换为验证者首选稳定币。 | MNT 是原生 gas 代币。Arsia 文档定义 `TotalFee = L2ExecutionFee + L1DataFee + OperatorFee`、动态 EIP-1559 基础费、DA 占用感知区块管理和 `eth_estimateTotalFee`；v1.5.4 已于 2026-04-22 宣布/计划在 Mantle 主网上线，最终公开声明前应验证主网实时状态。 | Tempo 优化了付款方用户体验和稳定币资金库核算；Mantle 保留了原生代币 rollup 经济模型和 EVM 费用熟悉感。 | \[U304\] \[M-NATIVE\] \[M-FEE\] \[M-ARSIA\] \[M-ARSIA-CHANGELOG\] \[M-ARSIA-GITHUB\] |
| 稳定币 / 代币标准 | TIP-20 是预编译级稳定币底层，兼容 ERC-20，并添加了 memos、奖励、政策钩子、费用资格和支付通道识别；TIP-403 提供共享政策注册表控制。 | 已审阅的 Mantle 文档使用标准 ERC-20/ERC-721 bridging 和 token-list 惯例；未验证到可与 TIP-20/TIP-403 类比的 Mantle 原生稳定币代币标准。 | Tempo 具有协议原生稳定币语义；Mantle 具有标准 EVM 代币兼容性和更便捷的资产复用。 | \[U303\] \[U311\] \[M-BRIDGE\] \[M-SDK\] \[M-TOKENLIST\] |
| 合规层 | Tempo 通过 TIP-20 角色、TIP-403 白名单/黑名单和复合转账政策、RBAC、暂停/铸造/销毁流程以及 Stablecoin Advisory 服务层支持面向发行方的控制。 | Mantle 可在 ERC-20 合约中托管代币级合规逻辑，但官方 Mantle 文档中未验证到原生合规政策注册表。生态合规提供商\[需要验证\]。 | Tempo 在受监管稳定币发行和转账政策执行方面具有结构性优势；Mantle 除非进一步验证，否则停留在应用/代币层面。 | \[U303\] \[U311\] \[M-DEV\] \[M-BRIDGE\] |
| 隐私 / 企业级执行 | Tempo Zones 是附属于 Tempo 主网的私有 validium 式执行环境；它们改善了企业隐私，但目前在区域运营者/排序器和证明成熟度方面存在明确的信任/就绪限制。 | Mantle 官方文档描述将公开 rollup 数据发布至以太坊 blobs，未验证原生私有执行或企业区域原语。生态隐私应用\[需要验证\]。 | Tempo 有原生企业隐私方向，但尚未完全成熟到可作为生产级替代方案；Mantle 没有经验证的原生类比物。 | \[U308\] \[M-TXLIFE\] \[M-DA\] |
| 共识 / 最终性 / 区块空间 | Tempo 通过 Commonware 使用 Simplex BFT，具有确定性亚秒级最终性和面向支付的区块空间规则；Payment Lanes 通过限制非支付 gas 上限来保护支付吞吐量，而非暴露独立通道用户体验。 | Mantle 使用 L2 排序器进行排序，通过以太坊 blobs 和 ZK 有效性证明进行 L1 结算；L1 最终性在证明验证后发生，强制纳入使用 OP Stack `OptimismPortal.depositTransaction` 路径，排序器窗口为 24 小时。 | Tempo 为支付应用提供更快的确定性结算和协议级支付 QoS；Mantle 继承了以太坊结算/安全属性，但有 rollup/排序器结算阶段。 | \[U305\] \[M-ARCH\] \[M-TXLIFE\] \[M-FTI\] |
| 数据可用性 / 证明 | 公开 Tempo 主网是 L1 而非 rollup DA 设计；Zones 将活动移出公链，应以其独立的 validium 式信任模型进行分析。 | 当前 Mantle 架构和生命周期文档表明 rollup 数据通过 EIP-4844 blobs 发布至以太坊，然后用于 ZK 证明；一份 DA 迁移通知描述了从 EigenDA/Validium 分类向标准 ZK Rollup 的迁移。部分 Mantle 页面仍提及 EigenDA，因此精确的实时状态验证仍有必要。 | Mantle 在以太坊对齐的 rollup DA/证明方面领先；Tempo Zones 需要单独审查，因为隐私改变了 DA/信任模型。 | \[U305\] \[U308\] \[M-ARCH\] \[M-TXLIFE\] \[M-DA\] |
| 排序器 / 验证者模型 | Tempo 启动模型采用许可制验证者，上游研究确认 Stripe、Visa 和 Zodia Custody 为已宣布的验证者；更广泛的验证者状态和生产职责应在公开声明前重新核实。 | 根据当前网络角色文档，Mantle 验证者节点开放，而排序器、提议者、批处理器和 DA 节点不开放；已记录单一 Succinct Proposer 可用性风险，并有回退到标准 op-proposer 路由的方案。 | 两者今天都有集中化/许可制运营界面；Mantle 拥有开放验证加以太坊结算，而 Tempo 使用企业验证者实现支付信任和分发。 | \[U312\] \[M-ROLES\] \[M-ZK\] |
| DEX / 流动性 / 资产引入 | Tempo 拥有带报价代币路由和 Flip Orders 的嵌入式 Stablecoin DEX 单例 CLOB；Fee AMM 是独立的，仅处理交易费用转换。 | Mantle 流动性是应用层 DeFi：公开博客提及 Merchant Moe、AGNI、Pendle、INIT、Compound、mETH/cmETH/FBTC、奖励以及 Bungee/SOCKET 访问；未验证到协议嵌入式 DEX。当前顶级 DEX/TVL 排名\[需要验证\]。 | Tempo 在协议内稳定币到稳定币路由方面具有结构性优势；Mantle 拥有更广泛的 DeFi 可组合性和现有流动性场所。 | \[U306\] \[U319\] \[M-LIQUIDITY\] |
| Bridge / Ramp / Token Registry | Tempo 资产引入是分层的：bridges/exchanges 提供库存，token list 和合约验证使资产可读，Stablecoin DEX 集中稳定币流动性，Fee AMM 使费用支付在流动性存在时可用。 | Mantle 官方 bridge 通过 StandardBridge 合约支持 MNT/ETH/ERC-20/ERC-721 和跨链消息；SDK 文档暴露存款和提款方法；Mantle token list 是 bridge 可用性的权威来源。 | Mantle 在标准以太坊 bridge 成熟度方面领先；Tempo 在稳定币可读性、注册表和支付流动性方面更专业化。 | \[U319\] \[M-BRIDGE\] \[M-SDK\] \[M-TOKENLIST\] |
| 治理 / 升级速度 | WHI-313 将 Tempo 描述为快速、内部的、由工程/安全把关的 TIP 流程，月度硬分叉节奏；公开 TIP 状态目前在部分 T3 相关事项上存在冲突，因此 TIP-1011/TIP-1022/TIP-1038 的激活状态\[需要验证\]。 | Mantle 治理是通过论坛讨论和 Snapshot 的代币持有者 MIP 治理；参数包括 200,000 MNT 提案门槛、最短 7 天投票时长、100,000,000 MNT 法定人数，主要为链下执行；指南中普通治理流程描述为 2-4 周。 | Tempo 可以更快地以更严格的控制推进；Mantle 提供更强的公共代币持有者合法性和资金库治理。 | \[U313\] \[T-TIPS\] \[M-GOV-OVERVIEW\] \[M-GOV-PARAMS\] \[M-GOV-GUIDE\] |
| SDK / 开发者体验 | Tempo 拥有跨 TypeScript/Viem/Wagmi、Accounts SDK、Foundry、Go、Python、Rust、CLI、`tempo request`、面向 agent 的 TOON/文档以及钱包感知 RPC 流程的第一方支付感知开发者体验。 | Mantle 共享以太坊 JSON-RPC，添加了 `eth_getBlockRange` 和 `rollup_getInfo` 等自定义方法，屏蔽了 `eth_getAccounts` 和 `eth_sendTransaction`，并提供 Mantle SDK、Mantle Viem、Hardhat、Foundry 和 Thirdweb 路径。 | Tempo 在支付/代理专用开发者体验方面领先；Mantle 在标准 EVM 开发者熟悉度方面领先。 | \[U314\] \[T-LLMS\] \[M-API\] \[M-DEV\] \[M-SDK\] |
| 生态系统 / 合作伙伴 | Tempo 上游研究将验证者、支付合作伙伴、交易所访问、钱包/托管/合规基础设施和咨询工作与稳定币支付流程相关联；确切的实时生产量和部分合作伙伴角色仍\[需要验证\]。 | Mantle 公开生态定位以流动性为先，包含 mETH/cmETH/FBTC、奖励、DeFi dApp、链抽象访问，以及更广泛的"Banking Chain"方向声明。 | Tempo 生态系统更直接地面向支付企业；Mantle 生态系统更广泛、DeFi 密集且以流动性驱动。 | \[U312\] \[U318\] \[U319\] \[M-LIQUIDITY\] |
| 支付工作负载契合度 | Tempo 与付款、汇款、薪资、嵌入式金融、资金库、代币化存款、微支付、智能代理商务和稳定币发行强度映射，因为费用可预测性、memos、赞助、支付通道、虚拟地址、合规、MPP 和 Zones 均为协议或第一方原语。 | Mantle 可通过 ERC-20 转账、智能账户/paymasters、bridges 和 DeFi 流动性托管支付应用，但已审阅文档未验证原生稳定币 gas、支付通道、转账 memos、MPP、类 TIP-20 标准或类 Zones 私有执行。 | Tempo 在原生支付工作负载契合度方面明显领先；Mantle 可先在应用/SDK/基础设施层面竞争，再考虑协议变更。 | \[U318\] \[U302\] \[U303\] \[U304\] \[U305\] \[U308\] \[U309\] \[U310\] \[M-AA\] \[M-FEE\] \[M-DEV\] |
| MPP / Agent 支付 | Tempo MPP 将 HTTP 402 转变为可编程支付握手，支持一次性支付、会话账单、流式支付、凭证以及 CLI/agent 流程。 | 未验证到官方 Mantle 类 MPP 的原生或第一方 HTTP 402 支付栈；应用层实现可行，但\[需要验证\]。 | Tempo 在智能代理和机器对机器支付方面具有结构性优势。 | \[U309\] \[T-LLMS\] \[M-SITEMAP\] |

## 来源交叉参考

| 对比点 | 上游 issue / 文档章节 | 上游来源引用 | Mantle 来源引用 | 置信度 |
| -- | -- | -- | -- | -- |
| 链定位 / 目标工作负载 | WHI-307 执行摘要；WHI-318 执行摘要和用例矩阵 | Tempo 文档 `learn/tempo`、`learn/use-cases/*`、`quickstart/evm-compatibility`；WHI-318 来源注册表 | Mantle 概览；Mantle Liquidity Chain 博客 | ✅ 高 |
| 执行模型 | WHI-307 EVM 差异清单 | Tempo `quickstart/evm-compatibility`、`protocol/rpc`，WHI-307 中的来源审阅 | Mantle 架构；Mantle 交易生命周期 | ✅ 高 |
| 交易模型 / 账户抽象 | WHI-302 交易类型分析；WHI-310 访问密钥/订阅 | Tempo `protocol/transactions/spec-tempo-transaction`、`protocol/transactions/eip-4337`、`protocol/transactions/AccountKeychain`，账户指南 | Mantle 账户抽象页面（Etherspot 和 Particle） | ✅ 高 |
| 费用模型 / Gas 代币设计 | WHI-304 费用系统和 Fee AMM | Tempo `protocol/fees/spec-fee`、`protocol/fees/fee-amm`、`protocol/fees/spec-fee-amm` | Mantle Fee 机制；原生代币迁移；Arsia 概览；v1.5.4 变更日志和 GitHub 发布 | ⚠️ 中等 |
| 稳定币 / 代币标准 | WHI-303 TIP-20/TIP-403；WHI-311 稳定币发行 | Tempo `protocol/tip20/overview`、`protocol/tip20/spec`、`protocol/tip403/overview`，发行指南 | Mantle 资产与数据跨链；Mantle SDK；Mantle Token List | ⚠️ 中等 |
| 合规层 | WHI-303 政策注册表；WHI-311 企业/合规控制 | Tempo TIP-20/TIP-403 文档，稳定币发行/管理稳定币文档 | Mantle EVM/开发文档和 bridge 文档；未验证到原生 Mantle 政策注册表 | ⚠️ 中等 |
| 隐私 / 企业执行 | WHI-308 Tempo Zones | Tempo `protocol/zones/architecture`、`protocol/zones/proving`、`protocol/zones/rpc`，私有区域指南 | Mantle 交易生命周期；Mantle DA 迁移；站点地图审阅（未发现原生隐私原语） | ⚠️ 中等 |
| 共识 / 最终性 / 区块空间 | WHI-305 共识和支付通道 | Tempo `protocol/blockspace/consensus`、`protocol/blockspace/overview`、`protocol/blockspace/payment-lane-specification` | Mantle 架构；交易生命周期；强制交易纳入 | ✅ 高 |
| 数据可用性 / 证明 | WHI-305 L1/区块空间背景；WHI-308 Zones 信任模型 | Tempo 区块空间文档；Tempo Zones 架构/证明文档 | Mantle 架构；交易生命周期；DA 迁移；ZK 风险文档 | ⚠️ 中等 |
| 排序器 / 验证者模型 | WHI-312 验证者网络；WHI-305 共识 | Tempo 验证者/节点指南；WHI-312 验证者/合作伙伴来源注册表 | Mantle 网络角色；ZK 有效性证明风险文档 | ⚠️ 中等 |
| DEX / 流动性 / 资产引入 | WHI-306 Stablecoin DEX；WHI-319 流动性启动 | Tempo `protocol/exchange/spec`、`protocol/exchange/quote-tokens`，稳定币 DEX 指南，Fee AMM 文档 | Mantle Liquidity Chain 博客；当前 DEX/TVL 分析仍需完成 | ⚠️ 中等 |
| Bridge / Ramp / Token Registry | WHI-319 bridges、ramps、token registry | Tempo `ecosystem/bridges`、`guide/bridge-layerzero`、`guide/bridge-relay`、`quickstart/tokenlist` | Mantle 资产与数据跨链；Mantle SDK；Mantle Token List | ✅ 高 |
| 治理 / 升级速度 | WHI-313 治理和升级节奏 | Tempo `protocol/tips/tip-0000`，节点升级节奏文档，`tips.sh` 状态索引 | Mantle 治理概览，治理参数，治理/核心贡献者指南 | ⚠️ 中等 |
| SDK / 开发者体验 | WHI-314 SDK/CLI/文档质量 | Tempo SDK 页面，Accounts SDK 页面，CLI 页面，`tempo request`，`llms.txt` | Mantle API，开发框架，Mantle SDK/Viem 文档 | ✅ 高 |
| 生态系统 / 合作伙伴 | WHI-312 合作伙伴；WHI-318 支付用例；WHI-319 生态基础设施 | Tempo `learn/partners`，生态页面，WHI-312 来源注册表 | Mantle Liquidity Chain 博客和公开生态定位；实时生产量未经验证 | ❓ 低 |
| 支付工作负载契合度 | WHI-318 工作负载需求；WHI-302/303/304/305/308/309/310 协议输入 | Tempo 用例文档，MPP 文档，支付指南，TIP-20/fee/zone/账户文档 | Mantle AA、fee、bridge、开发文档；未验证到原生支付原语文档 | Tempo 契合度 ✅ 高；Mantle 契合度 ⚠️ 中等 |
| MPP / Agent 支付 | WHI-309 MPP 和 AI agent 支付 | Tempo MPP 指南，`guide/machine-payments/*`，`learn/tempo/machine-payments`，CLI 文档 | Mantle 文档站点地图和开发文档；未验证到第一方 MPP 等价物 | ⚠️ 中等 |

## 置信度评估

| 维度 | 评级 | 原因 | 证据 | 下游处理 |
| -- | -- | -- | -- | -- |
| 费用模型 / Gas 代币设计 | ⚠️ 中等 | Tempo 费用架构来源充分。Mantle 费用组件和 MNT gas 是官方信息，但最终公开声明前应验证 Arsia 主网实时状态。 | 矩阵行：费用模型；WHI-304；Mantle Fee 机制，原生代币迁移，Arsia 文档，v1.5.4 变更日志/GitHub 发布 | WHI-316 可推荐应用/paymaster 实验；WHI-317 应注明 Arsia 实时激活的警告，除非独立验证。 |
| 账户抽象 | ✅ 高 | Tempo 原生 AA 和 Mantle 第三方 AA 文档均明确。 | 矩阵行：交易模型/AA；WHI-302；WHI-310；Mantle AA 文档 | WHI-316 可自信地对比 Tempo 原生 AA 与 Mantle 应用层 AA。 |
| 代币 / 合规 | ⚠️ 中等 | Tempo TIP-20/TIP-403 来源充分；Mantle 官方文档验证了 ERC-20/bridge/token-list 模式，但未验证所有生态合规工具的缺失。 | 矩阵行：稳定币/代币标准，合规层；WHI-303；WHI-311；Mantle Bridge、SDK、Token List | WHI-316 应优先推荐代币/注册表/合规用户体验；将生态合规提供商扫描标记为后续工作。 |
| 支付通道 / 最终性 | ✅ 高 | Tempo 支付通道和 Simplex BFT 已由上游来源审阅覆盖；Mantle 排序/最终性路径已在官方架构/生命周期文档中记录。 | 矩阵行：共识/最终性/区块空间；WHI-305；Mantle 架构，交易生命周期，FTI | WHI-316 可将此作为核心结构差异使用。 |
| DA / 证明 | ⚠️ 中等 | Mantle 当前文档支持 blob DA 和 ZK 证明，但文档在 EigenDA 方面存在版本偏差，实时状态需确认。Tempo Zones 有独立的信任模型。 | 矩阵行：数据可用性/证明；WHI-308；Mantle 架构，交易生命周期，DA 迁移，ZK 风险文档 | WHI-316 不应基于过时的 EigenDA 声明提出建议；WHI-317 应验证实时配置。 |
| 验证者 / 排序器 | ⚠️ 中等 | 双方都有已记录的集中化/许可制运营界面，但实时验证者职责和 Mantle 提议者运营需要更多运营证据。 | 矩阵行：排序器/验证者模型；WHI-312；Mantle 网络角色，ZK 风险文档 | 作为风险/权衡输入使用，而非单独作为决定性建议。 |
| DEX / 流动性 | ⚠️ 中等 | Tempo 嵌入式 DEX 来源充分；Mantle DeFi 定位是公开的，但当前顶级 DEX、稳定币深度和 TVL 未独立验证。 | 矩阵行：DEX/流动性；WHI-306；WHI-319；Mantle Liquidity Chain 博客 | WHI-316 在推荐稳定币路由或 DEX 策略前，应建议进行实时流动性分析。 |
| 资产引入 | ✅ 高 | Tempo 和 Mantle 在 bridges、token list/registry、SDK 路径和 bridge 支持方面均有清晰的来源覆盖。 | 矩阵行：Bridge/ramp/token registry；WHI-319；Mantle Bridge、SDK、Token List | WHI-316 可直接将此用于 registry/bridge 用户体验建议。 |
| 治理 / 升级速度 | ⚠️ 中等 | Mantle 治理参数来源充分。Tempo 流程有来源，但公开 TIP 状态与部分 T3 项目的上游激活声明存在冲突。 | 矩阵行：治理/升级速度；WHI-313；`tips.sh`；Mantle 治理文档 | WHI-316 可使用流程权衡；WHI-317 应验证具体 Tempo TIP 激活状态。 |
| SDK / 开发者体验 | ✅ 高 | 双方均有强大的官方文档和上游分析。 | 矩阵行：SDK/DX；WHI-314；Tempo SDK/CLI 文档；Mantle API/开发框架/SDK | WHI-316 可自信地推荐 Mantle 支付专用开发者体验增强。 |
| 隐私 / Zones | ⚠️ 中等 | Tempo Zones 已有文档，但就绪/信任假设很重要；在已审阅的官方文档中，Mantle 没有经验证的原生类比物。 | 矩阵行：隐私/企业执行；WHI-308；Mantle 站点地图，交易生命周期，DA 迁移 | WHI-316 应将隐私定位为企业探索方向；WHI-317 应注明 Zones 成熟度的警告。 |
| MPP / Agent 支付 | ⚠️ 中等 | Tempo MPP 来源充分；Mantle 缺少第一方 MPP 是基于官方文档审阅，但生态/应用层等价物未被详尽搜索。 | 矩阵行：MPP/agent 支付；WHI-309；Tempo MPP 文档；Mantle 站点地图/开发文档 | WHI-316 可推荐应用层类 MPP 试点；将生态扫描标记为后续工作。 |
| 生态系统 / 合作伙伴 | ❓ 低 | 公开声明和生态博客无法证明实时生产量、客户转化或路线图承诺。 | 矩阵行：生态系统/合作伙伴；WHI-312；WHI-318；WHI-319；Mantle Liquidity Chain 博客 | WHI-316 应避免基于量的声明；WHI-317 应在公开叙述前进行验证。 |
| 支付工作负载契合度 | Tempo ✅ 高；Mantle ⚠️ 中等 | Tempo 契合度已强烈映射到原生原语。Mantle 支付契合度是从通用 EVM/bridge/AA 能力推断出的应用层路径，而非原生支付文档。 | 矩阵行：支付工作负载契合度；WHI-318 加 WHI-302/303/304/305/308/309/310；Mantle AA/Fee/Dev 文档 | WHI-316 可为 Mantle 优先考虑低冲击的应用层支付建议。 |

## 关键架构差异

1. Tempo 将支付关切纳入协议原语，而 Mantle 将大多数支付专用行为保留在应用、代币合约、钱包或第三方服务层面。\[U302\] \[U303\] \[U304\] \[U305\] \[U306\] \[M-AA\] \[M-DEV\]
2. Tempo 通过向符合资格的稳定币收取 USD 计价费用，消除了对波动性原生 gas 代币的需求；Mantle 使用 MNT 作为原生 gas，并在 Arsia 之后拥有 rollup 式费用组件，实时激活/配置仍被列为最终报告的待解问题。\[U304\] \[M-NATIVE\] \[M-ARSIA\]
3. Tempo 的账户抽象是原生交易类型，而 Mantle 经验证的 AA 文档依赖 ERC-4337/智能钱包提供商，如 Etherspot 和 Particle。\[U302\] \[M-AA\]
4. Tempo 通过 Simplex BFT 和支付通道核算优化区块空间用于支付结算；Mantle 通过排序器排序、blob DA、ZK 证明和强制纳入优化以太坊对齐的 rollup 结算。\[U305\] \[M-ARCH\] \[M-TXLIFE\] \[M-FTI\]
5. Tempo 具有稳定币发行、合规、memos、DEX 路由、费用转换、虚拟地址和 MPP 的协议及第一方机制；Mantle 与现有 EVM 合约和流动性场所的兼容性更强。\[U303\] \[U306\] \[U309\] \[U310\] \[U311\] \[M-BRIDGE\] \[M-DEV\] \[M-LIQUIDITY\]
6. Tempo 治理显得更快、更内部控制；Mantle 治理更慢，但通过 MIP、Snapshot、法定人数和资金库监督在公共代币持有者中具有更强的中介性。\[U313\] \[M-GOV-OVERVIEW\] \[M-GOV-PARAMS\] \[M-GOV-GUIDE\]

## Tempo 的结构性优势领域

* 支付用户体验：原生费用赞助、稳定币费用代币、批量调用、WebAuthn/P256、访问密钥、有效性窗口和并行/过期 nonce 直接减少了付款方和商户的摩擦。\[U302\] \[U304\] \[U310\]
* 对账和企业控制：TIP-20 memos、虚拟地址、TIP-403 政策、RBAC、发行方角色和面向合规的稳定币发行是原生或第一方界面。\[U303\] \[U310\] \[U311\]
* 支付吞吐量和可预测性：Simplex BFT 最终性加支付通道 gas 核算为支付交易提供了拥塞期间的协议级保护机制。\[U305\]
* 稳定币流动性专业化：嵌入式 Stablecoin DEX 和独立 Fee AMM 使稳定币交换和费用转换成为一流的协议关切。\[U306\] \[U304\]
* 智能代理支付：MPP、402 协商、会话/凭证流程、流式支付和 `tempo request` 使机器支付成为具体的开发者界面，而不仅仅是愿景叙述。\[U309\] \[U314\]
* 企业私有执行方向：Zones 为 Tempo 提供了原生隐私/私有执行架构，尽管就绪和信任假设仍需纳入任何建议中。\[U308\]

## Mantle 的优势领域

* EVM 兼容性和迁移：Mantle 明确以以太坊合约和工具的最小修改为目标，而 Tempo 的支付原生变更创造了钱包和原生代币语义差异。\[M-OVERVIEW\] \[M-DEV\] \[U307\]
* 以太坊对齐的 rollup 安全路径：当前 Mantle 文档描述了以太坊 blob DA、ZK 有效性证明、L1 验证和强制纳入机制；公开声明前主网实时状态仍需最终验证。\[M-ARCH\] \[M-TXLIFE\] \[M-DA\] \[M-FTI\]
* 现有流动性和 DeFi 界面：Mantle 在 mETH、cmETH、FBTC、DEX、货币市场、Pendle、奖励和通过 Bungee/SOCKET 的链抽象访问方面具有公开的生态定位。\[M-LIQUIDITY\]
* 标准 bridge 和 token registry：官方 bridge、SDK 存提款流程和 token-list 治理为 Mantle 提供了清晰的以太坊资产引入路径。\[M-BRIDGE\] \[M-SDK\] \[M-TOKENLIST\]
* 公共治理合法性：代币持有者治理、Snapshot 投票、法定人数、资金库托管和核心贡献者指导已有文档且外部可读。\[M-GOV-OVERVIEW\] \[M-GOV-PARAMS\] \[M-GOV-GUIDE\]
* 原生代币对齐：MNT gas 和治理赋予 Mantle 以代币为中心的经济模型；Tempo 为支付用户体验刻意回避了波动性 gas 代币。\[M-NATIVE\] \[M-GOV-PARAMS\] \[U304\]

## 待解问题

以下是 WHI-316 和 WHI-317 的正式"模糊/需要验证"事项。

| 待解问题 | 重要原因 | 负责方 / 使用方 | 证据 / 当前状态 | 下游处理 |
| -- | -- | -- | -- | -- |
| Arsia 之后 Mantle DA/证明实时状态 | 过时的 EigenDA 声明会扭曲架构比较和最终报告。 | WHI-317 最终报告警告；WHI-316 仅在推荐 DA/安全定位时适用 | 当前架构/生命周期文档和 v1.5.4 发布证据指向以太坊 blobs；部分 Mantle 页面仍提及 EigenDA。\[M-ARCH\] \[M-TXLIFE\] \[M-DA\] \[M-ZK\] \[M-ARSIA-GITHUB\] | 在公开声明前，用激活后来源或链/运营商证据验证主网实时配置。 |
| Mantle ZK/证明活跃度和回退行为 | ZK 结算优势取决于提议者可用性和回退操作。 | WHI-317 警告；WHI-316 风险框架 | 文档描述了单一 Succinct Proposer 风险和回退到标准 op-proposer 的 7 天挑战窗口。\[M-ZK\] | 验证监控/SLO 以及回退是否已被使用。 |
| Mantle DEX 排名和稳定币流动性深度 | 支付建议需要真实的流动性深度，而非仅仅是生态定位。 | WHI-316 建议影响 | Mantle 博客确认了 DEX 和流动性叙事，但当前顶级 DEX/TVL/稳定币深度未独立验证。\[M-LIQUIDITY\] | 在推荐稳定币路由或 DEX 策略前运行 DefiLlama/Mantle 仪表板/链上流动性检查。 |
| Mantle 原生隐私/合规/支付原语 | 决定建议是从零开始还是扩展现有原语。 | WHI-316 建议影响；WHI-317 警告 | 官方 Mantle 文档中未验证到与 Zones、TIP-403、MPP、支付通道或 TIP-20 memos 等价的原生功能。\[M-SITEMAP\] \[M-AA\] \[M-DEV\] | 在官方文档中视为缺失；将生态等价物标记为\[需要验证\]。 |
| Tempo T3/TIP 激活冲突 | 影响虚拟地址/增强访问密钥是否可作为实时生产原语推荐。 | WHI-317 警告；WHI-316 依赖项（若使用这些功能） | WHI-313 报告了快速硬分叉进展；`tips.sh` 在 2026-05-04 仍将 TIP-1011、TIP-1022 和 TIP-1038 标记为 Testnet。\[U313\] \[T-TIPS\] | 在最终报告或生产建议前，验证当前主网激活状态。 |
| Tempo Zones 就绪度 | 防止夸大私有结算成熟度。 | WHI-316 风险框架；WHI-317 警告 | WHI-308 确认了区域运营者/排序器、证明模式和生产成熟度方面的明确信任/就绪限制。\[U308\] | 将 Zones 视为战略方向；在称其成熟之前验证证明/运营者/活跃度状态。 |
| Tempo 和 Mantle 合作伙伴/客户生产量 | 合作关系不等于实时支付量或路线图承诺。 | WHI-317 最终报告警告；WHI-316 优先级排定 | WHI-312 和 Mantle 博客提供了合作伙伴/生态信号，而非经验证的生产量。\[U312\] \[M-LIQUIDITY\] | 在直接公开指标、客户参考或链上数据得到验证之前，避免基于量的声明。 |

## WHI-316 输入项

1. 优先考虑可在协议之上推出的 Mantle 建议：稳定币支付 SDK、参考 memo/事件标准、发票/对账辅助工具和托管 paymaster 流程比原生协议变更风险更低。由矩阵行"交易模型/账户抽象"、"稳定币/代币标准"、"费用模型"和"支付工作负载契合度"支撑；上游 WHI-302、WHI-303、WHI-304、WHI-318。\[U302\] \[U303\] \[U304\] \[U318\] \[M-AA\] \[M-DEV\]
2. 将稳定币 gas 抽象视为最高杠杆的 Mantle 支付实验：在考虑协议级多代币 gas 之前，先从赞助交易/paymasters 和费用估算用户体验入手。由矩阵行"费用模型/gas 代币设计"和"交易模型/账户抽象"支撑；上游 WHI-304。\[U304\] \[M-AA\] \[M-ARSIA\]
3. 通过改善注册表元数据、bridge 用户体验、代币验证和标准支付代币列表来加强 Mantle 稳定币引入；这直接映射到 Tempo 的资产可读性经验，无需嵌入式代币标准。由矩阵行"Bridge / Ramp / Token Registry"支撑；上游 WHI-319。\[U319\] \[M-BRIDGE\] \[M-SDK\] \[M-TOKENLIST\]
4. 考虑为 Mantle API 和 agent 制定类 MPP 应用标准：HTTP 402 协商、一次性支付、会话账单和流式凭证可在协议变更之前通过 ERC-20 转账和智能账户进行原型设计。由矩阵行"MPP / agent 支付"支撑；上游 WHI-309。\[U309\] \[M-AA\] \[M-DEV\]
5. 不要在没有采用证据的情况下推荐 Mantle 嵌入式 DEX 或原生 AA 克隆。更安全的路径是官方稳定币路由/流动性接口、SDK 支持以及与现有 DEX/paymasters 的合作关系。由矩阵行"DEX / 流动性 / 资产引入"和"交易模型/账户抽象"支撑；上游 WHI-306 和 WHI-319。\[U306\] \[U319\] \[M-LIQUIDITY\] \[M-DEV\]
6. 将隐私/合规定位为企业探索方向，而非立即的协议承诺：在提议类似 Zones 的 Mantle 功能之前，验证实际客户需求、生态提供商和监管要求。由矩阵行"隐私/企业执行"和"合规层"支撑；上游 WHI-308 和 WHI-311。\[U308\] \[U311\] \[M-SITEMAP\]
7. 清晰阐明核心 WHI-316 权衡：Tempo 最重要的经验是支付专用协议集成；Mantle 最重要的约束是 EVM 兼容性、rollup 安全对齐、治理流程和现有流动性生态系统。由矩阵行"链定位"、"支付工作负载契合度"、"治理"和"生态系统"支撑；上游 WHI-318 和 WHI-319。\[U318\] \[U319\] \[M-OVERVIEW\] \[M-GOV-PARAMS\] \[M-LIQUIDITY\]
