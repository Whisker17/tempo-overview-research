# [DevEx] SDK 生态系统、CLI 工具与文档质量

## 执行摘要

对于一条新的 EVM 兼容链而言，Tempo 的开发者体验覆盖面异常广泛——协议层面的差异被封装进 SDK、Accounts SDK 抽象、Foundry 支持、CLI 工作流以及 AI 友好的文档中，而非以原始 RPC/规范的形式暴露给开发者。覆盖最完整的是 TypeScript/Wagmi/Viem 与 Foundry 的组合；Go 和 Python 覆盖了核心 Tempo Transaction 路径；Rust 拥有官方 Alloy 集成，但示例较少；以下所有质量评估均基于文档和源码，而非实际安装包或运行测试，除非另有说明。[来源：Tempo SDKs](https://docs.tempo.xyz/sdk.md)；[来源：TypeScript SDKs](https://docs.tempo.xyz/sdk/typescript.md)；[来源：Foundry for Tempo](https://docs.tempo.xyz/sdk/foundry.md)

## 信息来源汇总

| 来源 | URL | 用途 | 提取的关键数据 |
| -- | -- | -- | -- |
| Tempo 文档索引 | [https://docs.tempo.xyz/llms.txt](https://docs.tempo.xyz/llms.txt) | 官方 AI 可读站点地图 | 确认文档结构及 SDK、Accounts、CLI、RPC、quickstart、guides、协议规范等 `.md` 页面。 |
| SDK 概览 | [https://docs.tempo.xyz/sdk.md](https://docs.tempo.xyz/sdk.md) | SDK 覆盖基准 | 官方卡片列出 TypeScript、Go、Foundry、Rust；Python 作为文档页存在于站点地图中。 |
| TypeScript SDKs | [https://docs.tempo.xyz/sdk/typescript.md](https://docs.tempo.xyz/sdk/typescript.md) | 最强的应用/工具 SDK 接触面 | Viem + Wagmi 覆盖、状态查询、Tempo txs、代币、AMM 池、Wagmi vs Viem 指南、pre-T3 access-key 文档注意事项。 |
| Go SDK | [https://docs.tempo.xyz/sdk/go.md](https://docs.tempo.xyz/sdk/go.md) | 后端/客户端语言覆盖 | RPC 客户端、签名、密钥管理、Tempo tx、批量调用、费用赞助；安装 `tempo-go@v0.3.0`，Go 1.21+。 |
| Rust SDK | [https://docs.tempo.xyz/sdk/rust.md](https://docs.tempo.xyz/sdk/rust.md) | 系统/Rust 覆盖 | `tempo-alloy` 与 Alloy `TempoNetwork`；查询、发送 Tempo txs、代币和 AMM 管理。 |
| Python SDK | [https://docs.tempo.xyz/sdk/python.md](https://docs.tempo.xyz/sdk/python.md) | 脚本/后端覆盖 | `pytempo`，web3.py 扩展，TempoTransaction，fee token，批量调用，2D nonces，费用赞助，有效期窗口。 |
| Foundry SDK | [https://docs.tempo.xyz/sdk/foundry.md](https://docs.tempo.xyz/sdk/foundry.md) | 智能合约工作流 | 上游 Foundry 支持，`tempo = true`，`hardfork = "tempo:T3"`，部署/验证，自定义 fee token，批量，零值规则。 |
| Accounts SDK 概览 | [https://docs.tempo.xyz/accounts.md](https://docs.tempo.xyz/accounts.md) | 账户架构 | Accounts SDK 是应用与签名适配器之间的 EIP-1193 provider/router；Tempo Wallet 与域绑定 passkeys；Wagmi 集成。 |
| Provider API | [https://docs.tempo.xyz/accounts/api/provider.md](https://docs.tempo.xyz/accounts/api/provider.md) | 直接的 provider 行为 | `Provider.create()`，默认 `dialog()` 适配器，`authorizeAccessKey`，fee payer，MPP 支持。 |
| Tempo Wallet 连接器 | [https://docs.tempo.xyz/accounts/wagmi/tempoWallet.md](https://docs.tempo.xyz/accounts/wagmi/tempoWallet.md) | 应用集成 | 由 Tempo Wallet dialog 支撑的 Wagmi 连接器，access key 认证，dialog，fee payer，host 选项。 |
| WebAuthn 连接器 | [https://docs.tempo.xyz/accounts/wagmi/webAuthn.md](https://docs.tempo.xyz/accounts/wagmi/webAuthn.md) | Passkey 集成 | 由 WebAuthn 适配器支撑的 Wagmi 连接器，auth URL/ceremony，access key 认证，fee payer。 |
| Relay handler | [https://docs.tempo.xyz/accounts/server/handler.relay.md](https://docs.tempo.xyz/accounts/server/handler.relay.md) | 服务端 DX | 钱包感知增强、赞助、自动兑换、最优 fee token、余额差异、require-funds 元数据。 |
| CLI 概览 | [https://docs.tempo.xyz/cli.md](https://docs.tempo.xyz/cli.md) | CLI 接触面 | `tempo wallet`、`tempo request`、`tempo node`、`tempo download`、`--help`、`--describe`、`--toon-output`。 |
| Wallet CLI | [https://docs.tempo.xyz/cli/wallet.md](https://docs.tempo.xyz/cli/wallet.md) | 终端钱包流程 | 浏览器认证、余额、access keys、充值、服务发现、sessions、转账。 |
| Request CLI | [https://docs.tempo.xyz/cli/request.md](https://docs.tempo.xyz/cli/request.md) | MPP 客户端 | 类 curl 的付费 HTTP 客户端，402 challenge 处理，dry-run，JSON/body/header 标志，TOON 输出。 |
| Agent 指南 | [https://docs.tempo.xyz/wallet/use-with-agents.md](https://docs.tempo.xyz/wallet/use-with-agents.md) | Agent 就绪性 | 自动安装技能，支持的 skill-enabled agents 包括 Codex，TOON 输出，服务发现，dry-run，作用域 access keys。 |
| 集成 Tempo | [https://docs.tempo.xyz/quickstart/integrate-tempo.md](https://docs.tempo.xyz/quickstart/integrate-tempo.md) | 上手流程 | EVM 兼容入口，连接钱包/网络，账户，支付，发行，DEX，节点/协议路径。 |
| 连接详情 | [https://docs.tempo.xyz/quickstart/connection-details.md](https://docs.tempo.xyz/quickstart/connection-details.md) | 网络配置 | 主网/测试网 RPC，chain IDs，USD 货币符号，钱包占位符警告。 |
| 水龙头 | [https://docs.tempo.xyz/quickstart/faucet.md](https://docs.tempo.xyz/quickstart/faucet.md) | 首次获取资金 | 水龙头 UI/API/RPC 路径及 pathUSD/AlphaUSD/BetaUSD/ThetaUSD 测试资产。 |
| 合约验证 | [https://docs.tempo.xyz/quickstart/verify-contracts.md](https://docs.tempo.xyz/quickstart/verify-contracts.md) | 部署 DX | 位于 `contracts.tempo.xyz` 的 Sourcify 兼容验证器，Foundry 和 Hardhat 流程。 |
| 代币列表 | [https://docs.tempo.xyz/quickstart/tokenlist.md](https://docs.tempo.xyz/quickstart/tokenlist.md) | 代币元数据 DX | Uniswap Token Lists 兼容 API 及 PR 流程。 |
| Mantle 快速访问 | [https://docs.mantle.xyz/network/for-developers/quick-access.md](https://docs.mantle.xyz/network/for-developers/quick-access.md) | Mantle DX 对比 | RPC、chain IDs、MNT 符号、bridge/faucet/token list、工具列表。 |
| Mantle 开发框架 | [https://docs.mantle.xyz/network/for-developers/resources-and-tooling/development-framework.md](https://docs.mantle.xyz/network/for-developers/resources-and-tooling/development-framework.md) | Mantle 工具对比 | 基于 optimism-sdk fork 的 Mantle SDK，Mantle Viem，Hardhat，Foundry，Thirdweb。 |
| Mantle API | [https://docs.mantle.xyz/network/for-developers/resources-and-tooling/mantle-api.md](https://docs.mantle.xyz/network/for-developers/resources-and-tooling/mantle-api.md) | Mantle RPC 对比 | Ethereum JSON-RPC API，自定义方法，不支持的 `eth_getAccounts` / `eth_sendTransaction`。 |
| Mantle 账户抽象 | [https://docs.mantle.xyz/network/for-developers/resources-and-tooling/account-abstraction.md](https://docs.mantle.xyz/network/for-developers/resources-and-tooling/account-abstraction.md) | Mantle 账户 UX 对比 | AA 主要通过第三方 Etherspot 和 Particle 记录。 |

## 详细发现

### SDK 功能覆盖矩阵

| 功能 / 语言 | TypeScript / Viem + Wagmi | Go | Rust | Python | Foundry |
| -- | -- | -- | -- | -- | -- |
| 官方文档页 | 有。[来源](https://docs.tempo.xyz/sdk/typescript.md) | 有。[来源](https://docs.tempo.xyz/sdk/go.md) | 有。[来源](https://docs.tempo.xyz/sdk/rust.md) | 有。[来源](https://docs.tempo.xyz/sdk/python.md) | 有。[来源](https://docs.tempo.xyz/sdk/foundry.md) |
| 主要受众 | 应用、钱包、库、工具、服务器、通过 Wagmi/Viem 分层的脚本。[来源](https://docs.tempo.xyz/sdk/typescript.md) | 需要 RPC、签名、密钥管理的后端客户端和服务。[来源](https://docs.tempo.xyz/sdk/go.md) | 使用 `TempoNetwork` 的 Rust/Alloy 开发者。[来源](https://docs.tempo.xyz/sdk/rust.md) | Python/web3.py 脚本和后端应用。[来源](https://docs.tempo.xyz/sdk/python.md) | Solidity 智能合约构建/测试/部署/验证工作流。[来源](https://docs.tempo.xyz/sdk/foundry.md) |
| Tempo Transactions | 作为常见操作覆盖。[来源](https://docs.tempo.xyz/sdk/typescript.md) | Builder 示例发送 Tempo tx。[来源](https://docs.tempo.xyz/sdk/go.md) | 文档说明支持发送 Tempo txs，但示例较少。[来源](https://docs.tempo.xyz/sdk/rust.md) | `TempoTransaction.create/sign/send_raw_transaction`。[来源](https://docs.tempo.xyz/sdk/python.md) | 原生 Foundry 支持 Tempo 协议功能和 tx 工作流。[来源](https://docs.tempo.xyz/sdk/foundry.md) |
| Fee token 选择 | 通过 Viem actions 和 Tempo SDK 范围覆盖。[来源](https://docs.tempo.xyz/sdk/typescript.md) | [待验证] 文档暗示费用赞助和 tx builder，但在抓取的部分中明确的 fee-token 示例不太明显。[来源](https://docs.tempo.xyz/sdk/go.md) | [待验证] 文档说明支持代币/AMM 管理，但明确的 fee-token 示例极少。[来源](https://docs.tempo.xyz/sdk/rust.md) | 明确的 `fee_token=ALPHA_USD` 示例。[来源](https://docs.tempo.xyz/sdk/python.md) | `--tempo.fee-token` 部署/脚本示例。[来源](https://docs.tempo.xyz/sdk/foundry.md) |
| 批量调用 | 在概览中支持。[来源](https://docs.tempo.xyz/protocol/transactions.md) | 文档列出批量调用并展示 `AddCall` builder 模式。[来源](https://docs.tempo.xyz/sdk/go.md) | [待验证] Tempo tx 模型支持，但 Rust 文档较稀疏。[来源](https://docs.tempo.xyz/sdk/rust.md) | 明确的多调用示例。[来源](https://docs.tempo.xyz/sdk/python.md) | `--batch` 示例和批量交易规则。[来源](https://docs.tempo.xyz/sdk/foundry.md) |
| 费用赞助 | 由 Tempo tx 设计支持。[来源](https://docs.tempo.xyz/protocol/transactions/spec-tempo-transaction.md) | 文档列出费用赞助。[来源](https://docs.tempo.xyz/sdk/go.md) | [待验证] 在抓取的 Rust 示例中未明确展示。[来源](https://docs.tempo.xyz/sdk/rust.md) | 明确的 fee-payer 签名示例。[来源](https://docs.tempo.xyz/sdk/python.md) | 通过 Tempo 协议功能支持；应用层赞助在 Accounts relay 中覆盖更好。[来源](https://docs.tempo.xyz/sdk/foundry.md)；[来源](https://docs.tempo.xyz/accounts/server/handler.relay.md) |
| 2D / 并行 nonces | 由 Tempo tx 规范覆盖，TS 生态可能通过 Viem 实现；直接的页面片段未展示完整示例。[来源](https://docs.tempo.xyz/protocol/transactions/spec-tempo-transaction.md)；[来源](https://docs.tempo.xyz/sdk/typescript.md) | [待验证] 在抓取的 Go 示例中未确认。[来源](https://docs.tempo.xyz/sdk/go.md) | [待验证] 在抓取的 Rust 示例中未确认。[来源](https://docs.tempo.xyz/sdk/rust.md) | 明确的并行 nonce-key 示例。[来源](https://docs.tempo.xyz/sdk/python.md) | 文档列出 Foundry 工作流中的 2D nonce 和过期 nonce 支持。[来源](https://docs.tempo.xyz/sdk/foundry.md) |
| 合约开发 | 通过 TS 脚本/应用，非主要合约工具。[来源](https://docs.tempo.xyz/sdk/typescript.md) | 仅客户端。[来源](https://docs.tempo.xyz/sdk/go.md) | 仅客户端。[来源](https://docs.tempo.xyz/sdk/rust.md) | 仅客户端。[来源](https://docs.tempo.xyz/sdk/python.md) | 最强：`forge`、`cast`、`anvil`、`chisel`，部署、验证、自定义 fee token、批量。[来源](https://docs.tempo.xyz/sdk/foundry.md) |
| 覆盖置信度 | 文档显示高。 | 文档显示中。 | 文档显示中低，因为示例较少。 | 文档显示高。 | 文档显示高。 |

### Accounts SDK 覆盖

- Accounts SDK 是一个 TypeScript 库，供应用程序和钱包在 Tempo 上创建、管理和与账户交互；在架构上，它是应用程序与签名适配器之间的路由器，暴露为 EIP-1193 Provider。[来源：Accounts SDK](https://docs.tempo.xyz/accounts.md)
- 官方适配器区分了两类：通用 Tempo Wallet（通过 iframe 或弹窗将签名委托给 `wallet.tempo.xyz`）和域绑定 passkeys（应用/钱包直接处理 WebAuthn ceremony）。[来源：Accounts SDK](https://docs.tempo.xyz/accounts.md)
- 文档建议大多数应用使用 Tempo Wallet，因为它提供统一的账户体验，内置 onramp、access keys 和交易编排；域绑定 passkeys 定位于直接管理 passkeys 的应用。[来源：Accounts SDK](https://docs.tempo.xyz/accounts.md)
- `Provider.create()` 默认使用 `dialog()`，支持原始 JSON-RPC `request`，暴露 Viem 客户端访问器，并接受 `authorizeAccessKey`、支持链、`feePayer`、MPP 和存储的选项。[来源：Provider API](https://docs.tempo.xyz/accounts/api/provider.md)
- Wagmi 连接器同时覆盖 Tempo Wallet dialog 集成和 WebAuthn passkey 账户，各自带有 access-key 和 fee-payer 选项。[来源：tempoWallet connector](https://docs.tempo.xyz/accounts/wagmi/tempoWallet.md)；[来源：webAuthn connector](https://docs.tempo.xyz/accounts/wagmi/webAuthn.md)
- `Handler.relay` 是重要的服务端 DX 层：它代理 RPC 请求并进行钱包感知增强，包括 fee-token 解析、基于模拟的余额差异、条件赞助、自动兑换、最优 fee token 和 require-funds 元数据。[来源：Handler.relay](https://docs.tempo.xyz/accounts/server/handler.relay.md)

### CLI、钱包与 Agent 工具

- `tempo` 二进制文件涵盖 `tempo wallet`、`tempo request` 和 `tempo node` / `tempo download`；所有命令支持 `--help`、`--describe` JSON schemas 以及 `-t` / `--toon-output`（紧凑机器可读输出）。[来源：Tempo CLI](https://docs.tempo.xyz/cli.md)
- `tempo wallet` 处理浏览器认证进入 Tempo Wallet、余额、access keys、充值、转账、MPP 服务发现和支付 sessions。[来源：Wallet CLI](https://docs.tempo.xyz/cli/wallet.md)
- `tempo request` 是一个类 curl 的客户端，通过读取 challenge、签名/提交支付、然后用凭证重试来处理 MPP 402 协商；还支持 `--dry-run`、JSON body、headers 和 TOON 输出。[来源：Request CLI](https://docs.tempo.xyz/cli/request.md)
- Agent 指南表示，安装会在支持 skill-enabled 的 agents（包括 Claude Code、Amp、Codex 及类似环境）中自动安装 `tempo-wallet` 和 `tempo-request` 技能。[来源：Use with Agents](https://docs.tempo.xyz/wallet/use-with-agents.md)
- 围绕 TOON 输出、服务发现、dry-run 支付预览和作用域 access keys/消费控制，Agent 就绪设计有明确文档。[来源：Use with Agents](https://docs.tempo.xyz/wallet/use-with-agents.md)

### 文档架构与上手流程

- Tempo 暴露 `https://docs.tempo.xyz/llms.txt` 作为紧凑的官方站点地图，涵盖 Learn、Quickstart、Guides、Protocol、SDKs、Accounts、CLI、Wallet 和 APIs 的文档页。[来源：llms.txt](https://docs.tempo.xyz/llms.txt)
- 快速上手路径从 EVM 兼容性和网络连接开始，然后将开发者引导至钱包支持、账户、支付、发行、稳定币交换、节点运行和协议规范。[来源：Integrate Tempo](https://docs.tempo.xyz/quickstart/integrate-tempo.md)
- 钱包和客户端的网络配置简明：Tempo 主网使用 chain ID `4217`，RPC `https://rpc.tempo.xyz`，WebSocket `wss://rpc.tempo.xyz`，浏览器 `https://explore.tempo.xyz`，货币 `USD`；Moderato 测试网使用 chain ID `42431`。[来源：Connection Details](https://docs.tempo.xyz/quickstart/connection-details.md)
- 水龙头支持 UI 充值、API 充值和 `tempo_fundAddress` RPC，在测试网上分发 pathUSD、AlphaUSD、BetaUSD 和 ThetaUSD。[来源：Faucet](https://docs.tempo.xyz/quickstart/faucet.md)
- 合约验证在 `https://contracts.tempo.xyz` 与 Sourcify 兼容，并为 Foundry、Hardhat 和 API 流程提供文档。[来源：Contract Verification](https://docs.tempo.xyz/quickstart/verify-contracts.md)
- Tempo 的代币列表与 Uniswap Token Lists 兼容，提供 `/list/{chain_id}`、资产、链图标和代币图标端点，以及基于 PR 的代币上线流程。[来源：Token List](https://docs.tempo.xyz/quickstart/tokenlist.md)

### Mantle 开发者工具与文档对比

- Mantle 快速访问提供标准 EVM 链上手数据：主网 RPC `https://rpc.mantle.xyz`、WebSocket、chain ID `5000`、代币符号 `MNT`、浏览器、bridge、推荐 Solidity 版本、wrapped MNT 地址、测试网水龙头和代币列表。[来源：Mantle Quick Access](https://docs.mantle.xyz/network/for-developers/quick-access.md)
- Mantle 的开发者框架文档将 Mantle SDK 列为 `optimism-sdk` 的 fork（用于存取款），将 Mantle Viem 列为扩展包，以及第三方 Hardhat、Foundry 和 Thirdweb 支持。[来源：Mantle Development Framework](https://docs.mantle.xyz/network/for-developers/resources-and-tooling/development-framework.md)
- Mantle API 文档说明 Mantle 共享 Ethereum JSON-RPC API 实现，新增了自定义的 `eth_getBlockRange` 和 `rollup_getInfo`，并出于安全原因在节点上屏蔽了 `eth_getAccounts` / `eth_sendTransaction`。[来源：Mantle API](https://docs.mantle.xyz/network/for-developers/resources-and-tooling/mantle-api.md)
- Mantle 的账户抽象文档主要面向合作伙伴/教程，将 Etherspot 和 Particle Network 作为 AA 路径，而非记录原生 Accounts SDK 等效物。[来源：Mantle Account Abstraction](https://docs.mantle.xyz/network/for-developers/resources-and-tooling/account-abstraction.md)
- Mantle 文档也暴露了 `llms.txt` 端点，但在本次评估中，Tempo 的文档在 AI agent 集成方面更深，因为 CLI 和钱包文档明确包含了 Codex/agent 设置、JSON schemas、TOON 输出、dry-run 支付和作用域消费控制。[来源：Mantle llms.txt](https://docs.mantle.xyz/llms.txt)；[来源：Tempo CLI](https://docs.tempo.xyz/cli.md)；[来源：Use with Agents](https://docs.tempo.xyz/wallet/use-with-agents.md)

## Tempo 设计精髓

Tempo 将 DevEx 视为协议产品的一部分：文档不仅解释一条链；它们将无原生代币费用、Tempo Transactions、passkey 账户、稳定币支付、费用赞助和 MPP 打包进 SDK、钱包、CLI 和 agent 工作流中。结果是一个分层的 DX 堆栈：Viem/Wagmi 用于 Web 应用，Accounts SDK 用于签名/账户编排，Foundry 用于合约，各语言 SDK 用于客户端，CLI 用于终端和 agents，docs `.md` 页面用于机器摄取。[来源：TypeScript SDKs](https://docs.tempo.xyz/sdk/typescript.md)；[来源：Accounts SDK](https://docs.tempo.xyz/accounts.md)；[来源：Foundry for Tempo](https://docs.tempo.xyz/sdk/foundry.md)；[来源：Tempo CLI](https://docs.tempo.xyz/cli.md)

对 Mantle 最重要的设计洞察是：Tempo 不将其非标准 EVM 行为留作脚注。它为钱包开发者提供检查清单，暴露官方代币元数据，通过多种途径为用户提供测试稳定币，提供 Sourcify 兼容的验证，并将 agent 支付流程作为一等公民。[来源：Wallet Integration](https://docs.tempo.xyz/quickstart/wallet-developers.md)；[来源：Token List](https://docs.tempo.xyz/quickstart/tokenlist.md)；[来源：Faucet](https://docs.tempo.xyz/quickstart/faucet.md)；[来源：Use with Agents](https://docs.tempo.xyz/wallet/use-with-agents.md)

## EVM / Mantle 启示

Mantle 不应盲目复制 Tempo 的协议特定 SDK 接口，因为 Mantle 的核心兼容性问题不同：Mantle 保持 MNT 原生 gas/value 语义和基本符合 Ethereum JSON-RPC，而 Tempo 移除了原生代币假设，因此需要更重的账户/费用/钱包抽象层。[来源：Mantle Quick Access](https://docs.mantle.xyz/network/for-developers/quick-access.md)；[来源：Mantle API](https://docs.mantle.xyz/network/for-developers/resources-and-tooling/mantle-api.md)；[来源：Tempo EVM Differences](https://docs.tempo.xyz/quickstart/evm-compatibility.md)

Mantle 可以以较低协议风险采纳的模式：

- AI 可读的文档入口和稳定的 `.md` 页面，因为两个生态系统现在都暴露了 `llms.txt`，但 Tempo 更明确地将 AI 文档与 CLI/支付工作流连接起来。[来源：Tempo llms.txt](https://docs.tempo.xyz/llms.txt)；[来源：Mantle llms.txt](https://docs.mantle.xyz/llms.txt)；[来源：Use with Agents](https://docs.tempo.xyz/wallet/use-with-agents.md)
- Agent 安全的 CLI 约定，如 JSON 命令 schemas、紧凑机器输出、dry-run 预览和作用域消费/权限，适配到 Mantle 自身的 bridge/API/AA 工作流。[来源：Tempo CLI](https://docs.tempo.xyz/cli.md)；[来源：Use with Agents](https://docs.tempo.xyz/wallet/use-with-agents.md)
- 更清晰的第一方账户/AA 抽象层，如果 Mantle 希望减少对合作伙伴特定上手路径的依赖；当前 Mantle AA 文档主要指向 Etherspot 和 Particle 教程。[来源：Mantle Account Abstraction](https://docs.mantle.xyz/network/for-developers/resources-and-tooling/account-abstraction.md)
- 围绕 Mantle 特定的 rollup 费用估算、不支持的 RPC 方法和 bridge/最终性 UX，提供更有主见的钱包/开发者检查清单，类比 Tempo 的钱包检查清单。[来源：Mantle API](https://docs.mantle.xyz/network/for-developers/resources-and-tooling/mantle-api.md)；[来源：Wallet Integration](https://docs.tempo.xyz/quickstart/wallet-developers.md)

## 待解问题 / 待验证事项

- [待验证] SDK 包质量未经过安装包、编译示例或发送测试网交易的实际测试。覆盖率评级仅基于官方文档和源代码形态。[来源：Tempo SDKs](https://docs.tempo.xyz/sdk.md)
- [待验证] TypeScript 文档明确警告，Accounts SDK 和钱包 RPC 文档仍描述的是旧版 pre-T3 access-key 请求格式；post-T3 access-key 集成应使用协议规范或 T3 兼容的 Viem，直到文档更新。[来源：TypeScript SDKs](https://docs.tempo.xyz/sdk/typescript.md)
- [待验证] Rust SDK 的成熟度仅凭文档难以判断，因为官方页面确认了 Alloy 集成，但提供的示例少于 TypeScript、Python、Go 或 Foundry。[来源：Rust SDK](https://docs.tempo.xyz/sdk/rust.md)
- [待验证] Mantle 的 SDK 状态应在实际操作中重新测试后再做最终建议；官方文档标识了 Mantle SDK 和 Mantle Viem，但本次评估未安装或运行它们。[来源：Mantle Development Framework](https://docs.mantle.xyz/network/for-developers/resources-and-tooling/development-framework.md)
- [待验证] Mantle `llms.txt` 存在，但 AI 文档质量应通过 agent 导航/测试任务来评估，而不仅仅是端点是否存在。[来源：Mantle llms.txt](https://docs.mantle.xyz/llms.txt)

## 对 WHI-315 / WHI-316 的输入

- WHI-315 应在第一方账户/支付/agent DX 方面给 Tempo 比 Mantle 更高的评分，但不应将其视为通用 EVM 优势；这源于 Tempo 的协议特定稳定币支付设计。[来源：Accounts SDK](https://docs.tempo.xyz/accounts.md)；[来源：Use with Agents](https://docs.tempo.xyz/wallet/use-with-agents.md)；[来源：Mantle Account Abstraction](https://docs.mantle.xyz/network/for-developers/resources-and-tooling/account-abstraction.md)
- WHI-315 应区分 Mantle 的 rollup SDK 需求与 Tempo 的支付 SDK 需求：Mantle SDK 专注于存取款和 Mantle Viem，而 Tempo SDKs 专注于 Tempo Transactions、fee tokens、passkey/账户流程和稳定币操作。[来源：Mantle Development Framework](https://docs.mantle.xyz/network/for-developers/resources-and-tooling/development-framework.md)；[来源：Tempo SDKs](https://docs.tempo.xyz/sdk.md)；[来源：Tempo Transactions](https://docs.tempo.xyz/protocol/transactions.md)
- WHI-316 应将 Tempo 的钱包检查清单和 CLI/agent 约定作为 Mantle 可适配的具体 DX 模式：机器可读的 CLI schemas、dry-run 模式、作用域密钥/预算、更好的 tokenlist/faucet/docs 流程，以及明确的钱包注意事项检查清单。[来源：Tempo CLI](https://docs.tempo.xyz/cli.md)；[来源：Wallet Integration](https://docs.tempo.xyz/quickstart/wallet-developers.md)；[来源：Token List](https://docs.tempo.xyz/quickstart/tokenlist.md)
- 最终报告应包含测试建议：在做出强有力的生产就绪声明之前，针对 TypeScript、Foundry、Python、Go、Rust、Accounts SDK、Tempo CLI、Mantle SDK 和 Mantle Viem 进行实际的 TTHW 基准测试。[来源：Tempo SDKs](https://docs.tempo.xyz/sdk.md)；[来源：Mantle Development Framework](https://docs.mantle.xyz/network/for-developers/resources-and-tooling/development-framework.md)
- 最需要升级的文档缺口是 Tempo pre-T3 access-key 警告，因为它位于 Accounts SDK 和钱包 RPC 用户采用 access keys 的关键路径上。[来源：TypeScript SDKs](https://docs.tempo.xyz/sdk/typescript.md)
