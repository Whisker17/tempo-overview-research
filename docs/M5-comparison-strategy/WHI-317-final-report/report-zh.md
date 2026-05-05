## 目录

 1. 执行摘要
 2. Tempo 架构概览
 3. 自 2026 年 1 月以来的变化
 4. Tempo vs Mantle 深度对比
 5. 四链背景分析
 6. 支付用例、生态系统与业务牵引力分析
 7. 面向 Mantle 的建议
 8. 开放问题 / 待验证事项
 9. 附录 A — 合并来源索引
10. 附录 B — TIP 目录摘要
11. 附录 C — 术语表
12. 附录 D — v1 到 v2 变更日志

## 来源基础与置信度标签

本报告综合了 Tempo Deep Dive 已完成的上游文档，从 WHI-300 到 WHI-320，其中 WHI-315 作为 Tempo-vs-Mantle 对比的主要输入，WHI-316 作为建议的主要输入，WHI-320 作为补充性的四链背景。报告不将 issue seed 值视为事实。Mantle 端的声明仅在追溯到 WHI-315、WHI-316、WHI-320 或其引用的 Mantle 来源时才予以使用；否则标记为 `[NEEDS VERIFICATION]`。

置信度标签继承自上游文档：`Verified / High` 表示声明在上游研究中有直接来源支持；`Moderate` 表示声明有支撑但仍存在版本漂移、实时状态或实现层面的不确定性；`[NEEDS VERIFICATION]` 表示在进行新一轮来源核查前，最终报告不应作为对外公开声明使用。

## 1\. 执行摘要

Tempo 是一条 EVM 兼容但在实质上专注于支付的链。其设计将稳定币支付关切移入协议层和一方应用层面：原生 Tempo Transaction 类型、稳定币手续费支付、TIP-20 稳定币语义、TIP-403 策略控制、Payment Lane blockspace、内置 Stablecoin DEX、Fee AMM 转换、Virtual Addresses、用于机器支付的 MPP，以及用于私有企业执行的 Zones。这对 Mantle 的意义在于，Tempo 展示了当支付 UX、发行方控制、对账和手续费可预测性成为一阶架构目标而非应用层便利时，一条链会呈现怎样的面貌。\[U302\] \[U303\] \[U304\] \[U305\] \[U306\] \[U308\] \[U309\] \[U310\] \[U318\]

Mantle 不应全盘复制 Tempo。Mantle 更适合被定位为一个通用型、与 Ethereum 对齐、以 MNT 为 gas 的 L2，具备 EVM 兼容性、现有 DeFi/流动性分发、桥接/token-list 基础设施、公共治理，以及 OP Stack / ZK-validity / Ethereum blob DA 的技术方向（该方向在最终公开措辞前仍需实时状态验证）。Mantle 的机遇是成为一个具备支付能力的 EVM L2，而非支付专用 L1 的克隆。\[U315\] \[U316\] \[U320\] \[M-ARCH\] \[M-TXLIFE\] \[M-DA\] \[M-ARSIA\]

### 决策者三大要点

1. Tempo 最强的差异化不仅在于速度，更在于支付原生语义。稳定币手续费、memo、策略钩子、赞助/批量/passkey 交易、Payment Lane blockspace、Virtual Addresses 和 MPP 共同降低了支付运营摩擦。\[U302\] \[U303\] \[U304\] \[U305\] \[U309\] \[U310\]
2. Mantle 近期的最佳路径是应用/账户/SDK/流动性层的适配：基于 paymaster 的 USDC/USDT 支付 UX、支付参考和存款归因标准，以及支付级稳定币注册/流动性计划。这些举措保留了 MNT gas 和 EVM 兼容性。\[U316\]
3. 风险较高的复制目标包括协议原生稳定币 gas、Tempo 式原生交易类型、内置 DEX、Payment Lanes 作为硬有效性规则，以及类 Zones 的私有执行。除非 Mantle 验证了需求和可行性，否则这些应作为 PoC/探索/后续轨道。\[U316\] \[U315\]

### 30 秒速览关键差异

| 维度 | Tempo | Mantle | 决策相关性 | 置信度 |
| -- | -- | -- | -- | -- |
| 链定位 | 支付专用 L1 / EVM 衍生链 | 通用型 Ethereum L2 / 流动性 Rollup | 选择性借鉴，不要克隆架构 | High \[U315\] |
| Gas / 手续费 | 通过 TIP-20 和 Fee AMM 实现的 USD 计价稳定币手续费 | MNT gas；Arsia 手续费模型/当前状态需实时核查 | 先用 paymaster，不要原生手续费重设计 | Moderate \[U304\] \[U316\] |
| 账户 UX | 原生 Tempo Tx，含赞助、批量处理、passkeys、access keys、有效期窗口 | 在已审阅文档中为第三方/应用层 AA | Base 式 AA/paymaster 路径最快 | High（Tempo）, Moderate（Mantle）\[U302\] \[U315\] |
| Token / 合规 | TIP-20 + TIP-403 稳定币/支付策略底层 | 标准 ERC-20/token-list/桥接模型；未验证原生策略注册表 | 可作为模板/注册表/策略合约适配 | Moderate \[U303\] \[U311\] |
| 支付运营 | Memos、Virtual Addresses、MPP、Payment Lanes、Stablecoin DEX | 通用 EVM 转账/DeFi；未验证原生等价物 | 构建元数据/索引器/paymaster/流动性堆栈 | High（Tempo）, Moderate（Mantle）\[U318\] \[U319\] |

## 2\. Tempo 架构概览

### 2.1 支付专用架构

Tempo 最好被理解为一条支付专用的 EVM 衍生链，而不是一条带有更便宜转账的标准 EVM 链。上游研究显示其修改覆盖了交易编码、手续费收取、token precompiles、合规策略钩子、orderbook 交易所、blockspace 计费、私有执行和支付 SDK。\[U302\] \[U303\] \[U304\] \[U305\] \[U306\] \[U307\] \[U308\] \[U314\]

```mermaid
flowchart TB
    Users[钱包、商户、代理] --> Tx[Tempo Transaction 0x76]
    Tx --> AA[原生 AA：passkeys、keychain、批量处理、赞助]
    Tx --> Fees[手续费 Token 选择：TIP-20 稳定币]
    Fees --> FeeAMM[Fee AMM / FeeManager]
    Tx --> Token[TIP-20 precompile]
    Token --> Policy[TIP-403 策略]
    Token --> Memo[Memos / 奖励 / 手续费资格]
    Tx --> Blockspace[Simplex BFT + Payment Lane 计费]
    Token --> DEX[内置 Stablecoin DEX]
    Users --> MPP[Machine Payments Protocol]
    Enterprise[企业应用] --> Zones[Tempo Zones]
    Zones --> Mainnet[Tempo Mainnet 结算 / 桥接]
```

其战略模式是围绕支付工作流的垂直整合。付款方可以通过应用友好的账户控制授权稳定币支付；发行方可以附加转账策略；商户可以通过 memo 或 Virtual Address 归因进行对账；验证者可以通过稳定币手续费偏好和转换路径获得报酬；支付应用获得了完善的开发者栈。\[U302\] \[U303\] \[U304\] \[U310\] \[U314\]

### 2.2 交易模型与原生 Account Abstraction

Tempo Transaction 类型 `0x76` 是上游来源审查中已验证的当前交易类型。本报告保留了上游冲突：部分文档/RPC 引用提及 `0x54`；WHI-302/WHI-315 使用 `0x76` 作为实现/规范支持的值，并标记该冲突待验证。\[U302\] \[U315\]

交易模型包含原生的支付导向 Account Abstraction 功能：手续费 token 选择、批量调用、`fee_payer_signature` 赞助语义、密钥授权、有效期窗口、P256/WebAuthn/passkey 支持，以及并行/过期 nonce 模式。报告避免声称存在显式的 `fee_payer` 字段，除非经过验证；上游研究明确指出更安全的措辞是通过 `fee_payer_signature` 实现赞助。\[U302\] \[U310\]

```mermaid
sequenceDiagram
    participant User
    participant Wallet
    participant Sponsor as 手续费支付方 / 赞助者
    participant Tempo as Tempo RPC / 执行层
    participant Token as TIP-20 token
    User->>Wallet: 批准支付意图
    Wallet->>Wallet: 构建 Tempo Tx 0x76，含调用列表、fee_token、有效期窗口
    Sponsor->>Wallet: 在赞助场景中添加 fee_payer_signature
    Wallet->>Tempo: 提交已签名的 Tempo Tx
    Tempo->>Token: 检查余额、策略、memo、手续费资格
    Tempo->>Tempo: 执行批量调用和 nonce 规则
    Tempo-->>User: 返回包含支付和手续费 token 结果的回执
```

对 Mantle 而言，对比要点在于已审阅的官方文档将 Account Abstraction 开发者指向第三方/供应商层（如 Etherspot 和 Particle）；未验证存在 Tempo 等价的原生交易类型。Mantle 仍然可以通过 ERC-4337/EIP-7702 式智能账户和 paymaster 支持强大的支付 UX，但这属于中间件/产品架构，而非协议原生交易模型。\[U315\] \[U316\]

### 2.3 TIP-20、TIP-403、合规与手续费模型

TIP-20 是 Tempo 面向稳定币的 token 标准，在 precompile/协议级别实现。上游研究将 memo、奖励、策略钩子、手续费资格、Virtual Address 兼容性和稳定币支付语义归因于 TIP-20，而非任意 ERC-20 转账。\[U303\] \[U310\]

TIP-403 提供了一种共享策略注册模式，用于白名单/黑名单和复合转账策略。其相关性在于支付和发行方工作流需要的不仅仅是可转账余额：发行方可能需要基于角色的控制、暂停、铸造/销毁、合规策略和稳定币生命周期工具。生产环境的发行方采用和确切的实时策略使用情况仍需验证。\[U303\] \[U311\]

```mermaid
flowchart LR
    Sender --> Transfer[TIP-20 转账，含可选 memo]
    Transfer --> PolicyCheck{TIP-403 / token 策略检查}
    PolicyCheck -- 通过 --> Ledger[Token 余额更新]
    PolicyCheck -- 失败 --> Reject[拒绝 / 回滚]
    Ledger --> MemoLog[Memo / 参考信息被索引]
    Issuer[发行方 / 合规管理员] --> Registry[策略注册表]
    Registry --> PolicyCheck
    Wallet[钱包 / 商户 SDK] --> MemoLog
```

Tempo 的手续费系统是稳定币原生的。手续费以 USD 计价，以符合条件的 TIP-20 稳定币支付；FeeManager/Fee AMM 可将付款方的手续费 token 转换为验证者偏好的稳定币。Stablecoin DEX 和 Fee AMM 是独立系统：DEX 是内置的稳定币交易/路由 orderbook，而 Fee AMM 用于交易手续费转换。\[U304\] \[U306\] \[U315\]

```mermaid
flowchart TB
    Payer[付款方选择符合条件的 TIP-20 手续费 token] --> Quote[USD 计价手续费报价]
    Quote --> MaxFee[收取最大手续费]
    MaxFee --> Execution[交易执行]
    Execution --> Refund[退还未使用金额]
    Execution --> FeeManager[FeeManager]
    FeeManager --> FeeAMM[Fee AMM 转换]
    FeeAMM --> Validator[验证者偏好的稳定币]
    DEX[Stablecoin DEX orderbook] -. 独立的用户流动性路径 .-> UserSwap[用户稳定币兑换]
```

### 2.4 共识、Payment Lanes 与 Stablecoin DEX

WHI-305 描述了 Tempo 通过 Commonware 使用 Simplex BFT 以及确定性亚秒级最终性的声明，Payment Lane blockspace 旨在通过约束非支付 gas 来保障支付吞吐量。活跃验证者集合、验证者经济模型和生产环境最终性分布仍为 `[NEEDS VERIFICATION]`。\[U305\] \[U312\]

```mermaid
flowchart LR
    Block[候选区块] --> LaneCheck{Payment Lane 计费}
    LaneCheck --> PaymentGas[支付类 gas]
    LaneCheck --> NonPaymentGas[非支付 gas 受限]
    PaymentGas --> BFT[Simplex BFT 共识]
    NonPaymentGas --> BFT
    BFT --> Final[确定性最终化区块]
```

WHI-306 描述了一个内置 Stablecoin DEX：一个 orderbook 式的稳定币交易所，带有 quote-token 路由和 Flip Orders。DEX 应被定义为稳定币流动性原语，而非与手续费转换相同的组件。本报告不以 DEX 的存在作为生产流动性深度的证明；流动性、交易量、做市商参与度和路由质量仍为待验证项。\[U306\] \[U319\]

```mermaid
flowchart LR
    Trader[用户 / 应用兑换] --> CLOB[Stablecoin DEX CLOB]
    CLOB --> Orderbook[价格-时间优先的 orderbooks]
    CLOB --> Routing[Quote-token / 多跳路由]
    CLOB --> Fill[稳定币兑换成交]
    TxFee[交易手续费支付] --> FeeAMM[独立的 Fee AMM]
    FeeAMM --> ValidatorToken[验证者手续费 token 偏好]
```

### 2.5 Zones、MPP、Virtual Addresses 与循环支付

Tempo Zones 是附加到 Tempo Mainnet 的私有 validium 式执行环境。它们对企业隐私和私有工作流设计很重要，但上游研究标记了就绪性/信任限制：zone 运营者/排序器假设、证明器就绪性、活跃性和生产成熟度不应被过度宣传。\[U308\]

MPP 将 HTTP 402 式支付协商转化为机器/API 支付的开发者界面，包括一次性收费、会话、流式支付、voucher 和 CLI/代理流程。上游研究将 MPP TIP-1034/precompile 标签标记为未验证，因此本报告将 MPP 视为已记录的支付产品/协议栈，而非断言特定的 precompile 标签。\[U309\] \[U314\]

```mermaid
sequenceDiagram
    participant Agent
    participant API
    participant Wallet
    participant Tempo
    Agent->>API: 请求受保护资源
    API-->>Agent: HTTP 402 + 收费条款
    Agent->>Wallet: 批准 Charge / Session / Stream
    Wallet->>Tempo: 提交稳定币支付或 voucher 结算
    Tempo-->>API: 可验证的支付回执
    API-->>Agent: 资源 / 持续会话访问
```

Virtual Addresses 提供仅限 TIP-20 的存款转发/归因。它们对交易所、入金通道和支付平台很有价值，因为许多面向客户的存款别名可以在保留归因的同时记入主账户。该功能不应被泛化到任意 token：非 TIP-20 转账可能导致资金滞留。\[U310\] \[U319\]

订阅和循环支付最好被描述为使用增强 access keys、支出限额、有效期窗口和委托授权的钱包/应用/产品模式。上游研究未验证存在独立的订阅原语，不应将其描述为与 access-key/账户模型分离的功能。\[U310\]

```mermaid
flowchart TB
    Customer[客户 Virtual Address] --> TIP20[TIP-20 转账路径]
    TIP20 --> Precompile[Virtual Address / 归因逻辑]
    Precompile --> Master[商户主账户]
    Precompile --> Event[客户 / 发票的归因事件]
    Other[发送到别名的非 TIP-20 资产] --> Risk[资金滞留风险]
```

## 3\. 自 2026 年 1 月以来的变化

旧版 1 月报告作为叙述背景仍有用处，但不应作为技术事实来源。WHI-300 和 WHI-301 识别了必须删除、加注警示或更新的旧声明。最终 v2 报告应以当前上游研究和来源索引条目为权威来源。\[U300\] \[U301\]

### 3.1 旧报告勘误

| 旧版/存疑声明 | v2 处理方式 | 证据 |
| -- | -- | -- |
| Default Delegation / `DEFAULT_7702_IMPL` 被视为已确定的当前架构 | 除非重新进行来源验证，否则删除或加注警示 | \[U300\] \[U301\] |
| `systemTransferFrom` 作为面向用户的授权绕过或 Payment Lane 机制 | 未经来源验证前不应呈现为面向用户的绕过或通道机制 | \[U301\] \[U307\] |
| 双内存池如 `aa_2d_pool` / `protocol_pool` | 除非与当前文档/源码验证一致，否则不予沿用 | \[U301\] |
| 旧版 sub-block/proposer 返利细节 | 除非当前来源明确验证，否则删除 | \[U301\] \[U305\] |
| Tempo Transaction 类型歧义（`0x54` vs `0x76`） | 使用 `0x76` 作为实现/规范支持值；保留冲突记录 | \[U302\] \[U315\] |
| 订阅作为独立协议原语 | 重新定义为基于 access keys / 有效期窗口 / 钱包产品流构建的模式 | \[U310\] |
| Stablecoin DEX 和 Fee AMM 作为同一系统 | 将 DEX 用户流动性与 Fee AMM 手续费转换分开 | \[U304\] \[U306\] |

### 3.2 1 月以来新增或更新的内容

v2 报告新增或更新了以下领域：通过 Commonware 的 Simplex BFT；当前区块/区块头字段和 `shared_gas_limit`；TIP-20 permit、Virtual Addresses 和复合策略；增强 access keys 和过期 nonces；Stablecoin DEX；Zones；MPP；企业功能；桥接/入金通道/token 注册表；以及 Mantle 对比/建议栈。\[U302\] \[U303\] \[U304\] \[U305\] \[U306\] \[U308\] \[U309\] \[U310\] \[U311\] \[U319\]

Tempo Zones 改变了隐私叙事。v2 不仅将 Tempo 视为公共支付链，还必须将私有企业执行描述为具有明确信任/就绪性警示的战略方向。\[U308\]

MPP 和 AI 代理支付改变了面向开发者的叙事。Tempo 不仅在优化人工结账和商户结算；它还在为 API、代理、会话和流式支付流构建可编程的支付握手协议。\[U309\]

Virtual Addresses 改变了对账/存款叙事。v2 应将 TIP-20 原生归因与通用 ERC-20 存款地址模式区分开来，并为非 TIP-20 转账保留资金滞留警示。\[U310\]

企业和合规功能改变了发行方叙事。v2 应将发行方角色、策略钩子、TIP-403、稳定币发行工作流和咨询服务描述为稳定币平台表面的一部分，同时避免未经验证的生产采用声明。\[U303\] \[U311\] \[U312\]

## 4\. Tempo vs Mantle 深度对比

WHI-315 是本节的主要来源。核心结论是 Tempo 和 Mantle 优化的目标不同：Tempo 优化稳定币支付语义；Mantle 优化 EVM/L2 兼容性、Ethereum 对齐的结算、MNT 经济模型、治理和现有流动性分发。\[U315\]

### 4.1 并排矩阵

| 维度 | Tempo | Mantle | 战略解读 | 置信度 |
| -- | -- | -- | -- | -- |
| 定位 | 支付专用的 EVM 衍生 L1 | 通用型 Ethereum L2 / 流动性 Rollup | Mantle 应添加支付能力而不放弃身份 | High \[U315\] |
| 交易模型 | 原生 Tempo Tx `0x76`，赞助、批量处理、passkeys、有效期窗口 | 标准 EVM tx 模型；在已审阅文档中通过供应商/应用层实现 AA | 先使用智能账户/paymasters | High（Tempo）；Moderate（Mantle）\[U302\] \[U315\] |
| Gas / 手续费 | 稳定币原生 USD 手续费，FeeManager/Fee AMM | MNT gas；Arsia 手续费模型文档；实时状态 \[NEEDS VERIFICATION\] | 通过 paymaster 实现稳定币 UX，而非先进行协议 gas 重设计 | Moderate \[U304\] \[U316\] |
| Token 标准 | TIP-20 稳定币 precompile，含 memos、奖励、策略、手续费资格 | ERC-20 式 token、桥接/token list；未验证 TIP-20 等价物 | 支付元数据标准和发行方模板是可行的 | Moderate \[U303\] \[U316\] |
| 合规 | TIP-403 共享策略注册表和发行方控制 | 未验证原生等价物；应用/token 级控制可能存在 | 先用合约/工具注册表；合规合作伙伴 \[NEEDS VERIFICATION\] | Moderate \[U303\] \[U311\] |
| Blockspace/最终性 | Simplex BFT + Payment Lane gas 计费 | L2 排序器，Ethereum blobs/proofs/最终性阶段 | 将用户包含与证明/桥接最终性分开 | Moderate \[U305\] \[U315\] |
| 隐私 | Zones 私有 validium 式环境，早期/信任警示 | 未验证原生隐私原语 | 对 Mantle 仅作探索 | Moderate / \[NEEDS VERIFICATION\] \[U308\] |
| DEX/流动性 | 内置 Stablecoin DEX + 独立 Fee AMM | 应用层 DeFi/DEX 流动性；深度 \[NEEDS VERIFICATION\] | 在内置 DEX 之前先做策展型稳定币路由/注册表 | Moderate \[U306\] \[U319\] |
| 资产上链 | 稳定币导向的桥接、token 注册表、流动性、手续费就绪 | 官方桥接/token list/SDK；标准资产移动 | Mantle 有良好基础但需要支付级注册表 | High \[U319\] \[U315\] |
| 治理 | 更快的、内部/安全门控的 TIP 流程；部分 TIP 激活冲突 | 公共 MNT 治理/MIP/Snapshot 模型 | 增加技术 RFC 层，而非仅限内部流程 | Moderate \[U313\] \[U316\] |
| 开发者体验 | 支付感知的 SDK/CLI/文档，`tempo request`，机器可读文档 | 熟悉的 EVM 文档、Mantle APIs/SDK/Viem/Foundry 路径 | 构建 Mantle 支付 SDK/指南 | High \[U314\] \[U316\] |

### 4.2 已验证事实 vs 假设

Tempo 的已验证/高置信度事实包括原生 Tempo Transaction 类型 `0x76`、TIP-20/TIP-403 文档、稳定币手续费模型和 Fee AMM、Stablecoin DEX 设计、MPP 文档，以及带有明确信任/就绪性警示的 Zones 文档。\[U302\] \[U303\] \[U304\] \[U306\] \[U308\] \[U309\]

来自上游对比的 Mantle 已验证/高置信度事实包括 MNT gas、EVM/OP Stack 衍生工具、官方桥接/token-list 界面、Mantle 治理参数，以及描述 Ethereum blob DA 和 ZK-validity 架构的文档。Arsia / OP Succinct 之后的实时部署状态以及精确的提款/证明行为必须保持 `[NEEDS VERIFICATION]`，除非经过新一轮确认。\[U315\] \[M-ARCH\] \[M-TXLIFE\] \[M-DA\] \[M-ARSIA\]

Mantle 的原生等价物未经验证的领域包括稳定币原生 gas、Payment Lanes、TIP-20 式 token 语义、TIP-403 式共享合规注册表、MPP、Virtual Addresses 或类 Zones 的私有执行。这是文档/来源层面的发现，不构成不存在任何生态系统供应商的证明；生态系统等价物仍为 `[NEEDS VERIFICATION]`。\[U315\] \[U316\]

### 4.3 Tempo 的优势所在

Tempo 在支付运营受益于协议原生行为的领域表现优异：付款方无需获取波动性 gas 的 UX、手续费赞助、稳定币记账、memos、Virtual Address 存款归因、发行方策略、支付专用 blockspace、API/代理支付流，以及企业隐私方向。\[U302\] \[U303\] \[U304\] \[U305\] \[U308\] \[U309\] \[U310\] \[U318\]

### 4.4 Mantle 的优势所在

Mantle 在标准 EVM 兼容性、现有 DeFi 流动性、公共 MNT 治理、桥接/token-list 成熟度、Ethereum 对齐的 Rollup 结算，以及更广泛的链上金融分发比原生支付语义更为重要的领域表现优异。部分架构声明仍需实时状态验证，因为上游发现了围绕 DA/证明过渡的文档版本漂移。\[U315\] \[U319\] \[M-GOV-PARAMS\] \[M-LIQUIDITY\]

### 4.5 需要保留的冲突与版本漂移

| 冲突 / 漂移 | 最终报告中的处理方式 | 来源 |
| -- | -- | -- |
| Tempo Tx 类型 `0x54` vs `0x76` | 使用 `0x76`；标记冲突 | \[U302\] \[U315\] |
| Mantle EigenDA 引用 vs Ethereum blob DA / ZK-validity 文档 | 陈述官方当前方向；标记实时状态 `[NEEDS VERIFICATION]` | \[U315\] \[M-DA\] \[M-ARCH\] |
| Mantle Arsia / OP Succinct 激活和提款时间 | 未经激活后/链上验证前不断言主网实时状态 | \[U315\] \[U316\] \[U320\] |
| Tempo T3/TIP 激活冲突（TIP-1011/TIP-1022/TIP-1038） | 保留激活冲突，在生产声明前验证 | \[U313\] \[U315\] |
| Zones 就绪性和证明 | 视为战略/私有执行方向，而非成熟的生产原语 | \[U308\] |
| 链上外汇/非 USD 手续费支持 | 除非来源验证实时状态，否则视为未来/开发中 | \[U311\] \[U318\] |

## 5\. 四链背景分析

WHI-320 对定位有参考价值，但不应主导 Tempo 报告。其关键贡献在于表明 Mantle 最接近的近期借鉴路径更接近 Base 式的账户/paymaster UX，而非 Tempo 更深层的协议原生支付 L1 模型或 Solana 的自定义执行架构。\[U320\]

| 链 | 对 Mantle 的最佳启示 | 边界 |
| -- | -- | -- |
| Tempo | 支付原生语义：稳定币手续费、memos、策略钩子、Virtual Addresses、MPP、Payment Lanes | 不改变 Mantle 身份的情况下难以借鉴协议原生 gas/最终性 \[U320\] |
| Base | 账户/paymaster UX、USDC 结账、支出权限/订阅、Flashblocks 预确认 | Flashblocks 不等于 Tempo 的确定性最终性 \[U320\] |
| Mantle | EVM 兼容性、MNT gas、桥接/token list、Ethereum blob DA / ZK-validity 方向 | DA/证明/提款实时状态 \[NEEDS VERIFICATION\] \[U315\] \[U320\] |
| Solana | 显式账户访问、token-program extensions、memo 惯例、高性能设计 | 直接借鉴 SVM 会损害 EVM 兼容性 \[U320\] |

```mermaid
quadrantChart
    title 战略定位
    x-axis 支付专用 --> 通用型
    y-axis EVM 兼容 / EVM 衍生 --> 自定义 VM / 非 EVM
    quadrant-1 通用型自定义 VM
    quadrant-2 支付专用自定义 VM
    quadrant-3 支付专用 EVM 衍生
    quadrant-4 通用型 EVM 兼容
    Tempo: [0.18, 0.25]
    Base: [0.78, 0.18]
    Mantle: [0.72, 0.20]
    Solana: [0.76, 0.86]
```

四链对比强化了一项建议：Mantle 应作为具备支付能力的 EVM L2 参与竞争。它可以快速借鉴 Base 的 UX 层，有选择地借鉴 Tempo 的支付元数据和发行方控制经验，并将 Solana 主要作为 token/账户/资源设计的概念参考。\[U316\] \[U320\]

## 6\. 支付用例、生态系统与业务牵引力分析

### 6.1 支付工作负载分类

WHI-318 将 Tempo 功能映射到支付工作负载。最强契合的领域包括全球付款、商户结账、嵌入式金融、资金库/代币化存款、汇款、稳定币发行、循环计费、微交易和代理/API 支付。薪资发放和注重隐私的企业工作流在战略上很有趣，但更依赖 Zones 成熟度和客户需求验证。\[U318\] \[U308\]

| 工作负载 | Tempo 契合度 | Mantle 适配路径 | 警示 |
| -- | -- | -- | -- |
| 商户结账 | 稳定币手续费、赞助、快速结算、memos | 基于 paymaster 的稳定币结账 + 支付参考 | Mantle AA/paymaster 生产界面 \[NEEDS VERIFICATION\] |
| 市场付款 | 稳定币手续费、Virtual Addresses、memos、策略控制 | 支付 SDK + memo/参考标准 + 注册表 | 流动性和合作伙伴需求 \[NEEDS VERIFICATION\] |
| 嵌入式金融 | 发行方控制、TIP-403、稳定币发行工具 | 发行方模板 + 策略合约 + 合规合作伙伴 | Mantle 合规生态系统 \[NEEDS VERIFICATION\] |
| 资金库 / 代币化存款 | Stablecoin DEX、Fee AMM、发行方控制 | 支付级 token 注册表 + 路由仪表板 | 稳定币深度/路由 \[NEEDS VERIFICATION\] |
| 代理/API 支付 | MPP、HTTP 402、会话、流式支付 | MPP/x402 应用层 PoC 配合 ERC-20 托管 | 需求和 UX \[NEEDS VERIFICATION\] |
| 薪资 / 私有工作流 | Zones + 策略 + 稳定币 | 仅作探索 | Zones 和 Mantle 隐私需求 \[NEEDS VERIFICATION\] |

### 6.2 生态系统、验证者与企业 GTM

Tempo 的生态系统研究将企业支付、验证者、交易所/桥接、钱包/托管/合规基础设施以及设计合作伙伴/咨询工作联系到稳定币支付 GTM。已公布的验证者/合作伙伴示例不应在未经验证的情况下转化为生产量声明。\[U312\] \[U318\] \[U319\]

Mantle 的生态系统优势不同：现有 EVM/DeFi 流动性、MNT 原生经济模型、桥接/token-list 资产、公共治理和更广泛的链上金融定位。在支付方面，Mantle 需要更窄的 GTM 切入点：选择设计合作伙伴和具体工作流，而不是将通用的"支付"一词作为路线图。\[U316\]

### 6.3 桥接、入金通道、Token 注册表与流动性引导

WHI-319 的核心启示是支付就绪是一个运营栈，而非 token-list 勾选框。稳定币支付采用需要资产入口/出口、token 来源、已验证的合约元数据、路由深度、paymaster 储备、DEX/路由器监控，以及发行方/支持流程。\[U319\]

对 Mantle 而言，当务之急不仅仅是 USDC/USDT 能否存在于链上。而是付款方、商户、paymaster、钱包、交易所和记账系统能否依赖规范资产、可预测的手续费、稳定的路由和机器可读的元数据。\[U316\] \[U319\]

## 7\. 面向 Mantle 的建议

WHI-316 是建议的主要输入。战略框架是：在考虑协议原生变更之前，通过应用/账户/SDK/索引器/流动性层使 Mantle 成为具备支付能力的 EVM L2。\[U316\]

### 7.1 分层路线图

```mermaid
flowchart LR
    T0[0-90 天：支付 UX 试点] --> T1[3-6 个月：元数据 + 注册表]
    T1 --> T2[6-12 个月：MPP 和发行方工具 PoCs]
    T2 --> T3[12 个月以上：协议探索]
    T0 --> Paymaster[USDC/USDT paymaster + 稳定手续费报价]
    T1 --> Metadata[支付参考事件 + 索引器]
    T1 --> Registry[支付级稳定币注册表]
    T2 --> MPPPoC[HTTP 402 / 会话托管 PoC]
    T2 --> Issuer[发行方模板 + 策略注册合约]
    T3 --> Lanes[Payment Lane 度量 / 排序器策略]
    T3 --> Native[原生 tx / 原生稳定币 gas 仅在证据支持时]
```

### 7.2 优先级建议

| 优先级 | 建议 | 可行性 / 工作量 / 风险 | 原因 |
| -- | -- | -- | -- |
| R1 | 通过 paymaster 实现稳定币支付 UX：用户支付 USDC/USDT；paymaster 支付 MNT；SDK 提供稳定手续费报价 | 可行，中等工作量，中等风险 | 在保留 MNT gas 的同时实现最大 UX 杠杆 \[U316\] |
| R2 | 支付元数据和存款归因：标准参考事件、SDK/索引器支持、带有明确 ERC-20 限制的类 Virtual Address PoCs | 可行，低-中等工作量，低-中等风险 | 无需协议重设计即可解决对账问题 \[U316\] |
| R3 | 支付级稳定币上链/流动性：注册表、桥接来源映射、路由监控、paymaster 储备 | 可行，低-中等工作量，低-中等风险 | 使支付在运营上可靠 \[U316\] \[U319\] |
| R4 | MPP/x402 应用层 PoC | 中等可行性，中等工作量，中等风险 | 在无协议承诺的情况下测试代理支付 \[U309\] \[U316\] |
| R5 | 合约/工具层的发行方/合规工具包 | 中等可行性，中等工作量，较高合规风险 | 借鉴 TIP-403 经验而无需原生标准 \[U303\] \[U311\] \[U316\] |
| R6 | Payment Lanes 先作为度量/软排序器策略 | 中等可行性，如硬化则高协议风险 | 避免过早的有效性规则变更 \[U305\] \[U316\] |
| R7 | 内置 DEX / 类 Zones 隐私 / 原生交易类型 | 探索或后续 | 在无需求证据的情况下影响面过大 \[U316\] |

### 7.3 Mantle 应复制、适配、避免或 PoC 的内容

| Tempo 功能 | Mantle 行动 | 原因 |
| -- | -- | -- |
| 稳定币手续费 UX | 先通过 paymaster 适配 | 在无需 MNT gas 重设计的情况下获取用户价值 \[U316\] |
| TIP-20 memos | 在应用/索引器层复制为支付参考标准 | 高价值对账，低协议风险 \[U303\] \[U316\] |
| Virtual Addresses | 谨慎 PoC | 通用 ERC-20 无清扫转发不等价 \[U310\] \[U316\] |
| TIP-403 策略 | 适配为发行方模板/共享策略合约 | 避免声称原生对等 \[U303\] \[U311\] \[U316\] |
| MPP | 在应用层 PoC | HTTP 402/会话托管可运行在 Mantle 之上 \[U309\] \[U316\] |
| Payment Lanes | 先度量；可能作为软策略 | 硬有效性规则风险高 \[U305\] \[U316\] |
| Stablecoin DEX | 避免先内置；协调路由器/流动性 | 现有 DeFi 场所可能已足够 \[U306\] \[U319\] \[U316\] |
| Zones | 仅作探索 | 需求和隐私栈成熟度未验证 \[U308\] \[U316\] |
| 原生 Tempo Tx | 近期避免 | 钱包/客户端/证明器/治理影响面大 \[U302\] \[U316\] |

## 8\. 开放问题 / 待验证事项

 1. `[NEEDS VERIFICATION]` Mantle 当前 AA/paymaster 供应商、EntryPoint/EIP-7702 支持、钱包支持、bundler 可靠性和生产赞助 UX。\[U316\]
 2. `[NEEDS VERIFICATION]` Mantle 稳定币流动性深度、规范/桥接资产策略、桥接/入金支持、DEX/路由器路由和 paymaster 再平衡场所。\[U316\] \[U319\]
 3. `[NEEDS VERIFICATION]` Arsia / OP Succinct 之后 Mantle 的实时 DA/证明/提款状态，包括 Ethereum blob DA、ZK 证明流和 12 小时提款表述是否为安全的当前状态声明。\[U315\] \[U320\]
 4. `[NEEDS VERIFICATION]` Mantle 企业支付合作伙伴需求、目标行业垂直领域、发行方/合规工具和现有生态系统供应商。\[U316\]
 5. `[NEEDS VERIFICATION]` Tempo T3/TIP 激活冲突（TIP-1011/TIP-1022/TIP-1038）及相关主网/测试网差异。\[U313\] \[U315\]
 6. `[NEEDS VERIFICATION]` Tempo Zones 就绪性：运营者/排序器信任模型、证明器状态、活跃性、生产部署和企业采用。\[U308\]
 7. `[NEEDS VERIFICATION]` Tempo 活跃验证者集合、验证者经济模型、生产最终性分布，以及支付/非支付拥堵期间的真实行为。\[U305\] \[U312\] \[U320\]
 8. `[NEEDS VERIFICATION]` Tempo Stablecoin DEX 和 Fee AMM 流动性深度、路由质量、做市商参与度和生产交易量。\[U306\] \[U319\]
 9. `[NEEDS VERIFICATION]` MPP TIP-1034/precompile 标签；在验证前将 MPP 流视为已记录的支付产品/协议流。\[U309\]
10. `[NEEDS VERIFICATION]` 链上外汇/非 USD 手续费支付为未来/开发中，除非当前来源验证已上线运行。\[U311\] \[U318\]
11. `[NEEDS VERIFICATION]` Base Flashblocks 路线图及任何更强的未来预确认/最终性保证；当前报告将 Flashblocks 视为预确认，而非确定性最终性。\[U320\]
12. `[NEEDS VERIFICATION]` 如超出概念对比使用，Solana 精确的实际时钟最终性和当前局部化手续费市场机制。\[U320\]
13. `[NEEDS VERIFICATION]` Tempo 和 Mantle 的生产合作伙伴/客户量；公告和生态系统列表不构成吞吐量或采用的证明。\[U312\] \[U320\]

## 9\. 附录 A — 合并来源索引

### 上游 Linear 文档

| 标签 | 文档 | 主要用途 |
| -- | -- | -- |
| \[U300\] | [WHI-300 — 逐章准确性验证](<https://linear.app/whisker-personal/document/review-chapter-by-chapter-accuracy-verification-cbae8f0f55f1>) | 旧报告准确性基线 |
| \[U301\] | [WHI-301 — 勘误列表与知识缺口分析](<https://linear.app/whisker-personal/document/review-errata-list-and-knowledge-gap-analysis-f5f1b57752d4>) | 勘误和知识缺口 |
| \[U302\] | [WHI-302 — Tempo Transaction 类型与原生 Account Abstraction](<https://linear.app/whisker-personal/document/section-tempo-transaction-type-and-native-account-abstraction-cca2939673ee>) | Tempo Tx、AA、赞助、nonces |
| \[U303\] | [WHI-303 — TIP-20 Token 标准与 TIP-403 Compliance Policy](<https://linear.app/whisker-personal/document/section-tip-20-token-standard-and-tip-403-compliance-policy-2027d91aa9ea>) | TIP-20、memos、策略注册表 |
| \[U304\] | [WHI-304 — Tempo Fee 系统：多 Token 手续费与 Fee AMM](<https://linear.app/whisker-personal/document/section-tempo-fee-system-multi-token-fees-and-fee-amm-ac8f348e8487>) | 稳定币手续费和 Fee AMM |
| \[U305\] | [WHI-305 — Simplex BFT 共识与 Payment Lane Blockspace](<https://linear.app/whisker-personal/document/section-simplex-bft-consensus-and-payment-lane-blockspace-d10286ac90f2>) | 共识、最终性、Payment Lanes |
| \[U306\] | [WHI-306 — 内置 Stablecoin DEX](<https://linear.app/whisker-personal/document/section-enshrined-stablecoin-dex-orderbook-flip-orders-and-routing-4cea2f0103b9>) | Stablecoin DEX、orderbook、路由 |
| \[U307\] | [WHI-307 — Tempo vs 标准 EVM 差异清单](<https://linear.app/whisker-personal/document/protocol-tempo-vs-standard-evm-complete-differences-inventory-05bcc0fb6863>) | EVM 差异和兼容性 |
| \[U308\] | [WHI-308 — Tempo Zones](<https://linear.app/whisker-personal/document/section-tempo-zones-private-execution-environment-f022f683e9ed>) | 私有执行和信任警示 |
| \[U309\] | [WHI-309 — MPP 与 AI Agent 支付](<https://linear.app/whisker-personal/document/section-machine-payments-protocol-mpp-and-ai-agent-payments-05e76ebe4e25>) | HTTP 402、会话、流式、代理支付 |
| \[U310\] | [WHI-310 — Virtual Addresses、订阅模式与增强 Access Keys](<https://linear.app/whisker-personal/document/section-virtual-addresses-subscription-pattern-and-enhanced-access-b4aba7d31e2c>) | Virtual Addresses、access keys、循环模式 |
| \[U311\] | [WHI-311 — 企业功能、合规控制与稳定币发行](<https://linear.app/whisker-personal/document/section-enterprise-features-compliance-controls-and-stablecoin-4ea4e3a173c2>) | 企业功能和发行方工具 |
| \[U312\] | [WHI-312 — 企业合作伙伴与 Validator 网络](<https://linear.app/whisker-personal/document/section-enterprise-partnerships-and-validator-network-996b233bdece>) | 合作伙伴、验证者、GTM 警示 |
| \[U313\] | [WHI-313 — TIP 治理、网络升级与工程迭代速度](<https://linear.app/whisker-personal/document/section-tip-governance-network-upgrades-and-engineering-velocity-630a8924ebf9>) | TIP 流程和激活冲突 |
| \[U314\] | [WHI-314 — SDK 生态、CLI 工具与文档质量](<https://linear.app/whisker-personal/document/devex-sdk-ecosystem-cli-tools-and-documentation-quality-ed5cd8495922>) | SDK、CLI、文档、代理 DX |
| \[U315\] | [WHI-315 — Tempo vs Mantle 架构对比矩阵](<https://linear.app/whisker-personal/document/analysis-tempo-vs-mantle-architecture-comparison-matrix-a4a82d121206>) | 主要对比矩阵 |
| \[U316\] | [WHI-316 — 面向 Mantle 的可行设计建议](<https://linear.app/whisker-personal/document/strategy-actionable-design-recommendations-for-mantle-c01cf0c5a7c7>) | 主要建议 |
| \[U318\] | [WHI-318 — 支付用例、负载需求与 Tempo 功能适配](<https://linear.app/whisker-personal/document/section-payment-use-cases-workload-requirements-and-tempo-feature-fit-ab0b4f9c3a96>) | 工作负载分类和功能适配 |
| \[U319\] | [WHI-319 — 桥接、入金通道、Token 注册表与流动性引导](<https://linear.app/whisker-personal/document/section-bridges-ramps-token-registry-and-liquidity-bootstrapping-600f0448f4a0>) | 资产上链和流动性 |
| \[U320\] | [WHI-320 — 四链横向对比](<https://linear.app/whisker-personal/document/analysis-four-chain-horizontal-comparison-tempo-vs-base-vs-mantle-vs-45fe29215e86>) | 补充性四链背景 |

### 沿用的外部和实现来源

| 标签 | 来源 | 用途 |
| -- | -- | -- |
| \[T-LLMS\] | [https://docs.tempo.xyz/llms.txt](<https://docs.tempo.xyz/llms.txt>) | Tempo 文档地图 |
| \[T-TX\] | [https://docs.tempo.xyz/protocol/transactions/spec-tempo-transaction](<https://docs.tempo.xyz/protocol/transactions/spec-tempo-transaction>) | Tempo Transaction 规范 |
| \[T-FEE\] | [https://docs.tempo.xyz/protocol/fees/spec-fee](<https://docs.tempo.xyz/protocol/fees/spec-fee>) 和 [https://docs.tempo.xyz/protocol/fees/spec-fee-amm](<https://docs.tempo.xyz/protocol/fees/spec-fee-amm>) | 手续费系统和 Fee AMM |
| \[T-TIP20\] | [https://docs.tempo.xyz/protocol/tip20/spec](<https://docs.tempo.xyz/protocol/tip20/spec>) | TIP-20 token 行为 |
| \[T-TIP403\] | [https://docs.tempo.xyz/protocol/tip403/spec](<https://docs.tempo.xyz/protocol/tip403/spec>) | 策略注册表 |
| \[T-DEX\] | [https://docs.tempo.xyz/protocol/exchange/spec](<https://docs.tempo.xyz/protocol/exchange/spec>) | Stablecoin DEX |
| \[T-BLOCKSPACE\] | [https://docs.tempo.xyz/protocol/blockspace/consensus](<https://docs.tempo.xyz/protocol/blockspace/consensus>) 和 `/payment-lane-specification` | Simplex BFT 和 Payment Lanes |
| \[T-CODE\] | WHI-320 中引用的本地代码路径：`crates/primitives/src/transaction/tempo_transaction.rs`、`crates/chainspec/src/constants.rs`、`crates/chainspec/src/spec.rs`、`crates/revm/src/handler.rs` | Tx 类型、手续费常量、EVM 行为 |
| \[M-ARCH\] | [https://docs.mantle.xyz/network/system-information/architecture.md](<https://docs.mantle.xyz/network/system-information/architecture.md>) | Mantle 架构 |
| \[M-TXLIFE\] | [https://docs.mantle.xyz/network/system-information/transaction-lifecycle.md](<https://docs.mantle.xyz/network/system-information/transaction-lifecycle.md>) | Mantle 交易生命周期 |
| \[M-DA\] | [https://docs.mantle.xyz/network/introduction/updated-notices/migration-of-data-availability-to-ethereum-blobs.md](<https://docs.mantle.xyz/network/introduction/updated-notices/migration-of-data-availability-to-ethereum-blobs.md>) | Mantle DA 迁移声明 |
| \[M-ARSIA\] | [https://docs.mantle.xyz/network/introduction/updated-notices/arsia-upgrade-mantles-new-fee-model-and-op-stack-alignment.md](<https://docs.mantle.xyz/network/introduction/updated-notices/arsia-upgrade-mantles-new-fee-model-and-op-stack-alignment.md>) | Mantle 手续费模型更新 |
| \[M-AA\] | [https://docs.mantle.xyz/network/for-developers/resources-and-tooling/account-abstraction.md](<https://docs.mantle.xyz/network/for-developers/resources-and-tooling/account-abstraction.md>) | Mantle AA 供应商 |
| \[M-BRIDGE\] | [https://docs.mantle.xyz/network/for-developers/common-use-cases/moving-assets-and-data.md](<https://docs.mantle.xyz/network/for-developers/common-use-cases/moving-assets-and-data.md>) | Mantle 资产移动 |
| \[M-GOV\] | [https://docs.mantle.xyz/governance/introduction/overview.md](<https://docs.mantle.xyz/governance/introduction/overview.md>) 和治理参数文档 | Mantle 治理 |
| \[B-FLASH\] | [https://docs.base.org/base-chain/flashblocks/overview](<https://docs.base.org/base-chain/flashblocks/overview>) | Base Flashblocks 预确认背景 |
| \[B-ACCOUNT\] | [https://docs.base.org/base-account/overview/what-is-base-account](<https://docs.base.org/base-account/overview/what-is-base-account>) | Base Account / 智能钱包背景 |
| \[S-TOKEN\] | [https://solana.com/docs/tokens](<https://solana.com/docs/tokens>) 和 token extension 文档 | Solana token-program 背景 |
| \[S-COMMIT\] | [https://docs.anza.xyz/consensus/commitments](<https://docs.anza.xyz/consensus/commitments>) | Solana commitment/最终性背景 |

## 10\. 附录 B — TIP 目录摘要

| TIP / 领域 | 在报告中的角色 | 状态处理 |
| -- | -- | -- |
| TIP-20 | 稳定币优先的 token 标准：memos、手续费资格、奖励、策略集成、Virtual Address 兼容 | 已记录设计高置信度；生产使用指标 \[NEEDS VERIFICATION\] \[U303\] |
| TIP-403 | 用于 token 转账的共享合规/策略注册表 | 已记录设计高置信度；采用情况 \[NEEDS VERIFICATION\] \[U303\] |
| Tempo Transaction / 类型 `0x76` | 原生交易和 Account Abstraction 表面 | 使用 `0x76`，保留 `0x54` 冲突 \[U302\] |
| Fee AMM / FeeManager | 付款方与验证者稳定币偏好之间的交易手续费转换 | 设计高置信度；流动性深度 \[NEEDS VERIFICATION\] \[U304\] |
| Payment Lane | 支付 blockspace 计费 / 非支付 gas 约束 | 设计有来源；实时行为 \[NEEDS VERIFICATION\] \[U305\] |
| Stablecoin DEX | 内置稳定币 orderbook 和路由 | 设计有来源；生产流动性 \[NEEDS VERIFICATION\] \[U306\] |
| Zones | 私有 validium 式企业执行 | 战略方向；就绪性/证明器/运营者状态 \[NEEDS VERIFICATION\] \[U308\] |
| MPP | HTTP 402 / Charge / Session / Streamed Payments | 流程有来源；TIP-1034/precompile 标签 \[NEEDS VERIFICATION\] \[U309\] |
| TIP-1011 / TIP-1022 / TIP-1038 | 上游激活冲突中引用的 T3 相关项 | 激活状态冲突；在最终公开声明前验证 \[U313\] \[U315\] |

## 11\. 附录 C — 术语表

| 术语 | 含义 |
| -- | -- |
| Tempo Transaction | Tempo 的原生 EIP-2718 式交易类型，用于 Account Abstraction 和支付功能。 |
| Native AA | 在链交易/账户模型中实现的 Account Abstraction 行为，而非仅通过 ERC-4337 中间件。 |
| TIP-20 | Tempo 面向稳定币的 token 标准，具有 memos、策略钩子、奖励和手续费资格等支付功能。 |
| TIP-403 | Tempo 用于合规式转账控制的策略注册表模式。 |
| Fee AMM | Tempo 将交易手续费支付转换为验证者偏好稳定币的组件。与 Stablecoin DEX 分离。 |
| Stablecoin DEX | Tempo 内置的稳定币 orderbook/路由系统，用于用户和应用的稳定币兑换。 |
| Payment Lane | Tempo 的 blockspace 计费机制，旨在拥堵期间保障支付吞吐量。 |
| Virtual Address | 仅限 TIP-20 的存款归因/转发机制；不可安全泛化到任意 token。 |
| MPP | Machine Payments Protocol，使用 HTTP 402 式支付协商、会话和流式支付流。 |
| Zones | Tempo 的私有执行环境，采用 validium 式设计，伴有重要的运营者/证明信任警示。 |
| Arsia | Mantle v2 手续费/模型对齐工作；在公开声明前必须验证实时状态。 |
| Payment-Capable EVM L2 | 推荐的 Mantle 定位：保持 EVM/MNT/L2 身份，同时添加支付 UX、元数据、注册表和 paymaster 层。 |

## 12\. 附录 D — v1 到 v2 变更日志

| 领域 | v1 / 1 月处理方式 | v2 处理方式 |
| -- | -- | -- |
| 来源权威 | 旧报告叙述 | 上游文档和来源索引为权威来源 \[U300\] \[U301\] |
| 交易类型 | 可能存在冲突或过时的值 | 使用 `0x76`，保留冲突 \[U302\] |
| Account Abstraction | 不完整/过时的委托框架 | 原生 Tempo Tx、passkeys、赞助、access keys、有效期窗口 \[U302\] \[U310\] |
| 手续费 | 提及稳定币手续费但不够精确 | FeeManager/Fee AMM、USD 手续费、符合条件的 TIP-20 token、退款/转换区分 \[U304\] |
| DEX | 可能与 Fee AMM 混淆 | Stablecoin DEX 与 Fee AMM 分离 \[U306\] |
| Blockspace | 旧版 sub-block/proposer 细节已删除 | Simplex BFT + Payment Lanes，含实时行为警示 \[U305\] |
| Token/合规 | TIP-20/TIP-403 不够完整 | Memos、奖励、策略钩子、复合策略、发行方控制 \[U303\] \[U311\] |
| Zones | 新增章节 | 私有执行方向，含就绪性警示 \[U308\] |
| MPP | 新增章节 | HTTP 402、charges、会话、流式、代理/API 流 \[U309\] |
| Virtual Addresses | 新增/扩展章节 | 仅限 TIP-20 的存款归因；资金滞留警示 \[U310\] |
| Mantle 对比 | 非核心 | 完整的 Tempo-vs-Mantle 矩阵和建议 \[U315\] \[U316\] |
| 四链背景 | 未包含 | Base 和 Solana 仅用于相关的 Mantle 战略背景 \[U320\] |

## 总结综述

Tempo 是本轮研究中支付功能成为链语义的最清晰示例。Mantle 应从这种整合中学习，但应先通过低影响面的层进行适配：稳定币支付 UX、元数据/对账、token 注册表/流动性运营、发行方/合规工具，以及类 MPP 的应用标准。协议原生复制应等待证据表明产品层工作无法满足 Mantle 真正想要赢得的支付工作负载时再行考虑。\[U316\]