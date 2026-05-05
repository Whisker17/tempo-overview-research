# [章节] 内嵌式 Stablecoin DEX — 订单簿、Flip Orders 与路由

# 执行摘要

Tempo 的 Stablecoin DEX 并非应用层 AMM，而是一个协议内嵌的单例订单簿，专为 USD TIP-20 稳定币交易设计，通过每个代币的 quote-token 树实现确定性路由。最重要的架构要点是关注点分离：用户稳定币兑换使用 Stablecoin DEX CLOB，而交易手续费转换使用独立的 Fee AMM。对于 Mantle 而言，相关问题并非简单地"是否应该增加一个 DEX"，而是协议级稳定币路由是否值得承担治理、生态系统和升级负担，而非依赖应用层交易场所。

# 主要发现

* Tempo 的 Stablecoin DEX 是位于 `0xdec0000000000000000000000000000000000000` 的单例协议合约，提供 TIP-20 稳定币交易的交易对创建、订单生命周期、兑换、报价及内部余额管理功能。\[来源：[https://docs.tempo.xyz/protocol/exchange/spec.md](https://docs.tempo.xyz/protocol/exchange/spec.md)\]
* 该 DEX 是链上中央限价订单簿，而非常数乘积 AMM：订单在离散的 tick 上挂单，价格更优的订单优先成交，同一 tick 内的订单按先进先出（FIFO）顺序成交。\[来源：[https://docs.tempo.xyz/protocol/exchange/spec.md](https://docs.tempo.xyz/protocol/exchange/spec.md)\]
* tick 系统使用 `PRICE_SCALE = 100_000`、`price = PRICE_SCALE + tick`、`MIN_TICK = -2000`、`MAX_TICK = 2000`、`TICK_SPACING = 10`，在锚定价格 +/-2% 范围内形成有效的 1 个基点订单网格。\[来源：[https://docs.tempo.xyz/protocol/exchange/spec.md](https://docs.tempo.xyz/protocol/exchange/spec.md)\]
* 源代码确认，Rust 预编译合约使用基于位图的 tick 发现机制，并追踪最优买入/卖出 tick，与文档中"高效发现下一个已初始化 tick"的描述一致。\[来源：[https://raw.githubusercontent.com/tempoxyz/tempo/main/crates/precompiles/src/stablecoin_dex/orderbook.rs](https://raw.githubusercontent.com/tempoxyz/tempo/main/crates/precompiles/src/stablecoin_dex/orderbook.rs)\]
* Flip Orders 在完全成交之前表现为普通挂单，完全成交后尝试在 `flipTick` 处在对手方向放置新订单；成交后的 flip 仅使用做市商的内部 DEX 余额，不会回退至 `transferFrom`。\[来源：[https://docs.tempo.xyz/protocol/exchange/spec.md](https://docs.tempo.xyz/protocol/exchange/spec.md)\]
* 源代码确认，成交后 flip 创建会交换方向和 tick/flipTick，调用 `place_flip(... internal_balance_only=true)`，并将业务逻辑 flip 失败视为不阻塞吃单方兑换的非关键错误。\[来源：[https://raw.githubusercontent.com/tempoxyz/tempo/main/crates/precompiles/src/stablecoin_dex/mod.rs](https://raw.githubusercontent.com/tempoxyz/tempo/main/crates/precompiles/src/stablecoin_dex/mod.rs)\]
* TIP-1030 是一项草案、T5 门控的变更，允许 `flipTick == tick`，仅取代 TIP-1002 中关于同 tick flip 订单的部分；它明确指出了订单簿锁定和 MEV 影响。\[来源：[https://tips.sh/1030](https://tips.sh/1030)\]
* TIP-1003 是关于 `clientOrderId` 幂等性和追踪的草案提案；当前读取的 `dispatch.rs` 入口点仍显示 `place` / `placeFlip` 调用不含 clientOrderId 参数，因此已部署/当前实现状态需要验证。\[来源：[https://tips.sh/1003](https://tips.sh/1003)；[https://raw.githubusercontent.com/tempoxyz/tempo/main/crates/precompiles/src/stablecoin_dex/dispatch.rs](https://raw.githubusercontent.com/tempoxyz/tempo/main/crates/precompiles/src/stablecoin_dex/dispatch.rs)\]
* 每个 TIP-20 有一个单一的 quote token；非循环的 quote-token 关系强制形成树结构，DEX 可通过沿该树的唯一路径在 USD TIP-20 代币之间路由。\[来源：[https://docs.tempo.xyz/protocol/exchange/quote-tokens.md](https://docs.tempo.xyz/protocol/exchange/quote-tokens.md)\]
* 源代码确认，多跳 DEX 兑换通过 `find_trade_path` 实现，包含 quote-token 关系遍历和逐跳执行；中间余额是临时性的。\[来源：[https://raw.githubusercontent.com/tempoxyz/tempo/main/crates/precompiles/src/stablecoin_dex/mod.rs](https://raw.githubusercontent.com/tempoxyz/tempo/main/crates/precompiles/src/stablecoin_dex/mod.rs)\]
* 兑换函数支持精确输入和精确输出执行，配有 `minAmountOut` / `maxAmountIn` 滑点保护；兑换从最优到较差 tick 遍历订单簿，并在内部为做市商计入收益。\[来源：[https://docs.tempo.xyz/protocol/exchange/executing-swaps.md](https://docs.tempo.xyz/protocol/exchange/executing-swaps.md)\]
* TIP-1027 以修订版 `TIP-1027-1` 和 `TIP-1027-2` 草案 Swap-and-Send 提案的形式存在，增加了面向接收方的兑换结算；裸 `https://tips.sh/1027` 不是规范路由。\[来源：[https://tips.sh/](https://tips.sh/)；[https://tips.sh/1027-1](https://tips.sh/1027-1)；[https://tips.sh/1027-2](https://tips.sh/1027-2)\]
* TIP-1033 是 Fee AMM 路由，而非 Stablecoin DEX 路由：`TIP-1033-2` 被列为已批准，添加了特定的两跳 Fee AMM 回退路径 `userToken -> userToken.quoteToken() -> validatorToken`。\[来源：[https://tips.sh/1033-2](https://tips.sh/1033-2)\]
* Fee AMM 与 Stablecoin DEX 是独立的：它通过位于 `0xfeec000000000000000000000000000000000000` 的 FeeManager 支持交易手续费转换，采用固定费率兑换和再平衡机制。\[来源：[https://docs.tempo.xyz/protocol/fees/spec-fee-amm.md](https://docs.tempo.xyz/protocol/fees/spec-fee-amm.md)\]
* Tempo 的稳定币手续费博客将 TIP-20 加 Fee AMM 定位为手续费基础设施，并将 Stablecoin DEX 单独描述为协议原生的稳定币交易所。\[来源：[https://tempo.xyz/blog/stablecoin-fees](https://tempo.xyz/blog/stablecoin-fees)\]
* Uniswap V3/V4 的比较应定位为订单簿与 AMM 的设计差异：Uniswap 文档描述的是集中流动性 AMM 区间/tick，而 Tempo 使用 tick 词汇表示离散挂单价格、FIFO 队列和 quote-token 树路由。\[来源：[https://docs.uniswap.org/concepts/protocol/concentrated-liquidity](https://docs.uniswap.org/concepts/protocol/concentrated-liquidity)；[https://docs.tempo.xyz/protocol/exchange/spec.md](https://docs.tempo.xyz/protocol/exchange/spec.md)\]
* Uniswap V4 的单例和 hooks 是围绕 AMM 池的应用层/协议合约架构选择；它们与 Tempo 协议强制执行的 Stablecoin DEX 订单簿或 Fee AMM 手续费转换路径并不等价。\[来源：[https://docs.uniswap.org/contracts/v4/overview](https://docs.uniswap.org/contracts/v4/overview)；[https://docs.tempo.xyz/protocol/exchange/spec.md](https://docs.tempo.xyz/protocol/exchange/spec.md)\]

# 技术深度解析

## Stablecoin DEX 架构

Tempo 的 Stablecoin DEX 是为 TIP-20 稳定币设计的内嵌式交易所。文档将其定义为位于 `0xdec0000000000000000000000000000000000000` 的单例合约/预编译合约，具备协议级函数，用于创建交易对、下单和取消限价/flip 订单、执行兑换、报价以及管理内部余额。

```mermaid
flowchart TD
  User["交易者 / 钱包"] --> DEX["Stablecoin DEX 单例\n0xdec0000000000000000000000000000000000000"]
  TIP20["TIP-20 稳定币"] --> QuoteMeta["quoteToken() 元数据"]
  QuoteMeta --> Tree["Quote-token 树\n非循环单一 quote token"]
  Tree --> Route["唯一 DEX 兑换路径\nLCA / quote-token 遍历"]
  DEX --> Books["每个 base/quote 交易对的订单簿"]
  Books --> BidAsk["买入/卖出 tick 队列\n价格时间优先级 + FIFO"]
  Books --> Bitmaps["Tick 位图\n发现下一个已初始化 tick"]
  DEX --> Balances["内部 DEX 余额\n按用户、按代币"]
  DEX --> Swaps["精确输入/精确输出兑换\n滑点检查"]
  DEX --> Orders["限价订单 + Flip Orders"]
  FeeAMM["Fee AMM / FeeManager\n0xfeec...\n交易手续费转换"] -. 独立协议组件 .- DEX
```

DEX 有三个对比较研究重要的设计约束：

1. 专为稳定币设计，目前核心 DEX 规范中是以美元计价的 TIP-20 代币。
2. 每个 TIP-20 强制指定一个 quote token，减少交易对碎片化，并在任意两个相连的 USD 稳定币之间创建单一路由。
3. 用户兑换使用订单簿机制而非流动性池储备。

## 订单簿机制

订单簿采用价格时间优先级。价格更优的订单优先成交，同一 tick 内较早的订单优先成交。买单使用 quote token 购买 base token；卖单将 base token 换成 quote token。

Tick 对锚定价格附近的价格进行编码：

| 参数 | 值 | 含义 |
| -- | -- | -- |
| `PRICE_SCALE` | `100_000` | Tick 0 对应价格 1.00000 |
| `price` | `PRICE_SCALE + tick` | 缩放后的 quote/base 价格 |
| `MIN_TICK` | `-2000` | 下限，约 -2% |
| `MAX_TICK` | `2000` | 上限，约 +2% |
| `TICK_SPACING` | `10` | 订单在 1 个基点网格上 |

这与 Uniswap V3 的 tick/区间设计不同。Uniswap V3 的 tick 定义 LP 流动性在 AMM 曲线上活跃的价格区间；Tempo DEX 的 tick 是订单簿中离散的限价订单价格。相同的"tick"一词不应被理解为相同的机制。

## Flip Order 机制

Flip Order 是一种做市商订单，在原始订单完全成交后自动尝试在对手方向重新挂单。这是 Stablecoin DEX 中主要的原生做市原语。

```mermaid
sequenceDiagram
  participant M as 做市商
  participant D as Stablecoin DEX
  participant T as 吃单方
  M->>D: placeFlip(amount, side, tick, flipTick)
  D->>D: 托管买单 quote 或卖单 base
  T->>D: 兑换消耗挂单
  D->>M: 将收益计入内部 DEX 余额
  alt 完全成交且内部余额/策略检查通过
    D->>D: 在对手方向放置 flip 订单
    D->>D: 新 tick = 旧 flipTick；新 flipTick = 旧 tick
  else 内部余额不足或业务逻辑错误
    D->>D: 不创建新 flip 订单
    D-->>T: 除非系统错误传播，否则兑换仍然成功
  end
```

为何重要：Flip Orders 近似了通常由链下做市系统或 AMM 头寸完成的部分做市商自动化，但保留了明确的价格点和 FIFO 优先级。做市商无需在每次成交后提交新交易，即可在买入和卖出价格之间保持流动性循环。对于做市商希望维持窄价差和反复库存再平衡的稳定交易对而言，这很有吸引力。

重要注意事项：成交后的 flip 不能保证执行。DEX 仅使用做市商的内部余额进行新订单。如果内部余额不足，或代币策略阻止 flip 路径，flip 可能失败而不会阻塞吃单方的兑换。这对吃单方用户体验是个好设计，但做市商必须监控其预期的 flip 阶梯是否仍然存活。

## 同 Tick Flip Orders 与交叉订单簿

当前文档表示允许交叉订单簿，主要是为了支持 flip 订单场景。TIP-1002 最初提议同时防止交叉订单放置和允许同 tick flip。TIP-1030 通过仅提取同 tick flip 变更来取代 TIP-1002。

TIP-1030 的实际影响对审阅者很重要：

* `flipTick == tick` 可能创建 `best_bid_tick == best_ask_tick` 的订单簿状态。
* 该 TIP 明确警告，更紧或同 tick 的 flip 可能增加抢先交易 MEV 风险。
* 源代码显示，当前 `place_flip` 路径中同 tick flip 受 `is_t5()` 门控。

\[需要验证\] T5 和 TIP-1030 行为的当前已部署硬分叉/网络状态。该议题范围验证了文档、TIP 和源代码行为，而非实时网络激活情况。

## Client Order IDs

TIP-1003 提议为下单添加可选的 `clientOrderId uint128` 字段。目标是幂等性和可预测的追踪：非零 client order ID 在用户活跃订单中必须唯一，订单成交或取消后可重复使用，并由 flip 订单继承。

这对钱包和做市商很重要，因为系统生成的 `orderId` 直到交易执行时才知晓。客户端提供的 ID 使取消、重试和链下对账工作流更接近传统交易所体验。

\[需要验证\] 当前实现/部署状态。TIP-1003 是草案，本议题中读取的当前 `dispatch.rs` 仍显示 `place` 和 `placeFlip` 调度不含 `clientOrderId` 参数。

## 兑换与路由范围

Tempo 的 Stablecoin DEX 支持两种用户兑换模式：

* `swapExactAmountIn(tokenIn, tokenOut, amountIn, minAmountOut)`
* `swapExactAmountOut(tokenIn, tokenOut, amountOut, maxAmountIn)`

DEX 优先使用调用者的内部 DEX 余额，然后从钱包提取差额。对于输出，标准兑换将最终输出代币转移到调用者的钱包。订单成交在内部为做市商计入收益。

路由基于 quote-token 关系。如果 `tokenIn` 和 `tokenOut` 没有直接配对，DEX 将通过 quote-token 树找到唯一路径并逐跳执行。源代码确认通过 `find_trade_path` 进行路由发现，包含逐跳执行和临时中间余额。

这不是通用流动性路由器。在已审阅的文档/源代码中，没有跨多个池的搜索或用户自选路径优化。该设计通过强制每个稳定币只有一个 quote token 来刻意减少碎片化。

## Swap-and-Send：TIP-1027

当前 `tips.sh` 索引列出了两个修订版草案条目 `TIP-1027-1` 和 `TIP-1027-2`，均标题为 StablecoinDEX Swap-and-Send。这些提案增加了面向接收方的兑换函数，例如可以将输出发送到另一个接收方或计入 DEX 内部余额路径的精确输入/输出变体。

这应被视为拟议的结算扩展，而非不同的路由算法。核心路由、定价和订单成交逻辑预期保持不变；语义差异在于最终输出结算目标、备注行为和策略检查。

\[需要验证\] 哪个修订版是当前报告的规范版本，以及任何修订版是已部署还是仅为提案。`tips.sh` 索引当前将 1027 条目标记为草案。

## Fee AMM 路由是独立的

Tempo 的 Fee AMM 是协议原生的，但服务于交易手续费转换而非用户交易。位于 `0xfeec000000000000000000000000000000000000` 的 FeeManager 收取用户手续费，在需要时将 userToken 转换为 validatorToken，退还未使用的手续费，并累积验证者手续费。

规范中 Fee AMM 的关键机制对比：

| 机制 | Stablecoin DEX | Fee AMM |
| -- | -- | -- |
| 用途 | 用户稳定币兑换和流动性提供 | 交易手续费代币转换 |
| 交易场所 | `0xdec...` 单例 DEX | `0xfeec...` FeeManager/Fee AMM |
| 定价 | 订单簿 tick 和挂单做市商订单 | 固定费率 |
| 常规兑换方向 | 用户自选稳定币兑换路径 | 用户手续费代币 -> 验证者手续费代币 |
| 路由 | 稳定币之间的 quote-token 树路径 | 直接池；TIP-1033 增加特定两跳回退 |
| LP 模型 | 限价订单 / Flip Orders | Fee AMM 池流动性 |

TIP-1033 不得被引用为 Stablecoin DEX 路由。它是 Fee AMM 两跳路由。`TIP-1033-2` 被列为已批准，仅在直接 Fee AMM 池缺乏足够流动性时添加 `userToken -> userToken.quoteToken() -> validatorToken`；它不引入通用图路由。

## 与 Uniswap V3/V4 的设计理念比较

| 维度 | Tempo Stablecoin DEX | Uniswap V3 | Uniswap V4 |
| -- | -- | -- | -- |
| 主要模型 | 稳定币交易对的协议单例订单簿 | 集中流动性区间的 AMM | 带单例 PoolManager 和 hooks 的 AMM 架构 |
| 价格表示 | 离散 tick 作为限价订单价格 | Tick 定义活跃流动性区间 | AMM 池状态加可扩展 hooks |
| 做市商模型 | 限价订单和 Flip Orders | 跨价格区间的 LP 头寸 | LP/池行为可通过 hooks 自定义 |
| 路由理念 | 协议设计中的单一 quote-token 树路径 | 通过应用层/路由器跨池/路径路由 | 应用层/路由器加 v4 单例/hooks 架构 |
| 稳定币专项 | 明确专注稳定币 | 通用代币对 AMM | 通用代币对 AMM 框架 |
| 主要权衡 | 强协议协调、较低碎片化、更多协议复杂性 | 无需许可的应用层流动性、更广泛的资产支持、可能有碎片化 | 更强的可扩展性，但 hooks 复杂性和应用层集成负担 |

WHI-315 的比较点应该精确：Tempo 借用了一些市场结构词汇（tick），但不是 AMM 机制。Tempo 的 DEX 给做市商精确的挂单价格和 FIFO 优先级；Uniswap 风格的 AMM 给 LP 提供跨价格区间的池敞口，并通过曲线/池路由交易。V4 的单例在部署架构词汇上更接近，但仍不等同于协议内嵌的稳定币订单簿。

## 对 Mantle DEX 生态系统的影响

\[需要验证\] Mantle 当前的稳定币路由、应用层 DEX、做市商和合作伙伴格局未在 WHI-306 中验证。因此本节将影响定位为决策标准，而非关于 Mantle 今日现状的事实声明。

如果 Mantle 希望拥有具有可预测路由、原生稳定币用户体验和稳定交易对协议标准的链级稳定币交易原语，Tempo 风格的内嵌稳定币 DEX 可能与 Mantle 具有战略相关性。它可以减少规范稳定币路由的碎片化，尤其是结合发行或跨链策略时。

代价是高昂的。内嵌 DEX 将交易所设计纳入协议治理和节点/预编译实现。这会带来升级风险、策略风险和生态系统权衡：第三方 DEX 和聚合器可能将原生场所视为竞争，而做市商需要对规则、手续费逻辑和合规路径保持稳定的信心。

# Mantle 相关性说明

* Mantle 应仅在战略目标是协议级稳定币互操作性而非单纯"更多 DEX 流动性"时考虑内嵌稳定币 DEX。\[需要验证\] 在建议这一方向之前，验证 Mantle 当前的稳定币用户体验和流动性碎片化状况。
* 最强的产品论据是稳定币支付：quote-token 树 DEX 可在受支持的稳定币之间提供确定性的单路径转换，比任意路由更易于钱包/支付流程推理。
* 最强的生态系统反对意见是挤出应用层 DEX。\[需要验证\] WHI-315 应比较 Mantle 的第三方 DEX 生态系统是否是会被原生订单簿损害的核心战略资产。
* 治理负担不可忽视：tick 边界、quote-token 资格、等效 TIP-20 策略检查、硬分叉门控、同 tick flip 行为和 client order IDs 都将成为协议关注事项。
* Fee AMM 和 Stablecoin DEX 在比较矩阵中应保持分离。Tempo 将 Fee AMM 用于 gas/验证者手续费转换，将 Stablecoin DEX 用于用户兑换。合并这些概念会扭曲架构比较。
* WHI-315 应包含以下行：内嵌 CLOB 与应用层 AMM、quote-token 树路由、Flip Orders、内部交易所余额、同 tick flip/MEV 风险、Fee AMM 分离和协议升级面。
* WHI-316 应关注合作伙伴和用户体验后果：如果 Mantle 探索类似原语，钱包、发行方、做市商、第三方 DEX 和聚合器都需要明确的激励措施和集成路径。

# 来源注册表

| # | URL | 描述 | 提取的关键数据 |
| -- | -- | -- | -- |
| 1 | [https://docs.tempo.xyz/llms.txt](https://docs.tempo.xyz/llms.txt) | Tempo 官方文档索引 | 确认了相关 DEX、Fee AMM、TIP-20 和协议文档页面 |
| 2 | [https://docs.tempo.xyz/protocol/exchange/spec.md](https://docs.tempo.xyz/protocol/exchange/spec.md) | Stablecoin DEX 技术规范 | 单例地址、订单簿范围、内部余额、tick、quote-token 树、兑换、交叉订单簿 |
| 3 | [https://docs.tempo.xyz/protocol/exchange/providing-liquidity.md](https://docs.tempo.xyz/protocol/exchange/providing-liquidity.md) | 流动性提供者指南 | 限价订单、Flip Orders、精确价格做市商行为、tick 示例、生命周期 |
| 4 | [https://docs.tempo.xyz/protocol/exchange/executing-swaps.md](https://docs.tempo.xyz/protocol/exchange/executing-swaps.md) | 兑换执行指南 | 精确输入/输出 API、滑点保护、订单簿遍历、余额行为、gas 驱动因素 |
| 5 | [https://docs.tempo.xyz/protocol/exchange/quote-tokens.md](https://docs.tempo.xyz/protocol/exchange/quote-tokens.md) | Quote-token 文档 | 每个 TIP-20 的单一 quote token、pathUSD 角色、树结构、USD 稳定币之间的单一路径 |
| 6 | [https://docs.tempo.xyz/protocol/exchange/exchange-balance.md](https://docs.tempo.xyz/protocol/exchange/exchange-balance.md) | DEX 余额文档 | 内部余额优先级、提款行为、做市商收益、订单托管/退款 |
| 7 | [https://docs.tempo.xyz/protocol/fees/spec-fee-amm.md](https://docs.tempo.xyz/protocol/fees/spec-fee-amm.md) | Fee AMM 规范 | FeeManager 地址、池结构、固定费率、手续费兑换/再平衡行为 |
| 8 | [https://docs.tempo.xyz/protocol/fees/fee-amm.md](https://docs.tempo.xyz/protocol/fees/fee-amm.md) | Fee AMM 概述 | Fee AMM 用途和用户/验证者手续费代币转换角色 |
| 9 | [https://docs.tempo.xyz/protocol/fees/spec-fee.md](https://docs.tempo.xyz/protocol/fees/spec-fee.md) | 手续费规范 | 稳定币手续费支付和协议手续费收取的背景 |
| 10 | [https://tempo.xyz/blog/stablecoin-fees](https://tempo.xyz/blog/stablecoin-fees) | Tempo 博客 | 官方产品定位：TIP-20 + Fee AMM 用于稳定币手续费；Stablecoin DEX 作为独立的协议原生交易所 |
| 11 | [https://tips.sh/](https://tips.sh/) | TIP 索引 | 当前列出的 TIP 及状态：TIP-1003 草案、TIP-1030 草案、TIP-1027 修订版草案、TIP-1033-2 已批准 |
| 12 | [https://tips.sh/1002](https://tips.sh/1002) | TIP-1002 | 交叉订单防止加同 tick flip 提案；部分被 TIP-1030 取代 |
| 13 | [https://tips.sh/1003](https://tips.sh/1003) | TIP-1003 | Client order IDs 提案、幂等性、重用、flip 继承、新事件/错误 |
| 14 | [https://tips.sh/1030](https://tips.sh/1030) | TIP-1030 | 同 tick flip 订单、T5、草案、订单簿锁定和 MEV 影响 |
| 15 | [https://tips.sh/1027-1](https://tips.sh/1027-1) | TIP-1027 修订版 | 含接收方/备注结算语义的 Swap-and-Send 提案 |
| 16 | [https://tips.sh/1027-2](https://tips.sh/1027-2) | TIP-1027 修订版 | 较早的 Swap-and-Send 修订版；视为规范前需比较 |
| 17 | [https://tips.sh/1033-2](https://tips.sh/1033-2) | TIP-1033-2 | 已批准的两跳 FeeAMM 路由；非 DEX 路由 |
| 18 | [https://raw.githubusercontent.com/tempoxyz/tempo/main/crates/precompiles/src/stablecoin_dex/mod.rs](https://raw.githubusercontent.com/tempoxyz/tempo/main/crates/precompiles/src/stablecoin_dex/mod.rs) | Tempo 源代码 | 预编译实现、兑换路由执行、flip 处理、T5 同 tick 行为 |
| 19 | [https://raw.githubusercontent.com/tempoxyz/tempo/main/crates/precompiles/src/stablecoin_dex/order.rs](https://raw.githubusercontent.com/tempoxyz/tempo/main/crates/precompiles/src/stablecoin_dex/order.rs) | Tempo 源代码 | 订单/flip 订单数据模型和验证行为 |
| 20 | [https://raw.githubusercontent.com/tempoxyz/tempo/main/crates/precompiles/src/stablecoin_dex/orderbook.rs](https://raw.githubusercontent.com/tempoxyz/tempo/main/crates/precompiles/src/stablecoin_dex/orderbook.rs) | Tempo 源代码 | Tick 常量、位图 tick 发现、价格转换、最优 tick 追踪 |
| 21 | [https://raw.githubusercontent.com/tempoxyz/tempo/main/crates/precompiles/src/stablecoin_dex/dispatch.rs](https://raw.githubusercontent.com/tempoxyz/tempo/main/crates/precompiles/src/stablecoin_dex/dispatch.rs) | Tempo 源代码 | 读取当前 place/placeFlip 调度面；调度路径中未见 clientOrderId |
| 22 | [https://docs.uniswap.org/concepts/protocol/concentrated-liquidity](https://docs.uniswap.org/concepts/protocol/concentrated-liquidity) | Uniswap 文档 | V3/V4 集中流动性 AMM 框架用于比较 |
| 23 | [https://docs.uniswap.org/contracts/v4/overview](https://docs.uniswap.org/contracts/v4/overview) | Uniswap 文档 | V4 单例/hooks 架构框架用于比较 |

# 置信度评估

| 声明 | 评估 | 说明 |
| -- | -- | -- |
| Stablecoin DEX 单例、地址和函数范围 | ✅ 已验证 | 直接来自官方 DEX 规范 |
| 订单簿价格时间优先级、tick 内 FIFO、tick 常量 | ✅ 已验证 | DEX 规范加订单簿源代码 |
| 内部 DEX 余额和做市商收益 | ✅ 已验证 | DEX 规范和 DEX 余额文档 |
| Flip Order 生命周期和仅内部余额重新挂单 | ✅ 已验证 | DEX 规范和 `mod.rs` 源代码 |
| TIP-1030 中同 tick flip 语义 | ✅ 已验证 | TIP-1030 和源代码显示 T5 门控 |
| 同 tick flip 是否在已部署网络上生效 | ❓ 不确定 | 需要硬分叉/网络激活验证 |
| Client order IDs 作为拟议 DEX 功能 | ✅ 已验证 | TIP-1003 草案文本 |
| Client order IDs 是否已实现/部署 | ❓ 不确定 | 当前调度源代码读取未显示新参数路径；需要部署/源代码审查 |
| 通过 quote-token 树的 DEX 多跳路由 | ✅ 已验证 | DEX 规范、quote-token 文档和源代码路由实现 |
| Swap-and-Send 存在于 TIP 索引中 | ✅ 已验证 | `tips.sh` 列出 `TIP-1027-1` 和 `TIP-1027-2`；索引中均为草案 |
| 哪个 TIP-1027 修订版是规范/当前版本 | ❓ 不确定 | 需要协调员或 Tempo 确认 |
| TIP-1033 是 Fee AMM 路由而非 DEX 路由 | ✅ 已验证 | TIP 标题/正文和 Fee AMM 范围确认 |
| Uniswap 比较为 AMM 与订单簿设计 | ⚠️ 推断 | 基于 Uniswap 官方文档和 Tempo DEX 文档；适用于矩阵级比较 |
| Mantle 相关性说明 | ⚠️ 推断 | WHI-306 中未验证 Mantle 当前状态事实 |
| Mantle 当前 DEX/稳定币生态系统影响 | ❓ 不确定 | 必须由 WHI-315/316 或专项 Mantle 生态系统研究验证 |

# 待解决问题

* \[需要验证\] T5 和 TIP-1030 同 tick flip 订单的当前已部署网络/硬分叉状态是什么？
* \[需要验证\] TIP-1003 `clientOrderId` 是否已在任何地方实现或部署，还是仍然只是草案提案？
* \[需要验证\] 哪个 TIP-1027 修订版（`1027-1` 还是 `1027-2`）应作为最终报告的规范版本，Swap-and-Send 是否已部署或仅为提案？
* \[需要验证\] `TIP-1033-2` 是否已在相关 Tempo 环境中部署，还是仅作为 TIP 获批？它应继续归类为 Fee AMM 路由而非 DEX 路由。
* \[需要验证\] Mantle 当前的稳定币路由/流动性状态是什么？内嵌 DEX 会补充还是竞争现有应用层 DEX 合作伙伴？
* \[需要验证\] 对于 WHI-315，Uniswap 比较应仅涵盖 V3/V4 设计原语，还是也包括实际部署和路由器/聚合器行为？
* \[需要验证\] 对于 WHI-316，应优先考虑哪个合作伙伴/用户体验维度：发行方入驻、钱包路由、做市商工作流还是第三方 DEX 生态系统影响？
