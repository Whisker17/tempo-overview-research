# [章节] TIP-20 Token 标准与 TIP-403 合规策略

# 执行摘要

Tempo 将稳定币行为从每个 token 专属的 Solidity 合约迁移到协议级 TIP-20 预编译中，并在此公共 token 基底之上叠加 TIP-403 转账策略、Payment Lane、手续费支付、备注和奖励机制。对 Mantle 的主要战略启示是：Tempo 正在将合规稳定币发行打造为链原生原语，而 Mantle 的验证模型仍保持 EVM/ERC-20 兼容，因此将大多数发行方特定控制推入 token 合约或共享应用合约中。

# 主要发现

* TIP-20 以协议预编译套件的形式实现，而非发行方专属 Solidity 合约，同时保留 ERC-20 风格的余额、授权额度、转账和委托转账。\[来源：[https://docs.tempo.xyz/protocol/tip20/spec.md](https://docs.tempo.xyz/protocol/tip20/spec.md)\]
* TIP-20 补充了基础 ERC-20 所缺少的支付专属原语：转账/铸币/销毁上的 32 字节备注、奖励分发、转账策略、基于角色的控制、货币标识符、报价 token，以及 Fee AMM / DEX 流程使用的系统函数。\[来源：同上\]
* Payment Lane 通过 `general_gas_limit` 约束非支付类 gas，为支付类 transaction 预留区块空间；分类基于使用 TIP-20 支付前缀的 transaction 目标，而非可变链状态。\[来源：[https://docs.tempo.xyz/protocol/blockspace/payment-lane-specification.md](https://docs.tempo.xyz/protocol/blockspace/payment-lane-specification.md)\]
* TIP-403 在 `0x403c000000000000000000000000000000000000` 提供共享策略注册表，内置策略 ID 0 和 1 分别对应始终拒绝和始终允许；自定义策略从 ID 2 开始。\[来源：[https://docs.tempo.xyz/protocol/tip403/spec.md](https://docs.tempo.xyz/protocol/tip403/spec.md)\]
* TIP-20 token 默认 `transferPolicyId = 1`，并在 token 转移操作上强制执行所配置的 TIP-403 策略；奖励操作在转移资金前也会执行 TIP-403 检查。\[来源：[https://docs.tempo.xyz/protocol/tip20/spec.md](https://docs.tempo.xyz/protocol/tip20/spec.md)\]
* TIP-1015 在 `tips.sh` 上标记为 Mainnet/T2，通过复合策略扩展 TIP-403，分别对发送方、接收方和铸币接收方进行授权。\[来源：[https://tips.sh/1015](https://tips.sh/1015)\]
* TIP-20 Rewards 采用选择加入的奖励接收方模型和按 `1e18` 缩放的 `globalRewardPerToken` 累加器，无需遍历所有持有者即可完成奖励分发。\[来源：[https://docs.tempo.xyz/protocol/tip20-rewards/spec.md](https://docs.tempo.xyz/protocol/tip20-rewards/spec.md)\]
* TIP-1004 标记为 Mainnet/T2，为 TIP-20 添加 EIP-2612 风格的 `permit()`；`permit()` 改变授权额度状态，但直到实际发生 token 转账时才执行转账策略检查。\[来源：[https://tips.sh/1004](https://tips.sh/1004)\]
* TIP-1006 `burnAt` 在 `tips.sh` 上仅标记为 In Review / protocolVersion TBD；在协调员确认活跃网络状态之前，应将其视为提案或尚未验证的能力，而非已上线功能。\[来源：[https://tips.sh/1006](https://tips.sh/1006)\]
* TIP-1035 Implicit Approval List 在 `tips.sh` 上标记为 Draft/T5；若激活，FeeManager 和 StablecoinDEX 将能够通过 `system_transfer_from` 无需事先授权即可拉取 TIP-20 token，同时仍执行 TIP-403 及其他检查。\[来源：[https://tips.sh/1035](https://tips.sh/1035)\]
* Tempo 虚拟机没有原生 token 余额语义：`BALANCE` 和 `SELFBALANCE` 始终返回 0，因此合约应使用 TIP-20 `balanceOf` 查询 token 余额。\[来源：[https://docs.tempo.xyz/quickstart/evm-compatibility.md](https://docs.tempo.xyz/quickstart/evm-compatibility.md)\]
* Tempo Zones 文档表明 zone 节点可直接同步访问 Tempo Mainnet 状态（包括 TIP-403 策略信息），token 管理文档显示策略从 mainnet 继承至 zone；每条 zone 端转账的确切规则仍需源码级验证。\[来源：[https://docs.tempo.xyz/protocol/zones/architecture.md](https://docs.tempo.xyz/protocol/zones/architecture.md)；[https://docs.tempo.xyz/protocol/zones/execution.md](https://docs.tempo.xyz/protocol/zones/execution.md)\]
* Mantle 官方文档将 Mantle 描述为 EVM 兼容，并表示 ERC-20 合约的运作方式与 Ethereum 上相同；MNT 是 Mantle v2 的原生 L2 gas token。\[来源：[https://docs.mantle.xyz/network/introduction/overviews.md](https://docs.mantle.xyz/network/introduction/overviews.md)；[https://docs.mantle.xyz/network/for-developers/common-use-cases/adding-mantle-to-a-cex.md](https://docs.mantle.xyz/network/for-developers/common-use-cases/adding-mantle-to-a-cex.md)；[https://docs.mantle.xyz/network/system-information/fee-mechanism/native-token-migration.md](https://docs.mantle.xyz/network/system-information/fee-mechanism/native-token-migration.md)\]

# 技术深度解析

## TIP-20 与 ERC-20 功能对比

| 维度 | ERC-20 基线 | Tempo TIP-20 |
| -- | -- | -- |
| 实现模型 | 通常是每个 token 各自部署的 Solidity 合约。 | 协议预编译套件，所有 TIP-20 token 具有标准化行为。 |
| 部署 | 发行方部署 token 合约代码或 factory 克隆。 | 发行方调用 `TIP20Factory.createToken`；地址在 TIP-20 前缀下确定性生成。 |
| 基本 token 方法 | `name`、`symbol`、`decimals`、`totalSupply`、`balanceOf`、`transfer`、`approve`、`transferFrom`。 | 暴露 ERC-20 兼容方法，`decimals()` 固定为 6。 |
| 备注支持 | 非 ERC-20 标准；通常为自定义事件或应用层元数据。 | `transferWithMemo`、`transferFromWithMemo`、`mintWithMemo`、`burnWithMemo`，带固定 32 字节备注字段。 |
| 手续费 token 角色 | ERC-20 通常无法在 Ethereum 风格的链上直接支付 gas。 | 以 USD 计价的 TIP-20 token 可支付 transaction 手续费；Fee AMM 处理换算。 |
| 专属支付区块空间 | 非 token 标准的一部分。 | TIP-20 支付前缀 transaction 可访问 Payment Lane，非支付 gas 单独受限。 |
| 奖励 | 通常需要质押或分发合约，常需存款或按持有者计账。 | 内置选择加入的按比例奖励，含奖励每 token 累加器和领取流程。 |
| 合规控制 | 每个 token 的自定义逻辑，或发行方选择的外部白名单/黑名单合约。 | TIP-403 共享策略注册表；token 存储 `transferPolicyId` 并在 token 转移时强制执行策略检查。 |
| 发送方/接收方不对称 | 需要自定义实现。 | TIP-1015 复合策略分别检查发送方、接收方和铸币接收方策略。 |
| 管理控制 | 特定于实现的角色，如 owner/minter/pauser。 | 标准角色：`DEFAULT_ADMIN_ROLE`、`ISSUER_ROLE`、`PAUSE_ROLE`、`UNPAUSE_ROLE`、`BURN_BLOCKED_ROLE`；TIP-1006 提议 `BURN_AT_ROLE`。 |
| Permit | 通过 EIP-2612 的可选 ERC-20 扩展。 | TIP-1004 为 TIP-20 添加 EIP-2612 兼容的 `permit()`。 |
| 授权绕过 | 非标准；临时实现存在风险。 | TIP-1035 提议仅针对已审查预编译的、受 hardfork 门控的可发现隐式授权列表。 |
| 原生余额操作码 | 原生 token 余额可通过 `BALANCE` 读取；ERC-20 余额通过合约调用。 | `BALANCE` / `SELFBALANCE` 返回 0；token 余额必须使用 TIP-20 `balanceOf`。 |
| Zones/私有执行 | 非 ERC-20 的一部分。 | Tempo Zones 可启用 TIP-20 token；文档显示 mainnet TIP-403 策略信息在 zone 中可读，失败的策略/暂停提现会弹回。 |

## 协议实现模型

TIP-20 最好理解为协议管理的稳定币接口，而非 token 库。Factory 在保留前缀下部署确定性 TIP-20 地址，并初始化默认状态：`transferPolicyId = 1`、最大供应上限、未暂停状态和零总供应量。文档明确警告集成方不要直接读取预编译存储槽，而应使用 ABI。\[来源：[https://docs.tempo.xyz/protocol/tip20/spec.md](https://docs.tempo.xyz/protocol/tip20/spec.md)\]

预编译模型之所以重要，是因为稳定币发行方无需部署或审计单独的 token 实现即可获得统一行为。这提升了集成一致性，但也意味着 `burnAt`、复合策略语义或隐式授权等功能变更属于协议/hardfork 问题，而非合约升级选择。

## 转账备注与 Payment Lane

TIP-20 备注方法为转账、铸币和销毁附加固定 32 字节备注。文档将其定位于发票 ID、支付参考和对账，博客明确将备注定位为稳定币转账与现有支付引擎之间的桥梁。\[来源：[https://docs.tempo.xyz/protocol/tip20/spec.md](https://docs.tempo.xyz/protocol/tip20/spec.md)；[https://tempo.xyz/blog/tip20/](https://tempo.xyz/blog/tip20/)\]

Payment Lane 与备注是分开的：它们是共识层的 gas 计账机制。当 transaction 目标或每个 Tempo Transaction 调用目标以 TIP-20 支付前缀开头时，该 transaction 被视为支付 transaction。区块必须将非支付提案者通道 gas 保持在 `general_gas_limit` 以下，即使在应用拥塞期间也能为支付 transaction 保留容量。\[来源：[https://docs.tempo.xyz/protocol/blockspace/payment-lane-specification.md](https://docs.tempo.xyz/protocol/blockspace/payment-lane-specification.md)\]

## 角色、铸币/销毁与管理控制

TIP-20 将运营角色标准化。`ISSUER_ROLE` 可铸币和销毁；`PAUSE_ROLE` 和 `UNPAUSE_ROLE` 分别控制紧急暂停和恢复；`BURN_BLOCKED_ROLE` 可从被配置的转账策略封锁的地址销毁 token。角色可被授予、撤销、放弃，其管理员角色也可更改。\[来源：[https://docs.tempo.xyz/protocol/tip20/spec.md](https://docs.tempo.xyz/protocol/tip20/spec.md)\]

TIP-1006 提议 `BURN_AT_ROLE`，允许特权调用者从任意账户销毁，无需转账策略检查（受保护的预编译地址除外）。由于 `tips.sh/1006` 将其标记为 In Review / protocolVersion TBD，对于活跃网络声明应标记为 `[NEEDS VERIFICATION]`。\[来源：[https://tips.sh/1006](https://tips.sh/1006)\]

## TIP-20 奖励机制

TIP-20 Rewards 内置于 token 中，而非实现为外部质押合约。用户通过 `setRewardRecipient` 选择加入，将其余额添加到 `optedInSupply`；分发方调用 `distributeReward(amount)` 增加 `globalRewardPerToken`；持有者随后调用 `claimRewards`，奖励支付给其配置的接收方。待领取奖励根据每个用户存储的奖励每 token 快照和当前余额计算。\[来源：[https://docs.tempo.xyz/protocol/tip20-rewards/spec.md](https://docs.tempo.xyz/protocol/tip20-rewards/spec.md)\]

```mermaid
flowchart LR
  Distributor["奖励分发方"] -->|distributeReward(amount)| TIP20["TIP-20 token"]
  Holder["Token 持有者"] -->|setRewardRecipient(recipient)| TIP20
  TIP20 --> RPT["globalRewardPerToken += amount * 1e18 / optedInSupply"]
  TIP20 --> Snapshot["每用户 rewardPerToken 快照"]
  Snapshot --> Claim["claimRewards()"]
  Claim --> Recipient["已配置的奖励接收方"]
  TIP403["TIP-403 策略检查"] --> TIP20
```

产品相关性：

* 稳定币发行方可分发储备收益、忠诚激励或推广奖励，无需持有者质押到单独合约。
* 薪资和嵌入式金融产品可使用选择加入的接收方，将奖励路由至财库、员工、客户或分销商账户，但合规检查仍然适用。
* 奖励每 token 累加器在调度时提供常数时间分发，避免了不可扩展的按持有者循环。

## TIP-403 合规策略架构

TIP-403 是一个按 ID 存储白名单和黑名单策略的共享注册表。TIP-20 token 存储 `transferPolicyId` 并在 token 转移时调用注册表。在基础 TIP-403 模型下，发送方和接收方都必须在同一策略下获得授权。\[来源：[https://docs.tempo.xyz/protocol/tip403/spec.md](https://docs.tempo.xyz/protocol/tip403/spec.md)\]

TIP-1015 添加了具有独立发送方、接收方和铸币接收方策略的复合策略。复合策略引用在创建后不可变，但被引用的简单策略仍可由其管理员修改。这是非对称合规的关键原语：token 可以允许广泛的接收方但限制发送方、要求接收方 KYC，或对铸币接收方与转账采用不同处理方式。\[来源：[https://tips.sh/1015](https://tips.sh/1015)\]

```mermaid
flowchart TD
  Issuer["发行方 / 策略管理员"] -->|创建/更新策略集| Registry["TIP-403 注册表"]
  Registry --> Simple["简单策略：白名单或黑名单"]
  Simple --> Compound["可选复合策略：发送方 / 接收方 / 铸币接收方"]
  Token["TIP-20 token"] -->|存储 transferPolicyId| Registry
  Transfer["transfer / transferFrom / 带备注转账"] -->|检查发送方 + 接收方| Token
  Mint["mint / mintWithMemo"] -->|检查铸币接收方| Token
  Rewards["distributeReward / setRewardRecipient / claimRewards"] -->|策略检查转移| Token
  Zones["Tempo Zones"] -. "读取 mainnet TIP-403 策略信息 [每条 zone 端路径仍需验证]" .-> Registry
```

## `system_transfer_from` 与标准 `transferFrom`

标准 `transferFrom` 仍基于授权额度，继续检查并递减授权。TIP-20 还暴露了仅限 Tempo 协议预编译使用的系统级转账路径，用于驱动手续费收取、退款、Fee AMM 和 DEX 内部计账。\[来源：[https://docs.tempo.xyz/protocol/tip20/spec.md](https://docs.tempo.xyz/protocol/tip20/spec.md)\]

TIP-1035 为可在没有事先 `approve()` 的情况下调用 `system_transfer_from` 的预编译提议了明确的 Implicit Approval List。初始草案列表包含 `TipFeeManager (FeeAMM)` 和 `StablecoinDEX`；提案称 `approve`、`permit`、`allowance` 和常规 `transferFrom` 的授权语义保持不变。由于 `tips.sh/1035` 将其标记为 Draft/T5，在最终声明中使用之前，可用性应标记为 `[NEEDS VERIFICATION]`。\[来源：[https://tips.sh/1035](https://tips.sh/1035)\]

## BALANCE 操作码含义

Tempo 在 EVM 意义上没有原生 gas token 余额。文档表明 `BALANCE` 和 `SELFBALANCE` 返回 0，`CALLVALUE` 返回 0，因此基于原生余额设置逻辑门控的合约将会失败或始终看到零值。集成方应使用 TIP-20 `balanceOf` 查询 token 余额，并避免原生余额假设。\[来源：[https://docs.tempo.xyz/quickstart/evm-compatibility.md](https://docs.tempo.xyz/quickstart/evm-compatibility.md)\]

## Zones 与策略继承

根据文档，Tempo Zones 目前仍处于早期/仅限测试网阶段。Zone 架构表明 zone 节点可直接同步访问 Tempo Mainnet 状态，包括 TIP-403 策略信息。执行文档表明已启用的 TIP-20 token 使用与 Tempo Mainnet 相同的地址，不能在 zone 内创建，且提现仍受 token 自身合规策略约束。跨链文档补充说，因策略检查或 token 暂停导致的失败提现会弹回，而非阻塞队列。\[来源：[https://docs.tempo.xyz/protocol/zones/architecture.md](https://docs.tempo.xyz/protocol/zones/architecture.md)；[https://docs.tempo.xyz/protocol/zones/execution.md](https://docs.tempo.xyz/protocol/zones/execution.md)；[https://docs.tempo.xyz/protocol/zones/bridging.md](https://docs.tempo.xyz/protocol/zones/bridging.md)\]

解读：策略继承对已启用 TIP-20 的 zone 而言强烈暗示，尤其是对于提现和 mainnet 状态读取，但文档并未完整列举每条 zone 端转账路径。在源码或专用 Zones 策略规范确认之前，"所有 zone 内部转账继承 mainnet TIP-403 策略"等宽泛声明应标记为 `[NEEDS VERIFICATION]`。

# Mantle 相关性说明

## 已验证的 Mantle 基线

Mantle 官方文档将 Mantle Network 描述为 Ethereum 的 EVM 兼容扩展解决方案。文档还表明 Mantle 上的 ERC-20 合约运作方式与 Ethereum 相同，Mantle v2 使用 MNT 作为系统/手续费的原生 L2 token。\[来源：[https://docs.mantle.xyz/network/introduction/overviews.md](https://docs.mantle.xyz/network/introduction/overviews.md)；[https://docs.mantle.xyz/network/for-developers/common-use-cases/adding-mantle-to-a-cex.md](https://docs.mantle.xyz/network/for-developers/common-use-cases/adding-mantle-to-a-cex.md)；[https://docs.mantle.xyz/network/system-information/fee-mechanism/native-token-migration.md](https://docs.mantle.xyz/network/system-information/fee-mechanism/native-token-migration.md)\]

这意味着 WHI-315 的清晰对比是：

* Tempo：协议原生稳定币基底，内置备注、策略检查、手续费资格、Payment Lane、奖励、确定性 token 地址以及提议中的隐式授权。
* Mantle：EVM 兼容 rollup，ERC-20 token 行为通常由合约定义；手续费以原生 MNT 支付，稳定币特定功能依赖发行方合约、共享应用合约、跨链桥或生态系统工具。

## Mantle 能否实现协议级 Token 功能？

技术上可行，但成本远高于添加 ERC-20 扩展库。在协议层面匹配 TIP-20 可能需要 L2 客户端/系统合约/预部署变更、网络升级治理、跨链桥和浏览器/索引器更新、钱包行为决策，以及对现有 ERC-20 假设的仔细兼容性分析。这是基于 Mantle EVM 兼容 rollup 架构和 Tempo 基于预编译设计的推断，并非经过验证的 Mantle 路线图项目。\[来源：[https://docs.mantle.xyz/network/introduction/overviews.md](https://docs.mantle.xyz/network/introduction/overviews.md)；[https://docs.tempo.xyz/protocol/tip20/spec.md](https://docs.tempo.xyz/protocol/tip20/spec.md)\]

Mantle 成本较低的替代方案包括：经审计的发行方模板、共享策略注册表合约、Permit2 / EIP-2612 模式、应用层备注以及 token 奖励合约。这些替代方案保留了 EVM 规范，但无法提供 Tempo 的链原生 Payment Lane、gas token 集成、统一预编译行为或受 hardfork 门控的隐式授权面。

## WHI-315 / WHI-316 说明

* WHI-315 应将 TIP-20 + TIP-403 视为捆绑的协议功能，而非"Tempo 有另一个 ERC-20 实现"。
* WHI-315 应将已确认上线的 TIP 与提案/审查中的 TIP 分开：TIP-1004 和 TIP-1015 标记为 Mainnet；TIP-1006 和 TIP-1035 未确认上线。
* WHI-316 应关注"策略 + 奖励 + 手续费/DEX 预编译"交互面：最有趣的风险/优势不在于单个 token 功能，而在于合规策略检查如何贯穿奖励、手续费支付、DEX 流程、虚拟地址和 zone 提现。
* Mantle 特定的生态系统声明（如今天哪些 Mantle 稳定币具有合规控制、奖励、permit 或冻结/销毁权限）均为 `[NEEDS VERIFICATION]`，应在最终报告前逐 token/逐发行方验证。

# 来源注册表

| \# | URL | 描述 | 提取的关键数据 |
| -- | -- | -- | -- |
| 1 | [https://docs.tempo.xyz/llms.txt](https://docs.tempo.xyz/llms.txt) | Tempo 官方文档索引 | 确认了相关文档页面和 TIP 页面。 |
| 2 | [https://docs.tempo.xyz/protocol/tip20/overview.md](https://docs.tempo.xyz/protocol/tip20/overview.md) | TIP-20 概述 | 手续费支付、Payment Lane、转账备注、奖励、RBAC、TIP-403 策略、货币/报价 token 行为。 |
| 3 | [https://docs.tempo.xyz/protocol/tip20/spec.md](https://docs.tempo.xyz/protocol/tip20/spec.md) | TIP-20 技术规范 | 预编译模型、ERC-20 接口、备注方法、策略检查、角色、系统函数、factory、确定性前缀、暂停行为。 |
| 4 | [https://docs.tempo.xyz/protocol/tip20-rewards/overview.md](https://docs.tempo.xyz/protocol/tip20-rewards/overview.md) | 奖励概述 | 内置奖励、选择加入参与、按比例分发、策略合规。 |
| 5 | [https://docs.tempo.xyz/protocol/tip20-rewards/spec.md](https://docs.tempo.xyz/protocol/tip20-rewards/spec.md) | 奖励规范 | `globalRewardPerToken`、`optedInSupply`、选择加入接收方模型、领取流程、TIP-403 集成、虚拟地址限制。 |
| 6 | [https://docs.tempo.xyz/guide/issuance/distribute-rewards.md](https://docs.tempo.xyz/guide/issuance/distribute-rewards.md) | 发行方奖励指南 | 任何人均可分发奖励；持有者必须选择加入并可领取奖励。 |
| 7 | [https://docs.tempo.xyz/protocol/tip403/overview.md](https://docs.tempo.xyz/protocol/tip403/overview.md) | TIP-403 概述 | TIP-20 访问控制的共享注册表。 |
| 8 | [https://docs.tempo.xyz/protocol/tip403/spec.md](https://docs.tempo.xyz/protocol/tip403/spec.md) | TIP-403 规范 | 注册表地址、策略 ID、白名单/黑名单语义、管理控制、token 集成、虚拟地址策略行为。 |
| 9 | [https://tips.sh/1004](https://tips.sh/1004) | TIP-1004 规范页面 | 状态 Mainnet/T2；EIP-2612 风格 permit；仅授权的 permit 不执行策略检查。 |
| 10 | [https://tips.sh/1006](https://tips.sh/1006) | TIP-1006 规范页面 | 状态 In Review/TBD；提议的 `burnAt` 和 `BURN_AT_ROLE`；受保护预编译例外。 |
| 11 | [https://tips.sh/1015](https://tips.sh/1015) | TIP-1015 规范页面 | 状态 Mainnet/T2；带发送方、接收方和铸币接收方策略 ID 的复合策略。 |
| 12 | [https://tips.sh/1035](https://tips.sh/1035) | TIP-1035 规范页面 | 状态 Draft/T5；隐式授权列表，初始 FeeManager 和 StablecoinDEX 地址，授权额度语义不变。 |
| 13 | [https://docs.tempo.xyz/protocol/blockspace/payment-lane-specification.md](https://docs.tempo.xyz/protocol/blockspace/payment-lane-specification.md) | Payment Lane 规范 | 按 TIP-20 前缀分类支付及独立的非支付 gas 约束。 |
| 14 | [https://docs.tempo.xyz/quickstart/evm-compatibility.md](https://docs.tempo.xyz/quickstart/evm-compatibility.md) | EVM 差异 | 无原生 token；`BALANCE` / `SELFBALANCE` 返回 0；使用 TIP-20 `balanceOf`。 |
| 15 | [https://docs.tempo.xyz/protocol/zones/architecture.md](https://docs.tempo.xyz/protocol/zones/architecture.md) | Zones 架构 | 早期/测试网状态；zone 读取 Tempo Mainnet 状态包括 TIP-403 策略信息；信任模型。 |
| 16 | [https://docs.tempo.xyz/protocol/zones/execution.md](https://docs.tempo.xyz/protocol/zones/execution.md) | Zones 执行与 gas | 已启用 TIP-20、与 mainnet 相同 token 地址、zone 内无法创建 token、策略继承图示。 |
| 17 | [https://docs.tempo.xyz/protocol/zones/bridging.md](https://docs.tempo.xyz/protocol/zones/bridging.md) | Zones 跨链 | 存款/提现，因策略或暂停失败的提现弹回。 |
| 18 | [https://docs.tempo.xyz/protocol/zones/accounts.md](https://docs.tempo.xyz/protocol/zones/accounts.md) | Zones 账户 | 私有 `balanceOf` / `allowance` 限制和固定 gas 侧信道上下文。 |
| 19 | [https://tempo.xyz/blog/tip20/](https://tempo.xyz/blog/tip20/) | TIP-20 官方博客 | 产品定位：自定义稳定币发行、Payment Lane、稳定币支付 gas、DEX、备注、合规、奖励。 |
| 20 | [https://docs.mantle.xyz/network/introduction/overviews.md](https://docs.mantle.xyz/network/introduction/overviews.md) | Mantle 官方概述 | EVM 兼容 ZK 有效性 rollup；Ethereum 工具/合约可最少修改使用。 |
| 21 | [https://docs.mantle.xyz/network/for-developers/common-use-cases/adding-mantle-to-a-cex.md](https://docs.mantle.xyz/network/for-developers/common-use-cases/adding-mantle-to-a-cex.md) | Mantle CEX 集成指南 | ERC-20 合约运作方式与 Ethereum 相同；Mantle 有标准跨链桥流程；MNT 是 L2 原生 token。 |
| 22 | [https://docs.mantle.xyz/network/system-information/fee-mechanism/native-token-migration.md](https://docs.mantle.xyz/network/system-information/fee-mechanism/native-token-migration.md) | Mantle 原生 token 迁移 | Mantle v2 使用 MNT 作为原生系统 token。 |
| 23 | [https://docs.mantle.xyz/network/system-information/fee-mechanism.md](https://docs.mantle.xyz/network/system-information/fee-mechanism.md) | Mantle 手续费机制 | L2 执行手续费和 L1 rollup 手续费；Mantle v2 下手续费以 MNT 计价。 |

# 置信度评估

* ✅ **已验证** — TIP-20 基于预编译，扩展 ERC-20 行为，使用 32 字节备注，具有标准角色，在 token 转移操作上强制执行 TIP-403，并使用确定性 factory 地址。官方 TIP-20 规范确认。
* ✅ **已验证** — TIP-20 Rewards 使用选择加入接收方、`globalRewardPerToken`、`optedInSupply`、每用户快照和 TIP-403 检查。官方奖励规范确认。
* ✅ **已验证** — TIP-403 支持白名单/黑名单策略、内置策略 ID 0/1、从 2 开始的自定义策略 ID、策略管理员和 token 级别的 `transferPolicyId`。官方 TIP-403 规范确认。
* ✅ **已验证** — TIP-1004 和 TIP-1015 截至 2026-05-04 在 `tips.sh` 上标记为 Mainnet。
* ✅ **已验证** — TIP-1006 在 `tips.sh` 上标记为 In Review，TIP-1035 标记为 Draft（截至 2026-05-04）；不应将其视为已确认上线功能。
* ✅ **已验证** — Tempo `BALANCE` 和 `SELFBALANCE` 返回 0；文档推荐使用 TIP-20 `balanceOf` 查询 token 余额。
* ✅ **已验证** — Mantle 文档将 Mantle 描述为 EVM 兼容，称 ERC-20 合约与 Ethereum 运作方式相同，并声明 MNT 是 Mantle v2 的原生 token。
* ⚠️ **推断** — Mantle 只能通过 L2 协议/系统合约/预部署升级和生态系统协调来实现协议级 token 功能。这基于架构，而非 Mantle 路线图。
* ⚠️ **推断** — TIP-20 的战略护城河在于 token 标准 + 策略 + 手续费 + 通道 + DEX + zones 的组合，而非任何单一 ERC-20 扩展。
* ❓ **不确定** — 所有 zone 内部 TIP-20 转账路径是否与提现一样完全继承 mainnet TIP-403 策略检查。文档暗示策略继承，但未列举每条路径。
* ❓ **不确定** — Mantle 上哪些稳定币或跨链资产目前实现了发行方合规控制、奖励、permit、冻结或从任意地址销毁权限。需要逐 token 验证。

# 待解问题

* \[NEEDS VERIFICATION\] 根据实际 hardfork 激活（而非仅凭文档存在）确认 TIP-1006 `burnAt` 和 TIP-1035 Implicit Approval List 的活跃网络状态。
* \[NEEDS VERIFICATION\] 通过 `tempoxyz/tempo` 源码确认是否每个 Tempo Zone TIP-20 操作（不仅是提现和 mainnet 状态读取）都执行相同的 TIP-403 策略语义。
* \[NEEDS VERIFICATION\] 确定 TIP-1035 的初始隐式授权列表在激活时是否仅包含 FeeManager 和 StablecoinDEX，或是否计划添加更多预编译。
* \[NEEDS VERIFICATION\] 对于 Mantle 对比，梳理主要 Mantle 稳定币并记录每个是否使用普通 ERC-20、EIP-2612 permit、黑名单/白名单/冻结、跨链桥铸币/销毁角色、奖励分发或其他发行方控制。
* \[NEEDS VERIFICATION\] 在最终报告中，将 Tempo 产品声明与已部署的协议事实分开：文档/博客描述了预期的发行方价值主张，但 TIP 状态决定了哪些内容可被描述为上线功能。
