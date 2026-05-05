# [幻灯片] Tempo 深度分析 v2 — 关键发现汇报

## 第 1 页 — 标题 / 目的

* Tempo 深度分析 v2：技术发现及对 Mantle 战略的影响。
* 受众：Mantle 内部决策者、工程、BD、生态系统及产品战略团队。
* 来源基础：WHI-300 至 WHI-320；WHI-315 为主要比较来源，WHI-316 为主要建议来源，WHI-320 为补充背景。
* 范围说明：本幻灯片为摘要，最终技术报告为权威来源。

建议配图：简洁的标题页，附来源快照和文档链接。

## 第 2 页 — 执行摘要论点

* Tempo 不仅仅是一条更快的 EVM 链，而是一个面向支付专业化的协议层。
* 其最强的差异化在于稳定币支付语义：费用、备注、策略、账户 UX、区块空间、DEX、MPP 及 Zones。
* Mantle 不应全盘复制 Tempo。
* Mantle 的最优路径是在保留 MNT gas、EVM 兼容性和流动性生态优势的前提下，成为具备支付能力的 EVM L2。[U316]

建议配图：单行论点摘要，以及 Tempo 与 Mantle 的身份定位对比。

## 第 3 页 — 30 秒了解核心差异

* Tempo：支付专业化 L1 / 基于 EVM 衍生，原生稳定币费用 UX，原生 AA，TIP-20/TIP-403，Payment Lanes。
* Mantle：通用型 Ethereum L2，MNT gas，EVM 工具链，bridge/token-list 成熟度，公开治理。
* Base：通过账户/paymaster 模式，是 Mantle 近期最接近的 UX 对标。
* Solana：有效的高性能/token-program 比较参照，并非直接的执行模型迁移目标。[U315] [U320]

建议配图：4 列快速对比表。

## 第 4 页 — Tempo 架构：将支付语义内嵌为协议

* Tempo 在交易、代币、费用、区块空间、交换、私有执行及 SDK 各层均整合了支付逻辑。
* 原生功能相互强化：稳定币费用代币、TIP-20 备注、策略钩子、Fee AMM、Stablecoin DEX、MPP 及 Zones。
* 最终形成的是一个完整的支付协议栈，而非孤立功能的堆叠。[U302-U310]

建议配图：来自报告第 2 节的分层架构图。

## 第 5 页 — 原生账户抽象与 Tempo Transaction

* Tempo Transaction 类型 `0x76` 是经验证的实现/规范支持值；`0x54` 作为已记录的冲突保留存档。[U302]
* 功能包括：通过 `fee_payer_signature` 实现赞助、批量交易、passkeys/P256/WebAuthn、有效期窗口，以及并行/过期 nonce 模式。
* 这使得核心支付 UX 无需依赖 ERC-4337 bundler/paymaster。
* Mantle 在已审阅文档中目前仅有应用层/提供者层 AA，尚无与 Tempo 等效的原生实现。[U315]

建议配图：流程图：付款方、钱包、赞助方、Tempo 执行层、TIP-20 代币。

## 第 6 页 — 稳定币费用与 Fee AMM

* Tempo 以符合条件的 TIP-20 稳定币收取 USD 计价的手续费。
* FeeManager/Fee AMM 负责在付款方费用代币与验证者偏好的稳定币之间进行转换。
* 稳定币费用 UX 是结账、付款、资金库和 agent 支付场景的核心。
* Mantle 应优先通过 paymasters 来适配这一能力，而非立即重构 MNT gas 机制。[U304] [U316]

建议配图：费用代币流转图，展示付款方代币、Fee AMM、验证者代币。

## 第 7 页 — TIP-20 与 TIP-403：面向支付的代币语义

* TIP-20 为稳定币转账增加了支付导向功能：备注、奖励、费用资格、策略集成及虚拟地址兼容性。
* TIP-403 提供共享策略注册表控制，支持白名单/黑名单及复合策略。
* 这些功能面向发行方、合规及对账需求。
* Mantle 应先以 ERC-20 模板、共享策略合约和注册表标准的形式进行适配，再考虑原生代币标准。[U303] [U311] [U316]

建议配图：策略流转图：转账 -> 策略检查 -> 账本/事件。

## 第 8 页 — 区块空间、最终性与 Payment Lanes

* WHI-305 描述了 Simplex BFT / Commonware 及确定性亚秒级最终性的声明。
* Payment Lanes 通过限制非支付 gas 来保障支付吞吐量。
* 线上验证者集、验证者经济模型及生产环境最终性分布仍为 `[待验证]`。
* Mantle 应先从测量和软排序策略入手，而非直接引入硬性的 payment-lane 有效性规则。[U305] [U316]

建议配图：区块空间划分图，展示支付 gas 与非支付 gas 的分配。

## 第 9 页 — Stablecoin DEX 与 Fee AMM 的区别

* Tempo 的 Stablecoin DEX 是一个内嵌于协议的稳定币订单簿/路由系统。
* Fee AMM 是一条独立的交易手续费转换路径。
* 不应将用户稳定币流动性与验证者费用代币结算混为一谈。
* Mantle 应先协调现有 DEX/router 流动性，再考虑内嵌 DEX。[U306] [U304] [U316]

建议配图：并排对比：DEX 用户兑换 vs Fee AMM 验证者费用。

## 第 10 页 — 2026 年 1 月以来的变化

* 旧版报告仅为叙述性基线，并非技术事实来源。[U300] [U301]
* 应删除/标注过时声明：包括默认委托、`systemTransferFrom`、双内存池、旧版子块/提案者返利细节。
* 应新增/更新：Simplex BFT、当前区块/头字段、TIP-20 策略扩展、增强型访问密钥、Stablecoin DEX、Zones、MPP、企业控制、bridges/ramps/registry。
* 保留已知冲突，而非静默地选择其中一种视图。

建议配图：v1 至 v2 的变更日志表格。

## 第 11 页 — 新功能群：Zones、MPP、Virtual Addresses、Subscriptions

* Zones：私有 validium 风格的企业执行环境，存在 operator/prover/liveness 注意事项。[U308]
* MPP：HTTP 402、Charge、Session、Streamed Payment 及 agent/API 支付流程。[U309]
* Virtual Addresses：仅限 TIP-20 的存款归因；非 TIP-20 转账可能丢失。[U310]
* Subscriptions：应用/钱包/访问密钥模式，尚未验证为独立的协议原语。[U310]

建议配图：四格功能群展示，附置信度标签。

## 第 12 页 — Tempo 与 Mantle：战略对比

* Tempo 在稳定币支付 UX、对账、发行方控制、私有/支付专属工作流及机器支付方面具有结构性优势。
* Mantle 在标准 EVM 迁移、MNT 代币经济、bridge/token-list 成熟度、DeFi 流动性、公开治理及以太坊对齐的 rollup 结算方向上具有结构性优势。
* Mantle 在 Arsia / OP Succinct 之后的线上 DA/证明/提款状态仍为 `[待验证]`。
* 正确的问题是功能适配度，而非笼统的链优越性。[U315]

建议配图：双栏优势对比表。

## 第 13 页 — 四链背景，不喧宾夺主

* Base 是最贴近实践的 UX 对标：智能账户、paymasters、USDC 流、订阅功能、Flashblocks 预确认。
* Base Flashblocks 并非等同于 Tempo 的确定性最终性。[U320]
* Solana 对账户/资源/token-program 概念有参考价值，但不是 Mantle 执行层迁移的直接目标。
* Mantle 可以在保持 EVM 兼容象限的同时，向支付能力方向移动。[U320]

建议配图：2x2 定位图，坐标轴为支付专业化 vs 通用型、EVM 兼容 vs 自定义 VM。

## 第 14 页 — 支付工作负载适配度

* Tempo 尤其适合：商户结账、付款、资金库/代币化存款、汇款、稳定币发行、微交易及 agent/API 支付。[U318]
* 重隐私的薪资发放和企业私有工作流依赖 Zones 的成熟度，需进一步验证。[U308] [U318]
* Mantle 最现实的支付切入点：嵌入式金融、市场付款、稳定币结账、资金库/代币化存款及 agent 服务。[U316]
* 工作负载的选择应驱动功能资金投入。

建议配图：工作负载与功能适配度热力图。

## 第 15 页 — 生态系统与流动性准备度

* Tempo 的生态故事涵盖：验证者、合作伙伴、bridges/ramps、代币注册表、稳定币流动性、合规及支付 SDK。
* 公告并不等于生产环境支付量；线上牵引力仍为 `[待验证]`。[U312]
* Mantle 的 bridge/token-list 和 DeFi 生态是资产，但支付就绪性还需要规范资产、路由深度、paymaster 储备及监控能力。[U319] [U316]

建议配图：支付基础设施栈：bridge/ramp -> registry -> liquidity -> paymaster -> merchant SDK。

## 第 16 页 — 建议一：通过 Paymasters 实现稳定币支付 UX

* 用户以 USDC/USDT 支付；paymaster 或 relayer 代缴 MNT gas。
* SDK 展示稳定的手续费报价和收据，同时保留底层 MNT 账务逻辑。
* 从 2-3 个设计合作伙伴和有限的稳定币支持开始。
* 主要风险：paymaster 偿付能力、MNT/稳定币再平衡、合规要求及报价可靠性。[U316]

建议配图：用户稳定币支付流程图，含 paymaster 资金库。

## 第 17 页 — 建议二和三：元数据 + 稳定币接入

* 支付元数据：标准支付参考事件、发票 ID、indexer schema、收据、退款引用。
* 存款归因：类虚拟地址 PoC，但不应过度宣称通用 ERC-20 无扫描转发功能。
* 稳定币接入：支付级代币注册表、bridge 来源映射、路由监控、已验证元数据、paymaster 储备。
* 这些是来自 Tempo 的高价值、低风险适配方案。[U316] [U319]

建议配图：双线路线图：对账标准与流动性注册表。

## 第 18 页 — 路线图、注意事项与决策请求

* 0-90 天：稳定币 paymaster 试点 + 支付 SDK。
* 3-6 个月：支付参考标准、indexer、代币注册表、路由/paymaster 监控。
* 6-12 个月：MPP/x402 PoC 及发行方/合规工具包。
* 12 个月以上：仅在有证据支持的情况下评估软支付优先级、原生 gas 变更、内嵌 DEX、原生交易变更或类 Zones 隐私方案。
* 决策请求：批准前两个路线图阶段的探索/试点；将协议原生复制方案保留为门控选项。[U316]

建议配图：含关卡和 `[待验证]` 标注的路线图时间轴。

## 附录页 — 剩余 `[待验证]` 事项

* Mantle AA/paymaster 生产环境功能面及钱包支持情况。
* Mantle 稳定币流动性、bridge/ramp 深度、DEX/router 路由及 paymaster 再平衡场所。
* Mantle 在 Arsia / OP Succinct 之后的线上 DA/证明/提款状态。
* Mantle 企业支付合作伙伴需求及合规/发行方工具情况。
* Tempo TIP 激活冲突、Zones 就绪状态、验证者/最终性/流动性线上状态、MPP TIP-1034/precompile 标签及线上合作伙伴/客户交易量。

建议配图：风险登记表，负责人分配至工程、BD、生态系统、研究各团队。
