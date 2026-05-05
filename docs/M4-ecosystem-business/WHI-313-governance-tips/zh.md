# [章节] TIP 治理、网络升级与工程速度

## 第一节：执行摘要

Tempo 呈现出一种快速但高度受控的协议演进模型：TIP-0000 定义了从草稿到主网激活的内部、评审门控 TIP 生命周期，而节点文档则规定了以测试网优先上线、主网提前告知窗口为特点的每月硬分叉节奏。[来源：https://docs.tempo.xyz/protocol/tips/tip-0000.md](https://docs.tempo.xyz/protocol/tips/tip-0000.md)；[来源：https://docs.tempo.xyz/guide/node/upgrade-cadence.md](https://docs.tempo.xyz/guide/node/upgrade-cadence.md)

截至 2026-05-04 的已核实公链状态为主网上 T3 活跃；T2 和 T3 已通过升级文档、RPC fork 时间表和本地 chainspec 确认，而 T4 仅核实为草稿元 TIP，未找到官方激活时间戳。[来源：https://docs.tempo.xyz/protocol/upgrades/t2.md](https://docs.tempo.xyz/protocol/upgrades/t2.md)；[来源：https://docs.tempo.xyz/protocol/upgrades/t3.md](https://docs.tempo.xyz/protocol/upgrades/t3.md)；[来源：https://docs.tempo.xyz/protocol/rpc.md](https://docs.tempo.xyz/protocol/rpc.md)；[来源：https://docs.tempo.xyz/protocol/tips/tip-1046.md](https://docs.tempo.xyz/protocol/tips/tip-1046.md)；来源：本地代码，/Users/whisker/Work/src/networks/tempo/tempo/crates/chainspec/src/genesis/presto.json

## 第二节：来源索引 / 关键发现

### 关键发现

* TIP-0000 定义了生命周期 `草稿 -> 审核中 -> 待考量 -> 已批准/待办/已拒绝 -> 已排期 -> 测试网 -> 主网`，并明确表示目前不接受外部 TIP 提交。[来源：https://docs.tempo.xyz/protocol/tips/tip-0000.md](https://docs.tempo.xyz/protocol/tips/tip-0000.md)
* TIP 评审以工程为主导、以风险为门控：草稿需包含问题陈述/设计/假设/备选方案/威胁模型/工具影响/成功标准，并经过利益相关方评审、工程评审、安全评审、影响评审，以及工程/研究/安全批准，才能进入网络升级会议考量。[来源：https://docs.tempo.xyz/protocol/tips/tip-0000.md](https://docs.tempo.xyz/protocol/tips/tip-0000.md)
* Tempo 记录了每月升级节奏：测试网激活至少提前 3 天公告，主网激活至少提前 7 天公告，主网通常在测试网后约一周跟进。[来源：https://docs.tempo.xyz/guide/node/upgrade-cadence.md](https://docs.tempo.xyz/guide/node/upgrade-cadence.md)
* T2 主网激活记录于 2026 年 3 月 31 日，时间戳 `1774965600`；T2 包含复合转账策略、TIP-20 permit 支持、Validator Config V2 和 TIP-1036 安全/审计加固。[来源：https://docs.tempo.xyz/protocol/upgrades/t2.md](https://docs.tempo.xyz/protocol/upgrades/t2.md)；[来源：https://docs.tempo.xyz/guide/node/network-upgrades.md](https://docs.tempo.xyz/guide/node/network-upgrades.md)
* T3 主网激活记录于 2026 年 4 月 27 日，时间戳 `1777298400`；T3 包含增强访问密钥、签名验证预编译合约和 TIP-20 虚拟地址。[来源：https://docs.tempo.xyz/protocol/upgrades/t3.md](https://docs.tempo.xyz/protocol/upgrades/t3.md)；[来源：https://docs.tempo.xyz/guide/node/network-upgrades.md](https://docs.tempo.xyz/guide/node/network-upgrades.md)
* `tempo_forkSchedule` 目前报告主网 `active: "T3"`，时间表包含 T0/T1/T1A/T1B/T1C/T2/T3，无 T4 条目。[来源：https://docs.tempo.xyz/protocol/rpc.md](https://docs.tempo.xyz/protocol/rpc.md)；2026-05-04 对 https://rpc.tempo.xyz 的实时 RPC 调用
* `tips.sh` 在 2026-05-04 列出 52 个可见 TIP 变体：草稿 33 个，审核中 3 个，已批准 5 个，测试网 4 个，主网 6 个，待办 1 个。[来源：https://tips.sh/](https://tips.sh/)
* 可见的草稿/已批准流水线集中于稳定币 DEX 路由、地址/策略控制、MPP/通道托管、支付分类、管理员/访问密钥加固和交易签名改进。[来源：https://tips.sh/](https://tips.sh/)
* Tempo 的公开主网公告日期为 2026 年 3 月 18 日，而本地 chainspec 中有更早的 T0/T1 激活时间戳；应将 3 月 18 日视为公开/主网可用性日期，而非 chainspec 创世时间。[来源：https://tempo.xyz/blog/mainnet](https://tempo.xyz/blog/mainnet)；来源：本地代码，/Users/whisker/Work/src/networks/tempo/tempo/crates/chainspec/src/genesis/presto.json
* Ethereum 的 EIP 流程是面向公众/社区的，作者负责构建社区共识，编辑处理行政/编辑工作；这与 Tempo 当前仅限内部的 TIP 提交有所不同。[来源：https://eips.ethereum.org/EIPS/eip-1](https://eips.ethereum.org/EIPS/eip-1)；[来源：https://docs.tempo.xyz/protocol/tips/tip-0000.md](https://docs.tempo.xyz/protocol/tips/tip-0000.md)
* Mantle MIPs 是代币持有者治理制度的产物，以论坛讨论形式提出，由委托的 $MNT 持有者通过 Snapshot 投票，批准后大多在链下实施；这与 Tempo 的协议规范到升级流水线有所不同。[来源：https://docs.mantle.xyz/governance/introduction/overview.md](https://docs.mantle.xyz/governance/introduction/overview.md)；[来源：https://docs.mantle.xyz/governance/parameters/governance.md](https://docs.mantle.xyz/governance/parameters/governance.md)

### 来源注册表

| \# | URL / 来源 | 描述 | 提取的关键数据 |
| -- | -- | -- | -- |
| 1 | [https://docs.tempo.xyz/llms.txt](https://docs.tempo.xyz/llms.txt) | Tempo 官方文档索引 | 确认 TIPs、升级、支付通道、费用、交易、区域的相关文档。 |
| 2 | [https://docs.tempo.xyz/protocol/tips/tip-0000.md](https://docs.tempo.xyz/protocol/tips/tip-0000.md) | TIP 流程 | 生命周期、评审门控、仅限内部提交、批准流程、网络升级会议。 |
| 3 | [https://tips.sh/](https://tips.sh/) | 当前可见 TIP 列表 | 2026-05-04 共 52 个可见 TIP 变体及当前状态分布。 |
| 4 | [https://docs.tempo.xyz/guide/node/upgrade-cadence.md](https://docs.tempo.xyz/guide/node/upgrade-cadence.md) | 升级节奏 | 每月硬分叉节奏、测试网/主网提前告知窗口、发布优先级类别。 |
| 5 | [https://docs.tempo.xyz/guide/node/network-upgrades.md](https://docs.tempo.xyz/guide/node/network-upgrades.md) | 节点升级时间线 | T2/T3 发布、激活日期、发布优先级、补丁版本。 |
| 6 | [https://docs.tempo.xyz/protocol/upgrades/t2.md](https://docs.tempo.xyz/protocol/upgrades/t2.md) | T2 升级页面 | T2 功能包和激活时间戳。 |
| 7 | [https://docs.tempo.xyz/protocol/upgrades/t3.md](https://docs.tempo.xyz/protocol/upgrades/t3.md) | T3 升级页面 | T3 功能包、破坏性变更、SDK 兼容性、激活时间戳。 |
| 8 | [https://docs.tempo.xyz/protocol/tips/tip-1046.md](https://docs.tempo.xyz/protocol/tips/tip-1046.md) | T4 元 TIP | T4 加固包规范为草稿；页面中无激活日期。 |
| 9 | [https://docs.tempo.xyz/protocol/rpc.md](https://docs.tempo.xyz/protocol/rpc.md) | Tempo RPC 参考 | `tempo_forkSchedule` 字段和示例时间表；实时 RPC 也返回 T3 活跃。 |
| 10 | [https://tempo.xyz/blog/mainnet](https://tempo.xyz/blog/mainnet) | 公开主网公告 | 2026 年 3 月 18 日公开主网可用性和 MPP 启动背景。 |
| 11 | 本地代码：`/Users/whisker/Work/src/networks/tempo/tempo/crates/chainspec/src/genesis/presto.json` | 主网 chainspec | `t2Time: 1774965600`，`t3Time: 1777298400`，无 `t4Time`。 |
| 12 | 本地代码：`/Users/whisker/Work/src/networks/tempo/tempo/crates/chainspec/src/spec.rs` | Fork 逻辑测试 | 主网和 Moderato 测试断言最新 fork 在最大时间戳处为 T3。 |
| 13 | 本地代码：`/Users/whisker/Work/src/networks/tempo/tempo/crates/chainspec/src/hardfork.rs` | Fork 激活映射 | 主网/Moderato T4 激活时间戳返回 `None`。 |
| 14 | 本地 git：`/Users/whisker/Work/src/networks/tempo/tempo`，分支 `main`，HEAD `496fbbd7` | 工程活动信号 | 自 2026-03-18 起 `main` 上 342 次提交；自 2026-03-18 起所有引用共 1370 次提交。 |
| 15 | [https://eips.ethereum.org/EIPS/eip-1](https://eips.ethereum.org/EIPS/eip-1) | Ethereum EIP 流程 | EIP 目的、公开作者/推进者角色、EIP 编辑、AllCoreDevs 协调。 |
| 16 | [https://docs.mantle.xyz/governance/introduction/overview.md](https://docs.mantle.xyz/governance/introduction/overview.md) | Mantle 治理概览 | MIPs 授权变更；论坛反馈后进行 Snapshot 投票；实施可在链上或链下进行。 |
| 17 | [https://docs.mantle.xyz/governance/parameters/governance.md](https://docs.mantle.xyz/governance/parameters/governance.md) | Mantle 治理参数 | 链下治理、Snapshot、委托、20 万 MNT 提案门槛、7 天投票期、1 亿 MNT 法定人数。 |
| 18 | [https://docs.mantle.xyz/governance/guidance/g0001.md](https://docs.mantle.xyz/governance/guidance/g0001.md) | Mantle 治理指引 | 普通治理流程历时 2-4 周，最少 7 天论坛讨论和 7 天投票。 |
| 19 | [https://docs.mantle.xyz/network/for-node-operators/network-updates/changelogs/mantle-v2-v1.5.4-arsia-upgrade.md](https://docs.mantle.xyz/network/for-node-operators/network-updates/changelogs/mantle-v2-v1.5.4-arsia-upgrade.md) | Mantle Arsia 发布 | 主网 Arsia 于 2026 年 4 月 22 日激活，节点运营商须升级。 |
| 20 | [https://docs.mantle.xyz/network/introduction/updated-notices/arsia-upgrade-mantles-new-fee-model-and-op-stack-alignment.md](https://docs.mantle.xyz/network/introduction/updated-notices/arsia-upgrade-mantles-new-fee-model-and-op-stack-alignment.md) | Mantle Arsia 概览 | 基于压缩的费用模型、运营商费用、动态 EIP-1559 参数、OP Stack 对齐。 |

## 第三节：详细发现 / 技术深度分析

### TIP 治理流程

Tempo 当前的治理流程并非公开的 DAO 提案流程；TIP-0000 表示目前不接受外部 TIP 提交。[来源：https://docs.tempo.xyz/protocol/tips/tip-0000.md](https://docs.tempo.xyz/protocol/tips/tip-0000.md)

TIP 始于一位负责人、一个 `tip/xxxx` 分支、一个草稿 PR，以及包含问题陈述、设计、假设、备选方案、威胁模型、工具/用户影响和成功标准的完整规范。[来源：https://docs.tempo.xyz/protocol/tips/tip-0000.md](https://docs.tempo.xyz/protocol/tips/tip-0000.md)

正式评审需要：利益相关方评审、证明该问题值得现在解决的依据、工程可行性/健壮性评审、安全评审、工具/集成商/合作伙伴的影响评审，以及工程/研究/安全批准。[来源：https://docs.tempo.xyz/protocol/tips/tip-0000.md](https://docs.tempo.xyz/protocol/tips/tip-0000.md)

网络升级会议决定"待考量"状态的 TIP 是否进入已批准、待办或已拒绝状态，而已批准的 TIP 只有在容量、目标升级、时间安排理由和实施就绪规范均具备时，才会进入已排期状态。[来源：https://docs.tempo.xyz/protocol/tips/tip-0000.md](https://docs.tempo.xyz/protocol/tips/tip-0000.md)

### TIP 状态分布（2026-05-04）

来源：2026-05-04 `tips.sh` 可见列表。[来源：https://tips.sh/](https://tips.sh/)

| 状态 | 数量 | 备注 |
| -- | -- | -- |
| 草稿 | 33 | 大多数流水线工作仍处于早期阶段。 |
| 审核中 | 3 | 包含 TIP-1036，尽管 T2 文档指出 T2 硬分叉已包含 TIP-1036；状态同步需检查。 |
| 已批准 | 5 | 包含 TIP-0000-1、TIP-1016-1、TIP-1016-2、TIP-1031、TIP-1033-2。 |
| 测试网 | 4 | 包含 T3 相关 TIPs 和 TIP-1038，尽管 RPC 报告 T3 在主网已激活；状态同步需检查。 |
| 主网 | 6 | 包含 TIP-1000、TIP-1004、TIP-1009、TIP-1010、TIP-1015、TIP-1017。 |
| 待办 | 1 | TIP-1016 基础变体。 |
| 合计 | 52 | 数量与来源日期相关，不应视为固定值。 |

### 网络升级时间线

| 里程碑 | 已核实的激活情况/状态 | 证据 |
| -- | -- | -- |
| 公开主网可用性 | 2026 年 3 月 18 日博客公告称公开 RPC 端点已可用。 | [来源：https://tempo.xyz/blog/mainnet](https://tempo.xyz/blog/mainnet) |
| T2 Moderato | 2026 年 3 月 26 日 16:00 CET，时间戳 `1774537200`。 | [来源：https://docs.tempo.xyz/protocol/upgrades/t2.md](https://docs.tempo.xyz/protocol/upgrades/t2.md) |
| T2 Presto | 2026 年 3 月 31 日 16:00 CEST，时间戳 `1774965600`。 | [来源：https://docs.tempo.xyz/protocol/upgrades/t2.md](https://docs.tempo.xyz/protocol/upgrades/t2.md)；来源：本地代码，crates/chainspec/src/genesis/presto.json |
| T3 Moderato | 2026 年 4 月 21 日 16:00 CEST，时间戳 `1776780000`。 | [来源：https://docs.tempo.xyz/protocol/upgrades/t3.md](https://docs.tempo.xyz/protocol/upgrades/t3.md)；来源：本地代码，crates/chainspec/src/genesis/moderato.json |
| T3 Presto | 2026 年 4 月 27 日 16:00 CEST，时间戳 `1777298400`；实时 RPC 报告 T3 活跃。 | [来源：https://docs.tempo.xyz/protocol/upgrades/t3.md](https://docs.tempo.xyz/protocol/upgrades/t3.md)；[来源：https://docs.tempo.xyz/protocol/rpc.md](https://docs.tempo.xyz/protocol/rpc.md)；来源：本地代码，crates/chainspec/src/genesis/presto.json |
| T4 | 草稿元 TIP 已存在；在网络升级页面、RPC fork 时间表或本地 Presto chainspec 中均未发现激活日期。 | [来源：https://docs.tempo.xyz/protocol/tips/tip-1046.md](https://docs.tempo.xyz/protocol/tips/tip-1046.md)；[来源：https://docs.tempo.xyz/protocol/rpc.md](https://docs.tempo.xyz/protocol/rpc.md)；来源：本地代码，crates/chainspec/src/hardfork.rs |

以 3 月 18 日公开主网公告为基准，T2 主网在 13 天后激活，T3 主网在 40 天后激活；以 T2 到 T3 计算，主网硬分叉间隔为 27 天。[来源：https://tempo.xyz/blog/mainnet](https://tempo.xyz/blog/mainnet)；[来源：https://docs.tempo.xyz/protocol/upgrades/t2.md](https://docs.tempo.xyz/protocol/upgrades/t2.md)；[来源：https://docs.tempo.xyz/protocol/upgrades/t3.md](https://docs.tempo.xyz/protocol/upgrades/t3.md)

### 来自草稿/已批准 TIPs 的近期功能路线图

可见的草稿/已批准流水线指向一个以支付、发行方控制、稳定币流动性和交易/账户用户体验为核心的路线图。[来源：https://tips.sh/](https://tips.sh/)

| TIP | 当前可见状态 | 路线图信号 | 置信度 |
| -- | -- | -- | -- |
| TIP-1027-1 / TIP-1027-2 StablecoinDEX Swap-and-Send | 草稿 | 稳定币兑换加支付交付流程。 | ⚠️ 从标题/状态推断。[来源：https://tips.sh/](https://tips.sh/) |
| TIP-1028-1 / -2 / -3 地址级接收策略 | 草稿 | 更细粒度的接收端支付控制。 | ⚠️ 从标题/状态推断。[来源：https://tips.sh/](https://tips.sh/) |
| TIP-1033-1 / TIP-1033-2 双跳 FeeAMM 路由 | 草稿 / 已批准 | 更健壮的费用代币转换路径。 | ⚠️ 从标题/状态推断。[来源：https://tips.sh/](https://tips.sh/) |
| TIP-1034-1 / TIP-1034-2 TIP-20 Channel Escrow Precompile | 草稿 | 可能与 MPP 的支付通道/会话结算相关，但具体 MPP 关联需 TIP 正文核实。 | ❓ \[需要核实\] [来源：https://tips.sh/](https://tips.sh/)；[来源：https://docs.tempo.xyz/learn/tempo/machine-payments.md](https://docs.tempo.xyz/learn/tempo/machine-payments.md) |
| TIP-1045 支付交易分类 | 草稿 | 支付通道资格逻辑的扩展/细化。 | ⚠️ 从标题/状态推断。[来源：https://tips.sh/](https://tips.sh/)；[来源：https://docs.tempo.xyz/protocol/blockspace/payment-lane-specification.md](https://docs.tempo.xyz/protocol/blockspace/payment-lane-specification.md) |
| TIP-1049 管理员访问密钥 | 草稿 | 面向运营支付工作流的更多账户/密钥管理能力。 | ⚠️ 从标题/状态推断。[来源：https://tips.sh/](https://tips.sh/) |
| TIP-1050 P384 和 SHA-384 扩展 | 草稿 | 更广泛的企业/WebAuthn 签名兼容性。 | ⚠️ 从标题/状态推断。[来源：https://tips.sh/](https://tips.sh/)；[来源：https://docs.tempo.xyz/protocol/transactions/spec-tempo-transaction.md](https://docs.tempo.xyz/protocol/transactions/spec-tempo-transaction.md) |
| TIP-1051 Tempo 交易和密钥授权的 EIP-712 签名 | 草稿 | 更好的钱包/开发者签名人体工程学。 | ⚠️ 从标题/状态推断。[来源：https://tips.sh/](https://tips.sh/)；[来源：https://docs.tempo.xyz/protocol/transactions/spec-tempo-transaction.md](https://docs.tempo.xyz/protocol/transactions/spec-tempo-transaction.md) |

TIP-1043 / Block Access Lists 在本次审查的官方来源中未找到，应保持\[需要核实\]状态。[来源：https://tips.sh/](https://tips.sh/)；[来源：https://docs.tempo.xyz/llms.txt](https://docs.tempo.xyz/llms.txt)

### 工程速度评估

Tempo 官方升级节奏目标为每月协议升级，已核实的 T2 到 T3 主网间隔为 27 天。[来源：https://docs.tempo.xyz/guide/node/upgrade-cadence.md](https://docs.tempo.xyz/guide/node/upgrade-cadence.md)；[来源：https://docs.tempo.xyz/protocol/upgrades/t2.md](https://docs.tempo.xyz/protocol/upgrades/t2.md)；[来源：https://docs.tempo.xyz/protocol/upgrades/t3.md](https://docs.tempo.xyz/protocol/upgrades/t3.md)

Tempo 也会在硬分叉之间发布补丁版本，用于安全、性能和非共识修复，优先级类别为必需、推荐和仅 RPC。[来源：https://docs.tempo.xyz/guide/node/upgrade-cadence.md](https://docs.tempo.xyz/guide/node/upgrade-cadence.md)；[来源：https://docs.tempo.xyz/guide/node/network-upgrades.md](https://docs.tempo.xyz/guide/node/network-upgrades.md)

本地 git 活动很高，但应视为粗略的活动信号，而非干净的交付指标：在分支 `main`、HEAD `496fbbd7` 上，`git rev-list --count --since=2026-03-18 HEAD` 返回 342 次提交，`git rev-list --count --since=2026-03-18 --all` 返回 1370 次提交。[来源：本地 git，/Users/whisker/Work/src/networks/tempo/tempo]

## 第四节：Tempo 设计本质

Tempo 的治理设计更接近于工程 RFC 和发布火车系统，而非代币持有者治理：一个提案在发布前需要有具名负责人、评审证据、明确的威胁建模、安全评审和升级会议排期。[来源：https://docs.tempo.xyz/protocol/tips/tip-0000.md](https://docs.tempo.xyz/protocol/tips/tip-0000.md)

升级机制以运营商为中心：硬分叉首先在测试网激活，公开文档规定了提前告知时间，发布版本带有运营优先级标签。[来源：https://docs.tempo.xyz/guide/node/upgrade-cadence.md](https://docs.tempo.xyz/guide/node/upgrade-cadence.md)；[来源：https://docs.tempo.xyz/guide/node/network-upgrades.md](https://docs.tempo.xyz/guide/node/network-upgrades.md)

通过草稿/已批准 TIPs 可见的路线图并非通用 EVM 维护；它集中于稳定币支付执行、费用转换、策略/合规控制、密钥管理和支付专属交易分类。[来源：https://tips.sh/](https://tips.sh/)；[来源：https://docs.tempo.xyz/protocol/blockspace/payment-lane-specification.md](https://docs.tempo.xyz/protocol/blockspace/payment-lane-specification.md)；[来源：https://docs.tempo.xyz/protocol/fees/spec-fee.md](https://docs.tempo.xyz/protocol/fees/spec-fee.md)

## 第五节：EVM / Mantle 启示 / Mantle 相关性说明

### 与 Ethereum EIP 的对比

Ethereum EIPs 是面向 Ethereum 社区的公开设计文档，EIP 作者/推进者负责构建社区共识并记录异议。[来源：https://eips.ethereum.org/EIPS/eip-1](https://eips.ethereum.org/EIPS/eip-1)

Ethereum 的流程区分作者、EIP 编辑和 Ethereum 核心开发者；编辑分配编号并合并格式正确的 EIPs，但不进行技术判断，而核心 EIPs 通过 AllCoreDevs 粗略共识协调。[来源：https://eips.ethereum.org/EIPS/eip-1](https://eips.ethereum.org/EIPS/eip-1)

Tempo 目前的提案接收范围更窄（仅限内部），但在排期前有更明确的内部工程/安全/研究门控。[来源：https://docs.tempo.xyz/protocol/tips/tip-0000.md](https://docs.tempo.xyz/protocol/tips/tip-0000.md)；[来源：https://eips.ethereum.org/EIPS/eip-1](https://eips.ethereum.org/EIPS/eip-1)

### 与 Mantle MIP 的对比

Mantle MIPs 是代币持有者治理机制：MIPs 以论坛讨论形式提出，经社区反馈修订后，由委托的 $MNT 持有者通过治理模块批准。[来源：https://docs.mantle.xyz/governance/introduction/overview.md](https://docs.mantle.xyz/governance/introduction/overview.md)；[来源：https://docs.mantle.xyz/governance/parameters/governance.md](https://docs.mantle.xyz/governance/parameters/governance.md)

Mantle 治理主要在链下进行：Snapshot 投票不会自动执行代码更新或国库操作，当前实施大多由核心贡献者团队在链下处理。[来源：https://docs.mantle.xyz/governance/parameters/governance.md](https://docs.mantle.xyz/governance/parameters/governance.md)

Mantle 的指引指出普通治理历时 2-4 周，至少需要 7 天论坛讨论和 7 天治理投票，这比 Tempo 记录的纯技术协议变更每月硬分叉列车更慢。[来源：https://docs.mantle.xyz/governance/guidance/g0001.md](https://docs.mantle.xyz/governance/guidance/g0001.md)；[来源：https://docs.tempo.xyz/guide/node/upgrade-cadence.md](https://docs.tempo.xyz/guide/node/upgrade-cadence.md)

Mantle 也已交付了必要的网络升级，例如 Arsia，于 2026 年 4 月 22 日在 Mantle 主网时间戳 `1776841200` 激活，节点运营商须进行升级。[来源：https://docs.mantle.xyz/network/for-node-operators/network-updates/changelogs/mantle-v2-v1.5.4-arsia-upgrade.md](https://docs.mantle.xyz/network/for-node-operators/network-updates/changelogs/mantle-v2-v1.5.4-arsia-upgrade.md)

### Mantle 相关性说明

Mantle 不应盲目照搬 Tempo 的每月节奏；相关经验是明确范围、状态、提前告知通讯、fork 时间表可见性和激活后权威来源文档的组合。[来源：https://docs.tempo.xyz/protocol/tips/tip-0000.md](https://docs.tempo.xyz/protocol/tips/tip-0000.md)；[来源：https://docs.tempo.xyz/guide/node/upgrade-cadence.md](https://docs.tempo.xyz/guide/node/upgrade-cadence.md)；[来源：https://docs.tempo.xyz/protocol/rpc.md](https://docs.tempo.xyz/protocol/rpc.md)

Mantle 可以从独立于代币持有者 MIP 授权的技术 RFC/TIP 式层面中受益，因为 Mantle 的官方文档将 MIPs 描述为广泛的治理授权，而非详细的实施规范。[来源：https://docs.mantle.xyz/governance/introduction/overview.md](https://docs.mantle.xyz/governance/introduction/overview.md)；[来源：https://docs.mantle.xyz/governance/parameters/governance.md](https://docs.mantle.xyz/governance/parameters/governance.md)

对于 WHI-315，对比轴应将治理合法性与工程发布机制分开：Mantle 拥有代币持有者授权；Tempo 拥有更严格的内部工程/研究/安全门控和有据可查的硬分叉列车。[来源：https://docs.mantle.xyz/governance/parameters/governance.md](https://docs.mantle.xyz/governance/parameters/governance.md)；[来源：https://docs.tempo.xyz/protocol/tips/tip-0000.md](https://docs.tempo.xyz/protocol/tips/tip-0000.md)

## 第六节：待解问题 / 需要核实 / 置信度评估

### 置信度评估

* ✅ 已核实：TIP-0000 生命周期、评审门控及当前仅限内部提交政策。[来源：https://docs.tempo.xyz/protocol/tips/tip-0000.md](https://docs.tempo.xyz/protocol/tips/tip-0000.md)
* ✅ 已核实：每月升级节奏和测试网/主网提前告知窗口。[来源：https://docs.tempo.xyz/guide/node/upgrade-cadence.md](https://docs.tempo.xyz/guide/node/upgrade-cadence.md)
* ✅ 已核实：来自文档、RPC 和本地 chainspec 的 T2 和 T3 激活时间戳。[来源：https://docs.tempo.xyz/protocol/upgrades/t2.md](https://docs.tempo.xyz/protocol/upgrades/t2.md)；[来源：https://docs.tempo.xyz/protocol/upgrades/t3.md](https://docs.tempo.xyz/protocol/upgrades/t3.md)；[来源：https://docs.tempo.xyz/protocol/rpc.md](https://docs.tempo.xyz/protocol/rpc.md)；来源：本地代码，crates/chainspec/src/genesis/presto.json
* ✅ 已核实：T4 元 TIP 以草稿形式存在，本地/源代码/RPC 检查未显示已排期的 T4 激活。[来源：https://docs.tempo.xyz/protocol/tips/tip-1046.md](https://docs.tempo.xyz/protocol/tips/tip-1046.md)；[来源：https://docs.tempo.xyz/protocol/rpc.md](https://docs.tempo.xyz/protocol/rpc.md)；来源：本地代码，crates/chainspec/src/hardfork.rs
* ✅ 已核实：来自 Mantle 官方文档的 Mantle 治理参数和 Arsia 主网升级事实。[来源：https://docs.mantle.xyz/governance/parameters/governance.md](https://docs.mantle.xyz/governance/parameters/governance.md)；[来源：https://docs.mantle.xyz/network/for-node-operators/network-updates/changelogs/mantle-v2-v1.5.4-arsia-upgrade.md](https://docs.mantle.xyz/network/for-node-operators/network-updates/changelogs/mantle-v2-v1.5.4-arsia-upgrade.md)
* ⚠️ 推断：草稿/已批准 TIP 路线图方向来自标题/状态；每个条目的确切功能语义需要单独的 TIP 正文审查。[来源：https://tips.sh/](https://tips.sh/)
* ⚠️ 推断：提交数量表明活动量高，但不是标准化的工程生产力指标。[来源：本地 git，/Users/whisker/Work/src/networks/tempo/tempo]
* ❓ 不确定：`tips.sh` 状态标签是否对某些已交付条目落后于网络激活文档。\[需要核实\] [来源：https://tips.sh/](https://tips.sh/)；[来源：https://docs.tempo.xyz/protocol/rpc.md](https://docs.tempo.xyz/protocol/rpc.md)

### 待解问题 / 需要核实

* \[需要核实\] T4 激活日期和 TIP-1046 以外的范围；官方文档、实时 RPC 和本地 Presto chainspec 在 2026-05-04 均未显示已排期的 T4 激活。[来源：https://docs.tempo.xyz/protocol/tips/tip-1046.md](https://docs.tempo.xyz/protocol/tips/tip-1046.md)；[来源：https://docs.tempo.xyz/protocol/rpc.md](https://docs.tempo.xyz/protocol/rpc.md)；来源：本地代码，crates/chainspec/src/genesis/presto.json
* \[需要核实\] `tips.sh` 状态同步：T3 相关条目显示为测试网，而 RPC 报告 T3 在主网已激活；TIP-1036 显示为审核中，而 T2 文档指出 T2 已包含 TIP-1036。[来源：https://tips.sh/](https://tips.sh/)；[来源：https://docs.tempo.xyz/protocol/upgrades/t2.md](https://docs.tempo.xyz/protocol/upgrades/t2.md)；[来源：https://docs.tempo.xyz/protocol/rpc.md](https://docs.tempo.xyz/protocol/rpc.md)
* \[需要核实\] TIP-1043 / Block Access Lists 在本次扫描的 `tips.sh` 或 `llms.txt` 中未找到。[来源：https://tips.sh/](https://tips.sh/)；[来源：https://docs.tempo.xyz/llms.txt](https://docs.tempo.xyz/llms.txt)
* \[需要核实\] TIP-1034 Channel Escrow Precompile 相对于 MPP 会话的确切设计和生产目标应从 TIP 正文或实现 PR 中核实。[来源：https://tips.sh/](https://tips.sh/)；[来源：https://docs.tempo.xyz/learn/tempo/machine-payments.md](https://docs.tempo.xyz/learn/tempo/machine-payments.md)
* \[需要核实\] 本地 git 提交数量在用作头条速度指标前，应针对合并策略、生成的提交和分支命名进行标准化处理。[来源：本地 git，/Users/whisker/Work/src/networks/tempo/tempo]

## 第七节：WHI-315 / WHI-316 输入内容

* WHI-315 应在以下独立轴上对比 Tempo 和 Mantle：提案接收、技术评审门控、公开治理合法性、硬分叉排期、运营商提前告知时间、实时 fork 时间表可见性和状态同步质量。[来源：https://docs.tempo.xyz/protocol/tips/tip-0000.md](https://docs.tempo.xyz/protocol/tips/tip-0000.md)；[来源：https://docs.mantle.xyz/governance/parameters/governance.md](https://docs.mantle.xyz/governance/parameters/governance.md)
* WHI-315 应将 Tempo T4 标记为未激活，除非协调员审查核实了更新的 fork 时间表；当前已核实状态为 T3 活跃。[来源：https://docs.tempo.xyz/protocol/rpc.md](https://docs.tempo.xyz/protocol/rpc.md)；来源：本地代码，crates/chainspec/src/hardfork.rs
* WHI-316 应将 Tempo 的每月升级列车视为高速协议迭代的设计模式，但对 Mantle 的建议应是建立协议 RFC/发布列车层，而不仅仅是缩短治理投票时间。[来源：https://docs.tempo.xyz/guide/node/upgrade-cadence.md](https://docs.tempo.xyz/guide/node/upgrade-cadence.md)；[来源：https://docs.mantle.xyz/governance/guidance/g0001.md](https://docs.mantle.xyz/governance/guidance/g0001.md)
* WHI-316 应建议 Mantle 在涉及费用市场、区块构建、协议记账或支付工作负载的变更时，将广泛的 MIP 授权与详细的实施规范分开。[来源：https://docs.mantle.xyz/governance/introduction/overview.md](https://docs.mantle.xyz/governance/introduction/overview.md)；[来源：https://docs.mantle.xyz/network/introduction/updated-notices/arsia-upgrade-mantles-new-fee-model-and-op-stack-alignment.md](https://docs.mantle.xyz/network/introduction/updated-notices/arsia-upgrade-mantles-new-fee-model-and-op-stack-alignment.md)
