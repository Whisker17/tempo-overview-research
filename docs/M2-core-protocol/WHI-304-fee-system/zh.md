## 执行摘要

Tempo 的手续费系统围绕一个核心产品主张构建：用户无需持有波动性原生 Gas 代币即可完成交易。手续费以 USD 计价，并通过 USD 计价的 TIP-20 稳定币支付。协议在执行前解析 fee token，从付费方收取最高手续费，执行后退还未使用金额，并在用户代币与验证者代币不同时，通过协议原生 Fee AMM 将已花费的手续费转换为验证者偏好的稳定币。来源：[Fee Specification](https://docs.tempo.xyz/protocol/fees/spec-fee.md)、[Fee AMM Specification](https://docs.tempo.xyz/protocol/fees/spec-fee-amm.md)、[Stablecoin Fees on Tempo](https://tempo.xyz/blog/stablecoin-fees/)。

与传统 EVM L2 最核心的设计区别在于：Gas 抽象并非仅通过 paymaster 附加实现，而是涉及交易字段、账户偏好、合约感知默认值、FeeManager 预编译合约、验证者偏好以及专用稳定币手续费转换 AMM 的协议级流程。这赋予 Tempo 一致的稳定币原生用户体验，但同时引入了新的运营依赖：每对"用户代币 → 验证者代币"都需要充足的 Fee AMM 流动性，否则交易在执行前即告无效。来源：[Fee Specification](https://docs.tempo.xyz/protocol/fees/spec-fee.md)、[Managing Fee Liquidity](https://docs.tempo.xyz/guide/stablecoin-dex/managing-fee-liquidity.md)。

主要注意事项在于较新 TIP 行为的部署/状态模糊性。TIP-1007 规定了 `getFeeToken()` 手续费代币内省功能，但已部署可用性仍为 \[NEEDS VERIFICATION\]。TIP-1033 规定了在直接 Fee AMM 池流动性不足时，通过 `userToken -> userToken.quoteToken() -> validatorToken` 的两跳 FeeAMM 路由，但当前公开文档页面返回 404，且 GitHub PR #3743 在 2026-05-04 检查时仍处于开放/未合并状态。来源：[TIP-1007](https://docs.tempo.xyz/protocol/tips/tip-1007.md)、[tips.sh TIP-1007](https://tips.sh/1007)、[TIP-1033](https://tips.sh/1033-1)、[TIP-1033 source branch](https://raw.githubusercontent.com/tempoxyz/tempo/tip/1033/tips/tip-1033.md)、[PR #3743](https://github.com/tempoxyz/tempo/pull/3743)。

## 关键发现

 1. **Tempo 的手续费模型中没有原生 Gas 代币；手续费以 USD 计价并通过 TIP-20 稳定币支付。** 手续费规范指出，交易手续费字段和区块基础手续费的单位为 attodollars/gas，而 TIP-20 代币使用 6 位小数，因此交易手续费单位通过 `ceil(base_fee * gas_used / 10^12)` 从 attodollars 转换为 microdollars。来源：[Fee Specification](https://docs.tempo.xyz/protocol/fees/spec-fee.md)、[EVM Differences](https://docs.tempo.xyz/quickstart/evm-compatibility.md)、[Stablecoin Fees on Tempo](https://tempo.xyz/blog/stablecoin-fees/)。
 2. **Fee token 选择是一个五层优先级链，而非单一的钱包选项。** 协议依次检查：交易级 `fee_token`、账户级 `setUserToken`、特定调用的 TIP-20 合约默认值、支持的 Stablecoin DEX `tokenIn`，最后是 pathUSD 回退。在第一个匹配层，无效代币、余额不足或 Fee AMM 流动性不足均会使交易无效，而非继续回退。来源：[Fee Specification](https://docs.tempo.xyz/protocol/fees/spec-fee.md)。
 3. **手续费赞助是 Tempo Transactions 的原生特性。** 若存在 `fee_payer_signature`，则由 fee payer 而非 sender 选择 fee token 并支付 Gas。Sender 和 fee payer 的签名必须均通过验证，且 fee payer 须有足够余额。赞助商指南还指出，被赞助的交易在 sender 签名载荷中省略 `fee_token`，以便 fee payer 自行选择。来源：[Fee Specification](https://docs.tempo.xyz/protocol/fees/spec-fee.md)、[Sponsor User Fees](https://docs.tempo.xyz/guide/payments/sponsor-user-fees.md)。
 4. **验证者可以选择接收手续费的代币，因此 Fee AMM 将付款方代币与验证者收款代币解耦。** 验证者通过 `setValidatorToken` 设置偏好；若未设置，则回退至 pathUSD。在 Moderato 测试网上，验证者当前期望接收 alphaUSD。来源：[Fee Specification](https://docs.tempo.xyz/protocol/fees/spec-fee.md)。
 5. **Fee AMM 使用固定汇率的定向资金池，而非通用价格发现 AMM。** 手续费交换以 `0.9970` validatorToken/userToken 的汇率执行。再平衡交换以相反方向按 `0.9985` userToken/validatorToken 运行，任何人均可调用。来源：[Fee AMM Specification](https://docs.tempo.xyz/protocol/fees/spec-fee-amm.md)、[Fee AMM source](https://github.com/tempoxyz/tempo/blob/main/crates/precompiles/src/tip_fee_manager/amm.rs)。
 6. **流动性不足是交易有效性风险。** 执行前，协议会检查用户余额并预留或验证最高手续费交换所需的足够 validator-token 流动性。若流动性不足，交易无效。来源：[Fee Specification](https://docs.tempo.xyz/protocol/fees/spec-fee.md)、[Fee AMM Specification](https://docs.tempo.xyz/protocol/fees/spec-fee-amm.md)、[Managing Fee Liquidity](https://docs.tempo.xyz/guide/stablecoin-dex/managing-fee-liquidity.md)。
 7. **FeeManager 预编译合约是用户偏好、验证者偏好、AMM 功能和手续费分配的控制平面。** 文档将 Fee Manager 地址列为 `0xfeec000000000000000000000000000000000000`；源码确认了一个 `TipFeeManager` 预编译合约，位于 `TIP_FEE_MANAGER_ADDRESS`，存储验证者代币偏好、用户代币偏好、已收集手续费、资金池、总供应量、流动性余额，以及用于保护新分叉逻辑中待处理手续费交换的瞬态预留映射。来源：[Predeployed Contracts](https://docs.tempo.xyz/quickstart/predeployed-contracts.md)、[Fee AMM Specification](https://docs.tempo.xyz/protocol/fees/spec-fee-amm.md)、[tempoxyz/tempo FeeManager source](https://github.com/tempoxyz/tempo/blob/main/crates/precompiles/src/tip_fee_manager/mod.rs)。
 8. **手续费代币内省已规范化，但尚未确认已上线。** TIP-1007 新增了 `getFeeToken()`，并定义了瞬态存储行为，但本次研究期间检查的当前 main 分支 ABI 未暴露该选择器。已部署可用性为 \[NEEDS VERIFICATION\]。来源：[TIP-1007](https://docs.tempo.xyz/protocol/tips/tip-1007.md)、[tips.sh TIP-1007](https://tips.sh/1007)、[tempoxyz/tempo FeeManager ABI](https://github.com/tempoxyz/tempo/blob/main/crates/contracts/src/precompiles/tip_fee_manager.rs)。
 9. **TIP-1033 是 FeeManager / Fee AMM 路由方案，而非 Stablecoin DEX 路由规则。** 它保留直接资金池为首选路径，仅在直接 Fee AMM 池流动性不足时回退至 `userToken -> userToken.quoteToken() -> validatorToken`；明确避免通用图搜索或路由器。由于文档页面返回 404 且 PR #3743 在 2026-05-04 检查时处于开放/未合并状态，部署/当前文档状态为 \[NEEDS VERIFICATION\]。来源：[TIP-1033](https://tips.sh/1033-1)、[TIP-1033 source branch](https://raw.githubusercontent.com/tempoxyz/tempo/tip/1033/tips/tip-1033.md)、[PR #3743](https://github.com/tempoxyz/tempo/pull/3743)、[docs TIP-1033 404](https://docs.tempo.xyz/protocol/tips/tip-1033.md)。
10. **在与 Mantle 的比较中，已验证的基础差异在于原生 Gas 资产。** Mantle 官方 tokenomics 页面指出 `$MNT` 用于 Mantle Network 上的 Gas 手续费。Mantle 是否具备任何应与 Tempo 协议原生多稳定币手续费流程相比较的当前一方或生态系统 Gas 抽象方案，属于 WHI-304 范围外的 \[NEEDS VERIFICATION\]。来源：[Mantle Tokenomics](https://docs.mantle.xyz/governance/parameters/tokenomics)。

## 技术深度解析

### 手续费单位模型

Tempo 的手续费计量明确以 USD 为原生单位。交易字段（如 `max_base_fee_per_gas` 和 `max_fee_per_gas`）以及区块 `base_fee_per_gas` 的单位均为 attodollars/gas。TIP-20 代币使用 6 位小数，因此最终代币单位为 microdollars。这使得协议能够精确表达低手续费，同时以稳定币收取。固定基础手续费设定为标准 TIP-20 转账成本低于 $0.001，TIP-1010 当前将基础手续费列为 `2 x 10^10` attodollars/gas，区块总 Gas 限额为 500M，通用 Gas 限额为 30M。来源：[Fee Specification](https://docs.tempo.xyz/protocol/fees/spec-fee.md)。

### Fee Token 解析流程

fee token 在用户代码执行前解析。关键特性是短路求值：一旦某个偏好层被选中，协议即验证该代币，若验证失败则不继续回退至后续层级。

```mermaid
flowchart TD
    A[Transaction submitted] --> B{Transaction fee_token set?}
    B -- yes --> V[Validate USD TIP-20, balance, Fee AMM liquidity]
    B -- no --> C{fee_payer account preference set?}
    C -- yes --> V
    C -- no --> D{Top-level TIP-20 transfer / transferWithMemo / startReward?}
    D -- yes --> V
    D -- no --> E{Stablecoin DEX swap with USD TIP-20 tokenIn?}
    E -- yes --> V
    E -- no --> F[pathUSD fallback]
    F --> V
    V -- valid --> G[Deduct max fee pre-tx]
    V -- invalid --> X[Transaction invalid before execution]
```

解析层级：

1. 交易级：Tempo Transactions 可指定 `fee_token`，覆盖账户和合约默认值。被赞助的交易允许 fee payer 自行选择。
2. 账户级：fee payer 可通过 FeeManager 上的 `setUserToken` 设置持久化默认值。
3. TIP-20 合约级：特定 TIP-20 方法默认使用被调用的代币合约。
4. Stablecoin DEX 级：特定交换默认使用 `tokenIn`。
5. 回退：pathUSD。

来源：[Fee Specification](https://docs.tempo.xyz/protocol/fees/spec-fee.md)、[Pay Fees in Any Stablecoin](https://docs.tempo.xyz/guide/payments/pay-fees-in-any-stablecoin.md)。

### 手续费生命周期

执行前：

* 确定 `fee_payer`。
* 确定 `fee_token`。
* 根据 Gas 限额和 Gas 价格计算最高手续费。
* 从 fee payer 的 `fee_token` 余额中扣除最高手续费。
* 若需要转换，验证验证者偏好代币的 Fee AMM 流动性是否充足。

执行后：

* 根据未使用的 Gas 计算退款金额。
* 将未使用的 `fee_token` 退还给 fee payer。
* 以 TIP-20 `Transfer` 事件的形式将实际手续费支付从用户发送至 FeeManager。
* 若 validator token 与 user token 不同，立即执行 Fee AMM 交换。
* 在 FeeManager 中累积验证者手续费，直至调用 `distributeFees()`。

来源：[Fee Specification](https://docs.tempo.xyz/protocol/fees/spec-fee.md)。

### 赞助交易

Tempo 支持 `fee_payer` 与 `tx.origin` 不同。在规范中，若不存在 `fee_payer_signature`，则 fee payer 即为 sender。若存在 `fee_payer_signature`，则按照 Tempo Transaction 规范推导出 fee payer。Sender 以空白 fee token 字段签名，随后 fee payer 选择 fee token 并签名。这使赞助流程成为协议原生特性，无需在执行后进行应用层报销。来源：[Fee Specification](https://docs.tempo.xyz/protocol/fees/spec-fee.md)、[Sponsor User Fees](https://docs.tempo.xyz/guide/payments/sponsor-user-fees.md)。

### Fee AMM 示意图

```mermaid
flowchart LR
    U[User / fee payer] -- pays actual fee in userToken --> FM[FeeManager precompile]
    FM -- if userToken == validatorToken --> CF[Collected fees ledger]
    FM -- if userToken != validatorToken --> AMM[Directional Fee AMM pool userToken to validatorToken]
    AMM -- fixed fee swap rate 0.9970 --> CF
    CF -- distributeFees validator token --> V[Validator]
    LP[Liquidity provider / rebalancer] -- adds validator-token liquidity or rebalances at 0.9985 --> AMM
```

AMM 与 Tempo 的通用 Stablecoin DEX 不同。它是专用于协议手续费转换的、与 FeeManager 集成的 AMM。资金池是定向的：对于代币 A 和 B，A→B 资金池与 B→A 资金池是独立的。手续费交换仅由协议发起，发生在交易后的手续费收集阶段。再平衡交换可由任何人调用，用于补充 validator-token 储备。来源：[Fee AMM Specification](https://docs.tempo.xyz/protocol/fees/spec-fee-amm.md)、[Fee AMM source](https://github.com/tempoxyz/tempo/blob/main/crates/precompiles/src/tip_fee_manager/amm.rs)。

### TIP-1033：两跳 FeeAMM 路由

TIP-1033 是一个 FeeManager / Fee AMM 路由提案，而非 Stablecoin DEX 路由规则。它改变了当 fee payer 的 `userToken` 与验证者的 `validatorToken` 不同时所使用的手续费收集路径。直接 Fee AMM 池仍为首选：`userToken -> validatorToken` 首先被检查，若有足够的 validator-token 流动性则使用该路径。来源：[TIP-1033](https://tips.sh/1033-1)、[TIP-1033 source branch](https://raw.githubusercontent.com/tempoxyz/tempo/tip/1033/tips/tip-1033.md)。

### 流动性与故障模式

协议在执行前根据最高手续费检查 Fee AMM 流动性。这是保守策略：退还 Gas 后实际手续费可能更低，但最高手续费路径必须预先具备足够流动性。对用户的影响不容忽视：钱包中可能有足够的稳定币余额，但若所选稳定币对缺乏 validator-token 储备，交易仍会失败。流动性管理指南明确要求 LP 和运营者监控资金池储备、在储备不足时补充流动性，并通过再平衡恢复 validator-token 储备。来源：[Fee Specification](https://docs.tempo.xyz/protocol/fees/spec-fee.md)、[Managing Fee Liquidity](https://docs.tempo.xyz/guide/stablecoin-dex/managing-fee-liquidity.md)。

### FeeManager 预编译合约与 ABI 接口

FeeManager 预编译合约的文档地址为 `0xfeec000000000000000000000000000000000000`。它暴露偏好设置、AMM 和分配等接口。源码确认 `TipFeeManager` 存储验证者代币偏好、用户代币偏好、已收集手续费、资金池、总供应量、流动性余额，以及用于在新硬分叉逻辑中保护待处理手续费交换的瞬态预留映射。

本次研究检查的当前源码 ABI 暴露以下接口：

* `userTokens(address)`
* `validatorTokens(address)`
* `setUserToken(address)`
* `setValidatorToken(address)`
* `distributeFees(address,address)`
* `collectedFees(address,address)`
* AMM 函数：`getPoolId`、`getPool`、`mint`、`burn`、`rebalanceSwap`、`totalSupply`、`liquidityBalances`

来源：[Predeployed Contracts](https://docs.tempo.xyz/quickstart/predeployed-contracts.md)、[FeeManager source](https://github.com/tempoxyz/tempo/blob/main/crates/precompiles/src/tip_fee_manager/mod.rs)、[FeeManager ABI source](https://github.com/tempoxyz/tempo/blob/main/crates/contracts/src/precompiles/tip_fee_manager.rs)。

### 手续费代币内省说明

TIP-1007 提议在 FeeManager 上新增 `getFeeToken()`。返回的代币应与交易验证期间解析出的代币相同。TIP 规定了瞬态存储、交易结束时自动清除、跨内部调用保持稳定值、在 `eth_call` 模拟（交易处理器不运行）中返回 `address(0)`，以及在 CALL 开销之前 100 gas 的热 `TLOAD` 读取。

实现状态为 \[NEEDS VERIFICATION\]。该 TIP 处于 In Review 状态，且从 `tempoxyz/tempo` main 分支源码检查的当前 `IFeeManager` ABI 中未暴露 `getFeeToken()`。来源：[TIP-1007](https://docs.tempo.xyz/protocol/tips/tip-1007.md)、[tips.sh TIP-1007](https://tips.sh/1007)、[FeeManager ABI source](https://github.com/tempoxyz/tempo/blob/main/crates/contracts/src/precompiles/tip_fee_manager.rs)。

### Mantle 对比

本 WHI-304 范围内已验证的 Mantle 基线：Mantle 文档说明 `$MNT` 用于 Mantle Network 上的 Gas 手续费。Tempo 的设计则从用户手续费路径中消除了原生 Gas 代币，并以 USD 计价手续费字段。因此 WHI-315 的直接比较点不是"链的手续费是否低廉"，而是"手续费货币选择权归属何处"。

WHI-315 的比较维度：

* **手续费资产：** Tempo 支持 USD TIP-20 fee token；根据官方 tokenomics，Mantle 使用 MNT 支付 Gas 手续费。Mantle 的任何稳定币手续费路径均为 \[NEEDS VERIFICATION\]。
* **决策位置：** Tempo 具有协议、账户、合约、DEX、回退、赞助商和验证者偏好等多个层级。Mantle 的等效层级为 \[NEEDS VERIFICATION\]。
* **转换机制：** Tempo 具有带固定汇率和流动性约束的协议原生 Fee AMM。Mantle 的等效机制（如有）为 \[NEEDS VERIFICATION\]。
* **应用用户体验：** Tempo 允许支付流程无需获取独立的 Gas 资产；Mantle 围绕 Gas 抽象、paymaster 或赞助稳定币支付的用户体验为 \[NEEDS VERIFICATION\]。

来源：[Fee Specification](https://docs.tempo.xyz/protocol/fees/spec-fee.md)、[Fee AMM Specification](https://docs.tempo.xyz/protocol/fees/spec-fee-amm.md)、[Mantle Tokenomics](https://docs.mantle.xyz/governance/parameters/tokenomics)。

## Mantle 相关性说明

### 协议层面

* 已验证的 Mantle 基线：Mantle 文档说明 `$MNT` 用于 Mantle Network 上的 Gas 手续费。任何声称 Mantle 支持协议原生稳定币 Gas、验证者偏好稳定币收款或内置 fee AMM 的说法均为 \[NEEDS VERIFICATION\]。来源：[Mantle Tokenomics](https://docs.mantle.xyz/governance/parameters/tokenomics)。
* Tempo 的协议级比较对象是 FeeManager 加 Fee AMM：fee token 选择、最高手续费收取/退款、validator-token 偏好和手续费转换均属于交易有效性的一部分，而不仅仅是钱包用户体验。对于 Mantle，等效的协议路径是否能允许 USDC/USDT 手续费与 MNT 并存，为 \[NEEDS VERIFICATION\]，可能属于 WHI-315/316 范畴。来源：[Fee Specification](https://docs.tempo.xyz/protocol/fees/spec-fee.md)、[Fee AMM Specification](https://docs.tempo.xyz/protocol/fees/spec-fee-amm.md)。

### 中间件层面

* Tempo 的赞助交易流程是协议原生的，但应用和钱包中间件仍需选择 fee token、处理流动性失败，并支持 fee-payer 签名。在与 Tempo 模型进行比较之前，Mantle 的 paymaster、relayer、账户抽象或第三方赞助路径均为 \[NEEDS VERIFICATION\]。来源：[Fee Specification](https://docs.tempo.xyz/protocol/fees/spec-fee.md)、[Sponsor User Fees](https://docs.tempo.xyz/guide/payments/sponsor-user-fees.md)、[Mantle Tokenomics](https://docs.mantle.xyz/governance/parameters/tokenomics)。

### 合约层面

* Tempo 合约有可能通过 TIP-1007 的 `getFeeToken()` 实现 fee-token 感知，但已部署可用性为 \[NEEDS VERIFICATION\]。Mantle 合约级用于检测、报销或强制执行手续费资产的原语也为 \[NEEDS VERIFICATION\]。来源：[TIP-1007](https://docs.tempo.xyz/protocol/tips/tip-1007.md)、[tips.sh TIP-1007](https://tips.sh/1007)、[FeeManager ABI source](https://github.com/tempoxyz/tempo/blob/main/crates/contracts/src/precompiles/tip_fee_manager.rs)。

### 生态系统层面

* Tempo 的生态系统负担在于手续费接受流动性：代币发行方、LP、验证者和钱包需要监控储备、补充 validator-token 流动性、再平衡资金池，并在流动性不足时处理无效交易。Mantle 是否通过桥接、DEX、paymaster、应用或钱包承担类似运营负担，为 \[NEEDS VERIFICATION\]。来源：[Managing Fee Liquidity](https://docs.tempo.xyz/guide/stablecoin-dex/managing-fee-liquidity.md)。
* TIP-1033 将通过允许经由 `userToken.quoteToken()` 的特定两跳路径，减少需要深度流动性的直接 Fee AMM 对数量，但其部署/当前文档状态为 \[NEEDS VERIFICATION\]。WHI-315/316 不应将 TIP-1033 视为当前有效行为，除非另行核实。来源：[TIP-1033](https://tips.sh/1033-1)、[TIP-1033 source branch](https://raw.githubusercontent.com/tempoxyz/tempo/tip/1033/tips/tip-1033.md)、[PR #3743](https://github.com/tempoxyz/tempo/pull/3743)。

## 来源注册表

| 来源 | 类型 | 用途 | 可信度 |
| -- | -- | -- | -- |
| [https://docs.tempo.xyz/llms.txt](https://docs.tempo.xyz/llms.txt) | 官方文档索引 | 范围发现与页面注册表 | 高 |
| [https://docs.tempo.xyz/protocol/fees/spec-fee.md](https://docs.tempo.xyz/protocol/fees/spec-fee.md) | 官方协议规范 | 手续费单位、生命周期、代币选择、赞助、验证者偏好 | 高 |
| [https://docs.tempo.xyz/protocol/fees/spec-fee-amm.md](https://docs.tempo.xyz/protocol/fees/spec-fee-amm.md) | 官方协议规范 | Fee AMM 汇率、资金池模型、FeeManager 函数、事件、Gas | 高 |
| [https://docs.tempo.xyz/protocol/fees/fee-amm/](https://docs.tempo.xyz/protocol/fees/fee-amm/) | 官方文档概览 | Fee AMM 行为概念说明 | 中 |
| [https://docs.tempo.xyz/protocol/tips/tip-1007.md](https://docs.tempo.xyz/protocol/tips/tip-1007.md) | 官方 TIP 文档 | 手续费代币内省设计与状态 | 提案高，已部署状态中 |
| [https://tips.sh/1007](https://tips.sh/1007) | 官方 TIP 注册表 | 交叉验证 TIP-1007 状态/内容 | 提案高，已部署状态中 |
| [https://tips.sh/1033-1](https://tips.sh/1033-1) | 官方 TIP 注册表 | TIP-1033 两跳 FeeAMM 路由内容、作者/日期、PR 链接、Draft 元数据 | 提案内容高，部署状态不确定 |
| [https://raw.githubusercontent.com/tempoxyz/tempo/tip/1033/tips/tip-1033.md](https://raw.githubusercontent.com/tempoxyz/tempo/tip/1033/tips/tip-1033.md) | 官方源码分支 | TIP-1033 分支文本、Approved 元数据、T5 protocolVersion、详细路由规则 | 分支内容高，部署状态不确定 |
| [https://github.com/tempoxyz/tempo/pull/3743](https://github.com/tempoxyz/tempo/pull/3743) | 官方 GitHub PR | TIP-1033 PR 状态；2026-05-04 检查时处于开放/未合并状态 | 检查时 PR 状态高，此后不确定 |
| [https://docs.tempo.xyz/protocol/tips/tip-1033.md](https://docs.tempo.xyz/protocol/tips/tip-1033.md) | 官方文档 URL | 2026-05-04 检查时返回 404；当前文档发布状态 | 2026-05-04 检查高，此后不确定 |
| [https://docs.tempo.xyz/quickstart/evm-compatibility.md](https://docs.tempo.xyz/quickstart/evm-compatibility.md) | 官方文档 | 无原生代币影响、钱包行为、fee-token 选择用户体验 | 高 |
| [https://docs.tempo.xyz/guide/payments/pay-fees-in-any-stablecoin.md](https://docs.tempo.xyz/guide/payments/pay-fees-in-any-stablecoin.md) | 官方指南 | SDK/账户级 fee-token 用户体验 | 高 |
| [https://docs.tempo.xyz/guide/payments/sponsor-user-fees.md](https://docs.tempo.xyz/guide/payments/sponsor-user-fees.md) | 官方指南 | 赞助流程与签名载荷行为 | 高 |
| [https://docs.tempo.xyz/guide/stablecoin-dex/managing-fee-liquidity.md](https://docs.tempo.xyz/guide/stablecoin-dex/managing-fee-liquidity.md) | 官方指南 | LP 和储备管理影响 | 高 |
| [https://docs.tempo.xyz/quickstart/predeployed-contracts.md](https://docs.tempo.xyz/quickstart/predeployed-contracts.md) | 官方文档 | FeeManager 地址和预部署注册表 | 高 |
| [https://tempo.xyz/blog/stablecoin-fees/](https://tempo.xyz/blog/stablecoin-fees/) | 官方博客 | 产品定位和生态系统价值主张 | 中高 |
| [https://github.com/tempoxyz/tempo/blob/main/crates/precompiles/src/tip_fee_manager/mod.rs](https://github.com/tempoxyz/tempo/blob/main/crates/precompiles/src/tip_fee_manager/mod.rs) | 官方源码 | FeeManager 存储和收集实现 | main 分支高 |
| [https://github.com/tempoxyz/tempo/blob/main/crates/precompiles/src/tip_fee_manager/amm.rs](https://github.com/tempoxyz/tempo/blob/main/crates/precompiles/src/tip_fee_manager/amm.rs) | 官方源码 | AMM 常量、资金池行为、预留逻辑 | main 分支高 |
| [https://github.com/tempoxyz/tempo/blob/main/crates/contracts/src/precompiles/tip_fee_manager.rs](https://github.com/tempoxyz/tempo/blob/main/crates/contracts/src/precompiles/tip_fee_manager.rs) | 官方源码 | 暴露的 ABI 接口及当前源码中 `getFeeToken()` 的缺失 | main 分支高 |
| [https://docs.mantle.xyz/governance/parameters/tokenomics](https://docs.mantle.xyz/governance/parameters/tokenomics) | 官方 Mantle 文档 | 验证 MNT 用于 Mantle Network Gas 手续费这一具体事实 | 该具体事实高 |

## 可信度评估

### ✅ 已验证

* Tempo 预期的手续费模型在原生 Gas 层面无代币，以 USD 计价，以稳定币支付。
* Fee token 选择优先级为：交易 → 账户 → TIP-20 合约 → Stablecoin DEX tokenIn → pathUSD。
* Fee AMM 固定汇率：协议手续费交换为 0.9970，再平衡为 0.9985。
* FeeManager 预编译合约地址为 `0xfeec000000000000000000000000000000000000`。
* 流动性不足可在执行前使交易无效。
* TIP-1033 提案/源码内容定义了直接优先的两跳 FeeAMM 回退路径（通过 `userToken.quoteToken()`），而非 Stablecoin DEX 路由或通用图搜索。
* Mantle 官方 tokenomics 页面说明 `$MNT` 用于 Mantle Network 上的 Gas 手续费。

### ⚠️ 推断

* 源码 main 分支反映当前已部署/测试网行为。这是官方源码，但部署版本需要链级验证。
* Moderato 测试网验证者当前期望 alphaUSD；主网验证者默认/偏好行为需要部署确认。
* 博客定位反映 Tempo 产品意图，但协议规范是机制的真实来源。
* 根据 2026-05-04 的检查，TIP-1033 可能未发布在当前文档/main 中，因为文档 URL 和 main 分支原始 URL 均返回 404，而 PR #3743 处于开放/未合并状态。

### ❓ 不确定

* `getFeeToken()` 已部署可用性。TIP-1007 处于 In Review，main ABI 源码中未暴露该函数。
* TIP-1033 已部署可用性、具体网络激活时间及最终状态，因为 tips.sh 嵌入 Draft 元数据，分支文件显示 Approved/T5，文档页面返回 404，PR #3743 在 2026-05-04 检查时处于开放/未合并状态。
* Mantle 完整的手续费抽象和赞助全貌（超出已验证的 MNT-Gas 基线范围）。
* 非 USD 稳定币手续费路线图及外汇转换机制。

## 待解问题

 1. TIP-1007 是否已在任何 Tempo 网络上部署，还是仅为提案？若已部署，集成者应依赖哪条链/硬分叉及哪个选择器/地址？
 2. 即使当前 main 源码未显示，线上 FeeManager ABI 是否包含 `getFeeToken()`？
 3. TIP-1033 是否已在任何 Tempo 网络上部署，若是，哪个网络/硬分叉激活了它？\[NEEDS VERIFICATION\]
 4. 下游研究应将哪个 TIP-1033 状态视为权威：tips.sh 嵌入的 Draft、分支文件中的 Approved/T5、PR #3743 的开放/未合并状态，还是后续发布的文档页面？\[NEEDS VERIFICATION\]
 5. 主网上线时验证者偏好代币的规范集是什么？验证者将如何协调偏好变更？
 6. 谁来为新 USD TIP-20 fee token 启动初始 Fee AMM 流动性：代币发行方、验证者、Tempo Foundation、LP，还是上述各方共同承担？
 7. Fee AMM 常量 `M=9970` 和 `N=9985` 是通过硬分叉治理、合约治理还是永久固定的？
 8. 当用户余额充足但 Fee AMM 流动性不足时，钱包应如何处理 fee-token 失败的用户体验？
 9. Tempo 计划如何从仅限 USD 的 fee token 扩展到非 USD 稳定币，外汇风险将由谁承担？
10. 对于 WHI-315/316：应将哪些 Mantle 原生或生态系统支持的 paymaster/Gas 赞助路径与 Tempo 的协议原生设计进行比较？\[NEEDS VERIFICATION\]
