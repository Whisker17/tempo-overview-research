## 执行摘要

本文档是 WHI-315、WHI-316 和 WHI-317 的横向对比输入材料。它补充了 Tempo 与 Mantle 的深度对比分析，并不预先决定 WHI-316 的策略方向。数据来源截止日期：2026-05-04。

在本组对比中，Tempo 是支付专业化程度最高的设计：一条 EVM 兼容但在实质上经过深度改造的 L1，其协议层面围绕稳定币费用、TIP-20 代币行为、原生账户用户体验、支付通道区块空间、合规钩子以及内置稳定币兑换进行了系统性设计。Base 是 EVM/通用用途及市场进入策略方面最强的参照基准：它在保持 OP Stack/Ethereum 兼容性的同时，通过 200ms Flashblocks 和账户层 USDC 支付流程来缩短用户感知延迟。Mantle 最适合被理解为一条以 Ethereum 为对齐目标、以 MNT 支付 gas 的 L2，正在经历 OP Stack 对齐、Ethereum blob DA 以及 ZK 有效性证明架构的演进；当前官方文档中尚未体现与 Tempo 同等的协议原生支付原语。Solana 是非 EVM 高性能方向上最强的参照链：其账户模型、sBPF/SVM 执行环境、承诺语义、SPL/Token-2022 特性以及成熟的代币程序生态系统，使其在性能与资产可编程性方面具有重要的参考价值，但 SOL 费用和非 EVM 的开发体验是实质性的差异。

Mantle 的实践启示并不是"复制 Tempo"。Mantle 可以最快地借鉴 Base 风格的账户/paymaster 用户体验，谨慎地借鉴 Solana 风格的竞争隔离概念，并在符合 MNT-gas L2 经济模型的前提下，有选择地借鉴 Tempo 风格的支付原语。协议原生稳定币 gas 和确定性 L1 BFT 最终性，是 Mantle 在不改变链的根本定位的情况下最难以借鉴的部分。

## 来源映射 / 来源注册表

本节为来源映射与来源注册表。除特别注明外，所有来源均为官方或权威来源。"本地代码"指 `/Users/whisker/Work/src/networks/tempo/tempo`，用于核实 Tempo 实现层面的声明。

| \# | URL | 链 | 描述 | 提取的关键数据 |
| -- | -- | -- | -- | -- |
| 1 | [https://docs.tempo.xyz/llms.txt](<https://docs.tempo.xyz/llms.txt>) | Tempo | 当前 Tempo 文档索引。 | 协议、交易、费用、TIP-20、TIP-403、区块空间、DEX、zones、支付和 SDK 页面的文档映射。 |
| 2 | [https://docs.tempo.xyz/protocol/blockspace/consensus](<https://docs.tempo.xyz/protocol/blockspace/consensus>) | Tempo | 共识与最终性文档。 | Simplex BFT/Commonware 框架以及确定性亚秒级最终性声明。 |
| 3 | [https://docs.tempo.xyz/protocol/blockspace/payment-lane-specification](<https://docs.tempo.xyz/protocol/blockspace/payment-lane-specification>) | Tempo | Payment Lane 规范。 | 专用/优先支付的区块空间及非支付 gas 限制。 |
| 4 | [https://docs.tempo.xyz/protocol/transactions/spec-tempo-transaction](<https://docs.tempo.xyz/protocol/transactions/spec-tempo-transaction>) | Tempo | Tempo 交易规范。 | EIP-2718 Tempo Tx、WebAuthn/P256、交易赞助、批量交易、可并行 nonce。 |
| 5 | 本地代码：`crates/primitives/src/transaction/tempo_transaction.rs` | Tempo | Tempo 交易实现。 | `TEMPO_TX_TYPE_ID = 0x76`、过期 nonce key、fee-payer 签名、valid-before/valid-after 字段。 |
| 6 | [https://docs.tempo.xyz/protocol/fees/spec-fee](<https://docs.tempo.xyz/protocol/fees/spec-fee>) 和 [https://docs.tempo.xyz/protocol/fees/spec-fee-amm](<https://docs.tempo.xyz/protocol/fees/spec-fee-amm>) | Tempo | 费用系统与 Fee AMM 规范。 | 稳定币费用支付、FeeManager/Fee AMM 转换、验证者支付偏好、交易赞助。 |
| 7 | 本地代码：`crates/chainspec/src/constants.rs`、`crates/chainspec/src/spec.rs` | Tempo | 基础费用实现。 | 硬分叉固定基础费用常量；`next_block_base_fee` 使用硬分叉基础费用而非 EIP-1559 父区块调整机制。 |
| 8 | [https://docs.tempo.xyz/protocol/tip20/spec](<https://docs.tempo.xyz/protocol/tip20/spec>) 和 [https://docs.tempo.xyz/protocol/tip20/overview](<https://docs.tempo.xyz/protocol/tip20/overview>) | Tempo | TIP-20 文档。 | 原生稳定币代币标准、备注、奖励、策略集成、费用兼容性。 |
| 9 | [https://docs.tempo.xyz/protocol/tip403/overview](<https://docs.tempo.xyz/protocol/tip403/overview>) 和 [https://docs.tempo.xyz/protocol/tip403/spec](<https://docs.tempo.xyz/protocol/tip403/spec>) | Tempo | TIP-403 文档。 | 用于白名单/黑名单式访问控制的共享策略注册表。 |
| 10 | [https://docs.tempo.xyz/protocol/exchange/spec](<https://docs.tempo.xyz/protocol/exchange/spec>) | Tempo | Stablecoin DEX 规范。 | 内置稳定币 DEX、价格-时间优先订单簿、flip orders、多跳路由。 |
| 11 | [https://docs.tempo.xyz/quickstart/evm-compatibility](<https://docs.tempo.xyz/quickstart/evm-compatibility>) 和本地代码 `crates/revm/src/handler.rs` | Tempo | EVM 差异与本地 EVM 行为。 | 部分 EVM 兼容性、无原生 value 语义、修改后的费用/代币行为。 |
| 12 | [https://docs.base.org/llms.txt](<https://docs.base.org/llms.txt>) | Base | 当前 Base 文档索引。 | Base Chain、Base Account、Flashblocks、网络费用、最终性、安全、RPC、账户用户体验的文档映射。 |
| 13 | [https://docs.base.org/base-chain/flashblocks/overview](<https://docs.base.org/base-chain/flashblocks/overview>) | Base | Flashblocks 概述。 | 200ms 增量状态更新，每 2s 区块包含 10 个 Flashblocks，预确认语义。 |
| 14 | [https://docs.base.org/base-chain/network-information/transaction-finality](<https://docs.base.org/base-chain/network-information/transaction-finality>) | Base | 交易最终性文档。 | \~200ms Flashblock 打包、\~2s L2 打包、\~2m L1 批次打包、\~20m L1 批次最终性、7 天提款期。 |
| 15 | [https://docs.base.org/base-chain/network-information/network-fees](<https://docs.base.org/base-chain/network-information/network-fees>) | Base | Base 费用文档。 | L2 执行费用 + L1 安全费用、OP Stack EIP-1559、最低基础费用、费用参数。 |
| 16 | [https://docs.base.org/base-chain/specs/protocol/overview](<https://docs.base.org/base-chain/specs/protocol/overview>) | Base | Base 协议概述。 | OP Stack/Ethereum rollup 框架、单一活跃排序器、Reth/op-reth 执行层参考。 |
| 17 | [https://docs.base.org/base-chain/security/security-council](<https://docs.base.org/base-chain/security/security-council>) 和 [https://docs.base.org/base-chain/specs/protocol/fault-proof/stage-one/index](<https://docs.base.org/base-chain/specs/protocol/fault-proof/stage-one/index>) | Base | 安全/欺诈证明文档。 | Stage 1 状态、无需许可的欺诈证明、升级治理/安全委员会。 |
| 18 | [https://docs.base.org/base-account/overview/what-is-base-account](<https://docs.base.org/base-account/overview/what-is-base-account>) | Base | Base Account 概述。 | ERC-4337 智能钱包、passkeys、一键 USDC 支付、多链支持。 |
| 19 | [https://docs.base.org/base-account/improve-ux/sponsor-gas/erc20-paymasters](<https://docs.base.org/base-account/improve-ux/sponsor-gas/erc20-paymasters>) | Base | ERC-20 paymaster 文档。 | 通过 paymasters 使用 ERC-20 支付 gas（包括 USDC）；属于账户/paymaster 层，非协议原生 gas。 |
| 20 | [https://docs.base.org/base-account/guides/accept-recurring-payments](<https://docs.base.org/base-account/guides/accept-recurring-payments>) | Base | 定期支付文档。 | Base Subscriptions、Spend Permissions、自动 USDC 支付；账户/应用层面宣称无商户手续费/即时结算。 |
| 21 | [https://docs.mantle.xyz/llms.txt](<https://docs.mantle.xyz/llms.txt>) | Mantle | 当前 Mantle 文档索引。 | Mantle v2 架构、OP Succinct、DA 迁移、Arsia 费用模型、Quick Access、APIs、AA 的文档映射。 |
| 22 | [https://docs.mantle.xyz/network/system-information/architecture.md](<https://docs.mantle.xyz/network/system-information/architecture.md>) | Mantle | Mantle v2 架构。 | ZK 有效性证明架构、排序器、op-batcher、Ethereum blobs、Succinct proposer、私有交易池。 |
| 23 | [https://docs.mantle.xyz/network/system-information/transaction-lifecycle.md](<https://docs.mantle.xyz/network/system-information/transaction-lifecycle.md>) | Mantle | 交易生命周期。 | 排序器执行、批量打包、DA 发布、证明生成、最终化流程。 |
| 24 | [https://docs.mantle.xyz/network/introduction/updated-notices/migration-of-data-availability-to-ethereum-blobs.md](<https://docs.mantle.xyz/network/introduction/updated-notices/migration-of-data-availability-to-ethereum-blobs.md>) | Mantle | DA 迁移公告。 | 从 EigenDA/Validium 式 DA 向 Ethereum blobs/标准 ZK Rollup 框架迁移；当前状态 \[需核实\]。 |
| 25 | [https://docs.mantle.xyz/network/introduction/updated-notices/mantle-op-succinct-mainnet-upgrade-and-withdrawal-period-transition.md](<https://docs.mantle.xyz/network/introduction/updated-notices/mantle-op-succinct-mainnet-upgrade-and-withdrawal-period-transition.md>) | Mantle | OP Succinct 过渡公告。 | ZK 有效性过渡、桥接提款期从 7 天缩短至 12 小时框架；当前状态 \[需核实\]。 |
| 26 | [https://docs.mantle.xyz/network/introduction/updated-notices/arsia-upgrade-mantles-new-fee-model-and-op-stack-alignment.md](<https://docs.mantle.xyz/network/introduction/updated-notices/arsia-upgrade-mantles-new-fee-model-and-op-stack-alignment.md>) | Mantle | Arsia 升级文档。 | L2 执行费 + L1 数据费 + 运营商费，动态 EIP-1559，DA 感知区块大小，`eth_estimateTotalFee`。 |
| 27 | [https://docs.mantle.xyz/network/for-developers/quick-access.md](<https://docs.mantle.xyz/network/for-developers/quick-access.md>) | Mantle | Quick Access。 | 主网 RPC、chain ID 5000、MNT 代币符号、桥接/代币列表权威来源。 |
| 28 | [https://docs.mantle.xyz/network/for-developers/resources-and-tooling/mantle-api.md](<https://docs.mantle.xyz/network/for-developers/resources-and-tooling/mantle-api.md>) | Mantle | Mantle API 文档。 | Ethereum JSON-RPC 兼容性、自定义方法、不支持的节点钱包方法。 |
| 29 | [https://docs.mantle.xyz/network/for-developers/resources-and-tooling/account-abstraction.md](<https://docs.mantle.xyz/network/for-developers/resources-and-tooling/account-abstraction.md>) | Mantle | 账户抽象工具页面。 | 通过 Etherspot 和 Particle 记录的 AA 支持，非协议原生 AA。 |
| 30 | [https://solana.com/docs/core/accounts](<https://solana.com/docs/core/accounts>) | Solana | 账户文档。 | 账户字段、32 字节地址、所有权/修改规则、租金。 |
| 31 | [https://solana.com/docs/core/transactions](<https://solana.com/docs/core/transactions>) | Solana | 交易文档。 | 原子指令集合、签名、recent blockhash、1,232 字节交易大小、150 slot blockhash 过期。 |
| 32 | [https://solana.com/docs/core/programs](<https://solana.com/docs/core/programs>) | Solana | Programs 文档。 | 可执行 sBPF program 账户、无状态程序、可变状态存储在数据账户中。 |
| 33 | [https://solana.com/docs/core/fees](<https://solana.com/docs/core/fees>) 和 [https://solana.com/docs/core/fees/compute-budget](<https://solana.com/docs/core/fees/compute-budget>) | Solana | 费用与计算预算文档。 | SOL 费用、每签名 5,000 lamports、优先费用公式、CU 与区块/账户限制。 |
| 34 | [https://solana.com/docs/tokens](<https://solana.com/docs/tokens>) 和 [https://solana.com/docs/tokens/extensions](<https://solana.com/docs/tokens/extensions>) | Solana | Token 与 Token Extensions 文档。 | SPL Token、Token-2022 扩展，包括转账费用、机密转账、备注转账、默认账户状态、转账钩子、永久委托、可暂停等。 |
| 35 | [https://spl.solana.com/memo](<https://spl.solana.com/memo>) | Solana | Memo Program 文档。 | UTF-8 备注验证与签名者验证/日志记录。 |
| 36 | [https://solana.com/docs/rpc](<https://solana.com/docs/rpc>) | Solana | RPC 概述。 | processed/confirmed/finalized 承诺定义。 |
| 37 | [https://docs.anza.xyz/consensus/commitments](<https://docs.anza.xyz/consensus/commitments>) | Solana | Anza 承诺状态。 | finalized 要求 66%+ 质押投票加上目标区块之上 31+ 个已确认区块。 |
| 38 | [https://docs.anza.xyz/consensus/fork-generation](<https://docs.anza.xyz/consensus/fork-generation>) 和 [https://solana.com/docs/references/terminology](<https://solana.com/docs/references/terminology>) | Solana | 分叉生成与术语。 | PoH/leader/fork 模型、投票、最终性/root 术语。 |

## 四链对比矩阵

| 维度 | Tempo | Base | Mantle | Solana |
| -- | -- | -- | -- | -- |
| 架构 / 执行模型 | 支付专业化 L1，基于 EVM/revm/Reth 并进行协议扩展：Tempo Transaction、TIP-20 预编译、FeeManager/Fee AMM、Stablecoin DEX、payment-lane 区块空间。已通过文档和本地代码验证。 | Ethereum L2 / OP Stack rollup，高度 EVM 兼容；Flashblocks 基础设施叠加在排序器路径上，执行层保持 Ethereum 风格。 | Ethereum L2 / OP Stack 衍生的 Mantle v2 架构。文档描述了 ZK 有效性证明架构、Ethereum blobs、排序器 + op-batcher + Mantle-Succinct-Proposer。各迁移步骤的当前部署状态 \[需核实\]。 | 高性能 L1，采用 SVM/sBPF programs。状态以账户为单位；programs 是可执行账户；运行时并行性依赖于显式账户访问和锁定。 |
| 共识 / 最终性 | 通过 Commonware 实现 Simplex BFT，文档声明确定性亚秒级最终性。本地代码验证了共识/header 字段，但未验证线上验证者性能。当前验证者集合和最终性分布情况 \[需核实\]。 | 通过 Flashblocks 在 \~200ms 内实现排序器预确认；L2 区块打包 \~2s；L1 批次打包 \~2m；Ethereum 已最终化批次 \~20m；在欺诈证明流程下提款至 Ethereum 仍需 7 天。Flashblock 打包不等同于 L1 确定性 BFT 最终性。 | Rollup 最终性依赖于排序器打包、Ethereum DA 发布、ZK 证明提交/验证以及桥接规则。官方文档描述了 OP Succinct/ZK 有效性和过渡后 12 小时提款目标，但当前生产状态应通过链上/发布记录核实。 | PoH/leader schedule 与质押加权投票及承诺。`processed` 可能回滚，`confirmed` 拥有 >2/3 质押投票，`finalized` 达到最大锁定；Anza 文档规定目标区块之上 31+ 个已确认区块方可 finalized。确切的实际最终性延迟 \[需核实\]。 |
| 账户 / 交易模型 | EVM 账户表面，但交易路径经过实质性改动。Tempo Tx 类型在本地代码中为 `0x76`，支持 fee-payer 签名、WebAuthn/P256/passkeys、批量交易、valid-before/valid-after 以及过期 nonces。原生 value 转账在修改后的 EVM 路径中被拒绝/归零。 | 标准 Ethereum 交易/账户模型，加上通过 Base Account 实现的 ERC-4337 智能钱包层。Flashblocks 改变感知打包延迟，但不改变核心 Ethereum 账户语义。 | Ethereum 账户/交易模型和签名原始交易。Mantle 文档称节点共享 Ethereum JSON-RPC API，包含自定义方法和被屏蔽的节点钱包方法（如 `eth_sendTransaction`）。AA 通过 Etherspot/Particle 记录，而非协议原生 AA。 | 以账户为中心的交易模型：交易包含指令、签名、recent blockhash 和显式账户地址；所有指令均为原子执行。Blockhash 有效期为 150 slots；交易最大大小为 1,232 字节。 |
| 费用模型 | 通过 TIP-20 fee tokens 和 FeeManager/Fee AMM 实现稳定币原生费用。本地代码显示基础费用使用硬分叉固定常量，而非标准 EIP-1559 动态基础费用。费用转换中的流动性可用性是协议层面的关注点。 | ETH 计价的 L2 成本：L2 执行费用 + L1 安全费用。OP Stack EIP-1559 参数和最低基础费用均有文档记录。ERC-20 gas 支付通过 Base Account/paymasters 实现，非协议原生 gas。 | MNT gas。Arsia 文档描述了 L2 执行费 + L1 数据费 + 运营商费、动态 EIP-1559 参数、DA 足迹感知区块大小以及 `eth_estimateTotalFee`。主网激活状态应对照发布/链上记录确认。 | 费用以 SOL 支付。基础费用为每签名 5,000 lamports，燃烧/验证者分成，另有可选的基于计算单元价格和限制的优先费用，支付给验证者。 |
| 代币 / 资产模型 | TIP-20 是以稳定币为优先的原生代币标准，具备备注、奖励、费用支付兼容性、合规/策略钩子、虚拟地址和 DEX 报价代币行为。在同等意义上没有类似 Ethereum 的原生 ETH value 代币语义。 | 标准 ERC-20/721/1155 EVM 资产模型；USDC 支付用户体验通过 Base Account 和 Pay/Subscriptions 在账户/应用层实现。网络货币为 ETH。 | 标准 ERC-20 风格 EVM 模型，MNT 作为原生 gas 代币，官方桥接代币列表映射。在当前文档中未发现 Mantle 原生的 TIP-20 同等稳定币标准。 | SPL Token 和 Token-2022 模型。Token-2022 支持可映射至支付/合规需求的扩展：转账费用、机密转账、默认账户状态、备注转账、转账钩子、永久委托、可暂停等。 |
| 支付适用性 | 最高原生适配性。费用、备注、赞助、批量交易、过期 nonces、虚拟地址、机器支付、Stablecoin DEX 和 TIP-403 直接针对支付工作负载设计。 | 通过 Coinbase 分发、Base Account、USDC 一键支付、订阅、paymasters 和 Flashblocks 实现强大的用户/渠道适配性。协议层仍为通用目的 ETH-gas OP Stack L2。 | 当前协议适配性中等：低成本 EVM L2、MNT 生态系统、桥接/代币列表、EVM 工具链，以及不断改进的费用模型。未发现已验证的支付通道、原生稳定币费用、协议备注或合规注册表同等功能。 | 强大的吞吐量和代币程序适配性，尤其适合低成本转账和成熟的稳定币生态系统，但 SOL 费用要求和非 EVM 账户模型对 EVM 原生团队的结账/入门增加了摩擦。 |
| 稳定币支持 | 核心设计目标：TIP-20 稳定币、稳定币费用支付、Stablecoin DEX、MPP、发行文档以及多稳定币 FX/费用。 | USDC 在账户/应用层得到良好支持。Base Account 文档强调一键 USDC 支付和订阅，但在没有 paymaster 抽象的情况下链 gas 仍为 ETH。 | 支持通过桥接/原生 ERC-20 稳定币作为 EVM 资产，但未验证链原生稳定币 gas 模型。mRWA/稳定币合规方法 \[需核实\]。 | SPL/Token-2022 稳定币是代币程序的一等资产；USDC 示例和生态系统支持已成熟。费用仍为 SOL。 |
| 合规 / 企业就绪性 | TIP-403 策略注册表和 TIP-20 策略集成是面向受监管发行者的协议可见钩子；Tempo 文档还列出了合规/安全生态系统合作伙伴。生产状态和发行者采用情况 \[需核实\]。 | 强大的 Coinbase 分发、Base Account 身份/个人资料功能、成熟的 EVM 工具链，以及安全委员会/治理文档。合规原语位于应用/账户层，非代币标准原生。 | 官方文档展示了桥接/代币列表流程、AA 提供商、审计以及 ZK/DA 安全迁移。在官方文档中未发现可与 TIP-403 媲美的 Mantle mRWA 合规机制；标记为 \[需核实\]。 | Token-2022 扩展提供了可配置的发行者控制以及类隐私/合规原语，但策略选择是代币程序/应用设计层面的决定，而非单一共享合规注册表。 |
| 生态系统与市场进入策略 | 生态系统处于起步阶段，支付优先定位，文档中有 Stripe/Tempo/Machine Payments 叙事；文档之外的当前实际采用情况 \[需核实\]。 | 强大的加密消费者分发和 Ethereum 开发者延续性：Coinbase/Base Account/Base App、EVM 工具链、OP Stack、USDC 流程。 | EVM 开发者熟悉度、MNT 代币/经济生态系统、桥接/代币列表、Bybit 相邻市场准入 \[运营商/GTM 具体声明需核实\]，以及活跃的 v2 协议升级。 | 庞大的非 EVM 生态系统、成熟的钱包/交易所/DeFi/支付、Anchor/Solana 工具链以及性能声誉。具体 GTM 声明未在此处深入研究。 |
| 开发者体验 | 熟悉的 Solidity/Foundry/Viem 入口，但具有非标准 EVM 行为、新交易类型、fee-token 语义、预编译和 SDK 特定路径。最适合愿意集成 Tempo 特定原语的支付应用。 | 最佳 EVM 延续性。现有 Ethereum 工具链可用，加上 Base Account SDK 和支持 Flashblocks 的 RPC 接口。 | 强大的 EVM 延续性，具有 Mantle 特定费用估算和 RPC 差异。开发者文档警告了速率限制、不支持的方法和 Mantle 特定 API。 | 成熟但不同的技术栈：Rust/Anchor/sBPF、账户约束、计算预算、PDAs、显式账户。对 Solana 原生团队来说很强大，但对纯 EVM 团队切换成本很高。 |
| 去中心化 / 信任假设 | L1 BFT，根据上游研究初始为有许可/机构化的验证者方向；当前验证者集合、许可状态和无许可路线图在最终报告前需要来源更新。\[需核实\] | 单一活跃排序器/预确认信任，加上 Ethereum 结算/欺诈证明治理。文档描述了 Stage 1 状态和安全委员会/治理假设。 | 排序器/运营商信任加上 Ethereum DA/proof 合约和升级治理。ZK 有效性（若已激活）可减少部分挑战假设，但当前激活状态和桥接延迟状态需要核实。 | L1 验证者集合/质押加权共识，包含分叉、leaders 和承诺级别。信任假设包括质押分布、验证者/客户端多样性以及 RPC 提供商质量。 |
| Mantle 可实际借鉴的内容 | 稳定币备注、虚拟地址存款归因、费用赞助、支付通道策略、发行者策略注册表。较难借鉴：稳定币原生 gas 和 L1 BFT 最终性，因为它们与 MNT-gas L2 定位存在冲突。 | 近期借鉴适配性最高：类似 Base Account 的智能钱包/支付用户体验、paymaster 资助的 ERC-20 gas、订阅流程、与 Mantle 排序器栈兼容的类 Flashblocks 预确认。 | 延伸现有 Mantle 方向：Arsia 总费用 API、OP Stack 对齐、ZK 有效性证明传递、桥接/代币列表开发者体验。在协议硬分叉之前添加支付专用 SDK/应用原语。 | 借鉴概念，而非架构：显式账户锁定/拥塞隔离、代币扩展模式、备注/日志约定、计算预算透明度。完整的 SVM 模型对 Mantle 来说不现实，因为会放弃 EVM 兼容性。 |

## 逐链设计精要

### Tempo

Tempo 的本质是"支付即协议语义"。其设计并非仅仅在一条低成本链上托管 ERC-20 转账，而是围绕稳定币支付需求改造了交易类型、费用代币模型、代币标准、区块空间策略、DEX 以及合规钩子。

关键设计要点：

* L1 架构，声称具备 Simplex BFT 确定性最终性，使用基于 Reth/revm 的实现组件。
* Tempo Transaction 是一种 EIP-2718 交易类型。本地代码验证了类型 ID `0x76`、fee-payer 签名、过期 nonce 支持以及时间窗口字段。
* 费用通过 TIP-20 稳定币支付，经由 FeeManager/Fee AMM 转换并按验证者支付偏好处理，而非标准的 ETH/MNT/SOL gas 代币模型。
* TIP-20 扩展了类 ERC-20 的支付行为，增加了 32 字节备注、奖励、策略集成和费用兼容性。
* TIP-403 为受监管/受控稳定币提供共享转账策略基础设施。
* Stablecoin DEX 是内置的协议基础设施，具有价格-时间优先订单簿/flip order/多跳机制。
* EVM 兼容性实用但不完整。本地代码确认非零交易 value 在相关路径中被拒绝，因此"EVM 兼容"不应等同于"Ethereum 等价"。

风险与注意事项：

* 确切的线上最终性分布、验证者集合去中心化程度以及当前许可状态 \[需核实\]。
* TIP 状态和硬分叉激活状态应在 WHI-317 最终报告冻结前刷新。
* 费用转换的流动性假设和 Stablecoin DEX 深度 \[需核实\]。

### Base

Base 的本质是"通用 Ethereum 兼容性加消费者级账户用户体验"。它不围绕稳定币重构协议，而是保持 OP Stack/Ethereum 语义，将支付用户体验转移到账户、paymaster、钱包和应用层。

关键设计要点：

* OP Stack/Ethereum L2，具备 rollup 最终性阶段和 Flashblocks 排序器预确认。
* Flashblocks 在标准 2s 区块间隔内流式传输 200ms 增量状态更新；这是预确认，不等同于 Tempo 的 BFT 最终性。
* 费用为 ETH 计价的 L2 执行成本 + L1 安全成本，采用 OP Stack EIP-1559 参数和最低基础费用。
* Base Account 是 ERC-4337 智能钱包基础设施，具备 passkeys、一键 USDC 支付和多链支持。
* ERC-20 gas 支付通过 paymasters 实现（包括 USDC），但这是账户/paymaster 层的抽象。
* 定期支付通过 Base Subscriptions/Spend Permissions 实现，在应用/账户层进行 USDC 结算。

风险与注意事项：

* Flashblock 重组/预确认行为不应与确定性 L1 最终性进行过度类比。
* Base 的企业/合规故事在 Coinbase/账户/产品层面很强，但在所审查的来源中并没有协议原生的 TIP-403 同等物。

### Mantle

Mantle 的本质是"EVM 兼容的 MNT-gas L2，具备 OP Stack 对齐和 ZK 有效性迁移路径"。其当前差异化优势不在于支付原生语义，而在于 Ethereum 对齐、MNT 生态系统经济学以及模块化/证明升级路径。

关键设计要点：

* Mantle v2 文档描述了排序器排序、rollup 区块生产、`op-batcher` 发布至 Ethereum blobs，以及 `Mantle-Succinct-Proposer` 提交 ZK 有效性证明。
* 交易生命周期是 rollup 原生的：用户交易 -> 排序器/op-geth 执行 -> 批次/DA -> 证明 -> L1 验证/最终化。
* 官方公告描述了 DA 向 Ethereum blobs 的迁移以及 OP Succinct 提款期变更；措辞混合了未来过渡公告和当前架构文档，因此当前主网激活状态 \[需核实\]。
* Arsia 引入了三部分费用模型：L2 执行费 + L1 数据费 + 运营商费、动态 EIP-1559 参数以及 `eth_estimateTotalFee`。
* 主网网络详情列出 chain ID 5000 和 MNT 代币符号。
* Mantle 文档称 API 共享 Ethereum JSON-RPC 实现，具有 Mantle 特定方法和不支持的节点钱包方法。
* 账户抽象通过 Etherspot 和 Particle 记录，非协议原生 AA。

风险与注意事项：

* Ethereum blob DA 迁移、OP Succinct 证明流程以及 12 小时提款期的当前生产状态，必须在 WHI-317 前通过链上合约/发布记录核实。
* 所审查的官方来源中均未显示 Mantle 原生稳定币 gas、支付通道、转账备注标准、Stablecoin DEX 或类 TIP-403 共享合规注册表。
* Mantle mRWA 合规方法仍 \[需核实\]。

### Solana

Solana 的本质是"具有显式状态访问和可编程资产账户的自定义高性能 L1"。它不是 EVM 链，但在吞吐量、账户竞争、代币程序特性设计以及支付友好原语方面是有价值的参照。

关键设计要点：

* 账户是基本状态单元，以 32 字节地址为键，包含 lamports/data/owner/executable/rent 字段。
* 交易包含指令、签名、recent blockhash 和显式账户地址；执行是原子的，交易大小上限为 1,232 字节。
* Programs 是可执行的 sBPF 账户，无状态；可变状态存在于独立的数据账户中。
* 费用以 SOL 支付：每签名 5,000 lamports，加上基于计算单元价格和限制的可选优先费用。
* Token Extensions / Token-2022 提供了与支付和类合规行为相关的丰富代币级控制。
* Memo Program 验证 UTF-8 备注和签名者批准/日志，提供官方备注约定，但不等同于 TIP-20 原生备注语义。
* 承诺级别为 processed/confirmed/finalized；Anza 文档规定 finalized 需要 66%+ 质押投票和目标区块之上 31+ 个已确认区块。

风险与注意事项：

* 当前 Solana 的实际最终性时间应 \[需核实\]；本文档避免将"\~400ms 最终性"视为有来源的当前事实。
* "本地费用市场"应谨慎使用。获取的官方文档支持计算预算/账户锁定/资源限制的事实；精确的当前协议本地化费用市场描述需要专项来源调研。

## 创新分析

| 创新维度 | Tempo 方法 | Base 方法 | Mantle 方法 | Solana 方法 | 更适合支付场景 | 更适合通用场景 | 证据来源 |
| -- | -- | -- | -- | -- | -- | -- | -- |
| 账户抽象 | 协议原生 Tempo Transaction，支持 passkeys/WebAuthn/P256、赞助、批量交易、fee payer 签名和访问密钥风格流程。 | 通过 Base Account 实现 ERC-4337 智能钱包层；passkeys 和一键 USDC 支付位于协议之上。 | 当前文档中通过 Etherspot/Particle 实现第三方 ERC-4337 风格工具；未发现协议原生 AA。 | program/account 模型支持自定义签名/控制模式、PDAs 和程序化所有权，但不是 ERC-4337 风格的账户用户体验。 | Tempo 适合协议原生支付 AA；Base 适合生产就绪的 EVM 结账用户体验。 | Base，因为它在保持标准 EVM/账户语义的同时增加了智能钱包用户体验。 | Tempo Tx 文档/本地代码；Base Account 文档；Mantle AA 文档；Solana 账户/programs 文档。 |
| Nonce 模型 | Tempo Tx 支持过期 nonce key/时间窗口语义；本地代码验证了过期 nonce 常量和 valid-before/valid-after 字段。 | 协议层面标准 Ethereum nonce 模型；AA 可以抽象用户体验但不改变 L2 协议 nonces。 | 文档中使用标准 Ethereum 风格签名交易模型；未发现原生并行/过期 nonce 原语。 | 交易使用 recent blockhash 有效性和显式账户；并发性来自账户访问/锁定模型而非 Ethereum nonce 排序。 | Tempo 适合支付并发性和定时/过期支付流程。 | Solana 适合应用可管理显式账户访问的高吞吐量自定义执行；Base/Mantle 适合 EVM 熟悉度。 | Tempo 本地代码；Base/Mantle JSON-RPC/EVM 文档；Solana 交易/账户文档。 |
| Gas 代币 / 费用抽象 | 通过 FeeManager/Fee AMM 以支持的 TIP-20 稳定币支付费用；在用户侧模型中无需单独的原生 gas 代币。 | ETH 是协议 gas；ERC-20/USDC gas 支付可通过 Base Account/paymasters 处理。 | MNT 是 gas 代币；Arsia 引入了改进的费用核算，但非稳定币原生 gas。 | 需要 SOL 支付交易费用。 | Tempo，因为稳定币 gas 与稳定币支付直接匹配。Base 在 paymasters 可用时也很强。 | Base/Mantle 适合标准 EVM 经济学；Solana 适合原生 SOL 资源定价。 | Tempo 费用文档/本地基础费用代码；Base 网络费用/paymaster 文档；Mantle 费用/quick access 文档；Solana 费用文档。 |
| 区块空间 / 拥塞隔离 | Payment Lane 在规范中保留/优先化支付类别区块空间并限制非支付 gas；线上行为 \[需核实\]。 | Flashblocks 通过 200ms 预确认减少感知延迟，但区块空间仍为通用目的。 | Arsia 改进了动态费用/建模；文档中未发现支付专用通道。 | 显式账户访问、计算预算和账户/资源限制支持高并行性和热账户竞争可见性；精确的本地费用市场机制 \[需核实\]。 | 如 Payment Lane 按设计运行，Tempo 最佳；Solana 适合独立账户高吞吐量转账。 | Base/Mantle 适合通用 EVM 应用；Solana 适合非 EVM 高吞吐量应用。 | Tempo 区块空间文档/本地 header 字段；Base Flashblocks 文档；Mantle Arsia 文档；Solana 费用/计算/账户文档。 |
| 代币标准 | TIP-20 以稳定币为优先的标准，具备备注、费用兼容性、策略集成、奖励、虚拟地址流程。 | ERC-20 标准加上 Base Account/USDC 支付产品层。 | ERC-20 风格资产，具有 Mantle 桥接/代币列表流程；未发现原生支付代币标准。 | SPL Token / Token-2022，具有转账费用、机密转账、备注转账、默认账户状态、转账钩子、永久委托、可暂停等扩展。 | Tempo 适合稳定币支付/对账；Solana Token-2022 适合灵活的发行者控制。 | Base/Mantle 适合 EVM 生态系统兼容性；Solana 适合非 EVM 代币程序灵活性。 | TIP-20 文档；Base Account/支付文档；Mantle Quick Access/代币列表文档；Solana 代币/扩展文档。 |
| 合规 / 发行者控制 | TIP-403 共享策略注册表和 TIP-20 策略集成在协议层可见。生产采用情况 \[需核实\]。 | 合规控制在应用/代币/账户层；所审查来源中未发现协议原生共享策略注册表。 | mRWA/合规机制仍 \[需核实\]；官方网络文档中未发现 TIP-403 同等物。 | Token-2022 扩展可实现发行者控制、转账钩子、默认状态、永久委托、暂停和机密转账模式。 | Tempo 适合已确认生产状态的共享稳定币发行者策略；Solana 适合灵活的代币级发行者控制。 | Base/Mantle 适合广泛 EVM 应用兼容性；Solana 适合自定义代币行为为核心的场景。 | TIP-403/TIP-20 文档；Base Account 文档；Mantle 文档缺口；Solana Token Extensions 文档。 |
| 支付基础设施 | 稳定币费用、TIP-20 备注、虚拟地址、MPP、内置 Stablecoin DEX、Fee AMM、访问密钥、payment-lane 区块空间。 | Base Account、Base Pay/Subscriptions、Spend Permissions、ERC-20 paymasters、USDC 流程、Flashblocks 预确认。 | EVM L2、MNT gas、桥接/代币列表、AA 提供商、费用估算；未发现原生稳定币支付栈。 | SPL/Token-2022 资产、Memo Program、低成本转账、高性能账户模型；获取的来源中未发现官方 MPP 类标准。 | Tempo 适合协议原生支付轨道；Base 适合近期消费者结账分发。 | Base/Mantle 适合 EVM 通用性；Solana 适合高性能非 EVM 应用。 | Tempo 支付/费用/DEX 文档；Base Account/paymaster/订阅文档；Mantle Quick Access/API/AA 文档；Solana 代币/备注文档。 |

## 战略定位图

坐标轴定义：

* X 轴：支付专业化 -> 通用目的
* Y 轴：EVM 兼容/EVM 衍生 -> 自定义 VM/非 EVM

|  | 支付专业化 | 通用目的 |
| -- | -- | -- |
| EVM 兼容/EVM 衍生 | Tempo：支付专业化，EVM 衍生但经过实质性改造。应置于 Mantle/Base 左侧，但需注意兼容性是部分的，支付语义是协议特定的。 | Base：标准 EVM/OP Stack 通用 L2，具有强大的账户/支付产品用户体验。Mantle：EVM/MNT-gas 通用 L2，具有 OP Stack 对齐、ZK 有效性/blob-DA 方向，以及未经验证的原生支付原语。 |
| 自定义 VM/非 EVM | 所审查的链中没有完全符合此象限的。一条假设的支付专业化 SVM/非 EVM 链将占据此象限。 | Solana：自定义 SVM/sBPF L1，具有高性能通用执行和成熟的代币程序生态系统。 |

```mermaid
quadrantChart
    title Four-Chain Positioning
    x-axis Payment-specialized --> General-purpose
    y-axis EVM-compatible / EVM-derived --> Custom VM / non-EVM
    quadrant-1 General-purpose Custom VM
    quadrant-2 Payment-specialized Custom VM
    quadrant-3 Payment-specialized EVM-derived
    quadrant-4 General-purpose EVM-compatible
    Tempo: [0.18, 0.25]
    Base: [0.78, 0.18]
    Mantle: [0.72, 0.20]
    Solana: [0.76, 0.86]
```

对 Mantle 的解读：

1. Mantle 目前与 Base 的位置更为接近，而非 Tempo。Mantle 和 Base 都保持了 EVM 风格的开发者假设，使用非稳定币原生 gas，并依赖账户/应用/paymaster 层来提供更好的支付用户体验。
2. Tempo 的位置之所以差异化，是因为它将支付关切纳入了协议语义。Mantle 可以借鉴部分原语，但借鉴的协议原生稳定币行为越多，就越需要与 MNT gas 和 rollup 经济学进行协调。
3. Solana 的位置是技术参照基准，而非直接迁移目标。其自定义 VM/账户模型有助于解释为何它能处理不同类型的工作负载，但 Mantle 的 EVM 兼容性在直接复制执行模型时会受到损害。
4. 可行的 Mantle 演进方向是从"通用 EVM L2"向"具备支付能力的 EVM L2"的对角线小幅移动，在进行深层协议变更之前，先采用账户/paymaster 用户体验、官方支付元数据标准和发行者策略接口。

## 支付工作负载适配性

| 支付工作负载 | Tempo 适配性 | Base 适配性 | Mantle 适配性 | Solana 适配性 | Mantle 借鉴启示 |
| -- | -- | -- | -- | -- | -- |
| 消费者结账 / 一次性 USDC 支付 | 极高：稳定币费用支付、备注、赞助、快速确定性结算声明。 | 高：Base Account 一键 USDC 支付和 Flashblocks 预确认；若未使用 paymaster，底层仍为 ETH gas。 | 中等：EVM 用户体验和低成本 L2 可行，但未发现协议原生稳定币支付流程。 | 中高：成熟的稳定币转账，但 SOL 费用要求和非 EVM 入门流程带来摩擦。 | 首先构建 paymaster/账户抽象；在协议硬分叉之前考虑转账备注/支付请求标准。 |
| 商户对账 / 存款归因 | 极高：TIP-20 备注和虚拟地址存款是专为此目的构建的。 | 中等：应用层元数据、ERC-20 事件、Base Account 个人资料/支付 API；无协议代币备注标准。 | 中低：标准 ERC-20 事件索引；未发现经验证的原生备注/虚拟地址原语。 | 中高：Memo Program 和关联代币账户支持约定，但并非每次代币转账都内置。 | 为 Mantle 增加官方稳定币支付 SDK/规范，用于备注类元数据和存款归因。 |
| 订阅 / 授权定期扣款 | 高：增强的访问密钥和定时/授权交易文档表明具有原生感的委托；确切的生产状态 \[需核实\]。 | 高：Base Subscriptions 和 Spend Permissions 是明确的。 | 中等：可通过智能合约/AA 提供商实现，但未发现官方定期支付原语。 | 中等：可编程账户可以实现，但钱包/账户用户体验是应用特定的。 | Base 风格的 Spend Permissions 是最接近 Mantle 高适配模式的参照。 |
| 机器/API 支付 | 极高：Tempo 文档包含 Machine Payments Protocol 和 MPP 门控服务。 | 中等：Base 在索引中有 x402/AI-agent 文档，但此处未深入研究。 | 中低：通用 EVM 支付可行；未发现官方 Mantle 机器支付标准。 | 中等：低成本代币转账可行，但未获取官方 MPP 类标准。 | 如果 Mantle 想要这一细分市场，从 SDK/协议标准开始，而非 L1 风格的共识变更。 |
| 稳定币 FX / 费用转换 | 极高：Fee AMM 和内置 Stablecoin DEX 是协议层面。 | 中等：第三方 DEX 生态系统/USDC 流动性；无内置 DEX。 | 中等：第三方 DEX 生态系统；未发现内置稳定币 DEX。 | 通过第三方路由器/DEX 提供高生态系统流动性；未内置。 | 内置 DEX 是重大协议承诺；精选支付路由器/SDK 是风险更低的第一步。 |
| 受监管发行者代币控制 | 高：TIP-403 注册表和 TIP-20 策略集成。 | 中等：应用/代币合约可执行策略；未发现共享注册表。 | \[需核实\]：官方网络文档中未溯源 mRWA/合规方法。 | 中高：Token-2022 扩展支持发行者控制，但策略设计是代币特定的。 | 调查 Mantle 是否能在不改变核心 gas/代币经济学的情况下标准化发行者策略接口。 |
| 拥塞下的高量无关支付突发 | 如 Payment Lane 按设计运行则高；确切的线上行为 \[需核实\]。 | 中等：Flashblocks 改善打包延迟，但区块空间仍为通用目的。 | 中等：Arsia 费用模型改善了定价；未发现差异化支付通道。 | 对非冲突账户而言高；热账户周围的拥塞仍然存在。 | 排序器策略/保留转账类别比采用 SVM 更为现实。 |

## Mantle 的战略启示

这些是 WHI-316 和 WHI-317 的输入材料，而非最终建议。

1. Mantle 当前的比较差距在于支付语义，而非原始 EVM 兼容性。与 Base 相比，Mantle 已可讲述 EVM L2 故事；Tempo 的差距在于稳定币原生用户体验、支付元数据、费用抽象以及发行者/合规原语。
2. Base 是最现实的近期借鉴目标。基于 paymaster 的 ERC-20 gas、智能账户结账、spend permissions 以及订阅用户体验，可以干净地映射到 Mantle 的 EVM 技术栈上，而无需将 MNT 作为 gas 代币的设定。
3. Tempo 展示了当协议经济学、代币标准、交易类型、区块空间和 DEX 全部围绕稳定币优化时，一条支付优先的链是什么样子。Mantle 可以借鉴部分模式，但稳定币原生 gas 和确定性 L1 最终性在结构上对于 MNT-gas rollup 而言很难实现。
4. Solana 主要作为概念参照。账户本地资源隔离、显式账户访问、丰富的代币扩展以及备注约定具有参考价值。用类 SVM 执行替换 Mantle 的 EVM 在本战略周期内不是可行的借鉴路径。
5. Mantle 现有的 Arsia/OP Succinct 路径如果配合产品级原语，仍可支撑支付叙事：稳定币支付 SDK、官方备注/存款归因约定、paymaster 配方、总费用估算以及精选发行者/代币列表工作流程。
6. Mantle 应避免声称具备与 Tempo 同等的最终性，除非它区分了排序器预确认、rollup 最终性、证明验证、Ethereum 最终性以及桥接提款最终性。
7. 最强的"Mantle 特色"角度，可能是在 Ethereum 对齐的 ZK 有效性 L2 之上实现支付/RWA 产品化，而非将协议全面重写为支付 L1。

## 置信度评估

图例：✅ 已验证 = 在当前官方文档和/或本地代码中得到确认；⚠️ 推断 = 有支持依据但涉及解读、证据缺失或某条链文档较弱；❓ 不确定 = 路线图/当前状态/采用情况未得到充分验证。

| 维度 | Tempo | Base | Mantle | Solana | 备注 |
| -- | -- | -- | -- | -- | -- |
| 架构 / 执行 | ✅ | ✅ | ⚠️ | ✅ | Mantle 架构文档清晰，但 DA/证明迁移的当前激活状态需要核实。 |
| 共识 / 最终性 | ⚠️ | ✅ | ❓ | ⚠️ | Base 文档清晰区分各阶段。Tempo 最终性有来源但线上验证者/性能状态未核实。Mantle 证明/桥接当前状态不确定。Solana 承诺语义已验证；确切实际最终性未核实。 |
| 账户抽象 | ✅ | ✅ | ⚠️ | ⚠️ | Tempo/Base 均有明确文档。Mantle 为第三方 AA 工具。Solana "基于程序的 AA" 是来自账户/program 模型的概念框架，而非单一官方 AA 标准。 |
| Nonce 模型 | ✅ | ✅ | ✅ | ⚠️ | Tempo 过期 nonce 字段已在代码中验证。Base/Mantle 标准 EVM nonce 模型。Solana blockhash/账户模型已验证，但应避免使用"每账户并行 nonce"的简化说法。 |
| Gas 代币 / 费用模型 | ✅ | ✅ | ✅ | ✅ | Gas 代币事实直接来自来源。Mantle Arsia 激活状态若作为当前主网行为使用，仍需确认。 |
| 区块空间 / 拥塞隔离 | ⚠️ | ✅ | ⚠️ | ⚠️ | Tempo Payment Lane 规范存在但线上行为未知。Base Flashblocks 已记录。Mantle 有费用模型改进，但无支付通道。Solana 资源/账户事实已验证；本地费用市场机制需要更多来源。 |
| 代币标准 | ✅ | ✅ | ✅ | ✅ | TIP-20、ERC-20、ERC-20 风格 Mantle 资产/代币列表以及 SPL/Token-2022 均有来源。Mantle"无 TIP-20 同等物"基于官方文档缺失。 |
| 合规 / 发行者控制 | ⚠️ | ⚠️ | ❓ | ⚠️ | TIP-403 和 Token-2022 控制已记录；生产采用情况和确切合规立场仍具解读性。Mantle mRWA/合规问题未解决。 |
| 支付基础设施 | ⚠️ | ✅ | ⚠️ | ⚠️ | Tempo 有丰富的支付文档但采用/流动性未核实。Base Account 支付流程文档完善。Mantle 差距来自文档缺失的推断。Solana 有相关原语，但获取的来源中没有单一官方支付栈。 |
| 生态系统 / GTM | ❓ | ✅ | ❓ | ⚠️ | Base 有官方账户/产品文档。Tempo 采用情况和 Mantle/Bybit GTM 声明需要刷新。Solana 生态系统成熟度广为人知，但此次调研中未深入溯源。 |
| 开发者体验 | ⚠️ | ✅ | ✅ | ✅ | 工具链来源已溯源；Tempo 开发体验较新且非标准，尽管 EVM 有一定熟悉度。 |
| Mantle 可借鉴性 | ⚠️ | ⚠️ | ⚠️ | ⚠️ | 可借鉴性是分析判断，而非溯源的协议事实。视为 WHI-316 输入材料，而非最终建议。 |

## 开放性问题 / 需核实事项

* \[需核实\] Mantle 当前主网 Ethereum blob DA 迁移、OP Succinct 证明验证以及 12 小时规范桥接提款期的状态。文档同时包含当前架构描述和过时的过渡语言。
* \[需核实\] Mantle mRWA/合规机制。所审查的官方来源中未显示类 TIP-403 注册表或详细的 mRWA 合规架构。
* \[需核实\] Tempo 当前验证者集合、验证者许可状态以及具体的无许可路线图时间节点。
* \[需核实\] Tempo 在支付/非支付拥塞情况下的线上最终性分布和生产延迟。
* \[需核实\] Tempo TIP 激活状态，涵盖 TIP-1009、TIP-1011、TIP-1022、T2/T3/T4 升级以及任何主网/测试网差异。
* \[需核实\] Tempo 上 Fee AMM 和 Stablecoin DEX 的流动性深度；协议设计本身不能证明生产执行质量。
* \[需核实\] 当前 Solana 的实际最终性时间。官方来源支持承诺语义和 31+ 区块锁定，但不支持当前普遍的"\~400ms 最终性"声明。
* \[需核实\] 来自官方 Agave/Solana 来源的当前 Solana 本地费用市场精确机制；获取的文档支持计算预算/账户锁定/资源限制事实，但不支持完整的本地化费用市场声明。
* \[需核实\] Base 的 Flashblocks 路线图以及未来预确认保证是否超出当前文档描述有实质性变化。
* \[需核实\] Bybit/Mantle GTM/运营商关系，若用于最终战略语言中；除非来自官方 Mantle 材料，否则措辞应保持保守。

## WHI-316 / WHI-317 的输入材料

对于 WHI-316 战略工作，将以下内容视为候选决策问题：

1. Mantle 应主要通过账户/paymaster/产品标准，还是通过协议变更来追求支付差异化？
2. 哪些 Tempo 原语具有高杠杆效应且与 MNT gas 冲突低：备注、虚拟存款归因、发行者策略注册表、稳定币费用赞助，还是支付通道调度？
3. 目标竞争对手是 Base 还是 Tempo？如果是 Base，优先级是 EVM 用户体验和分发；如果是 Tempo，优先级是稳定币原生语义。
4. Mantle 能否通过 paymasters 使 MNT gas 与稳定币结账用户体验兼容，同时不削弱 MNT 经济学？
5. 对于外部战略表述，哪些证明/最终性措辞是安全的：应分别区分排序器打包、证明最终化、Ethereum 最终性和桥接提款。

对于 WHI-317 最终报告，建议的措辞边界：

* 可以说："Base 通过 200ms Flashblocks 预确认缩短了用户感知延迟。"不要说它具有与 Tempo 同等的确定性最终性。
* 可以说："Tempo 最强的差异化优势是支付原生的经济语义。"不要将 Tempo 简化为"低延迟 EVM"。
* 可以说："Mantle 的官方文档描述了 ZK 有效性/Ethereum blob DA 方向，但当前部署状态需要通过发布/链上核实确认。"不要在没有发布/链上核实的情况下过度声称迁移已完成。
* 可以说："Solana 提供了一个具有显式账户/状态访问的高性能自定义 L1 参照。"不要说 Mantle 可以直接借鉴 Solana 的执行模型而不失去 EVM 兼容性。
* 可以说："Mantle 可以最快地借鉴 Base 风格的账户/paymaster 用户体验，然后有选择地标准化稳定币支付元数据和发行者控制。"在 WHI-316 完成之前，不要呈现最终产品路线图。
