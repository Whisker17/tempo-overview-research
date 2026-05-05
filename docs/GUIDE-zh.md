# Tempo Deep Dive — 研究文档导航指南

> 本文件夹包含 **Tempo Deep Dive** 项目产出的所有研究文档，按 Milestone 和 Issue 组织。每个 Issue 文件夹包含：
> - `en.md` — 英文原版研究文档
> - `zh.md` — 中文翻译版（技术术语保留英文）

---

## 项目概述

Tempo Deep Dive 是一个结构化研究项目，旨在分析 Tempo 的区块链架构、协议创新、生态系统，以及对 Mantle 的战略意义。研究覆盖 5 个 Milestone、共 21 个 Issue，从历史报告审查、核心协议分析、新功能研究、生态系统分析，到竞品对比和战略建议，层层递进。

---

## 文档索引

### M1: 历史报告审查与勘误

| Issue | 文档 | 说明 |
|-------|------|------|
| [WHI-300](M1-historical-review/WHI-300-report-accuracy-review/) | 逐章准确性验证 | 将 2026 年 1 月的 Tempo Deep Dive PDF 与当前官方文档逐条交叉验证 |
| [WHI-301](M1-historical-review/WHI-301-errata-gap-analysis/) | 勘误列表与知识缺口分析 | 汇总所有需要修正的内容，并列出旧报告完全遗漏的功能 |

---

### M2: 核心协议深度研究

| Issue | 文档 | 说明 |
|-------|------|------|
| [WHI-302](M2-core-protocol/WHI-302-tempo-transaction/) | Tempo Transaction 类型与原生 Account Abstraction | Tempo 自定义交易格式、Passkey 认证、Access Key，以及与 EIP-4337 的差异 |
| [WHI-303](M2-core-protocol/WHI-303-tip20-tip403/) | TIP-20 Token 标准与 TIP-403 Compliance Policy | Precompile 级别的 Token 标准，内建合规控制（冻结、白名单、黑名单、复合策略） |
| [WHI-304](M2-core-protocol/WHI-304-fee-system/) | Tempo Fee 系统 — 多 Token 手续费与 Fee AMM | 用户可用任意稳定币支付手续费，Fee AMM 自动转换为链的 Quote Token |
| [WHI-305](M2-core-protocol/WHI-305-simplex-bft-consensus/) | Simplex BFT 共识与 Payment Lane Blockspace | 通过 Commonware 的 Simplex BFT 实现亚秒级最终性，加上专用 Payment Lane 交易优先级机制 |
| [WHI-306](M2-core-protocol/WHI-306-stablecoin-dex/) | 内置 Stablecoin DEX — Orderbook、Flip Orders 与路由 | 协议级别的稳定币 Orderbook DEX，与 Fee AMM 集成实现路由 |
| [WHI-307](M2-core-protocol/WHI-307-evm-differences/) | Tempo vs 标准 EVM — 完整差异清单 | Tempo EVM 与标准 Ethereum 的全面差异对比（操作码、Precompile、状态模型） |

---

### M3: 新功能研究（2026 年新增）

| Issue | 文档 | 说明 |
|-------|------|------|
| [WHI-308](M3-new-features/WHI-308-tempo-zones/) | Tempo Zones — 隐私执行环境 | 通过 Validium 风格的 Zones 实现隐私保护执行，配合 Validity Proof |
| [WHI-309](M3-new-features/WHI-309-machine-payments/) | Machine Payments Protocol (MPP) 与 AI Agent 支付 | 机器对机器和 AI Agent 支付流协议（一次性、会话、流式） |
| [WHI-310](M3-new-features/WHI-310-virtual-addresses/) | Virtual Addresses、订阅模式与 Enhanced Access Keys | TIP-1022 Virtual Addresses 用于存款归因、订阅计费，以及细粒度 Access Key 权限 |
| [WHI-311](M3-new-features/WHI-311-enterprise-compliance/) | 企业功能、合规控制与稳定币发行 | 企业支付功能、TIP-403 合规实践，以及完整的稳定币发行流程 |

---

### M4: 生态系统与商业分析

| Issue | 文档 | 说明 |
|-------|------|------|
| [WHI-312](M4-ecosystem-business/WHI-312-partnerships-validators/) | 企业合作伙伴与 Validator 网络 | Stripe、Visa、DoorDash 等企业合作伙伴全景图；Validator 经济模型分析 |
| [WHI-313](M4-ecosystem-business/WHI-313-governance-tips/) | TIP 治理、网络升级与工程迭代速度 | TIP 治理流程、T2/T3/T4 硬分叉历史、升级节奏，以及工程成熟度信号 |
| [WHI-314](M4-ecosystem-business/WHI-314-sdk-devex/) | SDK 生态、CLI 工具与文档质量 | 多语言 SDK 覆盖、Accounts SDK、CLI 工具、开发者入门体验与文档架构 |
| [WHI-318](M4-ecosystem-business/WHI-318-payment-use-cases/) | 支付用例、负载需求与 Tempo 功能适配 | 以用例驱动的分类法，将支付负载映射到 Tempo 功能，含 Mantle 差距分析 |
| [WHI-319](M4-ecosystem-business/WHI-319-bridges-ramps-liquidity/) | 跨链桥、入金通道、Token 注册与流动性引导 | 资产入链路径（LayerZero、Relay、OKX）、Token 注册表、DEX/Fee AMM 流动性架构 |

---

### M5: Mantle 对比与战略建议

| Issue | 文档 | 说明 |
|-------|------|------|
| [WHI-315](M5-comparison-strategy/WHI-315-tempo-vs-mantle-matrix/) | Tempo vs Mantle 架构对比矩阵 | 跨 12+ 架构维度的结构化对比，附证据引用 |
| [WHI-316](M5-comparison-strategy/WHI-316-strategy-recommendations/) | 面向 Mantle 的可行设计建议 | 基于证据的优先级建议，含影响/工作量/风险评估与可行性草案 |
| [WHI-317](M5-comparison-strategy/WHI-317-final-report/) | Tempo Deep Dive v2 最终技术报告 + 要点演示稿 | 综合全部研究的 25-35 页完整报告，加 15-20 页要点摘要演示稿 |
| [WHI-320](M5-comparison-strategy/WHI-320-four-chain-comparison/) | 四链横向对比：Tempo vs Base vs Mantle vs Solana | 跨架构、创新、取舍与战略定位的四链综合对比 |

---

## 阅读顺序

### 完整阅读（推荐）：

1. **从 M1 开始**（WHI-300 → WHI-301）— 了解上一版报告以来的变化
2. **按顺序阅读 M2**（WHI-302 → WHI-307）— 建立协议级理解
3. **阅读 M3**（WHI-308 → WHI-311）— 了解 2026 年新增功能
4. **阅读 M4**（WHI-312 → WHI-319）— 生态系统、商业与运营背景
5. **以 M5 收尾**（WHI-315 → WHI-317）— 对比分析、战略建议与最终报告

### 快速战略审阅：

1. WHI-317 — 最终综合报告（从这里开始获取全貌）
2. WHI-316 — 面向 Mantle 的可行设计建议
3. WHI-315 — Tempo vs Mantle 对比矩阵
4. WHI-320 — 四链横向对比

### 协议深度研究：

1. WHI-302 — Tempo Transaction（Account Abstraction）
2. WHI-303 — TIP-20 & TIP-403（Token + 合规）
3. WHI-305 — Simplex BFT（共识）
4. WHI-304 — Fee 系统
5. WHI-306 — Stablecoin DEX
6. WHI-307 — EVM 差异

### 新功能专题：

1. WHI-308 — Tempo Zones（隐私）
2. WHI-309 — Machine Payments Protocol
3. WHI-310 — Virtual Addresses 与订阅模式
4. WHI-311 — 企业功能与合规

---

## 来源与追踪

- **Linear 项目**: [Tempo Deep Dive](https://linear.app/whisker-personal/project/tempo-deep-dive)
- **持久化任务**: WHI-321 — [Ops] Persist All Research Documents to Local Folder with Issue-Based Organization
- **生成日期**: 2026-05-04，更新于 2026-05-05

---

> **说明**: WHI-317 包含两个文档 — `report-en.md` / `report-zh.md`（完整技术报告）和 `slides-en.md` / `slides-zh.md`（要点演示稿）。其他所有 Issue 均遵循标准的 `en.md` / `zh.md` 命名约定。
