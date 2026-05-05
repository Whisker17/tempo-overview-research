## 执行摘要

Tempo 将通过 Commonware 实现的 Simplex BFT 共识与明确的支付导向区块空间规则相结合：已最终确认的区块具有确定性，而 Payment Lane 通过限制非支付 Gas 而非创建独立的可见交易路径来保护支付吞吐量。对 `/Users/whisker/Work/src/networks/tempo/tempo` 的源码审查解决了本节的基础手续费争议：Tempo 当前实现使用硬分叉固定基础手续费（`T0 = 10_000_000_000`，`T1+ = 20_000_000_000` attodollars/gas），而非需求调节的 EIP-1559 式基础手续费曲线。

在与 Mantle 的比较方面，主要注意事项仍是版本问题：WHI-305 提到"OP Stack + EigenDA"，但当前 Mantle 文档也描述了从 EigenDA 迁移至 Ethereum blobs 的方案和 ZK-rollup 路径。WHI-315/316 在最终比较前应锁定目标 Mantle 网络/版本。

## 关键发现

* Tempo 通过 Commonware 使用 Simplex BFT 实现确定性最终性；已最终确认的区块不可逆转，无需额外确认。\[来源：[https://docs.tempo.xyz/protocol/blockspace/consensus.md](https://docs.tempo.xyz/protocol/blockspace/consensus.md)\]
* Tempo 文档说明正常条件下区块生产约 600ms：500ms 构建循环加网络延迟和验证。<250ms 的说法出现在 Tempo x Commonware 博客中，作为未来合作目标。\[来源：[https://docs.tempo.xyz/protocol/blockspace/consensus.md](https://docs.tempo.xyz/protocol/blockspace/consensus.md)；[https://tempo.xyz/blog/tempo-commonware](https://tempo.xyz/blog/tempo-commonware)\]
* Commonware Simplex 宣传的特性：2 次网络跳转实现快速出块、3 次网络跳转实现最终确认、VRF 支持、应用自定义区块格式以及可插拔密码学。\[来源：[https://docs.rs/commonware-consensus/0.0.65/commonware_consensus/simplex/](https://docs.rs/commonware-consensus/0.0.65/commonware_consensus/simplex/)\]
* Tempo 从许可验证者开始：测试网有 4 个验证者，主网以机构验证者启动，文档说明有向无许可验证迈进的路线图。\[来源：[https://docs.tempo.xyz/protocol/blockspace/consensus.md](https://docs.tempo.xyz/protocol/blockspace/consensus.md)\]
* Visa、Stripe 和 Standard Chartered 旗下的 Zodia Custody 已通过 Visa 官方公告验证为首批外部验证者。\[来源：[https://corporate.visa.com/en/sites/visa-perspectives/newsroom/visa-tempo-network-validator.html](https://corporate.visa.com/en/sites/visa-perspectives/newsroom/visa-tempo-network-validator.html)\]
* Tempo 在 Ethereum 区块头基础上扩展了 `general_gas_limit`、`shared_gas_limit` 和 `timestamp_millis_part`；TIP-1031 在激活后在区块头末尾附加可选的共识上下文。\[来源：[https://docs.tempo.xyz/protocol/blockspace/overview.md](https://docs.tempo.xyz/protocol/blockspace/overview.md)；[https://docs.tempo.xyz/protocol/tips/tip-1031.md](https://docs.tempo.xyz/protocol/tips/tip-1031.md)\]
* Tempo 源码确认了区块头扩展和共识上下文字段（`epoch`、`view`、`parent_view`、`proposer`）；TIP-1031 文本使用 `leader`，除非源码命名有特殊意义，否则使用"proposer/leader"。\[来源：[https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/primitives/src/header.rs#L7-L58](https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/primitives/src/header.rs#L7-L58)\]
* Payment Lane 是共识层 Gas 约束：总 Gas 受 `gas_limit` 限制，proposer lane 中的非支付交易还受 `general_gas_limit` 上限约束；支付交易可使用剩余容量。\[来源：[https://docs.tempo.xyz/protocol/blockspace/payment-lane-specification.md](https://docs.tempo.xyz/protocol/blockspace/payment-lane-specification.md)\]
* TIP-1010 设置每区块总 Gas 500M、共享 Gas 50M、非共享 Gas 450M、通用 Gas 30M，当通用流量达到上限时，留给支付流量的 proposer Gas 至少为 420M。\[来源：[https://docs.tempo.xyz/protocol/tips/tip-1010.md](https://docs.tempo.xyz/protocol/tips/tip-1010.md)\]
* TIP-1010 的 ~20,000 TPS 数字是基于 `10,000 次转账/区块 x 500ms 出块` 假设的设计目标，而非实测/当前吞吐量数据；使用共识文档中 ~600ms 的正常生产时间计算，算术吞吐量会更低，除非经独立验证。\[来源：[https://docs.tempo.xyz/protocol/tips/tip-1010.md](https://docs.tempo.xyz/protocol/tips/tip-1010.md)；[https://docs.tempo.xyz/protocol/blockspace/consensus.md](https://docs.tempo.xyz/protocol/blockspace/consensus.md)\]
* 基础手续费经源码验证为当前实现中的硬分叉固定值：`TempoHardfork::base_fee()` 返回 T0 或 T1+ 常量，`TempoChainSpec::next_block_base_fee(_parent, target_timestamp)` 忽略父区块使用率并返回 `tempo_hardfork_at(target_timestamp).base_fee()`。\[来源：[https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/chainspec/src/constants.rs#L14-L29](https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/chainspec/src/constants.rs#L14-L29)；[https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/chainspec/src/hardfork.rs#L196-L208](https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/chainspec/src/hardfork.rs#L196-L208)；[https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/chainspec/src/spec.rs#L322-L324](https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/chainspec/src/spec.rs#L322-L324)\]
* 共识验证强制执行源码推导的基础手续费：一项 T1 测试将 T0 基础手续费放入子区块头时，预期会抛出 `ConsensusError::BaseFeeDiff`。\[来源：[https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/consensus/src/lib.rs#L128-L132](https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/consensus/src/lib.rs#L128-L132)；[https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/consensus/src/lib.rs#L719-L751](https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/consensus/src/lib.rs#L719-L751)\]
* Tempo 仍支持 EIP-1559 式交易手续费字段和 effective-gas-price 计算，但这是在硬分叉固定基础手续费下的交易定价，并不意味着协议基础手续费会随区块使用率动态调整。\[来源：[https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/primitives/src/transaction/tempo_transaction.rs#L660-L665](https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/primitives/src/transaction/tempo_transaction.rs#L660-L665)；[https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/transaction-pool/src/tt_2d_pool.rs#L76-L80](https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/transaction-pool/src/tt_2d_pool.rs#L76-L80)\]
* TIP-1000 提高了状态创建成本，而 TIP-1016 使用储量模型使用户支付状态 Gas 但状态 Gas 不计入区块限额，从而保护新账户支付吞吐量。\[来源：[https://docs.tempo.xyz/protocol/tips/tip-1000.md](https://docs.tempo.xyz/protocol/tips/tip-1000.md)；[https://docs.tempo.xyz/protocol/tips/tip-1016.md](https://docs.tempo.xyz/protocol/tips/tip-1016.md)\]
* TIP-1045 处于 Draft 状态，将用基于目标/选择器/calldata 长度的允许列表加空访问列表规则取代宽泛的 TIP-20 前缀支付分类；支付分类对版本敏感。\[来源：[https://tips.sh/1045](https://tips.sh/1045)\]
* Mantle 文档确认其采用 OP Stack 派生的 sequencer 架构，但也显示了从 EigenDA 迁移至 Ethereum blobs 的 DA 过渡；"Mantle = OP Stack + EigenDA"在确切比较日期的状态为 \[NEEDS VERIFICATION\]。\[来源：[https://docs.mantle.xyz/network/system-information/off-chain-system/node-introduction.md](https://docs.mantle.xyz/network/system-information/off-chain-system/node-introduction.md)；[https://docs.mantle.xyz/network/introduction/updated-notices/migration-of-data-availability-to-ethereum-blobs.md](https://docs.mantle.xyz/network/introduction/updated-notices/migration-of-data-availability-to-ethereum-blobs.md)\]

## 技术深度解析

### Simplex BFT 共识机制

Tempo 通过 Commonware 使用 Simplex BFT。在 Tempo 的文档中，正常条件下区块生产约 600ms，proposer 选择使用 VRF，已最终确认的区块不可逆转，若 BFT 阈值被突破，协议选择停止而非最终确认冲突区块，以安全性优先于活性。文档说明安全性要求拜占庭验证者少于三分之一，活性要求诚实/在线验证者至少三分之二。

```mermaid
sequenceDiagram
    autonumber
    participant L as VRF-selected proposer/leader
    participant V as Validators
    participant C as Commonware Simplex
    participant E as Tempo execution
    L->>E: Build block with Tempo header and tx sections
    L->>V: Propose block for view v
    V->>V: Verify parent, payload, lane rules, consensus context
    V->>C: Broadcast notarize(c, v)
    C-->>V: 2f+1 notarize messages mark block notarized
    V->>C: Broadcast finalize(c, v)
    C-->>E: 2f+1 finalize messages mark block finalized
    E-->>V: Finalized block is canonical; no post-finality reorg
```

比较框架：

| 协议族 | 形态 | 与 Tempo 的相关性 |
| -- | -- | -- |
| PBFT | 经典 BFT 复制，多阶段投票。 | 确定性 BFT 基线，但未针对应用定义的区块链区块格式进行优化。 |
| Tendermint / CometBFT | 提案/预投票/预提交轮次，+2/3 阈值。 | 确定性最终性的成熟区块链 BFT 比较参考点。 |
| HotStuff | 基于 leader 的部分同步 BFT，线性通信，具有响应性目标。 | 相似的现代 BFT 设计谱系。 |
| Commonware Simplex | Simplex 启发的 BFT，2 跳出块时间、3 跳最终确认、VRF、可插拔密码学、应用定义区块格式。 | Tempo 直接使用，用于低延迟支付结算。 |

### Tempo 与 Ethereum 区块结构对比

| 领域 | Ethereum 基线 | Tempo 差异 |
| -- | -- | -- |
| 区块头 | 标准字段，如父哈希、状态根、Gas 限额、Gas 使用量、时间戳、基础手续费。 | `TempoHeader` 包裹标准 `inner` 区块头，并添加 `general_gas_limit`、`shared_gas_limit`、`timestamp_millis_part` 及已激活的共识上下文。 |
| 时间 | 秒级时间戳。 | 完整时间戳为 `inner.timestamp * 1000 + timestamp_millis_part`。 |
| Gas 容量 | 单一区块 Gas 限额。 | 通用/非支付上限加上为验证者子块保留的共享 Gas。 |
| 基础手续费 | EIP-1559 基础手续费随父区块使用率和目标 Gas 变化。 | 源码覆盖 `next_block_base_fee` 以返回当前 Tempo 硬分叉的固定基础手续费；父区块使用率不被使用。 |
| 共识上下文 | 无 Simplex 上下文。 | TIP-1031 激活后将 epoch/view/parent view/proposer 提交至区块头。 |
| 区块体顺序 | 标准交易体。 | 区块开始系统交易、proposer lane 交易、剩余共享 Gas 交易、区块结束系统交易；Rewards Registry 必须在首位。 |

### Payment Lane 机制架构

```mermaid
flowchart TD
    A[Incoming tx pool] --> B{Payment classification}
    B -->|Payment| C[May use remaining payment capacity]
    B -->|Non-payment| D[Counts against general_gas_limit]
    D --> E{Within non-payment cap?}
    E -->|No| F[Skip or invalid for proposer lane]
    E -->|Yes| G[Include]
    C --> H{Within non_shared_gas_limit?}
    G --> H
    H -->|Yes| I[Execute and update regular block gas]
    H -->|No| J[Leave shared gas for validator subblocks]
    I --> K[Validate total gas, non-payment gas, shared gas]
```

TIP-1010 参数：

| 参数 | 值 | 功能 |
| -- | -- | -- |
| 总区块 Gas | 500,000,000 | 区块整体容量。 |
| 共享 Gas | 50,000,000 | 为验证者子块保留。 |
| 非共享 Gas | 450,000,000 | Proposer 池容量。 |
| 通用 Gas | 30,000,000 | 非支付 proposer-lane 交易上限。 |
| 通用流量达到上限时保证的 proposer 支付容量 | 420,000,000 | `450M - 30M`。 |

### 基础手续费源码解析

当前 Tempo 源码应作为 WHI-305 的控制性来源。它将此前的争议解决为支持硬分叉固定基础手续费：

| 证据 | 源码结果 | 含义 |
| -- | -- | -- |
| 常量 | `TEMPO_T0_BASE_FEE = 10_000_000_000`；`TEMPO_T1_BASE_FEE = 20_000_000_000`。 | 基础手续费值为命名常量。 |
| 硬分叉 API | `TempoHardfork::base_fee()` 在 `is_t1()` 时返回 T1 基础手续费，否则返回 T0。 | 基础手续费由硬分叉决定。 |
| Chain spec 覆盖 | `next_block_base_fee(&self, _parent, target_timestamp)` 返回 `tempo_hardfork_at(target_timestamp).base_fee()`。 | 父区块使用率被忽略。 |
| 区块构建路径 | `next_evm_env` 将 `chain_spec().next_block_base_fee(parent, attributes.timestamp)` 传入 `EvmEnv::for_eth_next_block`。 | 新区块获取硬分叉推导的值。 |
| 共识验证 | `validate_against_parent_eip1559_base_fee` 使用 `TempoChainSpec` 调用；一项测试拒绝使用 T0 基础手续费的 T1 子区块头。 | 区块头必须匹配硬分叉推导的基础手续费。 |
| 交易池 | 注释说明："由于 Tempo 具有固定基础手续费，插入后优先级不会改变。" | 池排序假设基础手续费不波动。 |

手续费模型发现：Payment Lane 具有经验证的容量差异化，而非独立的 Payment Lane 基础手续费计划。TIP-1010 的 `2 x 10^10` attodollars/gas 值支持约 0.1 美分的 TIP-20 转账定价目标，源码审查证实这是 T1+ 协议基础手续费。EIP-1559 交易字段和 `effective_gas_price` 仍然存在，但它们在硬分叉固定基础手续费下运行，并不意味着基于使用率调整的基础手续费曲线。

TIP-1016 在 Gas 计账讨论中包含关于"基础手续费更新规则"的文字。对于 WHI-305，除非 WHI-315 锁定到显示不同 `next_block_base_fee` 实现的更晚源码提交，否则应将当前运行时实现视为更高优先级。

支付分类也在演进中：当前 Payment Lane 规范使用 TIP-20 前缀检查，而 Draft TIP-1045 将 T5 的允许列表和空访问列表规则正式化。WHI-315/316 应按协议版本进行比较。

### 状态创建成本差异

| 操作 | TIP-1000 / TIP-1016 结果 |
| -- | -- |
| 新状态元素 | TIP-1000 将新的零到非零状态创建提升至 250,000 Gas；TIP-1016 将成本拆分为常规 Gas + 状态 Gas。 |
| 账户创建 | nonce 首次从 0 -> 1 时共 250,000 Gas。 |
| 合约创建 | 500,000 预付成本；TIP-1016 将代码存储提升至 2,500 gas/字节，拆分为 200 常规 + 2,300 状态 Gas。 |
| TIP-20 向已有地址转账 | ~50,000 常规 Gas；TIP-1010 以此推导 500ms 出块假设下约 20,000 TPS 的设计目标。 |
| TIP-20 向新地址转账 | ~70,000 常规 Gas + 230,000 状态 Gas；在 TIP-1016 下状态 Gas 须支付但不计入区块限额。 |

TIP-1016 最具价值的含义在于：它使状态增长保持高成本，同时不让状态创建消耗支付区块容量。文档估计，在无豁免的情况下，新账户转账容量约为 1,700 次/区块，采用储量模型后提升至约 7,150 次/区块，而现有账户转账容量维持在约 10,000 次/区块。

### 与 Mantle 共识/区块生产的比较

| 维度 | Tempo | Mantle | 备注 |
| -- | -- | -- | -- |
| 核心模型 | 具有 Simplex BFT 验证者的专用 L1。 | 基于 OP Stack 的 rollup，含 sequencer、batcher、proposer/prover 及 Ethereum 结算。 | 已验证。 |
| 区块生产者 | 由 VRF 选出的分布式验证者 proposer/leader。 | Sequencer 接收交易并生产 rollup 区块；文档中 sequencer 节点不开放。 | 已验证。 |
| 最终性路径 | 直接确定性 BFT 最终性。 | Sequencer 收录 -> 批处理/DA -> 证明/状态提交 -> L1 验证/最终确认。 | 用户侧确切最终性为 \[NEEDS VERIFICATION\]。 |
| DA | 审查文档中使用 Tempo 原生区块数据。 | 文档包含 EigenDA 语言和更新的 Ethereum blobs 迁移语言。 | 目标快照的状态为 \[NEEDS VERIFICATION\]。 |
| 支付优先级 | 共识强制执行的非支付 Gas 上限。 | 未发现官方专用支付通道；Mantle 文档描述按 base/priority fee 的私有交易池排序。 | 若路线图/源码另有说明则为 \[NEEDS VERIFICATION\]。 |
| 手续费 | 硬分叉固定 Tempo 基础手续费，EIP-1559 交易字段，无单独验证的 Payment Lane 手续费曲线。 | Arsia 文档：L2 执行手续费 + L1 数据手续费 + 运营商手续费，动态 EIP-1559，DA 占用感知的区块管理。 | Tempo 源码在提交 `496fbbd7` 处验证；Mantle Arsia 由文档验证。 |

## Mantle 相关性说明

Mantle 能否实现 Payment Lane 或优先区块空间？

* 软性 sequencer 优先化在技术上可行，但比 Tempo 的设计弱。Tempo 的通道是区块有效性/Gas 计账不变量，而非仅仅是 mempool 排序规则。由于未审查 Mantle 源码，此 Mantle 可行性说法为 \[NEEDS VERIFICATION\]。
* 与 Tempo 等效的 Mantle 设计需要支付分类、通道 Gas 计账、手续费估算语义，以及通过 OP Stack 派生/证明规则或其他可审计机制进行强制执行。
* 当前 Mantle 文档未显示官方专用支付通道，仅显示私有交易池和按 base fee / priority fee 处理交易。

WHI-316 建议评分的层级表：

| 层级 | 示例实现 | 保证强度 | 等同于 Tempo Payment Lane？ |
| -- | -- | -- | -- |
| 应用/生态系统层 | 特定应用优先队列、批量支付器、首选中继器。 | 帮助特定工作流但不约束区块生产。 | 否。有用的产品工具，非协议区块空间。 |
| 中间件/运营级 sequencer 策略 | Sequencer 按本地策略对支付形态交易进行排序或预留容量。 | 若遵守则用户体验更好，但较弱，因为用户必须信任 sequencer 运营和策略连续性。 | 部分。更易上线，保证更弱。 |
| 协议级派生/证明强制规则 | OP Stack 派生、有效性/故障证明或区块有效性规则拒绝违反支付通道 Gas 计账的区块。 | 最强；使通道行为可审计/可强制执行。 | 最接近 Tempo。工程和治理成本最高。 |

OP Stack 的 sequencer 模型对比如何？

* Tempo 将区块生产分布在 BFT 验证者之间；Mantle 将 L2 区块生产集中在 sequencer 基础设施中，下游进行 Ethereum 结算/证明。
* Tempo 的最终性在其链上直接且确定。Mantle 的最终性必须区分 sequencer 收录与 DA/证明/L1 最终确认。
* 对于 WHI-315：包含版本锁定的 Mantle DA 行，不要将"EigenDA"作为永恒的当前事实。
* 对于 WHI-316：产品问题是 Mantle 优先通道应被建模为应用/生态系统队列、软性 sequencer 策略，还是协议级派生/证明强制规则。

## 来源注册表

| # | URL | 描述 | 提取的关键数据 |
| -- | -- | -- | -- |
| 1 | [https://docs.tempo.xyz/llms.txt](https://docs.tempo.xyz/llms.txt) | Tempo 文档索引 | 相关协议文档和 TIP 页面。 |
| 2 | [https://docs.tempo.xyz/protocol/blockspace/consensus.md](https://docs.tempo.xyz/protocol/blockspace/consensus.md) | 共识文档 | Simplex BFT、~600ms 出块、最终性、验证者集、BFT 阈值。 |
| 3 | [https://docs.rs/commonware-consensus/0.0.65/commonware_consensus/simplex/](https://docs.rs/commonware-consensus/0.0.65/commonware_consensus/simplex/) | Commonware Simplex 文档 | 2 跳出块时间、3 跳最终确认、VRF、应用定义区块格式。 |
| 4 | [https://tempo.xyz/blog/tempo-commonware](https://tempo.xyz/blog/tempo-commonware) | Tempo x Commonware 博客 | Commonware 采用及 <250ms 作为未来目标。 |
| 5 | [https://corporate.visa.com/en/sites/visa-perspectives/newsroom/visa-tempo-network-validator.html](https://corporate.visa.com/en/sites/visa-perspectives/newsroom/visa-tempo-network-validator.html) | Visa 验证者公告 | Visa/Stripe/Zodia 作为首批外部验证者。 |
| 6 | [https://docs.tempo.xyz/protocol/blockspace/overview.md](https://docs.tempo.xyz/protocol/blockspace/overview.md) | 区块空间概览 | 区块头字段、区块体顺序、系统交易。 |
| 7 | [https://docs.tempo.xyz/protocol/blockspace/payment-lane-specification.md](https://docs.tempo.xyz/protocol/blockspace/payment-lane-specification.md) | Payment Lane 规范 | 支付分类和非支付 Gas 上限。 |
| 8 | [https://docs.tempo.xyz/protocol/tips/tip-1000.md](https://docs.tempo.xyz/protocol/tips/tip-1000.md) | TIP-1000 | 状态创建成本提升。 |
| 9 | [https://docs.tempo.xyz/protocol/tips/tip-1010.md](https://docs.tempo.xyz/protocol/tips/tip-1010.md) | TIP-1010 | 主网 Gas 参数、支付容量、20k TPS 目标计算、T1 基础手续费目标。 |
| 10 | [https://docs.tempo.xyz/protocol/tips/tip-1016.md](https://docs.tempo.xyz/protocol/tips/tip-1016.md) | TIP-1016 | 储量模型和状态 Gas 豁免；文字提及基础手续费更新规则，但当前源码覆盖了运行时基础手续费选择。 |
| 11 | [https://docs.tempo.xyz/protocol/tips/tip-1031.md](https://docs.tempo.xyz/protocol/tips/tip-1031.md) | TIP-1031 | 区块头共识上下文。 |
| 12 | [https://tips.sh/1045](https://tips.sh/1045) | TIP-1045 Draft | 未来允许列表支付分类。 |
| 13 | [https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/primitives/src/header.rs#L7-L58](https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/primitives/src/header.rs#L7-L58) | Tempo 源码 | 区块头/上下文实现。 |
| 14 | [https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/payload/builder/src/lib.rs#L303-L309](https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/payload/builder/src/lib.rs#L303-L309) | Tempo 源码 | 共享/非共享/通用 Gas 计算。 |
| 15 | [https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/payload/builder/src/lib.rs#L480-L535](https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/payload/builder/src/lib.rs#L480-L535) | Tempo 源码 | 构建器通道强制执行。 |
| 16 | [https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/chainspec/src/constants.rs#L14-L29](https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/chainspec/src/constants.rs#L14-L29) | Tempo 源码 | T0/T1 基础手续费常量。 |
| 17 | [https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/chainspec/src/hardfork.rs#L196-L208](https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/chainspec/src/hardfork.rs#L196-L208) | Tempo 源码 | `TempoHardfork::base_fee()` 硬分叉推导的基础手续费。 |
| 18 | [https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/chainspec/src/spec.rs#L322-L324](https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/chainspec/src/spec.rs#L322-L324) | Tempo 源码 | `next_block_base_fee` 忽略父区块使用率并返回活跃硬分叉基础手续费。 |
| 19 | [https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/evm/src/lib.rs#L174-L179](https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/evm/src/lib.rs#L174-L179) | Tempo 源码 | 区块构建使用 `next_block_base_fee`。 |
| 20 | [https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/consensus/src/lib.rs#L128-L132](https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/consensus/src/lib.rs#L128-L132) | Tempo 源码 | 区块头验证调用针对 Tempo chain spec 的基础手续费验证。 |
| 21 | [https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/consensus/src/lib.rs#L719-L751](https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/consensus/src/lib.rs#L719-L751) | Tempo 源码测试 | 错误的 T1 基础手续费被拒绝为 `BaseFeeDiff`。 |
| 22 | [https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/transaction-pool/src/tt_2d_pool.rs#L76-L80](https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/transaction-pool/src/tt_2d_pool.rs#L76-L80) | Tempo 源码 | 交易池假设基础手续费为常量。 |
| 23 | [https://docs.mantle.xyz/network/system-information/off-chain-system/node-introduction.md](https://docs.mantle.xyz/network/system-information/off-chain-system/node-introduction.md) | Mantle 节点文档 | Sequencer/batcher/proposer 角色。 |
| 24 | [https://docs.mantle.xyz/network/for-node-operators/network-roles.md](https://docs.mantle.xyz/network/for-node-operators/network-roles.md) | Mantle 角色 | Sequencer/proposer/batcher/DA 节点不开放。 |
| 25 | [https://docs.mantle.xyz/network/system-information/transaction-lifecycle.md](https://docs.mantle.xyz/network/system-information/transaction-lifecycle.md) | Mantle 生命周期 | Blobs、证明、L1 最终确认路径。 |
| 26 | [https://docs.mantle.xyz/network/for-developers/the-differences-between-mantle-op-stack-and-ethereum.md](https://docs.mantle.xyz/network/for-developers/the-differences-between-mantle-op-stack-and-ethereum.md) | Mantle OP Stack 差异 | OP Stack 基础和 EigenDA 语言。 |
| 27 | [https://docs.mantle.xyz/network/introduction/updated-notices/migration-of-data-availability-to-ethereum-blobs.md](https://docs.mantle.xyz/network/introduction/updated-notices/migration-of-data-availability-to-ethereum-blobs.md) | Mantle DA 迁移 | EigenDA 至 blobs 迁移注意事项。 |
| 28 | [https://docs.mantle.xyz/network/introduction/whats-new-in-mantle-v2-arsia.md](https://docs.mantle.xyz/network/introduction/whats-new-in-mantle-v2-arsia.md) | Mantle Arsia | 模块化手续费模型、动态 EIP-1559、OP Stack 对齐。 |

## 可信度评估

* ✅ 已验证 — Tempo 通过 Commonware 使用 Simplex BFT，具有确定性最终确认区块语义。
* ✅ 已验证 — Tempo 文档支持 ~600ms 出块；在无更多证据的情况下，不应将 <250ms 表述为当前生产状态。
* ✅ 已验证 — Tempo 从许可/机构验证者开始，有向无许可验证迈进的路径。
* ✅ 已验证 — Visa/Stripe/Zodia 为首批外部验证者。
* ✅ 已验证 — Tempo 区块头和源码包含通道 Gas 字段和共识上下文。
* ✅ 已验证 — Payment Lane 是容量/Gas 限额强制执行，而非独立验证的手续费曲线。
* ✅ 已验证 — Tempo 当前源码使用硬分叉固定基础手续费：T0 = `10_000_000_000`，T1+ = `20_000_000_000` attodollars/gas；`next_block_base_fee` 忽略父区块使用率。
* ✅ 已验证 — Tempo 支持 EIP-1559 交易字段/有效 Gas 价格计算，但这与动态协议基础手续费调整不同。
* ✅ 已验证 — TIP-1010 Gas 参数支持 500ms 假设下约 20k TPS 的设计目标计算。
* ✅ 已验证 — TIP-1000/TIP-1016 将状态增长抑制与状态 Gas 豁免于区块限额相结合。
* ✅ 已验证 — Mantle 基于 OP Stack 并使用 sequencer 架构。
* ⚠️ 推断 — Mantle 可在 sequencer 策略层面实现软性优先通道，但匹配 Tempo 的保证可能需要协议级强制执行。
* ❓ 不确定 — TIP-1045 支付分类的当前活跃状态。
* ❓ 不确定 — WHI-315 比较快照的确切 Mantle DA 模式。
* ❓ 不确定 — 完整的 Tempo 验证者准入/移除/惩罚流程。

## 待解问题

* \[NEEDS VERIFICATION\] 最终报告应使用哪个 Tempo 协议版本进行支付分类：基于前缀的规范还是 TIP-1045 允许列表？
* \[NEEDS VERIFICATION\] Tempo 主网的确切活跃验证者数量和完整的当前验证者名单是什么？
* \[NEEDS VERIFICATION\] 正式的验证者准入/移除/惩罚流程及向无许可验证迈进的路径是什么？
* \[NEEDS VERIFICATION\] <250ms 最终性仅为路线图目标，还是已在可验证环境中实现？
* \[NEEDS VERIFICATION\] 除共享固定基础手续费机制和容量资格外，Payment Lane 是否有任何单独的手续费/优先小费行为？
* \[NEEDS VERIFICATION\] 在比较快照中，Mantle 当前使用 EigenDA、Ethereum blobs，还是处于迁移中？
* \[NEEDS VERIFICATION\] 对于 WHI-316，Mantle 优先通道应被建模为应用/生态系统队列、sequencer 策略、派生规则，还是证明强制的有效性规则？
* \[NEEDS VERIFICATION\] TIP-1010 引用的子块规范未单独审查；共享 Gas 和验证者子块可能需要后续深入研究。
