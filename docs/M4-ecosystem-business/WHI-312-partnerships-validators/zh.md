# 执行摘要

Tempo 的企业生态系统不只是一面 logo 墙：其中最清晰的规律是以支付为先的市场策略——验证者、设计合作伙伴、交易所接入、钱包/托管/合规基础设施，以及前置部署顾问服务，全都指向生产环境中的稳定币支付流程。Stripe、Visa 和 Zodia Custody 已宣布成为活跃验证者，而 DoorDash、Stripe、Coastal、ARQ、Felix、Karta、OnePay 和 Howard Hughes 则被定位于具体的支付、结算、对账或资金管理工作流，而非泛泛的链上采纳。[来源：Tempo 验证者公告，2026 年 4 月 14 日](https://tempo.xyz/blog/stripe-visa-zodia-join-as-validators)；[来源：Tempo 企业/顾问公告，2026 年 4 月 21 日](https://tempo.xyz/blog/enterprise)

# 来源索引

| \# | URL | 描述 | 提取的关键数据 |
| -- | -- | -- | -- |
| 1 | [https://docs.tempo.xyz/llms.txt](https://docs.tempo.xyz/llms.txt) | Tempo 官方文档索引 | 确认文档覆盖验证者、生态系统、费用、DEX、TIPs 及 EVM 差异。 |
| 2 | [https://tempo.xyz/blog/stripe-visa-zodia-join-as-validators](https://tempo.xyz/blog/stripe-visa-zodia-join-as-validators) | 验证者合作伙伴公告，2026 年 4 月 14 日 | Stripe、Visa 和 Zodia Custody 成为验证者；曾为设计合作伙伴；Tempo 表示将向无许可验证扩展。 |
| 3 | [https://docs.tempo.xyz/guide/node/validator.md](https://docs.tempo.xyz/guide/node/validator.md) | 验证者概览 | 当前活跃验证者集为许可制；有意向的验证者需联系 Tempo 团队。 |
| 4 | [https://docs.tempo.xyz/guide/node/validator-setup.md](https://docs.tempo.xyz/guide/node/validator-setup.md) | 验证者接入指南 | 需要 ed25519 签名密钥、添加验证者签名、验证者地址、入站/出站网络信息、费用接收地址，并向 Tempo 团队提交。 |
| 5 | [https://docs.tempo.xyz/protocol/tips/tip-1017.md](https://docs.tempo.xyz/protocol/tips/tip-1017.md) | ValidatorConfig V2 TIP | 链上验证者信息、仅所有者可添加、ed25519 证明、唯一公钥/入站地址、生命周期/历史字段。 |
| 6 | [https://docs.tempo.xyz/protocol/fees/spec-fee.md](https://docs.tempo.xyz/protocol/fees/spec-fee.md) | 费用系统规范 | 无原生代币；费用以 USD 稳定币支付；验证者设置首选费用代币；Fee AMM 负责费用转换。 |
| 7 | [https://docs.tempo.xyz/protocol/fees/spec-fee-amm.md](https://docs.tempo.xyz/protocol/fees/spec-fee-amm.md) | Fee AMM 规范 | 费用兑换以固定 0.9970 汇率将用户费用代币转换为验证者代币；验证者可提取累积费用。 |
| 8 | [https://tempo.xyz/blog/enterprise](https://tempo.xyz/blog/enterprise) | 企业+稳定币顾问公告，2026 年 4 月 21 日 | DoorDash、Stripe、Coastal、ARQ 为生产/设计合作伙伴；顾问服务涵盖策略、架构、FDE、合作伙伴接入。 |
| 9 | [https://tempo.xyz/blog/stripe-and-tempo-stablecoin-settlement-for-global-money-movement](https://tempo.xyz/blog/stripe-and-tempo-stablecoin-settlement-for-global-money-movement) | Stripe 案例，2026 年 4 月 21 日 | Stripe 资金管理在 Tempo 上进行稳定币转账；覆盖 100+ 个国家；亚秒级结算；固定 $0.001 声明。 |
| 10 | [https://tempo.xyz/blog/doordash-partners-with-tempo-to-bring-stablecoin-payments-to-its-global-marketplace](https://tempo.xyz/blog/doordash-partners-with-tempo-to-bring-stablecoin-payments-to-its-global-marketplace) | DoorDash 案例，2026 年 4 月 21 日 | 在 40+ 个国家为商家和 Dashers 提供市场收款服务。 |
| 11 | [https://tempo.xyz/blog/coastal-bank-partners-with-tempo-to-build-stablecoin-settled-cross-border-payments](https://tempo.xyz/blog/coastal-bank-partners-with-tempo-to-build-stablecoin-settled-cross-border-payments) | Coastal 案例，2026 年 4 月 21 日 | 许可制银行/金融科技跨境通道；保留现有合规/消息传递；结算迁移至 Tempo 上的稳定币。 |
| 12 | [https://tempo.xyz/blog/arq-is-building-cross-border-payment-infrastructure-on-tempo](https://tempo.xyz/blog/arq-is-building-cross-border-payment-infrastructure-on-tempo) | ARQ 案例，2026 年 4 月 21 日 | 200 万以上客户，年化交易额超 100 亿美元，结算基础设施迁移至 Tempo。 |
| 13 | [https://tempo.xyz/blog/felix-brings-instant-remittance-settlement-on-tempo](https://tempo.xyz/blog/felix-brings-instant-remittance-settlement-on-tempo) | Felix 案例，2026 年 4 月 22 日 | WhatsApp 汇款产品；100 万以上用户；累计交易额超 50 亿美元；引入 Tempo 提供冗余/结算能力。 |
| 14 | [https://tempo.xyz/blog/karta-is-building-its-self-custody-money-app-on-tempo](https://tempo.xyz/blog/karta-is-building-its-self-custody-money-app-on-tempo) | Karta 案例，2026 年 4 月 23 日 | Karta 资金库已上线；Karta Personal 即将推出；技术栈为 Privy + Bridge + Tempo；卡片/自托管约束与 Tempo 原语对应。 |
| 15 | [https://tempo.xyz/blog/onepay](https://tempo.xyz/blog/onepay) | OnePay 合作公告，2026 年 4 月 28 日 | 聚焦稳定币收款/账户资金补充；OnePay 计划启动 Tempo 验证者节点。 |
| 16 | [https://tempo.xyz/blog/howard-hughes](https://tempo.xyz/blog/howard-hughes) | Howard Hughes 客户案例，2026 年 5 月 1 日 | TDV/OneRail 试点用于对账、审计、现金管理；向稳定币结算推进。 |
| 17 | [https://tempo.xyz/blog/okx-launches-as-tempos-first-international-exchange-partner](https://tempo.xyz/blog/okx-launches-as-tempos-first-international-exchange-partner) | OKX 公告，2026 年 4 月 24 日 | OKX 成为首个国际交易所合作伙伴；支持 USDT0 充提款和 OKX Wallet。 |
| 18 | [https://tempo.xyz/blog/tempo-x-merkle](https://tempo.xyz/blog/tempo-x-merkle) | Merkle 公告，2026 年 2 月 9 日 | Merkle/Farcaster 团队加入 Tempo，负责协议/产品工程。 |
| 19 | [https://tempo.xyz/blog/tempo-x-ithaca](https://tempo.xyz/blog/tempo-x-ithaca) | Ithaca 收购，2025 年 10 月 17 日 | Ithaca 团队加入 Tempo；Foundry/Reth/Alloy/Solar/Porto 作为中立开源项目继续运营。 |
| 20 | [https://tempo.xyz/blog/infra-partners](https://tempo.xyz/blog/infra-partners) | 基础设施合作伙伴公告，2025 年 9 月 23 日/12 月 9 日更新 | 初始及扩展的基础设施合作伙伴群；类别包括托管、合规、出入金通道、卡片、编排、工具。 |
| 21 | [https://docs.tempo.xyz/ecosystem/node-infrastructure.md](https://docs.tempo.xyz/ecosystem/node-infrastructure.md) | 节点基础设施生态页面 | RPC/托管节点合作伙伴包括 Alchemy、Blockdaemon、Chainstack、Conduit、QuickNode、Validation Cloud 等。 |
| 22 | [https://docs.tempo.xyz/ecosystem/wallets.md](https://docs.tempo.xyz/ecosystem/wallets.md) | 钱包生态页面 | 钱包合作伙伴涵盖嵌入式、托管/机构、自托管及代理人类别。 |
| 23 | [https://www.mantle.xyz/blog/ecosystem/building-the-liquidity-chain-one-block-at-a-time](https://www.mantle.xyz/blog/ecosystem/building-the-liquidity-chain-one-block-at-a-time) | Mantle 官方博客，2025 年 5 月 26 日 | Mantle 将自身定位为具有原生收益资产、EigenDA、SP1 ZK 路线图及 Bungee/SOCKET 接入的流动性链。 |
| 24 | [https://token-list.mantle.xyz/](https://token-list.mantle.xyz/) | Mantle 官方代币列表 | 代币列表声明自身是 Mantle Bridge 代币可用性的权威来源，并采用 PR/审核流程。 |

# 详细发现

## 关键发现

* Stripe、Visa 和 Standard Chartered 旗下的 Zodia Custody 已宣布成为 Tempo 验证者；Tempo 表示他们每年处理数万亿美元的支付，曾作为设计合作伙伴参与，并正在 Tempo 上构建支付流程。[来源：Tempo 验证者公告，2026 年 4 月 14 日](https://tempo.xyz/blog/stripe-visa-zodia-join-as-validators)
* Tempo 的验证者集目前为许可制；有意向的验证者需联系 Tempo 团队，接入流程需要 ed25519 密钥对、证明签名、验证者运营商地址、入站/出站网络信息、费用接收地址，并向 Tempo 团队提交。[来源：验证者指南](https://docs.tempo.xyz/guide/node/validator.md)；[来源：验证者接入](https://docs.tempo.xyz/guide/node/validator-setup.md)
* ValidatorConfig V2 将验证者信息存储在链上，新增 ed25519 密钥所有权验证、历史生命周期字段、唯一公钥，以及对活跃验证者入站地址/地址数据的唯一性约束。[来源：TIP-1017](https://docs.tempo.xyz/protocol/tips/tip-1017.md)
* 已确认的验证者经济模型基于交易费用，而非原生代币 gas：Tempo 无原生代币，交易费用以 USD 稳定币支付，验证者选择首选费用代币，Fee AMM 将用户支付的费用代币转换为验证者首选代币。[来源：费用规范](https://docs.tempo.xyz/protocol/fees/spec-fee.md)；[来源：Fee AMM 规范](https://docs.tempo.xyz/protocol/fees/spec-fee-amm.md)
* 未找到明确表示"无质押奖励"的 Tempo 官方来源；将"无原生代币 = 无质押奖励"作为结论会夸大证据。\[需要核实\] [来源：费用规范确认无原生代币但未描述质押奖励](https://docs.tempo.xyz/protocol/fees/spec-fee.md)
* DoorDash 正与 Tempo 合作，为 40+ 个国家的商家和 Dashers 提供稳定币驱动的收款服务，重点强调更快的付款速度、更低的跨境成本和对账能力。[来源：DoorDash 公告，2026 年 4 月 21 日](https://tempo.xyz/blog/doordash-partners-with-tempo-to-bring-stablecoin-payments-to-its-global-marketplace)
* Stripe 的资金管理功能支持在 Tempo 上为 100+ 个国家的企业进行稳定币转账，Tempo 被描述为用于直接从 Stripe 持有、发送和接收稳定币的结算基础设施。[来源：Stripe 公告，2026 年 4 月 21 日](https://tempo.xyz/blog/stripe-and-tempo-stablecoin-settlement-for-global-money-movement)
* Coastal 正在构建一条跨境通道，现有消息传递、KYC/AML 筛查、银行确认、已知交易对手和白名单钱包保持不变，同时将结算迁移至 Tempo 上的稳定币。[来源：Coastal 公告，2026 年 4 月 21 日](https://tempo.xyz/blog/coastal-bank-partners-with-tempo-to-build-stablecoin-settled-cross-border-payments)
* ARQ 正将其拉丁美洲跨境平台（200 万以上客户，年化交易额超 100 亿美元）的结算基础设施迁移至 Tempo。[来源：ARQ 公告，2026 年 4 月 21 日](https://tempo.xyz/blog/arq-is-building-cross-border-payment-infrastructure-on-tempo)
* Felix 正将 Tempo 添加为基于 WhatsApp 的汇款产品（服务 100 万以上用户，累计交易额超 50 亿美元）的结算冗余方案。[来源：Felix 公告，2026 年 4 月 22 日](https://tempo.xyz/blog/felix-brings-instant-remittance-settlement-on-tempo)
* Karta 的资金库已在 Tempo 上线；Karta Personal 在规划中，技术栈描述为：Privy 用于自托管钱包，Bridge 用于法币通道/虚拟账户，Tempo 用于结算。[来源：Karta 公告，2026 年 4 月 23 日](https://tempo.xyz/blog/karta-is-building-its-self-custody-money-app-on-tempo)
* OnePay 正围绕稳定币收款和即时账户资金补充与 Tempo 合作，并计划启动 Tempo 验证者节点。[来源：OnePay 公告，2026 年 4 月 28 日](https://tempo.xyz/blog/onepay)
* Howard Hughes 正在 Tempo 上试点 TDV 和 OneRail，用于对账、审计、现金管理，并推进稳定币结算路径。[来源：Howard Hughes 案例，2026 年 5 月 1 日](https://tempo.xyz/blog/howard-hughes)
* OKX 是 Tempo 首个国际交易所合作伙伴，支持 Tempo 主网 USDT0 的充提款，并在 OKX Wallet 中提供原生支持。[来源：OKX 公告，2026 年 4 月 24 日](https://tempo.xyz/blog/okx-launches-as-tempos-first-international-exchange-partner)
* Tempo 稳定币顾问服务是一项实操性业务，涵盖用例梳理、经济模型设计、解决方案架构、前置部署工程，以及托管/合规/出入金通道/卡片/编排合作伙伴的接入支持。[来源：企业/顾问公告，2026 年 4 月 21 日](https://tempo.xyz/blog/enterprise)

## Tempo 生态合作伙伴地图

| 类别 | 合作伙伴/示例 | 验证内容 |
| -- | -- | -- |
| 验证者 | Stripe、Visa、Standard Chartered 旗下 Zodia Custody；OnePay 计划中 | 机构运营能力、网络可靠性、支付信誉。[来源：验证者公告](https://tempo.xyz/blog/stripe-visa-zodia-join-as-validators)；[来源：OnePay 公告](https://tempo.xyz/blog/onepay) |
| 企业支付运营商 | DoorDash、Stripe、Coastal、ARQ、Felix、Karta、OnePay | 生产环境收款、跨境、账户资金补充、卡片/自托管、汇款及结算工作流。[来源：企业公告](https://tempo.xyz/blog/enterprise) |
| 对账/资金管理运营商 | Howard Hughes | 链上核验、审计、现金管理及未来结算工作流。[来源：Howard Hughes 案例](https://tempo.xyz/blog/howard-hughes) |
| 交易所/出入金通道接入 | OKX | 直接 USDT0 充提款和 OKX Wallet 支持降低了用户接入门槛。[来源：OKX 公告](https://tempo.xyz/blog/okx-launches-as-tempos-first-international-exchange-partner) |
| 工程/协议/产品人才 | Ithaca、Merkle | Reth/Foundry/Alloy/Solar/Porto 和 Farcaster/产品经验加入 Tempo。[来源：Ithaca 公告](https://tempo.xyz/blog/tempo-x-ithaca)；[来源：Merkle 公告](https://tempo.xyz/blog/tempo-x-merkle) |
| 生态系统基础设施 | Across、LayerZero、Relay、钱包/托管/合规/RPC/编排合作伙伴 | 围绕托管、合规、出入金通道、卡片、编排、钱包、RPC 和工具构建生产技术栈。[来源：基础设施合作伙伴](https://tempo.xyz/blog/infra-partners)；[来源：节点基础设施](https://docs.tempo.xyz/ecosystem/node-infrastructure.md)；[来源：钱包](https://docs.tempo.xyz/ecosystem/wallets.md) |
| 顾问/实施支持 | Stablecoin Advisory | 将合作伙伴经验转化为可复制的 GTM/服务动作，推动企业采纳。[来源：企业/顾问公告](https://tempo.xyz/blog/enterprise) |

## 验证者集分析

Tempo 的验证者策略在启动时以机构为先：活跃集为许可制，首批宣布的验证者合作伙伴为 Stripe、Visa 和 Standard Chartered 旗下的 Zodia Custody。这为 Tempo 构建了与支付网络可靠性相契合的验证者叙事，而非第一天就追求无许可验证者规模。[来源：验证者指南](https://docs.tempo.xyz/guide/node/validator.md)；[来源：验证者公告](https://tempo.xyz/blog/stripe-visa-zodia-join-as-validators)

技术准入流程更类似于精选运营商接入流程，而非开放质押流程：生成 ed25519 签名密钥，对验证者详情创建添加验证者签名，提供运营商地址、公钥、入站/出站地址、费用接收地址和签名至 Tempo 团队，然后等待链上添加和下一纪元激活。[来源：验证者接入](https://docs.tempo.xyz/guide/node/validator-setup.md)

ValidatorConfig V2 在强化精选模型的同时，也为更多自助式生命周期操作做好准备：它将验证者记录存储在链上，要求注册时提供 ed25519 证明，永久预留公钥，跟踪添加/停用区块高度，并将 addValidator 限制为仅所有者可调用。[来源：TIP-1017](https://docs.tempo.xyz/protocol/tips/tip-1017.md)

经济证据仅限于交易费用流转：用户以 USD TIP-20 稳定币支付费用；验证者选择首选费用代币；当用户代币与验证者代币不同时，Fee AMM 进行转换；验证者可通过 FeeManager 分配提取累积费用。未发现官方质押/奖励计划、验证者保证金要求或原生代币质押机制。[来源：费用规范](https://docs.tempo.xyz/protocol/fees/spec-fee.md)；[来源：Fee AMM 规范](https://docs.tempo.xyz/protocol/fees/spec-fee-amm.md)

## 企业采纳模式分析

反复出现的采纳切入点是高量支付中的运营痛点：市场收款、跨境结算、汇款、自托管卡片流程、银行通道，以及对账/审计工作流。这在 DoorDash、Stripe、Coastal、ARQ、Felix、Karta、OnePay 和 Howard Hughes 的公告中均有体现。[来源：企业公告](https://tempo.xyz/blog/enterprise)；[来源：Howard Hughes 案例](https://tempo.xyz/blog/howard-hughes)

Tempo 的功能叙事与这些用例高度契合：亚秒级确定性最终性、美元计价费用、支付通道、备忘字段、合规控制、访问密钥/账户控制和隐私区域被反复援引为企业采纳的原因。[来源：企业公告](https://tempo.xyz/blog/enterprise)；[来源：Stripe 案例](https://tempo.xyz/blog/stripe-and-tempo-stablecoin-settlement-for-global-money-movement)；[来源：Karta 案例](https://tempo.xyz/blog/karta-is-building-its-self-custody-money-app-on-tempo)

商业模式模式似乎将协议使用与企业服务动作相结合：Stablecoin Advisory 提供用例梳理、架构设计、前置部署工程和基础设施合作伙伴接入。这表明 Tempo 正通过帮助企业设计完整的支付技术栈来降低采纳风险，而不仅仅是提供一条链。[从官方公告推断；来源：Stablecoin Advisory 章节](https://tempo.xyz/blog/enterprise)

## 与 Mantle 合作伙伴策略的对比

Tempo 的官方叙事聚焦于企业支付运营商和机构验证者将具体支付工作流推向生产环境。[来源：企业公告](https://tempo.xyz/blog/enterprise)；[来源：验证者公告](https://tempo.xyz/blog/stripe-visa-zodia-join-as-validators)

Mantle 的官方叙事（基于当前已重新核实的来源）聚焦于通过原生收益资产、DeFi 可组合性、EigenDA、计划中的 SP1 ZK 有效性 rollup 迁移，以及通过 Bungee/SOCKET 实现的链抽象访问，打造"流动性链"。[来源：Mantle 流动性链博客，2025 年 5 月 26 日](https://www.mantle.xyz/blog/ecosystem/building-the-liquidity-chain-one-block-at-a-time)

Mantle 有一份官方代币列表，声称自身是 Mantle Bridge 代币可用性的权威来源，并采用 PR/审核流程；这与 Tempo 的代币列表和资产可发现性工作类似，但本身不能证明存在面向支付的企业 BD 动作。[来源：Mantle 代币列表](https://token-list.mantle.xyz/)

不应在未获取新鲜证据的情况下使用的 Mantle 未核实声明：当前 sequencer/验证者架构、当前桥接合约、当前稳定币结算合作伙伴、当前 gas 代币用户体验，以及任何可与 Stripe/DoorDash 相媲美的企业支付生产流程。\[需要核实\]

# Tempo 设计本质

Tempo 将协议设计、验证者公信力和市场策略打包在一起。许可制机构验证者为受监管的支付运营商提供公信力；稳定币原生费用消除了原生代币记账摩擦；支付通道和确定性最终性支持运营保障；备忘字段、策略控制和隐私区域直接响应对账和合规需求；顾问/FDE 支持弥合了"链已就绪"与"支付流程投入生产"之间的差距。[来源：验证者公告](https://tempo.xyz/blog/stripe-visa-zodia-join-as-validators)；[来源：费用规范](https://docs.tempo.xyz/protocol/fees/spec-fee.md)；[来源：企业/顾问公告](https://tempo.xyz/blog/enterprise)

这是一套完整的企业采纳策略：协议原语由设计合作伙伴塑造，基础设施合作伙伴填补生产缺口，Stablecoin Advisory 将来之不易的合作伙伴集成转化为可复制的动作。[从官方来源推断；来源：企业/顾问公告](https://tempo.xyz/blog/enterprise)；[来源：基础设施合作伙伴](https://tempo.xyz/blog/infra-partners)

# EVM / Mantle 启示

Tempo 保持 EVM 兼容性，同时在支付用户体验需要的地方有意识地与 Ethereum 产生差异：无原生 gas 代币，费用代币为 USD 稳定币，钱包/原生余额处理与标准 ETH 假设不同。[来源：EVM 差异](https://docs.tempo.xyz/quickstart/evm-compatibility.md)；[来源：费用规范](https://docs.tempo.xyz/protocol/fees/spec-fee.md)

对于 Mantle 对比工作，关键启示不是简单地"添加企业 logo"。Tempo 的证据表明，企业 BD、验证者参与、支付通道语义、代币/费用用户体验、备忘/合规原语，以及顾问实施支持是相互强化的。[从官方来源推断；来源：企业公告](https://tempo.xyz/blog/enterprise)；[来源：验证者公告](https://tempo.xyz/blog/stripe-visa-zodia-join-as-validators)

Mantle 已核实的定位在流动性/资本效率方面更强，而非支付运营商工作流证据：官方 Mantle 来源强调 mETH/cmETH/FBTC、DeFi 集成、Bungee/SOCKET 接入、EigenDA 和 SP1 ZK 路线图。Mantle 是否拥有可与 Stripe/DoorDash 相媲美的企业支付生产合作伙伴仍属\[需要核实\]。[来源：Mantle 流动性链博客](https://www.mantle.xyz/blog/ecosystem/building-the-liquidity-chain-one-block-at-a-time)

# 待解问题 / 需要核实

* 验证者奖励/质押经济模型：未找到关于质押奖励、验证者保证金或非费用类验证者补偿的官方来源。除非 Tempo 来源确认，否则将"无质押奖励"标记为\[需要核实\]。[来源缺口：费用规范仅确认无原生代币和费用流转](https://docs.tempo.xyz/protocol/fees/spec-fee.md)
* 验证者去中心化路径：Tempo 表示将向无许可验证扩展，但时间表、标准、质押/保证金模型和治理流程均属\[需要核实\]。[来源：验证者公告](https://tempo.xyz/blog/stripe-visa-zodia-join-as-validators)
* 合作伙伴深度：许多合作伙伴页面描述的是建设中、试点或规划阶段；除非官方页面有明确说明，Tempo 上的确切生产交易量、启动日期及合同/商业条款均属\[需要核实\]。[来源：企业公告](https://tempo.xyz/blog/enterprise)
* OnePay 验证者状态：官方来源表示"计划启动"验证者，而非已上线。[来源：OnePay 公告](https://tempo.xyz/blog/onepay)
* Mantle 企业支付合作伙伴集、当前桥接用户体验、当前 sequencer/验证者模型和 gas 代币用户体验，在最终对比前需要新鲜的官方 Mantle 核实。\[需要核实\]
* Stablecoin Advisory 的变现方式未有说明；是否为付费咨询、捆绑企业 BD、生态系统赋能或实施支持服务均属\[需要核实\]。[来源：顾问公告](https://tempo.xyz/blog/enterprise)

# WHI-315 / WHI-316 输入内容

* WHI-315 对比轴：GTM 模型应区分"企业支付工作流生产环境"与"DeFi 流动性/资本效率生态系统"。Tempo 在前者有充分证据；Mantle 在后者已核实。[来源：Tempo 企业公告](https://tempo.xyz/blog/enterprise)；[来源：Mantle 流动性链博客](https://www.mantle.xyz/blog/ecosystem/building-the-liquidity-chain-one-block-at-a-time)
* WHI-315 对比轴：验证者/sequencer 模型应将许可制机构验证者公信力与无许可去中心化区分开来。Tempo 在启动时为许可制，并宣布了向无许可验证扩展的路径；Mantle 当前验证者/sequencer 详情需要新鲜的官方核实。[来源：Tempo 验证者指南](https://docs.tempo.xyz/guide/node/validator.md)；[来源：验证者公告](https://tempo.xyz/blog/stripe-visa-zodia-join-as-validators)
* WHI-315 对比轴：费用用户体验应在重新核实后，将 Tempo 的无原生代币 USD 稳定币费用系统与 Mantle 当前的 gas 代币和费用模型进行对比。[来源：Tempo 费用规范](https://docs.tempo.xyz/protocol/fees/spec-fee.md)；Mantle 方面\[需要核实\]
* WHI-316 建议：Mantle 可将 Tempo 的设计合作伙伴/FDE/顾问循环作为稳定币支付采纳模式加以研究，但应在选择窄垂直切入点（如收款、资金管理、汇款或代币化存款）后再考虑借鉴。[从 Tempo 合作伙伴集推断；来源：企业公告](https://tempo.xyz/blog/enterprise)
* WHI-316 建议：如果 Mantle 希望吸引支付运营商，可能需要更清晰的资产元数据/代币列表叙事、桥接/出入金叙事、合规/对账叙事，以及企业实施动作。这是从 Tempo 已记录的采纳技术栈和 Mantle 已核实的代币列表/流动性定位推断而来。[来源：Tempo 基础设施合作伙伴](https://tempo.xyz/blog/infra-partners)；[来源：Mantle 代币列表](https://token-list.mantle.xyz/)

# 置信度评估

* ✅ 已核实：Stripe、Visa 和 Zodia Custody 是 Tempo 验证者。[来源](https://tempo.xyz/blog/stripe-visa-zodia-join-as-validators)
* ✅ 已核实：Tempo 当前活跃验证者集为许可制。[来源](https://docs.tempo.xyz/guide/node/validator.md)
* ✅ 已核实：验证者接入需要 ed25519 密钥/签名并向 Tempo 团队提交相关信息。[来源](https://docs.tempo.xyz/guide/node/validator-setup.md)
* ✅ 已核实：Tempo 无原生代币，费用以 USD 稳定币支付。[来源](https://docs.tempo.xyz/protocol/fees/spec-fee.md)
* ✅ 已核实：Fee AMM 将费用代币转换为验证者首选代币，验证者可通过 FeeManager 分配提取累积费用。[来源](https://docs.tempo.xyz/protocol/fees/spec-fee-amm.md)
* ⚠️ 推断：Tempo 的 GTM 是一套结合协议功能、验证者、基础设施合作伙伴、顾问服务和 FDE 的完整企业采纳动作。[来源](https://tempo.xyz/blog/enterprise)
* ❓ 不确定：无质押奖励 / 无验证者保证金 / 验证者经济模型超出交易费用的部分。\[需要核实\]
* ✅ 已核实：Mantle 官方博客将 Mantle 定位为具有原生收益资产和 SP1/EigenDA 路线图的流动性链。[来源](https://www.mantle.xyz/blog/ecosystem/building-the-liquidity-chain-one-block-at-a-time)
* ❓ 不确定：Mantle 当前可与 Tempo 相媲美的企业支付合作伙伴深度。\[需要核实\]
