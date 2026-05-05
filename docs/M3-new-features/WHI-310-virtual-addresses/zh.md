# [章节] Virtual Addresses、订阅模式与 Enhanced Access Keys

## 执行摘要

Tempo 的 Virtual Addresses 功能是针对 TIP-20 代币的协议层/TIP-1022 存款转发原语，而订阅功能则更应理解为一种应用层或钱包层面的模式——由 enhanced access keys、周期性消费限额、范围化调用、到期时间以及可选的定时交易窗口共同构成。官方资料将 access keys 称为原生原语，并将订阅作为一种可实现的计费流程进行推广，但并未将"订阅（Subscriptions）"定义为独立的协议原语；激活状态同样需要核实，因为 4 月 27 日的企业博客称这些功能已在主网上线，而 [tips.sh](http://tips.sh) 则将 TIP-1011 和 TIP-1022 列为 Testnet 状态。\[来源：[TIP-1022](https://docs.tempo.xyz/protocol/tips/tip-1022.md)、[TIP-1011](https://docs.tempo.xyz/protocol/tips/tip-1011.md)、[Subscriptions blog](https://tempo.xyz/blog/subscriptions-on-tempo)、[Enterprise payments blog](https://tempo.xyz/blog/new-features-for-enterprise-payments)、[tips.sh/1011](https://tips.sh/1011)、[tips.sh/1022](https://tips.sh/1022)\]

## 来源索引

| \# | 来源 | 描述 | 提取的关键数据 | 可信度 |
| -- | -- | -- | -- | -- |
| 1 | [docs llms.txt](https://docs.tempo.xyz/llms.txt) | 官方文档索引 | 确认相关文档/TIP 页面存在于 Tempo 官方文档中。 | 已验证 |
| 2 | [Virtual addresses docs](https://docs.tempo.xyz/protocol/tip20/virtual-addresses.md) | 概念说明与操作指南 | Virtual addresses 是存款别名；主钱包接收余额；无归集交易；单次 SLOAD 查询；事件保留归因信息。 | 已验证 |
| 3 | [TIP-1022 docs](https://docs.tempo.xyz/protocol/tips/tip-1022.md) 和 [tips.sh/1022](https://tips.sh/1022) | 协议规范及 TIP 注册表状态 | 保留地址布局、注册 PoW、转账/铸造路径解析、事件不变量、非 TIP-20 限制；状态列为 Testnet。 | 已验证，但激活状态存在风险 |
| 4 | [Virtual addresses guide](https://docs.tempo.xyz/guide/payments/virtual-addresses.md) | 开发者操作指南 | 注册主地址、链下推导 virtual addresses、转账路径、余额/事件检查、生产注意事项。 | 已验证 |
| 5 | [Virtual addresses blog](https://tempo.xyz/blog/virtual-addresses) | 产品定位 | 交易所、入金通道、互联网银行和金融机构可在无需归集交易的情况下发行唯一存款地址。 | 已验证（Tempo 声明） |
| 6 | [TIP-1011 docs](https://docs.tempo.xyz/protocol/tips/tip-1011.md) 和 [tips.sh/1011](https://tips.sh/1011) | Enhanced access key 规范及注册表状态 | 周期性限额、调用范围、接收方范围、重置行为、合约创建禁止；状态列为 Testnet。 | 已验证，但激活状态存在风险 |
| 7 | [Account Keychain docs](https://docs.tempo.xyz/protocol/transactions/AccountKeychain.md) | 预编译合约规范 | Access keys 具备到期时间、消费限额、调用范围、撤销功能，以及协议侧的强制执行。 | 已验证 |
| 8 | [Authorize access keys guide](https://docs.tempo.xyz/guide/use-accounts/authorize-access-keys.md) | 开发者指南 | 消费限额中的 `period` 自动重置，用于订阅/循环计费示例；最佳实践建议设置范围、到期时间和限额。 | 已验证 |
| 9 | [Scheduled transactions guide](https://docs.tempo.xyz/guide/use-accounts/scheduled-transactions.md) | 交易时间窗口指南 | `validAfter` 和 `validBefore` 由协议验证；已签名的定时交易仍需链下存储和提交。 | 已验证 |
| 10 | [Modern transactions docs](https://docs.tempo.xyz/learn/tempo/modern-transactions.md) | 产品概览 | Tempo Transactions 将批处理、手续费代付、可配置手续费代币、定时支付和 passkey 认证归入协议级交易功能。 | 已验证，存在措辞保留 |
| 11 | [Subscriptions blog](https://tempo.xyz/blog/subscriptions-on-tempo) | 产品声明 | Access keys 支持周期性消费限额；无需反复确认或转让账户控制权即可实现订阅；目前仅支持固定周期，日历周期为未来功能。 | 已验证（产品声明） |
| 12 | [Enterprise payments blog](https://tempo.xyz/blog/new-features-for-enterprise-payments) | 企业定位 | 通过 enhanced access keys 实现订阅计费/自动付款，通过 virtual addresses 实现存款归因/发票对账/多租户钱包结构。 | 已验证（产品声明） |
| 13 | [EIP-1337](https://eips.ethereum.org/EIPS/eip-1337) | Ethereum 订阅提案 | EIP-1337 是一个停滞的 ERC 提案，使用签名订阅数据和智能合约执行，而非 Tempo 原生账户授权。 | 已验证 |
| 14 | [本地代码：primitives address.rs](https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/primitives/src/address.rs#L61-L94) | Tempo 源码，地址辅助函数 | `VIRTUAL_MAGIC = [0xFD; 10]`，字节 `[4:14]`，以及 `new_virtual(masterId,userTag)` 布局。 | 已在 commit `496fbbd` 验证 |
| 15 | [本地代码：address_registry/mod.rs](https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/precompiles/src/address_registry/mod.rs#L76-L157) | Tempo 源码，注册表预编译 | 注册时验证 PoW/冲突，接收方解析返回已注册主地址或回滚。 | 已在 commit `496fbbd` 验证 |
| 16 | [本地代码：account_keychain/mod.rs](https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/precompiles/src/account_keychain/mod.rs#L136-L158) 和 [滚动代码](https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/precompiles/src/account_keychain/mod.rs#L1086-L1166) | Tempo 源码，access key 限额状态 | 周期状态存储 `remaining`、`max`、`period`、`period_end`；验证时滚动周期并递减剩余限额。 | 已在 commit `496fbbd` 验证 |

## 详细发现

### 核心发现

* Virtual addresses 是协议层/TIP-1022 原语：一种保留的 20 字节 EVM 地址格式，使受覆盖的 TIP-20 接收方路径将余额记入已注册的主钱包，而非字面意义上的 virtual address。\[来源：[TIP-1022](https://docs.tempo.xyz/protocol/tips/tip-1022.md)、[Virtual addresses docs](https://docs.tempo.xyz/protocol/tip20/virtual-addresses.md)\]
* 地址格式为 `masterId(4 bytes) | 0xFD...0xFD(10 bytes) | userTag(6 bytes)`，48 位的 `userTag` 由运营方自行用于归因标记。\[来源：[TIP-1022](https://docs.tempo.xyz/protocol/tips/tip-1022.md)、[本地 address.rs](https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/primitives/src/address.rs#L61-L94)\]
* Virtual address 转发为受支持的 TIP-20 存款消除了归集任务：主钱包只需注册一次，存款地址在链下推导，TIP-20 预编译合约在转账/铸造路径中解析 virtual 接收方。\[来源：[Virtual addresses docs](https://docs.tempo.xyz/protocol/tip20/virtual-addresses.md)、[TIP-1022](https://docs.tempo.xyz/protocol/tips/tip-1022.md)、[地址注册表源码](https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/precompiles/src/address_registry/mod.rs#L76-L157)\]
* 存款归因基于事件：virtual address 在两跳 `Transfer` 事件中仍然可见，其末尾的 `userTag` 可映射到客户、发票或内部路由记录。\[来源：[Virtual addresses docs](https://docs.tempo.xyz/protocol/tip20/virtual-addresses.md)、[TIP-1022](https://docs.tempo.xyz/protocol/tips/tip-1022.md)\]
* Virtual addresses 的设计是有意为之的窄范围：转发仅适用于 TIP-20 转账和铸造路径，发送/铸造到 virtual address 的非 TIP-20 代币或不感知协议的头寸可能被搁置或无法恢复。\[来源：[TIP-1022](https://docs.tempo.xyz/protocol/tips/tip-1022.md)、[Virtual addresses guide](https://docs.tempo.xyz/guide/payments/virtual-addresses.md)\]
* Enhanced access keys 是 Tempo 订阅功能背后的协议/账户原语：TIP-1011 新增了周期性消费限额、目标/函数调用范围以及受限的接收方范围。\[来源：[TIP-1011](https://docs.tempo.xyz/protocol/tips/tip-1011.md)、[AccountKeychain docs](https://docs.tempo.xyz/protocol/transactions/AccountKeychain.md)\]
* 官方订阅资料描述的是一种由带周期性限额的 access keys 所支持的循环计费产品流程；它并未将"订阅（Subscriptions）"定义为独立的协议原语。\[来源：[Subscriptions blog](https://tempo.xyz/blog/subscriptions-on-tempo)、[TIP-1011](https://docs.tempo.xyz/protocol/tips/tip-1011.md)、[Authorize access keys guide](https://docs.tempo.xyz/guide/use-accounts/authorize-access-keys.md)\]
* 循环限额目前支持天或周等固定时间周期，而月份等日历周期在官方博客中被描述为未来支持的功能。\[来源：[Subscriptions blog](https://tempo.xyz/blog/subscriptions-on-tempo)\]
* 定时交易通过 `validAfter` 和 `validBefore` 提供协议验证的时间边界，但详细指南指出已签名的定时交易仍需由用户、服务或合约负责存储和提交。\[来源：[Scheduled transactions guide](https://docs.tempo.xyz/guide/use-accounts/scheduled-transactions.md)\]
* 4 月 27 日的企业博客称 enhanced access keys 和 virtual addresses 已在主网上线，而 [tips.sh](http://tips.sh) 将 TIP-1011 和 TIP-1022 均列为 Testnet；因此激活状态为 \[需要核实\]。\[来源：[Enterprise payments blog](https://tempo.xyz/blog/new-features-for-enterprise-payments)、[tips.sh/1011](https://tips.sh/1011)、[tips.sh/1022](https://tips.sh/1022)\]

### Virtual Address 工作流程

```mermaid
sequenceDiagram
  participant Operator
  participant Registry as Address Registry Precompile
  participant Sender
  participant TIP20 as TIP-20 Precompile
  participant Master as Registered Master Wallet
  participant Backend as Operator Ledger/Indexer

  Operator->>Registry: registerVirtualMaster(salt)
  Registry-->>Operator: masterId
  Operator->>Operator: derive virtualAddress = masterId + magic + userTag
  Sender->>TIP20: transfer(virtualAddress, amount)
  TIP20->>Registry: resolveRecipient(virtualAddress)
  Registry-->>TIP20: master wallet
  TIP20->>Master: credit balance
  TIP20-->>Backend: Transfer(sender -> virtual), Transfer(virtual -> master)
  Backend->>Backend: map userTag to customer/invoice
```

该工作流程已通过文档和源码双重验证：主地址注册是一次链上调用，地址推导在链下完成，预编译合约解析已注册的 virtual 接收方，运营方通过事件中可见的 `userTag` 值进行对账。\[来源：[Virtual addresses guide](https://docs.tempo.xyz/guide/payments/virtual-addresses.md)、[TIP-1022](https://docs.tempo.xyz/protocol/tips/tip-1022.md)、[地址注册表源码](https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/precompiles/src/address_registry/mod.rs#L76-L157)\]

### 与传统存款地址的效率与成本对比

| 维度 | 传统每客户独立地址 | Tempo virtual address |
| -- | -- | -- |
| 余额位置 | 资金首先落入各客户存款地址，随后需要归集。\[来源：[Virtual addresses docs](https://docs.tempo.xyz/protocol/tip20/virtual-addresses.md)\] | 资金在 TIP-20 转账路径中直接记入已注册的主钱包。\[来源：[TIP-1022](https://docs.tempo.xyz/protocol/tips/tip-1022.md)\] |
| 归集操作 | 需要独立的归集工作流和归集交易。\[来源：[Virtual addresses blog](https://tempo.xyz/blog/virtual-addresses)\] | 无需归集交易或二次代币移动。\[来源：[Virtual addresses docs](https://docs.tempo.xyz/protocol/tip20/virtual-addresses.md)\] |
| 状态创建 | 每个真实的链上存款账户会产生持久状态和运营开销。\[来源：[TIP-1022](https://docs.tempo.xyz/protocol/tips/tip-1022.md)\] | TIP-1022 说明存款地址永远不会创建链上状态，避免了 Tempo 的 250,000 gas 新账户成本。\[来源：[TIP-1022](https://docs.tempo.xyz/protocol/tips/tip-1022.md)\] |
| 归因 | 需要将大量实际余额和归集流映射回客户记录。\[来源：[Virtual addresses blog](https://tempo.xyz/blog/virtual-addresses)\] | 归因来自事件中的 virtual address 和 `userTag`，同时余额保留在主钱包中。\[来源：[Virtual addresses docs](https://docs.tempo.xyz/protocol/tip20/virtual-addresses.md)\] |
| 风险面 | 大量活跃账户或钱包端点需要监控和运营管控。\[来源：[Virtual addresses blog](https://tempo.xyz/blog/virtual-addresses)\] | 持有余额的账户更少，但存在新的 UI/索引器风险，因为 virtual 别名不应被视为规范持有人。\[来源：[TIP-1022](https://docs.tempo.xyz/protocol/tips/tip-1022.md)\] |

### 订阅机制：原语 vs UX vs 应用模式

| 层级 | 已验证内容 | 来源 |
| -- | -- | -- |
| 协议/账户原语 | Access keys 和 AccountKeychain 强制执行到期时间、消费限额、周期重置、调用范围和接收方范围。 | [TIP-1011](https://docs.tempo.xyz/protocol/tips/tip-1011.md)、[AccountKeychain docs](https://docs.tempo.xyz/protocol/transactions/AccountKeychain.md)、[account_keychain 源码](https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/precompiles/src/account_keychain/mod.rs#L1086-L1166) |
| 钱包/账户 UX 模式 | 用户使用限额、范围和到期时间一次性授权 access key，后续扣款可在无需反复 passkey 确认的情况下签名。 | [Authorize access keys guide](https://docs.tempo.xyz/guide/use-accounts/authorize-access-keys.md)、[Subscriptions blog](https://tempo.xyz/blog/subscriptions-on-tempo) |
| 应用计费模式 | 服务方使用已授权的 key 在每周期限额内按计划扣款，从而支持 SaaS、自动付款和按量计费流程。 | [Subscriptions blog](https://tempo.xyz/blog/subscriptions-on-tempo)、[Enterprise payments blog](https://tempo.xyz/blog/new-features-for-enterprise-payments) |
| 时间窗口原语 | `validAfter` 和 `validBefore` 约束签名交易的执行时机，但详细指南指出存储/提交目前仍在链下完成。 | [Scheduled transactions guide](https://docs.tempo.xyz/guide/use-accounts/scheduled-transactions.md) |
| 未验证为独立原语 | 本文档中没有任何官方来源将名为 `Subscription` 的协议对象定义为原语；官方语言指向 access keys 和周期性限额作为原语。 | [TIP-1011](https://docs.tempo.xyz/protocol/tips/tip-1011.md)、[Subscriptions blog](https://tempo.xyz/blog/subscriptions-on-tempo) |

与信用卡订阅相比，Tempo 的模式更接近可撤销的范围化账户授权，而非卡号凭证存档计费：消费上限、周期、代币、到期时间、目标合约、选择器以及接收方限制都是协议强制执行的 access key 约束。\[来源：[TIP-1011](https://docs.tempo.xyz/protocol/tips/tip-1011.md)、[Subscriptions blog](https://tempo.xyz/blog/subscriptions-on-tempo)\]

与 EIP-1337 相比，Tempo 并不依赖订阅合约标准作为主要原语。EIP-1337 是一个停滞的 ERC 提案，用户签署订阅数据后由接收方提交至客户智能合约；Tempo 的文档化模式以原生账户授权和 AccountKeychain 强制执行为核心。\[来源：[EIP-1337](https://eips.ethereum.org/EIPS/eip-1337)、[TIP-1011](https://docs.tempo.xyz/protocol/tips/tip-1011.md)、[AccountKeychain docs](https://docs.tempo.xyz/protocol/transactions/AccountKeychain.md)\]

### Enhanced Access Key 权限模型

```mermaid
graph TD
  Root[Root account key / passkey] --> Authorize[Authorize access key]
  Authorize --> Expiry[Expiry]
  Authorize --> Limits[Token spending limits]
  Limits --> OneTime[One-time limit]
  Limits --> Periodic[Periodic limit: max + period + period_end]
  Authorize --> Scopes[Allowed calls]
  Scopes --> Target[Target address]
  Target --> Selector[Function selector]
  Selector --> Recipient[Optional recipient/spender allowlist]
  Authorize --> Revocation[Root revokes or updates]
  Periodic --> Validation[Protocol validates each spend]
  Scopes --> PreExec[Pre-execution call-scope validation]
```

该模型有两个独立的验证门：消费限额必须通过，调用范围也必须通过。TIP-1011 明确指出两项检查相互独立且均须通过；源码在递减剩余限额前存储周期状态并滚动周期。\[来源：[TIP-1011](https://docs.tempo.xyz/protocol/tips/tip-1011.md)、[account_keychain 源码](https://github.com/tempoxyz/tempo/blob/496fbbd7f60e05e4cdd481eb148dca40e7d5844a/crates/precompiles/src/account_keychain/mod.rs#L1086-L1166)\]

TIP-1011 还禁止使用 access keys 签名的交易创建合约，无论该 key 是否受限或已限定范围，从而降低了委托 key 的权限提升攻击面。\[来源：[TIP-1011](https://docs.tempo.xyz/protocol/tips/tip-1011.md)\]

### 安全性与局限性

* Virtual address 注册在协议层不可变，TIP-1022 建议需要密钥轮换的运营方使用代理/多签模式，以避免被列入黑名单的主地址在无政策约束的情况下轮换出去。\[来源：[TIP-1022](https://docs.tempo.xyz/protocol/tips/tip-1022.md)\]
* 未注册的 virtual 格式接收方会导致受覆盖的 TIP-20 调用回滚，因此批量发送方若接受不受信任的接收方，需要进行预验证或针对每笔转账的错误隔离。\[来源：[TIP-1022](https://docs.tempo.xyz/protocol/tips/tip-1022.md)\]
* Virtual addresses 应在已解析的主钱包层面配置 TIP-403 策略，因为策略操作拒绝 virtual 别名，转账/铸造的授权检查使用主钱包。\[来源：[TIP-1022](https://docs.tempo.xyz/protocol/tips/tip-1022.md)、[TIP-403 spec](https://docs.tempo.xyz/protocol/tip403/spec.md)\]
* 根据官方订阅博客注脚，周期性限额为固定时长窗口，而非日历月份订阅。\[来源：[Subscriptions blog](https://tempo.xyz/blog/subscriptions-on-tempo)\]
* 定时交易执行窗口由协议验证，但详细指南中的持久化存储和最终提交并非完全由协议负责；这对循环付款的可靠性有影响。\[来源：[Scheduled transactions guide](https://docs.tempo.xyz/guide/use-accounts/scheduled-transactions.md)\]

## Tempo 设计本质

Tempo 将支付特定的工作流状态推入协议相邻原语，而非让每个应用自行重建相同的控制平面。Virtual addresses 将存款归因转化为代币预编译解析规则，在保留每客户地址 UX 的同时避免了归集操作。Enhanced access keys 将循环付款授权转化为账户级能力委托，并附带消费、时间、目标、选择器和接收方约束。\[来源：[TIP-1022](https://docs.tempo.xyz/protocol/tips/tip-1022.md)、[TIP-1011](https://docs.tempo.xyz/protocol/tips/tip-1011.md)、[Modern transactions docs](https://docs.tempo.xyz/learn/tempo/modern-transactions.md)\]

核心设计权衡在于范围的收窄：Tempo 通过将原语限定于 TIP-20 和 Tempo Transactions 来获得强有力的保证。Virtual addresses 不能推广至所有 EVM 代币合约，订阅也不是通用的协议调度器；它们是由账户授权、消费窗口和交易提交组合而成的计费模式。\[来源：[TIP-1022](https://docs.tempo.xyz/protocol/tips/tip-1022.md)、[Scheduled transactions guide](https://docs.tempo.xyz/guide/use-accounts/scheduled-transactions.md)、[Subscriptions blog](https://tempo.xyz/blog/subscriptions-on-tempo)\]

## EVM / Mantle 启示

* 通用 EVM 链无法将 Tempo 风格的 virtual addresses 实现为拦截任意 ERC-20 `transfer(to,amount)` 调用的应用合约，因为 TIP-1022 的工作原理是修改原生 TIP-20 预编译合约的接收方解析路径。Mantle 的等效实现需要协议/预编译支持、原生代币路径，或每个代币/协议的显式支持。\[来源：[TIP-1022](https://docs.tempo.xyz/protocol/tips/tip-1022.md)\]
* 钱包/paymaster 或智能账户层可以通过 session keys、授权额度、paymasters 或辅助合约来近似实现循环付款 UX，但 TIP-1011 的动机说明中指出，与原生调用范围相比，代理合约变通方案会增加 gas 开销和复杂度。Mantle 当前的实际能力未在此处重新验证，属于 \[需要核实\]。\[来源：[TIP-1011](https://docs.tempo.xyz/protocol/tips/tip-1011.md)、[AccountKeychain docs](https://docs.tempo.xyz/protocol/transactions/AccountKeychain.md)\]
* 对于 Mantle，架构拆分应评估三个层级：钱包层 UX（用于同意与撤销）、合约层计费（用于服务特定逻辑）、协议层强制执行（用于消费限额、调用范围和 virtual 存款路由）。这是从 Tempo 设计推断而来，并非已验证的 Mantle 路线图。\[来源：[TIP-1011](https://docs.tempo.xyz/protocol/tips/tip-1011.md)、[TIP-1022](https://docs.tempo.xyz/protocol/tips/tip-1022.md)\]
* 如果 Mantle 希望在无归集操作的情况下实现 CEX/互联网银行式存款归因，关键问题在于是否需要具备接收方解析能力的原生稳定币/代币标准，因为 Tempo 的成本优势依赖于预编译层的转发和不创建每存款账户状态。\[来源：[TIP-1022](https://docs.tempo.xyz/protocol/tips/tip-1022.md)\]
* 如果 Mantle 希望实现类似订阅的稳定币计费，关键问题在于与智能账户/session key 实现相比，协议强制执行的周期性消费限额是否值得承担共识/预编译层面的复杂度。Mantle 的需求和生态契合度属于 \[需要核实\]。\[来源：[TIP-1011](https://docs.tempo.xyz/protocol/tips/tip-1011.md)、[Subscriptions blog](https://tempo.xyz/blog/subscriptions-on-tempo)\]

## 待解问题 / 需要核实

| 声明 / 问题 | 状态 | 重要性 | 来源 |
| -- | -- | -- | -- |
| TIP-1011 和 TIP-1022 是否已于 2026 年 4 月 27 日在 Tempo 主网上线？ | \[需要核实\] | 企业博客称功能已在主网上线，而 [tips.sh](http://tips.sh) 将两者均列为 Testnet。 | [Enterprise payments blog](https://tempo.xyz/blog/new-features-for-enterprise-payments)、[tips.sh/1011](https://tips.sh/1011)、[tips.sh/1022](https://tips.sh/1022) |
| Tempo 是否有协议层调度器来存储和提交循环交易？ | \[需要核实\] | 详细的定时交易指南称存储/提交是用户的责任；现代交易文档使用了更宽泛的协议功能语言。 | [Scheduled transactions guide](https://docs.tempo.xyz/guide/use-accounts/scheduled-transactions.md)、[Modern transactions docs](https://docs.tempo.xyz/learn/tempo/modern-transactions.md) |
| 日历月份订阅窗口 | \[需要核实\] | 博客称目前仅支持固定周期，日历支持需等待未来升级。 | [Subscriptions blog](https://tempo.xyz/blog/subscriptions-on-tempo) |
| Mantle 钱包/paymaster/session key 对等能力 | \[需要核实\] | Mantle 侧的事实未在本 issue 中重新验证；在未经独立来源核实前，不得声称 Mantle 已有相关支持。 | 本 issue 中 Mantle 部分无适用来源 |
| 发送到 virtual addresses 的非 TIP-20 代币的操作支持 | 已验证为限制 | TIP-1022 指出非 TIP-20 转账不会被转发，且可能无法恢复。 | [TIP-1022](https://docs.tempo.xyz/protocol/tips/tip-1022.md) |

可信度评估：

| 主要声明 | 评级 | 依据 |
| -- | -- | -- |
| Virtual addresses 是 TIP-20 存款转发的协议层/TIP-1022 原语。 | 已验证 | 官方文档、TIP 规范、[tips.sh](http://tips.sh)、本地代码。 |
| Virtual addresses 通过直接记入主钱包消除了 TIP-20 归集交易。 | 已验证 | 官方文档、TIP 规范、博客、源码。 |
| Enhanced access keys 提供周期性限额、调用范围和接收方范围。 | 已验证 | TIP-1011、AccountKeychain 文档、本地源码。 |
| "订阅"是产品/应用模式，而非独立的协议原语。 | 推断但高置信度 | 官方来源将 access keys/周期性限额标识为原语；未发现独立的 `Subscription` 原语。 |
| TIP-1011/TIP-1022 的确切主网激活状态。 | 不确定 | 官方来源存在冲突。 |
| Mantle 实施可行性。 | 推断/不确定 | 仅基于 Tempo 架构；Mantle 侧验证待完成。 |

## WHI-315 / WHI-316 的输入

| 输入 | 对下游工作的重要性 | 来源 |
| -- | -- | -- |
| 对比 Tempo 的 virtual addresses 与 Mantle 当前的存款地址、CEX 入驻和钱包/账户抽象方案。 | 如果 Mantle 缺乏预编译层的存款路由，这是一个高价值的差异化对比点。 | [TIP-1022](https://docs.tempo.xyz/protocol/tips/tip-1022.md) |
| 将"订阅"拆分为原语和 UX：AccountKeychain、周期性消费限额、调用范围、到期时间、定时交易窗口、链下调度器/服务。 | 防止最终报告夸大"订阅"的协议原语地位。 | [TIP-1011](https://docs.tempo.xyz/protocol/tips/tip-1011.md)、[Scheduled transactions guide](https://docs.tempo.xyz/guide/use-accounts/scheduled-transactions.md) |
| 在对比矩阵中标注 TIP-1011 和 TIP-1022 的激活状态冲突。 | WHI-315 在协调员确认主网/测试网状态之前，不应对生产就绪性进行评级。 | [Enterprise payments blog](https://tempo.xyz/blog/new-features-for-enterprise-payments)、[tips.sh/1011](https://tips.sh/1011)、[tips.sh/1022](https://tips.sh/1022) |
| 在 WHI-316 叙述中，将 Tempo 的优势定位为协议嵌入的支付操作，而非通用 EVM 可编程性。 | 这能在不将每个产品博客模式都当作协议的前提下，准确呈现设计本质。 | [Virtual addresses docs](https://docs.tempo.xyz/protocol/tip20/virtual-addresses.md)、[Modern transactions docs](https://docs.tempo.xyz/learn/tempo/modern-transactions.md) |
| Mantle 侧的声明必须保持条件性，直到独立验证完成。 | 用户明确要求 Mantle 的事实需要重新验证。 | 本 issue 未进行 Mantle 来源验证。 |
