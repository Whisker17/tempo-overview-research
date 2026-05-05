## 第一节：审查摘要

* 已审查章节/小节总数：针对一月份 Tempo Deep Dive PDF 的 20 个技术声明组，包含 issue 指定的共识检查。
* 状态分布：7 ✅ / 10 ⚠️ / 3 ❌
* 总体评估：旧报告仍可作为叙事基准使用，但不能作为事实来源。核心定位、Tempo 交易类型 `0x76`、费用代付、Payment Lane 分类以及 Fee AMM 机制仍然准确。Default Delegation、`systemTransferFrom` 对 payment-lane 的解释以及 Dual Mempools 应视为无效，直至重新验证。其他几个章节需要根据当前文档进行更新：Simplex BFT 共识、增强版 Access Keys、固定 nonce-key 燃料计划、`shared_gas_limit`、TIP-20 permit/虚拟地址，以及 TIP-1015 复合策略。

## 第二节：逐章审查表

| 章节 | 声明 | 状态 | 当前实际情况 | 验证来源 |
| -- | -- | -- | -- | -- |
| 1.1 Tempo 简介 | Tempo 是一条以支付为核心的链，保留了通用可编程性，而非成为封闭的应用链。 | ✅ 仍然准确 | 当前文档将 Tempo 描述为通用区块链，针对支付进行了优化，具备即时确定性结算、可预测的低费用以及以稳定币为原生的用户体验。 | [https://docs.tempo.xyz/learn/tempo.md](<https://docs.tempo.xyz/learn/tempo.md>)&#10;[https://docs.tempo.xyz/index.md](<https://docs.tempo.xyz/index.md>) |
| 1.1 / 3.1.2 区块空间定位 | 支付交易需要可预测的区块空间，不应与任意 DeFi/NFT 活动完全竞争。 | ✅ 仍然准确 | 当前文档保留了这一论点：Payment Lane 在拥堵时为支付交易预留区块空间，用户无需任何操作。 | [https://docs.tempo.xyz/protocol/blockspace/payment-lane-specification.md](<https://docs.tempo.xyz/protocol/blockspace/payment-lane-specification.md>)&#10;[https://docs.tempo.xyz/protocol/tip20/overview.md](<https://docs.tempo.xyz/protocol/tip20/overview.md>) |
| 1.2 支付专属链 vs EVM | Ethereum 的顺序 nonce 和原生燃料代币要求不适合高并发稳定币支付。 | ✅ 仍然准确 | 当前文档指出 Tempo 没有原生燃料代币，费用以稳定币支付，Tempo Transaction 新增了可并行化的 nonce。 | [https://docs.tempo.xyz/quickstart/evm-compatibility.md](<https://docs.tempo.xyz/quickstart/evm-compatibility.md>)&#10;[https://docs.tempo.xyz/protocol/transactions/spec-tempo-transaction.md](<https://docs.tempo.xyz/protocol/transactions/spec-tempo-transaction.md>) |
| 共识覆盖 | 旧版 PDF 未明确描述 Tempo 共识机制。 | ⚠️ 部分过时 | 当前文档表明 Tempo 通过 Commonware 使用 Simplex BFT，具有确定性亚秒级终局性、VRF 提案者选取，以及启动时的许可验证者集合。任何更新后的报告中应补充此内容。 | [https://docs.tempo.xyz/protocol/blockspace/consensus.md](<https://docs.tempo.xyz/protocol/blockspace/consensus.md>)&#10;[https://docs.tempo.xyz/quickstart/evm-compatibility.md](<https://docs.tempo.xyz/quickstart/evm-compatibility.md>) |
| 2.2.1 Default Delegation | Default Delegation 通过 `DEFAULT_7702_IMPL` 和 `DefaultAccountRegistrar` 自动将 EOA 升级为 SCA。 | ❌ 不再有效 | 当前公开文档不再列出 Default Delegation 或 `spec-default-delegation`。EIP-7702 相关行为现在通过 Tempo Transactions 和授权列表来描述，而非自动默认委托。 | [https://docs.tempo.xyz/protocol/transactions/eip-7702.md](<https://docs.tempo.xyz/protocol/transactions/eip-7702.md>)&#10;[https://docs.tempo.xyz/llms.txt](<https://docs.tempo.xyz/llms.txt>) |
| 2.2.2 Tempo Transaction | Tempo 引入 EIP-2718 交易类型 `0x76`，包含批量调用、`fee_token`、`fee_payer_signature`、`valid_before`、`valid_after`、`key_authorization` 以及 AA 授权列表。 | ✅ 仍然准确 | 当前交易规范与此结构一致，并列出了 WebAuthn/P256 签名、可并行化 nonce、燃料代付、批量调用、定时交易以及 Access Keys。 | [https://docs.tempo.xyz/protocol/transactions/spec-tempo-transaction.md](<https://docs.tempo.xyz/protocol/transactions/spec-tempo-transaction.md>) |
| 2.2.2.1 费用代币选择 | 费用代币偏好顺序为：交易 `fee_token`、账户偏好、TIP-20 目标、DEX 兑换 `tokenIn`，最后是 pathUSD 回退。 | ⚠️ 部分过时 | 层级关系基本正确，但当前文档增加了更严格的规则：费用代币必须是 USD TIP-20 代币；检查失败会使交易无效；TIP-20 默认仅适用于特定函数；TempoTransactions 要求所有顶层 TIP-20 调用指向同一代币；DEX 默认仅适用于单个顶层兑换调用。 | [https://docs.tempo.xyz/protocol/fees/spec-fee.md](<https://docs.tempo.xyz/protocol/fees/spec-fee.md>) |
| 2.2.2.1 燃料代付 | `fee_payer_signature` 将发送方与费用支付方分离；发送方执行交易逻辑，费用支付方支付燃料费。 | ✅ 仍然准确 | 当前文档描述了相同的双签名代付流程和费用支付方验证。 | [https://docs.tempo.xyz/protocol/fees/spec-fee.md](<https://docs.tempo.xyz/protocol/fees/spec-fee.md>)&#10;[https://docs.tempo.xyz/protocol/transactions/spec-tempo-transaction.md](<https://docs.tempo.xyz/protocol/transactions/spec-tempo-transaction.md>) |
| 2.2.2.2 Keychain / Access Keys | Root Keys 授权 Access Keys，带有过期时间和 TIP-20 消费限额；Access Keys 不能修改 keychain 状态。 | ⚠️ 部分过时 | 核心两层层级是准确的，但当前文档新增了周期性消费限额、调用范围、收款方范围、Access Key 签名交易不得创建合约、更新后的 RLP 编码，以及用 `u64::MAX` 表示永不过期的密钥。 | [https://docs.tempo.xyz/protocol/transactions/AccountKeychain.md](<https://docs.tempo.xyz/protocol/transactions/AccountKeychain.md>)&#10;[https://docs.tempo.xyz/protocol/tips/tip-1011.md](<https://docs.tempo.xyz/protocol/tips/tip-1011.md>) |
| 2.2.2.3 2D Nonce | `nonce_key` 加 `nonce` 创建独立的 nonce 通道；密钥 `0` 为协议 nonce。 | ⚠️ 部分过时 | 核心设计仍然准确。旧燃料公式已过时：当前规范规定现有用户 nonce key 额外消耗 5,000 燃料，新用户 nonce key 固定消耗 22,100 燃料，而非 `num_active_keys * 20,000`。当前规范还说明"无 Nonce 过期"，而部分指南仍使用"expiring nonce"术语。 | [https://docs.tempo.xyz/protocol/transactions/spec-tempo-transaction.md](<https://docs.tempo.xyz/protocol/transactions/spec-tempo-transaction.md>) |
| 3.1.1 Sub Blocks | 验证者提交已签名的 sub-block，使用保留序列密钥命名空间 `(0x5b << 248) + validatorPubKey120 + x`，提案者因包含而获得燃料激励。 | ⚠️ 部分过时 | 当前交易规范仍然为 MSB 为 `0x5b` 的 nonce key 保留验证者序列用途，但当前公开文档不再包含旧版 Sub-block 规范或详细的提案者返佣机制。这些细节需要实现层面的确认。 | [https://docs.tempo.xyz/protocol/transactions/spec-tempo-transaction.md](<https://docs.tempo.xyz/protocol/transactions/spec-tempo-transaction.md>)&#10;[https://docs.tempo.xyz/protocol/blockspace/overview.md](<https://docs.tempo.xyz/protocol/blockspace/overview.md>)&#10;[https://docs.tempo.xyz/protocol/blockspace/consensus.md](<https://docs.tempo.xyz/protocol/blockspace/consensus.md>) |
| 3.1.2 Payment Lane 分类 | 支付交易通过 TIP-20 支付前缀（普通交易）或所有 `tx.calls` 均指向 TIP-20 前缀地址（TempoTransactions）来识别。 | ✅ 仍然准确 | 当前 Payment Lane 规范与此一致，并指出分类完全根据交易载荷完成，无需状态查找。 | [https://docs.tempo.xyz/protocol/blockspace/payment-lane-specification.md](<https://docs.tempo.xyz/protocol/blockspace/payment-lane-specification.md>) |
| 3.1.2 Payment Lane 燃料模型 | 旧报告仅描述了 `gas_limit` 和 `general_gas_limit`，以及 90% 提案者通道、燃料激励通道和 sub-block 协同效应。 | ⚠️ 部分过时 | 当前区块头包含 `general_gas_limit`、`shared_gas_limit` 和 `timestamp_millis_part`。当前 Payment Lane 规范不要求特定排序，说明支付/非支付交易可以混合排列。 | [https://docs.tempo.xyz/protocol/blockspace/overview.md](<https://docs.tempo.xyz/protocol/blockspace/overview.md>)&#10;[https://docs.tempo.xyz/protocol/blockspace/payment-lane-specification.md](<https://docs.tempo.xyz/protocol/blockspace/payment-lane-specification.md>) |
| 3.2.1 TIP-20 vs ERC-20 | TIP-20 是类似 ERC-20 的预编译套件，具有 32 字节备注、RBAC、供应上限、暂停/恢复、TIP-403 策略、奖励以及系统函数。 | ⚠️ 部分过时 | 核心特性准确，但旧章节不完整。当前文档新增了确定性 TIP-20 Factory 部署、货币和报价代币规则、EIP-2612 permit、虚拟地址收款方、无效收款方保护，以及仅限 USD 的费用资格。 | [https://docs.tempo.xyz/protocol/tip20/overview.md](<https://docs.tempo.xyz/protocol/tip20/overview.md>)&#10;[https://docs.tempo.xyz/protocol/tip20/spec.md](<https://docs.tempo.xyz/protocol/tip20/spec.md>)&#10;[https://docs.tempo.xyz/protocol/tips/tip-1004.md](<https://docs.tempo.xyz/protocol/tips/tip-1004.md>)&#10;[https://docs.tempo.xyz/protocol/tips/tip-1022.md](<https://docs.tempo.xyz/protocol/tips/tip-1022.md>) |
| 3.2.1 系统函数 | `systemTransferFrom` 意味着用户交易走 Payment Lane 并绕过标准授权检查。 | ❌ 不再有效 | 当前文档通过收款方/调用目标前缀来分类支付交易，而非 `systemTransferFrom`。TIP-20 系统函数仅可由协议预编译调用，用于费用收取/退款/内部记账，TIP-403 检查仍适用于代币流转。 | [https://docs.tempo.xyz/protocol/tip20/spec.md](<https://docs.tempo.xyz/protocol/tip20/spec.md>)&#10;[https://docs.tempo.xyz/protocol/blockspace/payment-lane-specification.md](<https://docs.tempo.xyz/protocol/blockspace/payment-lane-specification.md>) |
| 3.2.2 TIP-20 奖励 | TIP-20 奖励使用选择性加入的每代币奖励累计器，避免持有者迭代，允许委托奖励收款方，并执行 TIP-403 检查。 | ⚠️ 部分过时 | 机制准确。需更新当前细节：标准奖励规范使用 `distributeReward(uint256)`、`setRewardRecipient` 和 `claimRewards`；虚拟地址被拒绝作为奖励收款方。旧版 `startReward(amount, 0)` 示例需要重新确认，因为费用规范仍引用 `startReward`。 | [https://docs.tempo.xyz/protocol/tip20-rewards/spec.md](<https://docs.tempo.xyz/protocol/tip20-rewards/spec.md>)&#10;[https://docs.tempo.xyz/protocol/fees/spec-fee.md](<https://docs.tempo.xyz/protocol/fees/spec-fee.md>) |
| 3.2.3 TIP-403 | TIP-403 是位于 `0x403c...` 的共享注册表，提供可复用的白名单/黑名单策略，由 TIP-20 代币检查调用。 | ⚠️ 部分过时 | 基本声明准确。当前文档新增了内置策略 `0` 和 `1`，以及 TIP-1015 复合策略，可对发送方、收款方和铸币收款方授权应用不同规则。 | [https://docs.tempo.xyz/protocol/tip403/spec.md](<https://docs.tempo.xyz/protocol/tip403/spec.md>)&#10;[https://docs.tempo.xyz/protocol/tips/tip-1015.md](<https://docs.tempo.xyz/protocol/tips/tip-1015.md>) |
| 3.3.1 原生 Fee AMM | Fee AMM 以固定费率 `0.9970` 将用户费用代币兑换为验证者偏好代币，再平衡费率为 `0.9985` / `1.0015`；流动性提供者赚取价差。 | ✅ 仍然准确 | 当前 Fee AMM 规范描述了两种方向性兑换机制、仅限协议的即时费率兑换、公开再平衡兑换、FeeManager 收取/退款，以及验证者领取费用流程。 | [https://docs.tempo.xyz/protocol/fees/spec-fee-amm.md](<https://docs.tempo.xyz/protocol/fees/spec-fee-amm.md>)&#10;[https://docs.tempo.xyz/protocol/fees/spec-fee.md](<https://docs.tempo.xyz/protocol/fees/spec-fee.md>) |
| 3.3.2 Dual Mempools | 交易根据 `nonce_key` 路由至 `aa_2d_pool` 或 `protocol_pool`，实现对不同 nonce key 的并行处理。 | ❌ 不再有效 | 当前公开文档未记录 Dual Mempools。当前交易规范仅讨论通用交易池预执行检查和有界 DoS 成本。在获得源码确认之前，不得将此作为当前文档事实引用。 | [https://docs.tempo.xyz/protocol/transactions/spec-tempo-transaction.md](<https://docs.tempo.xyz/protocol/transactions/spec-tempo-transaction.md>)&#10;[https://docs.tempo.xyz/llms.txt](<https://docs.tempo.xyz/llms.txt>) |
| 4.1-4.2 未来链形态 / Mantle 推演 | Tempo 暗示未来执行层可以按应用类型分段，Mantle 可以复制这一结构。 | ⚠️ 部分过时 | 这是一个解释性设计论点，而非 Tempo 协议声明。可作为分析内容保留，但应与已验证的 Tempo 事实明确区分。 | [https://docs.tempo.xyz/learn/tempo.md](<https://docs.tempo.xyz/learn/tempo.md>)&#10;[https://docs.tempo.xyz/protocol/blockspace/payment-lane-specification.md](<https://docs.tempo.xyz/protocol/blockspace/payment-lane-specification.md>) |

## 第三节：来源注册表

| \# | URL | 已针对此来源验证的内容 |
| -- | -- | -- |
| 1 | [https://docs.tempo.xyz/llms.txt](<https://docs.tempo.xyz/llms.txt>) | 当前官方文档页面注册表；用于确认当前标准页面及 Default Delegation/Sub-block/Dual Mempool 页面的缺失。 |
| 2 | [https://docs.tempo.xyz/index.md](<https://docs.tempo.xyz/index.md>) | Tempo 作为通用区块链（针对支付优化）的定位。 |
| 3 | [https://docs.tempo.xyz/learn/tempo.md](<https://docs.tempo.xyz/learn/tempo.md>) | 支付优先定位、以稳定币为原生的用户体验、确定性结算、通用可编程性。 |
| 4 | [https://docs.tempo.xyz/quickstart/evm-compatibility.md](<https://docs.tempo.xyz/quickstart/evm-compatibility.md>) | EVM 兼容性、无原生燃料代币、费用代币行为、VM 差异、共识摘要。 |
| 5 | [https://docs.tempo.xyz/protocol/blockspace/consensus.md](<https://docs.tempo.xyz/protocol/blockspace/consensus.md>) | 通过 Commonware 实现的 Simplex BFT、确定性终局性、验证者集合、容错。 |
| 6 | [https://docs.tempo.xyz/protocol/transactions/spec-tempo-transaction.md](<https://docs.tempo.xyz/protocol/transactions/spec-tempo-transaction.md>) | Tempo 交易类型 `0x76`、字段、签名、费用支付方、nonce 模型、燃料成本、mempool DoS 说明。 |
| 7 | [https://docs.tempo.xyz/protocol/transactions/AccountKeychain.md](<https://docs.tempo.xyz/protocol/transactions/AccountKeychain.md>) | Account Keychain 地址、Access Key 限制、存储、接口、层级结构。 |
| 8 | [https://docs.tempo.xyz/protocol/tips/tip-1011.md](<https://docs.tempo.xyz/protocol/tips/tip-1011.md>) | 增强版 Access Key 权限：周期性限额、调用范围、收款方范围。 |
| 9 | [https://docs.tempo.xyz/protocol/fees/spec-fee.md](<https://docs.tempo.xyz/protocol/fees/spec-fee.md>) | 费用代币偏好层级、费用支付方流程、费用生命周期。 |
| 10 | [https://docs.tempo.xyz/protocol/fees/spec-fee-amm.md](<https://docs.tempo.xyz/protocol/fees/spec-fee-amm.md>) | Fee AMM 费率、方向性、FeeManager、费率/再平衡兑换、收取流程。 |
| 11 | [https://docs.tempo.xyz/protocol/blockspace/overview.md](<https://docs.tempo.xyz/protocol/blockspace/overview.md>) | 当前区块头字段、区块体排序、系统交易。 |
| 12 | [https://docs.tempo.xyz/protocol/blockspace/payment-lane-specification.md](<https://docs.tempo.xyz/protocol/blockspace/payment-lane-specification.md>) | 支付交易分类和燃料计费约束。 |
| 13 | [https://docs.tempo.xyz/protocol/tip20/overview.md](<https://docs.tempo.xyz/protocol/tip20/overview.md>) | TIP-20 功能概览及 payment-lane/稳定费用定位。 |
| 14 | [https://docs.tempo.xyz/protocol/tip20/spec.md](<https://docs.tempo.xyz/protocol/tip20/spec.md>) | 当前 TIP-20 接口、备注、系统函数、角色、factory、货币、报价代币、虚拟收款方。 |
| 15 | [https://docs.tempo.xyz/protocol/tip20-rewards/spec.md](<https://docs.tempo.xyz/protocol/tip20-rewards/spec.md>) | 每代币奖励累计器、选择性加入模型、TIP-403 检查、奖励虚拟地址拒绝。 |
| 16 | [https://docs.tempo.xyz/protocol/tip403/spec.md](<https://docs.tempo.xyz/protocol/tip403/spec.md>) | TIP-403 注册表、白名单/黑名单策略、内置策略 ID、注册表地址。 |
| 17 | [https://docs.tempo.xyz/protocol/tips/tip-1015.md](<https://docs.tempo.xyz/protocol/tips/tip-1015.md>) | 复合转账策略及发送方/收款方/铸币收款方授权拆分。 |
| 18 | [https://docs.tempo.xyz/protocol/tips/tip-1004.md](<https://docs.tempo.xyz/protocol/tips/tip-1004.md>) | TIP-20 EIP-2612 permit 新增。 |
| 19 | [https://docs.tempo.xyz/protocol/tips/tip-1022.md](<https://docs.tempo.xyz/protocol/tips/tip-1022.md>) | 用于 TIP-20 存款转发的虚拟地址。 |
| 20 | [https://docs.tempo.xyz/protocol/exchange/spec.md](<https://docs.tempo.xyz/protocol/exchange/spec.md>) | 当前稳定币 DEX 架构及报价代币上下文。 |

## 第四节：待解问题

* \[待验证\] Default Delegation：当前文档不再列出 `spec-default-delegation`、`DEFAULT_7702_IMPL` 或 `DefaultAccountRegistrar`。请从当前实现中确认它是被完全移除还是仅从公开文档中移除。
* \[待验证\] Sub-blocks：当前文档保留了验证者序列的保留序列密钥，但不再公开旧版 Sub-block 规范。请确认签名 sub-block/提案者返佣机制是否仍然存在。
* \[待验证\] Dual Mempools：当前文档未提及 `aa_2d_pool`/`protocol_pool`。请在保留此声明之前从当前源码验证。
* \[待验证\] Nonce 术语：交易规范说明"无 Nonce 过期"，而当前指南和 TIP-1009 参考仍使用"expiring nonce"术语。在撰写下游解释前需厘清。
* \[待验证\] TIP-20 奖励 ABI 命名：奖励规范使用 `distributeReward(uint256)`，而费用规范仍引用 `startReward(uint256 amount, uint32 seconds_)`；请在当前 ABI 中确认标准函数命名。
* \[待验证\] 网络状态详情：验证者数量、许可机制以及主网/测试网状态可能发生变化。如果下游报告包含网络运营事实，应在发布前立即重新核实。
