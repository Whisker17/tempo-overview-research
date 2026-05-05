# [协议] Tempo 与标准 EVM — 完整差异清单

## 执行摘要

Tempo 的兼容性定位是"EVM 兼容、支付专项"：Solidity 合约和标准 Ethereum 工具链通常可以在 Tempo 上部署和交互，因为 Tempo 以 Osaka EVM 硬分叉为目标并暴露 Ethereum JSON-RPC 方法，但 Tempo 刻意移除了原生代币价值语义，并用以 USD 计价的 TIP-20 手续费代币逻辑替代了 gas 支付。实际迁移风险不在于 Solidity 语法；而在于所有假设原生余额、`msg.value`、ETH/MNT 式 gas、标准状态创建 gas 或概率性确认语义的钱包、dApp、索引器、跨链桥和基础设施组件。[来源：Tempo EVM 差异](https://docs.tempo.xyz/quickstart/evm-compatibility.md)

## 来源地图

| 来源 | URL | 使用原因 | 提取的关键数据 |
| -- | -- | -- | -- |
| Tempo 文档索引 | [https://docs.tempo.xyz/llms.txt](https://docs.tempo.xyz/llms.txt) | 官方 AI/文档站点地图 | 确认了协议、SDK、账户、CLI、RPC、快速入门页面的 `.md` 文档覆盖范围。 |
| EVM 差异 | [https://docs.tempo.xyz/quickstart/evm-compatibility.md](https://docs.tempo.xyz/quickstart/evm-compatibility.md) | 主要兼容性声明 | Osaka 目标、标准 JSON-RPC 声明、无原生 gas 代币、`eth_getBalance` 占位符、VM 操作码行为、状态成本、最终性摘要。 |
| 钱包集成 | [https://docs.tempo.xyz/quickstart/wallet-developers.md](https://docs.tempo.xyz/quickstart/wallet-developers.md) | 钱包迁移指南 | 移除原生余额检查、在需要时使用 USD 符号、用手续费代币报价 gas、使用代币列表、优先使用 Tempo Transactions。 |
| 手续费规范 | [https://docs.tempo.xyz/protocol/fees/spec-fee.md](https://docs.tempo.xyz/protocol/fees/spec-fee.md) | 手续费代币权威来源 | USD attodollar 计算、固定基础费、手续费扣除/退款流程、手续费赞助方、五级手续费代币偏好层级、gas 参数。 |
| Tempo Transactions | [https://docs.tempo.xyz/protocol/transactions.md](https://docs.tempo.xyz/protocol/transactions.md) | 交易层概述 | EIP-2718 Tempo Transactions 及推荐功能集。 |
| Tempo Transaction Spec | [https://docs.tempo.xyz/protocol/transactions/spec-tempo-transaction.md](https://docs.tempo.xyz/protocol/transactions/spec-tempo-transaction.md) | 交易类型和字段 | 类型字节 `0x76`；WebAuthn/P256、2D nonces、手续费赞助、批处理、有效性窗口、访问密钥。 |
| RPC 参考 | [https://docs.tempo.xyz/protocol/rpc.md](https://docs.tempo.xyz/protocol/rpc.md) | API 接口 | `tempo_`、仅验证者 `consensus_`、仅管理员 `admin_`、修改过的 `eth_` 方法。 |
| 预部署合约 | [https://docs.tempo.xyz/quickstart/predeployed-contracts.md](https://docs.tempo.xyz/quickstart/predeployed-contracts.md) | 预部署清单 | TIP-20 Factory、Fee Manager、Stablecoin DEX、Signature Verifier、Address Registry、pathUSD、标准工具。 |
| 共识 | [https://docs.tempo.xyz/protocol/blockspace/consensus.md](https://docs.tempo.xyz/protocol/blockspace/consensus.md) | 最终性模型 | Simplex BFT、约 600ms 出块、确定性最终性、`finalized` 标签、验证者假设。 |
| TIP 注册表 | [https://tips.sh/](https://tips.sh/) | TIP 状态图 | TIP-1000 主网、TIP-1010 主网、TIP-1020/1022 测试网、TIP-1016 变体状态。 |
| TIP-1000 | [https://docs.tempo.xyz/protocol/tips/tip-1000.md](https://docs.tempo.xyz/protocol/tips/tip-1000.md) | 状态 gas 变更 | 新存储/账户创建 25 万 gas、合约代码成本模型。 |
| TIP-1016 | [https://docs.tempo.xyz/protocol/tips/tip-1016.md](https://docs.tempo.xyz/protocol/tips/tip-1016.md) | 状态 gas 拆分 | 水库模型、常规/状态 gas 拆分、区块限制豁免设计。 |
| TIP-1020 | [https://docs.tempo.xyz/protocol/tips/tip-1020.md](https://docs.tempo.xyz/protocol/tips/tip-1020.md) | 签名验证器 | 预编译地址和支持的签名类型。 |
| Account Keychain | [https://docs.tempo.xyz/protocol/transactions/AccountKeychain.md](https://docs.tempo.xyz/protocol/transactions/AccountKeychain.md) | 访问密钥预编译 | Keychain 地址、作用域访问密钥、到期、消费限额、调用范围。 |
| TIP-1022 | [https://docs.tempo.xyz/protocol/tips/tip-1022.md](https://docs.tempo.xyz/protocol/tips/tip-1022.md) | 虚拟地址 | TIP-20 专用虚拟地址转发和非 TIP-20 不可恢复风险。 |
| Tempo 源码：RPC | [https://github.com/tempoxyz/tempo/blob/496fbbd7/crates/node/src/rpc/mod.rs#L70-L73](https://github.com/tempoxyz/tempo/blob/496fbbd7/crates/node/src/rpc/mod.rs#L70-L73) | 本地实现检查 | `eth_getBalance` 占位符常量。 |
| Tempo 源码：余额 RPC | [https://github.com/tempoxyz/tempo/blob/496fbbd7/crates/node/src/rpc/mod.rs#L275-L283](https://github.com/tempoxyz/tempo/blob/496fbbd7/crates/node/src/rpc/mod.rs#L275-L283) | 本地实现检查 | `EthState::balance` 返回占位符。 |
| Tempo 源码：tx 类型 | [https://github.com/tempoxyz/tempo/blob/496fbbd7/crates/primitives/src/transaction/tempo_transaction.rs#L17-L18](https://github.com/tempoxyz/tempo/blob/496fbbd7/crates/primitives/src/transaction/tempo_transaction.rs#L17-L18) | 本地实现检查 | `TEMPO_TX_TYPE_ID = 0x76`。 |
| Tempo 源码：envelope | [https://github.com/tempoxyz/tempo/blob/496fbbd7/crates/primitives/src/transaction/envelope.rs#L58-L60](https://github.com/tempoxyz/tempo/blob/496fbbd7/crates/primitives/src/transaction/envelope.rs#L58-L60) | 本地实现检查 | Tempo 交易 envelope 类型为 `0x76`。 |
| Tempo 源码：禁止 value | [https://github.com/tempoxyz/tempo/blob/496fbbd7/crates/revm/src/handler.rs#L1509-L1513](https://github.com/tempoxyz/tempo/blob/496fbbd7/crates/revm/src/handler.rs#L1509-L1513) | 本地实现检查 | 非零交易 value 被拒绝。 |
| Tempo 源码：Osaka 映射 | [https://github.com/tempoxyz/tempo/blob/496fbbd7/crates/chainspec/src/hardfork.rs#L341-L344](https://github.com/tempoxyz/tempo/blob/496fbbd7/crates/chainspec/src/hardfork.rs#L341-L344) | 本地实现检查 | Tempo 硬分叉映射到 `SpecId::OSAKA`。 |
| Mantle 架构 | [https://docs.mantle.xyz/network/system-information/architecture.md](https://docs.mantle.xyz/network/system-information/architecture.md) | Mantle 比较 | 当前文档描述 Mantle v2 Skadi 为使用 Ethereum DA blobs 的 ZK Validity Proof 架构。 |
| Mantle DA 迁移公告 | [https://docs.mantle.xyz/network/introduction/updated-notices/migration-of-data-availability-to-ethereum-blobs.md](https://docs.mantle.xyz/network/introduction/updated-notices/migration-of-data-availability-to-ethereum-blobs.md) | Mantle 比较 | 官方公告称 DA 从 EigenDA 迁移到 Ethereum blobs，从 Validium 转变为标准 ZK Rollup。 |
| Mantle 快速访问 | [https://docs.mantle.xyz/network/for-developers/quick-access.md](https://docs.mantle.xyz/network/for-developers/quick-access.md) | Mantle 比较 | 链 ID、RPC、原生代币符号 MNT、代币列表、入驻工具。 |
| Mantle 手续费机制 | [https://docs.mantle.xyz/network/system-information/fee-mechanism.md](https://docs.mantle.xyz/network/system-information/fee-mechanism.md) | Mantle 比较 | 手续费类似 Ethereum 加 L1 rollup 手续费；Mantle v2 使用原生代币手续费设计，gas 以 MNT 计价。 |
| Mantle API | [https://docs.mantle.xyz/network/for-developers/resources-and-tooling/mantle-api.md](https://docs.mantle.xyz/network/for-developers/resources-and-tooling/mantle-api.md) | Mantle 比较 | Mantle 共享 Ethereum JSON-RPC API，增加 `eth_getBlockRange`、`rollup_getInfo`；屏蔽 `eth_getAccounts`、`eth_sendTransaction`。 |
| Mantle OP Succinct 公告 | [https://docs.mantle.xyz/network/introduction/updated-notices/mantle-op-succinct-mainnet-upgrade-and-withdrawal-period-transition.md](https://docs.mantle.xyz/network/introduction/updated-notices/mantle-op-succinct-mainnet-upgrade-and-withdrawal-period-transition.md) | Mantle 比较 | ZK validity 过渡，规范跨链桥提款周期从 7 天变为 12 小时。 |

## 详细发现

### 综合差异清单

| 层级 | 标准 EVM / Ethereum 式预期 | Tempo 行为 | 开发者影响 |
| -- | -- | -- | -- |
| 兼容性基准 | 链遵循 Ethereum 硬分叉和标准 JSON-RPC。 | Tempo 以 Osaka 为目标，文档称标准 Ethereum JSON-RPC 方法开箱即用，但有已记录的例外。[来源：Tempo EVM 差异](https://docs.tempo.xyz/quickstart/evm-compatibility.md)；[来源：本地 Osaka 映射](https://github.com/tempoxyz/tempo/blob/496fbbd7/crates/chainspec/src/hardfork.rs#L341-L344) | 大多数 Solidity 合约和 EVM 工具链可从正常 EVM 假设出发，然后修补以下例外。 |
| 原生代币 | 类原生 ETH 账户余额是真实的，用于 gas/价值转移。 | Tempo 没有原生 gas 代币；`eth_getBalance` 返回 `0x9612084f0316e0ebd5182f398e5195a51b5ca47667d4c9b26c9b26c9b26c9b2`，约为 `4.2424e+75` 的占位符十进制值。[来源：Tempo EVM 差异](https://docs.tempo.xyz/quickstart/evm-compatibility.md)；[来源：本地 RPC 常量](https://github.com/tempoxyz/tempo/blob/496fbbd7/crates/node/src/rpc/mod.rs#L70-L73) | 钱包不得以原生余额作为操作门控，UI 应隐藏原生余额或将其视为占位符。 |
| 钱包货币符号 | 钱包链配置通常显示原生符号，如 ETH 或 MNT。 | 如果必须显示原生货币符号，Tempo 推荐使用 `USD`，因为手续费以 USD 计价。[来源：钱包集成](https://docs.tempo.xyz/quickstart/wallet-developers.md)；[来源：连接详情](https://docs.tempo.xyz/quickstart/connection-details.md) | 链配置、gas 显示、入驻文案和余额面板需要 Tempo 专项处理。 |
| 手续费资产 | Gas 以原生代币支付。 | 手续费以 USD attodollar 计价，用 USD 计价的 TIP-20 代币支付；Fee AMM 流动性在执行前预留，退款以所选手续费代币进行。[来源：手续费规范](https://docs.tempo.xyz/protocol/fees/spec-fee.md) | 应用/钱包必须考虑手续费代币余额、FeeManager 设置、pathUSD 回退和 AMM 流动性，而非原生 gas 余额。 |
| 手续费代币选择 | 手续费资产是隐式的原生代币。 | 偏好顺序为：交易 `fee_token`、账户 FeeManager 偏好、TIP-20 转账合约、Stablecoin DEX `tokenIn`，然后是 pathUSD。[来源：手续费规范](https://docs.tempo.xyz/protocol/fees/spec-fee.md) | 标准 EVM 交易可能正常工作，但手续费代币推断可能令应用意外，除非明确使用 Tempo Transactions 或设置用户手续费偏好。 |
| 交易类型 | 根据链支持情况，支持 EIP-1559 / EIP-2930 / 传统 / EIP-7702。 | Tempo 支持普通 EVM 交易，并增加了带手续费代币选择、赞助、批处理、访问密钥、2D nonces 和有效性窗口的 Tempo EIP-2718 交易类型。[来源：Tempo Transactions](https://docs.tempo.xyz/protocol/transactions.md)；[来源：Tempo Transaction Spec](https://docs.tempo.xyz/protocol/transactions/spec-tempo-transaction.md) | 在控制提交时，钱包和 SDK 应优先使用 Tempo Transactions。 |
| Tempo 交易类型字节 | 标准 EVM 不适用。 | 规范和本地源码确认为 `0x76`；RPC 文档写的是 `0x54`，存在文档冲突。[来源：Tempo Transaction Spec](https://docs.tempo.xyz/protocol/transactions/spec-tempo-transaction.md)；[来源：本地 tx 类型](https://github.com/tempoxyz/tempo/blob/496fbbd7/crates/primitives/src/transaction/tempo_transaction.rs#L17-L18)；[来源：RPC 参考](https://docs.tempo.xyz/protocol/rpc.md) | 以规范+源码验证的 `0x76` 为准；将 RPC 页面的 `0x54` 声明保留为\[需要验证\]。 |
| `msg.value` / 原生价值 | 原生价值转移可为非零，并可被合约读取。 | Tempo 文档称 `CALLVALUE` 始终返回 `0`；本地 EVM 处理器拒绝非零交易 value。[来源：Tempo EVM 差异](https://docs.tempo.xyz/quickstart/evm-compatibility.md)；[来源：本地 value 拒绝](https://github.com/tempoxyz/tempo/blob/496fbbd7/crates/revm/src/handler.rs#L1509-L1513) | Payable 流程必须围绕 TIP-20 转账重写；原生价值存款、托管、版税和拍卖模式将无法按原有方式工作。 |
| 余额操作码 | `BALANCE` 和 `SELFBALANCE` 返回原生余额。 | Tempo 文档声明两者均始终返回 `0`；应用应使用 TIP-20 `balanceOf`。[来源：Tempo EVM 差异](https://docs.tempo.xyz/quickstart/evm-compatibility.md) | 使用原生余额计算、拉取付款、退款或偿付能力检查的合约需要迁移。 |
| 状态创建 gas | Ethereum SSTORE 零到非零在现代冷热计算细节之前通常为 2 万 gas。 | TIP-1000 将新状态元素创建提高到 25 万 gas，并增加账户/合约创建费用；TIP-1016 将状态 gas 拆分为常规 gas 和水库 gas。[来源：TIP-1000](https://docs.tempo.xyz/protocol/tips/tip-1000.md)；[来源：TIP-1016](https://docs.tempo.xyz/protocol/tips/tip-1016.md) | 部署、首次使用、账户创建和存储密集型流程需要更高的 gas 限制和成本估算。 |
| 共识/最终性 | Ethereum 式最终性在头部是概率性的，在更长窗口内基于经济/最终性工具。 | Tempo 使用 Simplex BFT，正常条件下约 600ms 出块，具有确定性最终性；最终性后无需额外确认。[来源：共识](https://docs.tempo.xyz/protocol/blockspace/consensus.md) | 支付 UX 可将已最终化区块视为结算；跨链桥/索引器应使用最终化标签/事件，而非任意确认数。 |
| 验证者模型 | 公开的 Ethereum 验证者集合。 | 测试网有 4 个许可制验证者；主网初期以机构验证者启动，具有许可制设置，并有无许可制路线图。[来源：共识](https://docs.tempo.xyz/protocol/blockspace/consensus.md) | 安全/去中心化分析不得将 Tempo 视为 Ethereum 等价；可用性和治理假设不同。 |
| 预部署/预编译 | 标准 Ethereum 预编译，加上链特定的 L2 预部署（如有）。 | Tempo 包含用于 TIP-20、Fee Manager、Stablecoin DEX、转账策略注册表、签名验证、虚拟地址和 pathUSD 的协议系统合约。[来源：预部署合约](https://docs.tempo.xyz/quickstart/predeployed-contracts.md) | 开发者应将这些用作协议功能，除非刻意绕过 Tempo 原生流程，否则不应重新部署等价实现。 |

### JSON-RPC / 节点 API 兼容性矩阵

| 命名空间 / 方法 | 可用性 | Tempo 行为 | 需关注方 |
| -- | -- | -- | -- |
| 标准 `eth_*` | 公开 RPC | 标准方法已暴露，但 `eth_getBalance`、`eth_estimateGas` 和 `eth_sendRawTransaction` 被明确修改。[来源：RPC 参考](https://docs.tempo.xyz/protocol/rpc.md) | 钱包、索引器、基础设施提供商、SDK。 |
| `eth_getBalance` | 公开 RPC | 始终返回大占位符，而非真实的原生余额。[来源：RPC 参考](https://docs.tempo.xyz/protocol/rpc.md)；[来源：本地实现](https://github.com/tempoxyz/tempo/blob/496fbbd7/crates/node/src/rpc/mod.rs#L275-L283) | 预检原生余额的钱包和 dApp。 |
| `eth_estimateGas` | 公开 RPC | 针对实际手续费支付方的 TIP-20 手续费代币余额进行估算，而非原生 ETH 余额。[来源：RPC 参考](https://docs.tempo.xyz/protocol/rpc.md) | 钱包、打包服务、gas 估算器、赞助交易中继。 |
| `eth_sendRawTransaction` | 公开 RPC | 接受标准 EVM 交易和 Tempo Transactions；RPC 文档称类型为 `0x54`，而规范/源码说是 `0x76`。[来源：RPC 参考](https://docs.tempo.xyz/protocol/rpc.md)；[来源：Tempo Transaction Spec](https://docs.tempo.xyz/protocol/transactions/spec-tempo-transaction.md)；[来源：本地 envelope](https://github.com/tempoxyz/tempo/blob/496fbbd7/crates/primitives/src/transaction/envelope.rs#L58-L60) | 钱包、SDK、自定义签名器。 |
| `tempo_forkSchedule` | 所有 Tempo 节点 | 返回 Tempo 分叉计划、活跃分叉、激活时间戳、活跃标志和 EIP-2124 分叉哈希。[来源：RPC 参考](https://docs.tempo.xyz/protocol/rpc.md) | 基础设施提供商、浏览器、SDK、分叉感知客户端。 |
| `tempo_fundAddress` | 仅启用水龙头的测试网 | 在 Moderato 上铸造测试稳定币，如 pathUSD、AlphaUSD、BetaUSD、ThetaUSD。[来源：RPC 参考](https://docs.tempo.xyz/protocol/rpc.md)；[来源：水龙头](https://docs.tempo.xyz/quickstart/faucet.md) | 测试网入驻和 CI 固件。 |
| `consensus_getFinalization`、`consensus_getLatest` | 仅验证者节点 | 暴露最终化和公证状态/证书。[来源：RPC 参考](https://docs.tempo.xyz/protocol/rpc.md) | 浏览器、跨链桥、索引器、验证者。 |
| `consensus_subscribe` | 仅验证者 WebSocket | 发出已公证/已最终化/已作废共识事件。[来源：RPC 参考](https://docs.tempo.xyz/protocol/rpc.md) | 低延迟结算监控器和跨链桥监视器。 |
| `admin_validatorKey` | 带管理员 API 的自托管节点 | 返回配置的节点验证者公钥或 `null`。[来源：RPC 参考](https://docs.tempo.xyz/protocol/rpc.md) | 仅节点运营商。 |

### 预部署系统合约 / 预编译清单

| 组件 | 地址 | 类别 | 已验证行为 / 用途 |
| -- | -- | -- | -- |
| TIP-20 Factory | `0x20fc000000000000000000000000000000000000` | 系统合约 | 创建 TIP-20 代币。[来源：预部署合约](https://docs.tempo.xyz/quickstart/predeployed-contracts.md) |
| Fee Manager | `0xfeec000000000000000000000000000000000000` | 系统合约 | 处理手续费支付、偏好和转换。[来源：预部署合约](https://docs.tempo.xyz/quickstart/predeployed-contracts.md)；[来源：手续费规范](https://docs.tempo.xyz/protocol/fees/spec-fee.md) |
| Stablecoin DEX | `0xdec0000000000000000000000000000000000000` | 系统合约 | 内嵌稳定币兑换；也参与 DEX 兑换的手续费代币偏好。[来源：预部署合约](https://docs.tempo.xyz/quickstart/predeployed-contracts.md)；[来源：手续费规范](https://docs.tempo.xyz/protocol/fees/spec-fee.md) |
| TIP-403 Registry | `0x403c000000000000000000000000000000000000` | 系统合约 | 转账策略注册表。[来源：预部署合约](https://docs.tempo.xyz/quickstart/predeployed-contracts.md) |
| Signature Verifier | `0x5165300000000000000000000000000000000000` | 预编译/系统接口 | 验证 secp256k1、P256 和 WebAuthn 签名；拒绝 Keychain 签名；是加法性的，不改变现有 Ethereum 预编译。[来源：TIP-1020](https://docs.tempo.xyz/protocol/tips/tip-1020.md) |
| Account Keychain | `0xAAAAAAAA00000000000000000000000000000000` | 预编译 | 管理带到期时间、TIP-20 消费限额和调用范围的授权访问密钥。这是已验证的原语；不要从中推断出独立的"Subscriptions"协议原语。[来源：Account Keychain](https://docs.tempo.xyz/protocol/transactions/AccountKeychain.md) |
| Address Registry | `0xFDC0000000000000000000000000000000000000` | 预编译/系统接口 | 将 TIP-20 虚拟存款地址解析为已注册的主钱包；TIP-1022 不改变非 TIP-20 转账行为。[来源：预部署合约](https://docs.tempo.xyz/quickstart/predeployed-contracts.md)；[来源：TIP-1022](https://docs.tempo.xyz/protocol/tips/tip-1022.md) |
| pathUSD | `0x20c0000000000000000000000000000000000000` | 系统代币 | 首个稳定币，也是默认回退手续费代币。[来源：预部署合约](https://docs.tempo.xyz/quickstart/predeployed-contracts.md)；[来源：手续费规范](https://docs.tempo.xyz/protocol/fees/spec-fee.md) |
| Multicall3 | `0xcA11bde05977b3631167028862bE2a173976CA11` | 标准工具 | 批量调用便利部署。[来源：预部署合约](https://docs.tempo.xyz/quickstart/predeployed-contracts.md) |
| CreateX | `0xba5Ed099633D3B313e4D5F7bdc1305d3c28ba5Ed` | 标准工具 | 确定性部署助手。[来源：预部署合约](https://docs.tempo.xyz/quickstart/predeployed-contracts.md) |
| Permit2 | `0x000000000022d473030f116ddee9f6b43ac78ba3` | 标准工具 | 代币授权和转账工具。[来源：预部署合约](https://docs.tempo.xyz/quickstart/predeployed-contracts.md) |
| Arachnid CREATE2 | `0x4e59b44847b379578588920cA78FbF26c0B4956C` | 标准工具 | CREATE2 部署代理。[来源：预部署合约](https://docs.tempo.xyz/quickstart/predeployed-contracts.md) |
| Safe Deployer | `0x914d7Fec6aaC8cd542e72Bca78B30650d45643d7` | 标准工具 | Safe 单例工厂/部署器支持。[来源：预部署合约](https://docs.tempo.xyz/quickstart/predeployed-contracts.md) |

### 开发者迁移检查清单

* 将标准 Solidity/EVM 工具链作为起点，因为 Tempo 以 Osaka 为目标，文档称 Ethereum JSON-RPC 方法可用，但要针对例外情况添加 Tempo 专项测试。[来源：Tempo EVM 差异](https://docs.tempo.xyz/quickstart/evm-compatibility.md)
* 移除原生余额门控和原生余额 UI；改为查询 TIP-20 余额和用户的手续费代币偏好。[来源：钱包集成](https://docs.tempo.xyz/quickstart/wallet-developers.md)
* 仅在钱包模式需要原生货币符号时使用 `USD`；不要将其呈现为真实的原生代币余额。[来源：钱包集成](https://docs.tempo.xyz/quickstart/wallet-developers.md)；[来源：连接详情](https://docs.tempo.xyz/quickstart/connection-details.md)
* 在控制提交时优先使用 Tempo Transactions，特别是用于明确的手续费代币、赞助、批处理、访问密钥、2D nonces 和有效性窗口。[来源：Tempo Transactions](https://docs.tempo.xyz/protocol/transactions.md)；[来源：Tempo Transaction Spec](https://docs.tempo.xyz/protocol/transactions/spec-tempo-transaction.md)
* 围绕 TIP-20 转账重写 `payable`、`msg.value`、`address.balance`、`BALANCE` 和 `SELFBALANCE` 设计。[来源：Tempo EVM 差异](https://docs.tempo.xyz/quickstart/evm-compatibility.md)
* 为状态创建增加部署和首次使用的 gas 预算；状态 gas 与标准 Ethereum 假设有实质性差异。[来源：TIP-1000](https://docs.tempo.xyz/protocol/tips/tip-1000.md)；[来源：TIP-1016](https://docs.tempo.xyz/protocol/tips/tip-1016.md)
* 对于结算，使用已最终化区块/共识最终化数据，而非任意确认数。[来源：共识](https://docs.tempo.xyz/protocol/blockspace/consensus.md)；[来源：RPC 参考](https://docs.tempo.xyz/protocol/rpc.md)
* 对于虚拟存款地址，仅使用官方 TIP-20 虚拟地址路径；向虚拟地址进行非 TIP-20 转账可能不可恢复。[来源：TIP-1022](https://docs.tempo.xyz/protocol/tips/tip-1022.md)

## Tempo 设计本质

Tempo 在有助于采用的地方保留了 EVM 开发者接口，但将经济接口从原生代币 gas 转移到稳定币支付轨道。核心模式是：保持 Solidity/工具链兼容性，然后用 TIP-20 余额、FeeManager 偏好逻辑、Fee AMM 流动性、确定性支付最终性和支付专项预部署替代原生价值。[来源：Tempo EVM 差异](https://docs.tempo.xyz/quickstart/evm-compatibility.md)；[来源：手续费规范](https://docs.tempo.xyz/protocol/fees/spec-fee.md)；[来源：共识](https://docs.tempo.xyz/protocol/blockspace/consensus.md)

这不仅仅是钱包 UI 决策。该设计深入到 RPC（`eth_getBalance`、`eth_estimateGas`）、VM/原生价值行为（`CALLVALUE`、`BALANCE`、`SELFBALANCE`）、交易编码（`0x76` Tempo Transactions）、gas 经济学（状态创建成本和水库 gas）以及系统合约（Fee Manager、Stablecoin DEX、Signature Verifier、Account Keychain）。[来源：RPC 参考](https://docs.tempo.xyz/protocol/rpc.md)；[来源：Tempo Transaction Spec](https://docs.tempo.xyz/protocol/transactions/spec-tempo-transaction.md)；[来源：TIP-1000](https://docs.tempo.xyz/protocol/tips/tip-1000.md)；[来源：预部署合约](https://docs.tempo.xyz/quickstart/predeployed-contracts.md)

## EVM / Mantle 影响

Mantle 当前的官方架构文档将 Mantle v2 Skadi 描述为使用 Ethereum DA blobs 的 ZK Validity Proof rollup，用户通过 RPC 节点将签名交易发送给排序器，rollup 数据通过 EIP-4844 blob 交易发布到 Ethereum。[来源：Mantle 架构](https://docs.mantle.xyz/network/system-information/architecture.md)；[来源：Mantle 交易生命周期](https://docs.mantle.xyz/network/system-information/transaction-lifecycle.md)；[来源：Mantle DA 迁移](https://docs.mantle.xyz/network/introduction/updated-notices/migration-of-data-availability-to-ethereum-blobs.md)

Mantle 保留了原生手续费思维模型：官方快速访问列出代币符号 `MNT`，手续费机制文档称 Mantle 手续费类似 Ethereum，由 L2 执行费加 L1 rollup 费构成，Mantle v2 采用原生代币手续费设计，gas 以 `$MNT` 计价。[来源：Mantle 快速访问](https://docs.mantle.xyz/network/for-developers/quick-access.md)；[来源：Mantle 手续费机制](https://docs.mantle.xyz/network/system-information/fee-mechanism.md)

Mantle 的 API 偏差比 Tempo 的无原生代币模型更接近 OP/Ethereum rollup 规范：Mantle 文档称其共享 Ethereum JSON-RPC API 实现，增加了 `eth_getBlockRange` 和 `rollup_getInfo`，并出于安全原因屏蔽了节点上的 `eth_getAccounts` / `eth_sendTransaction`。[来源：Mantle API](https://docs.mantle.xyz/network/for-developers/resources-and-tooling/mantle-api.md)

对于 WHI-315，高价值比较点是：Tempo 改变了原生资产/价值语义，并将支付轨道嵌入手续费选择、交易、预部署和最终性；Mantle 主要保留了 Ethereum 原生 gas/价值假设，同时改变了 rollup 架构、DA/证明/L1 最终性、手续费构成和 OP-stack RPC/工具细节。[来源：Tempo EVM 差异](https://docs.tempo.xyz/quickstart/evm-compatibility.md)；[来源：Mantle 差异](https://docs.mantle.xyz/network/for-developers/the-differences-between-mantle-op-stack-and-ethereum.md)

## 待解决问题 / 需要验证

* \[需要验证\] `eth_sendRawTransaction` 交易类型文档冲突：RPC 页面称 Tempo Transactions 类型为 `0x54`，而交易规范和本地代码确认为 `0x76`。[来源：RPC 参考](https://docs.tempo.xyz/protocol/rpc.md)；[来源：Tempo Transaction Spec](https://docs.tempo.xyz/protocol/transactions/spec-tempo-transaction.md)；[来源：本地 tx 类型](https://github.com/tempoxyz/tempo/blob/496fbbd7/crates/primitives/src/transaction/tempo_transaction.rs#L17-L18)
* \[需要验证\] TIP-1016 状态需要协调员审查：文档描述了水库/状态 gas 行为，而 `tips.sh` 列出了 TIP-1016 加上已批准的 TIP-1016 变体；最终报告应确认哪个确切变体在当前 Tempo 主网/测试网上活跃。[来源：TIP-1016](https://docs.tempo.xyz/protocol/tips/tip-1016.md)；[来源：TIP 注册表](https://tips.sh/)
* \[需要验证\] Mantle DA 文档包含混合引用：当前架构和迁移公告称 Ethereum blobs；部分差异/手续费页面仍提到 EigenDA。除非最终比较以迁移公告为当前规范来源，否则将 EigenDA 视为历史/当前状态模糊。[来源：Mantle 架构](https://docs.mantle.xyz/network/system-information/architecture.md)；[来源：Mantle DA 迁移](https://docs.mantle.xyz/network/introduction/updated-notices/migration-of-data-availability-to-ethereum-blobs.md)；[来源：Mantle 差异](https://docs.mantle.xyz/network/for-developers/the-differences-between-mantle-op-stack-and-ethereum.md)
* \[需要验证\] Tempo 文档提到了当前测试网和未来主网验证者配置；在最终报告时应再次检查确切的生产验证者集合和许可设置。[来源：共识](https://docs.tempo.xyz/protocol/blockspace/consensus.md)
* \[需要验证\] 本轮次中没有官方来源将"Subscriptions"定义为 Tempo 协议原语。Account Keychain 中的周期性消费限额已验证，但"Subscriptions"不应在没有未来官方来源的情况下被提升为原语。[来源：Account Keychain](https://docs.tempo.xyz/protocol/transactions/AccountKeychain.md)

## WHI-315 / WHI-316 输入内容

* 比较矩阵行应将 EVM 接口兼容性与经济语义分开：Tempo 是 EVM 兼容但无原生代币；Mantle 是 EVM/OP-stack 兼容，带有 MNT 原生手续费语义。[来源：Tempo EVM 差异](https://docs.tempo.xyz/quickstart/evm-compatibility.md)；[来源：Mantle 快速访问](https://docs.mantle.xyz/network/for-developers/quick-access.md)
* 为以下内容添加明确的矩阵行：`eth_getBalance`、`msg.value`/`CALLVALUE`、`BALANCE`/`SELFBALANCE`、gas 代币、手续费代币选择、交易类型、状态创建 gas、最终性和自定义 RPC 命名空间。[来源：RPC 参考](https://docs.tempo.xyz/protocol/rpc.md)；[来源：手续费规范](https://docs.tempo.xyz/protocol/fees/spec-fee.md)；[来源：共识](https://docs.tempo.xyz/protocol/blockspace/consensus.md)
* Mantle 比较应使用 2026 年当前文档：ZK validity + Ethereum blobs + MNT 原生手续费模型，同时将残余的 EigenDA 引用标记为过时/模糊，直至协调员审查。[来源：Mantle DA 迁移](https://docs.mantle.xyz/network/introduction/updated-notices/migration-of-data-availability-to-ethereum-blobs.md)；[来源：Mantle 手续费机制](https://docs.mantle.xyz/network/system-information/fee-mechanism.md)
* WHI-316 应将迁移检查清单转化为破坏风险分类：钱包 UX、合约价值语义、手续费估算、gas 预算、最终性监控、虚拟地址安全和 RPC 提供商支持。[来源：钱包集成](https://docs.tempo.xyz/quickstart/wallet-developers.md)；[来源：TIP-1022](https://docs.tempo.xyz/protocol/tips/tip-1022.md)
* 最终叙述应将 Tempo 的核心赌注定位为"稳定币支付 UX 优先于原生代币纯粹性"，并明确披露尽管有广泛的 EVM 工具支持，这会带来真实的兼容性例外。[来源：Tempo EVM 差异](https://docs.tempo.xyz/quickstart/evm-compatibility.md)；[来源：手续费规范](https://docs.tempo.xyz/protocol/fees/spec-fee.md)
