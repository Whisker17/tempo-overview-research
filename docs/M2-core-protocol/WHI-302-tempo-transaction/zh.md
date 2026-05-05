# [章节] Tempo Transaction 类型与原生 Account Abstraction

## 执行摘要

Tempo Transactions 是一种协议原生的 Account Abstraction 设计：Tempo 将手续费赞助、批量调用、WebAuthn/P256 签名、定时有效窗口、Access Key 以及可并发/到期 nonce 直接纳入一种 EIP-2718 transaction 类型，而非将其叠加在 ERC-4337 EntryPoint、bundler、Paymaster 或应用专属智能账户之上。

本研究范围中最重要的纠正是：当前 Tempo 文档和源码将 Tempo Transactions 标识为类型 `0x76`；Ethereum transaction 类型 `0x04` 是标准 EIP-7702，而 Tempo 将 7702 风格的授权作为其自有 transaction 格式中的一个字段携带。

## 主要发现

* Tempo Transactions 目前被规范并实现为 EIP-2718 transaction 类型，类型字节为 `0x76`，而非 Ethereum 类型 `0x04`；`0x04` 之所以相关，是因为 Tempo 同样支持 EIP-7702 风格的授权列表。\[来源：[https://docs.tempo.xyz/protocol/transactions/spec-tempo-transaction.md](https://docs.tempo.xyz/protocol/transactions/spec-tempo-transaction.md)；[https://raw.githubusercontent.com/tempoxyz/tempo/main/crates/primitives/src/transaction/tempo_transaction.rs](https://raw.githubusercontent.com/tempoxyz/tempo/main/crates/primitives/src/transaction/tempo_transaction.rs)\]
* 核心 transaction 字段包括 EIP-1559 手续费字段，以及 Tempo 专属字段：`fee_token`、`calls`、`nonce_key`、`nonce`、`valid_before`、`valid_after`、`fee_payer_signature`、`key_authorization`，以及 `tempo_authorization_list`/`aaAuthorizationList`。\[来源：同上\]
* 手续费赞助通过赞助方签名（`fee_payer_signature`）表示，协议对其进行验证；Tempo 自身的对比文档指出，这消除了原生 Tempo Transactions 对 ERC-4337 Paymaster 合约、EntryPoint 流程或 bundler 基础设施的需求。\[来源：[https://docs.tempo.xyz/protocol/transactions/eip-4337.md](https://docs.tempo.xyz/protocol/transactions/eip-4337.md)\]
* Tempo 原生支持 secp256k1、P256 和 WebAuthn 签名，P256/WebAuthn 地址由 `keccak256(pub_key_x || pub_key_y)[12:32]` 派生，无需自定义验证合约即可实现 passkey 风格的账户。\[来源：[https://docs.tempo.xyz/guide/use-accounts/webauthn-p256-signatures.md](https://docs.tempo.xyz/guide/use-accounts/webauthn-p256-signatures.md)；[https://docs.tempo.xyz/protocol/transactions/spec-tempo-transaction.md](https://docs.tempo.xyz/protocol/transactions/spec-tempo-transaction.md)\]
* 原生批量执行通过 transaction 中的 `calls` 数组实现；多个调用以原子方式执行，源码级验证要求调用列表非空、合约创建受限，且 EIP-7702 授权列表不能与 `CREATE` 调用组合使用。\[来源：同上\]
* TIP-1009 到期 nonce 使用 `nonceKey = uint256.max`、`nonce = 0`，并要求 `validBefore` 在 30 秒最大窗口内；重放保护基于 transaction hash 加到期时间，允许同一发送方的并发 transaction 无需改变顺序 nonce 状态。\[来源：[https://tips.sh/1009](https://tips.sh/1009)；[https://docs.tempo.xyz/protocol/tips/tip-1009.md](https://docs.tempo.xyz/protocol/tips/tip-1009.md)\]
* Tempo 的 EIP-4337 兼容性独立于原生 Tempo Transactions：文档表示部署了 ERC-4337 EntryPoint 以兼容工具链，但推荐使用原生 Tempo Transactions 以获得更简单的集成和更低的 gas 成本。\[来源：[https://docs.tempo.xyz/protocol/transactions/eip-4337.md](https://docs.tempo.xyz/protocol/transactions/eip-4337.md)\]
* Linear issue 引用了一篇标题为"Account Abstraction on Tempo"、日期为 2026-03-12 的博客，但本次检索中官方博客索引未暴露该文章；应将该来源标记为 `[NEEDS VERIFICATION]` 而非证据。\[来源：[https://tempo.xyz/blog](https://tempo.xyz/blog)\]

## 技术深度解析

### Tempo Transaction 架构

```mermaid
flowchart TD
  App["应用 / 钱包 / SDK"] --> Build["构建 Tempo Transaction"]
  Build --> Fields["EIP-1559 手续费 + fee_token + calls + nonce_key/nonce + 有效窗口"]
  Build --> Sig["发送方签名：secp256k1 / P256 / WebAuthn / Keychain"]
  Build --> Sponsor{"是否有手续费赞助方？"}
  Sponsor -- 是 --> FeeSig["对赞助方 hash 的 fee_payer_signature"]
  Sponsor -- 否 --> SenderPays["发送方自付手续费"]
  Sig --> Pool["Tempo tx pool 验证"]
  FeeSig --> Pool
  SenderPays --> Pool
  Pool --> Validate["协议验证：签名、nonce 模式、有效窗口、手续费支付方余额"]
  Validate --> Keychain{"key_authorization / access key？"}
  Keychain -- 是 --> AK["AccountKeychain 预编译验证密钥、到期时间、范围、限额"]
  Keychain -- 否 --> Execute
  AK --> Execute["原子执行 calls 数组"]
  Execute --> Fee["按所选 TIP-20 / 稳定币手续费路径扣除费用"]
  Fee --> Receipt["收据 / 状态转换"]
```

### 字段级对比：Tempo Tx 与标准 EVM Tx

| 字段 / 能力 | Tempo Transaction | 标准 EVM Transaction |
| -- | -- | -- |
| EIP-2718 类型 | 当前 Tempo 源码中为 `0x76` | Legacy `0x00`、EIP-2930 `0x01`、EIP-1559 `0x02`、EIP-7702 `0x04` |
| 手续费模型 | EIP-1559 手续费字段加可选 `fee_token` 偏好 | 原生 gas token 手续费模型；无 transaction 级别的稳定币手续费 token 偏好 |
| 调用 | `calls: Vec<Call>`；单笔 transaction 中包含多个操作 | 每笔 transaction 仅有单个 `to`/`value`/`data` 操作 |
| 批量原子性 | 原生：transaction 中的调用作为一个原子批次执行 | 需要合约级批量处理或智能账户逻辑 |
| 签名方案 | secp256k1、P256、WebAuthn、Keychain 封装 | 普通 Ethereum transaction 仅支持 secp256k1 |
| 手续费赞助 | `fee_payer_signature`；赞助方由协议恢复并收费 | 非原生；通常通过 ERC-4337 Paymasters 或 relayer 实现 |
| Nonce 模型 | `nonce_key` + `nonce` 构成 2D nonce；TIP-1009 到期 nonce 模式通过 `nonceKey = uint256.max` 实现 | 单一顺序账户 nonce，EIP-4337 的账户级 nonce 机制除外 |
| 定时有效性 | `valid_before` 和 `valid_after` 字段 | 普通 transaction 不原生支持 |
| Access Key | 可选的 `key_authorization` 和 AccountKeychain 预编译 | 需要智能账户/session key 合约或钱包专属基础设施 |
| EIP-7702 兼容性 | 带有 Tempo 签名支持的 `tempo_authorization_list`/`aaAuthorizationList` | 类型 `0x04` set-code transaction，采用标准 Ethereum 签名假设 |

### 功能对比：Tempo Tx vs ERC-4337 vs EIP-7702

| 功能 | Tempo Transactions | ERC-4337 | EIP-7702 |
| -- | -- | -- | -- |
| AA 所在位置 | 协议 transaction 类型 | 使用 UserOperation、bundler、EntryPoint、智能账户、可选 Paymaster 的上层系统 | 协议级 EOA 委托给合约代码 |
| 是否需要 bundler | 原生 Tempo Tx 不需要 | 需要 | 无专用 4337 bundler，但应用仍需委托合约逻辑 |
| 是否需要 EntryPoint | 原生 Tempo Tx 不需要 | 需要 | 不需要 |
| 手续费赞助 | 原生赞助方签名和协议手续费扣除 | Paymaster 合约 + bundler/EntryPoint 流程 | 可通过委托合约/应用逻辑实现，EIP-7702 本身不原生支持 |
| 批量调用 | 原生 `calls` 数组 | 智能账户 calldata / 账户实现 | 通过委托合约逻辑 |
| 替代签名 | 原生支持 secp256k1、P256、WebAuthn | 账户合约定义验证；passkey 需要智能账户支持 | Ethereum 授权为 secp256k1；Tempo 在其自有 tx 格式内扩展授权签名 |
| 定时有效性 | 原生 `validAfter`/`validBefore` | 验证数据可在账户/paymaster 层面包含有效窗口 | 非 EIP-7702 原生功能 |
| 并发提交 | 2D nonce 和 TIP-1009 到期 nonce | 智能账户 nonce 设计；UserOperation mempool 规则 | 非原生功能 |
| 在 Tempo 上的兼容角色 | 首选原生路径 | 根据 Tempo 文档支持，用于现有工具链兼容 | 作为 Tempo Tx 内的 `aa_authorization_list` 语义支持 |

### 编码与验证说明

当前 Rust 源码定义了 `TEMPO_TX_TYPE_ID: u8 = 0x76`、`FEE_PAYER_SIGNATURE_MAGIC_BYTE: u8 = 0x78`、签名类型常量、`TEMPO_EXPIRING_NONCE_KEY = U256::MAX` 以及 `TEMPO_EXPIRING_NONCE_MAX_EXPIRY_SECS = 30`。`TempoTransaction` 结构体与规范对齐：EIP-1559 字段、`fee_token`、`calls`、`access_list`、`nonce_key`、`nonce`、`fee_payer_signature`、`valid_before`、`valid_after`、`key_authorization` 以及 `tempo_authorization_list`。

源码验证路径揭示了文档之外的一个细节：calls 列表不能为空；只有第一个调用可以是 `CREATE`；后续调用必须是普通调用；当存在 Tempo 7702 风格授权列表时，`CREATE` 会被拒绝。这使得原生批量处理具有表达力，同时在 EIP-7702 语义上仍有边界约束。

### 签名方案与用户引导

Tempo 的签名模型为 EOA 提供了多种原生身份验证路径。secp256k1 保留了普通 Ethereum 钱包的兼容性。P256 和 WebAuthn 允许账户通过平台 passkey、Face ID、Touch ID、硬件安全密钥或 WebCrypto 风格的密钥进行身份验证。P256 和 WebAuthn 使用相同的公钥坐标地址派生方式，因此同一密钥对在两种签名形式下映射到相同的账户地址。

用户引导意义重大，但需谨慎表述：Tempo 可以将 passkey 优先的引导流程作为协议支持的 EOA 流程，而 ERC-4337 通常通过智能账户验证合约和相关基础设施实现 passkey。这是经过验证的架构差异；产品转化影响属于推断，需单独衡量。

### 手续费赞助

Tempo 的手续费赞助与 ERC-4337 Paymaster 看起来截然不同。Transaction 携带手续费支付方签名；协议验证发送方签名和赞助方签名，恢复手续费支付方，检查手续费支付，并向赞助方收费。在 ERC-4337 中，赞助通常意味着 Paymaster 合约通过 EntryPoint 参与 `validatePaymasterUserOp`/`postOp`，而 UserOperation 必须由 bundler 收集并提交。

关于 WHI-315/316 的命名说明：WHI-302 提示中提到 `fee_payer`，但当前源码/规范证据指向 `fee_payer_signature` 作为 transaction 字段；手续费支付方地址由赞助方签名恢复。除非另一规范版本另有说明，否则任何明确的 `fee_payer` 地址字段声明均应标记为 `[NEEDS VERIFICATION]`。

### 批量调用

Tempo 将批量处理直接以 `calls` 的形式嵌入 transaction。文档将其描述为原子执行：若一个操作失败，整个批次回滚。与 ERC-4337 和 EIP-7702 相比，Tempo 的独特之处不仅在于批量处理成为可能，更在于批量处理是 transaction 载荷的一等公民，而非智能账户 calldata 或委托合约代码中的惯例。

### 并行执行与到期 Nonce

Tempo 有两种相关的 nonce 设计：

* 2D nonce：`nonce_key` 加 `nonce`，其中 key `0` 是协议 nonce，用户 key 可代表独立的 nonce 流。
* TIP-1009 到期 nonce：`nonceKey = uint256.max`、`nonce = 0`，并要求 `validBefore`。这类 transaction 使用 transaction hash 重放保护和已见 hash 的循环缓冲区，而非递增普通 nonce 状态。

TIP-1009 将有效窗口上限定为 30 秒，重放缓冲区大小为 300,000 条，文档注明为 10,000 TPS 乘以 30 秒。该 TIP 还声明不变量 E7：同一发送方的多个并发 transaction 可在同一区块中执行。这是 WHI-302 范围内"单账户并行提交"最清晰的协议级答案。

### 对 Mantle 参考价值的评估

Tempo 对 Mantle 研究的价值，与其说是可直接采用的实现，不如说是原生 AA 原语的参考架构。它展示了当链直接改变 transaction 类型、tx pool 验证、签名验证、nonce 处理、手续费赞助以及账户密钥授权时，Account Abstraction 的面貌。

对 Mantle 而言，参考价值取决于目标是兼容性还是产品级用户体验。若目标是与现有 Ethereum AA 生态系统兼容，ERC-4337 和 EIP-7702 仍是自然选择。若目标是以最少中间件实现 Stripe/金融科技风格的支付体验，Tempo 展示了更为集成的设计。Mantle 的确切可行性为 `[NEEDS VERIFICATION]`，因为本次检索未验证 Mantle 当前的 AA 部署面、EntryPoint 版本、支持的 bundler、Paymaster 或 sequencer/客户端修改路线图。

## Mantle 相关性说明

### Tempo 原生 AA 与 Mantle EIP-4337 支持对比

\[NEEDS VERIFICATION\] 本次检索未从 Mantle 官方页面直接验证 Mantle 特定的 EIP-4337 支持。本次检索的 Mantle 官方文档将 Mantle 定位为 EVM 兼容的扩展解决方案，但未在搜索中暴露可直接引用的 Mantle EIP-4337 页面。

假设 Mantle 的 AA 面遵循标准 ERC-4337，对比如下：

| 主题 | Tempo 原生 AA | 基于标准 ERC-4337 假设的 Mantle |
| -- | -- | -- |
| 用户对象 | 真实协议 transaction | 提交至 alt mempool/bundler 的 UserOperation |
| 执行协调者 | 协议验证/执行 | EntryPoint 合约 |
| 赞助 | 原生赞助方签名 | Paymaster 合约及存款/质押流程 |
| 批量处理 | Transaction `calls` 数组 | 智能账户执行 calldata |
| Passkey | 原生 P256/WebAuthn 签名支持 | 智能账户验证逻辑或钱包提供商支持 |
| Nonce 并发 | 2D nonce 和 TIP-1009 到期 nonce | 智能账户 nonce 设计和 bundler 策略 |
| 运营层级 | 原生 AA 所需的强制移动部件更少 | Bundler、EntryPoint、account factory、paymaster 技术栈 |

### Mantle 采用类似原生 AA 需要什么？

Mantle 至少需要评估以下各层的变更：

* Transaction 格式：添加或采用新的类型化 transaction，携带批量调用、替代签名、赞助方签名、有效窗口、密钥授权和 nonce 模式。
* Sequencer / tx pool：在纳入前验证 P256/WebAuthn 签名、赞助方签名、到期 nonce、有效窗口、余额检查和重放状态。
* 执行引擎：实现原子调用数组执行语义，并集成 access key/keychain 强制执行。
* 手续费系统：若产品目标包含稳定币手续费体验，则支持 transaction 级别的 fee token 偏好或赞助方手续费收取。
* 预编译 / 系统合约：实现类 AccountKeychain 的存储和检查、到期 nonce 重放存储，以及可能的签名验证预编译。
* RPC / 钱包 / SDK：暴露构建器、签名器、账户派生、手续费支付方签名、批量调用用户体验和错误语义。
* 索引器 / 浏览器 / 审计：解析新的 transaction 信封，暴露赞助方、调用、密钥授权和 nonce 模式。
* 治理与兼容性：决定是将 Ethereum 兼容性作为主要约束，还是优先考虑原生用户体验而非精确的 L1 transaction 等效性。

\[NEEDS VERIFICATION\] 确切的 Mantle 工程路径取决于 Mantle 当前的客户端技术栈、v2 路线图以及任何已部署的 Account Abstraction 基础设施。

### WHI-315 / WHI-316 说明

* WHI-315 不应在未纠正类型标签的情况下将"Tempo Type 4"与"Mantle EIP-4337"进行比较：Tempo Tx 是 `0x76`；Ethereum `0x04` 是 EIP-7702。
* WHI-315 应将"原生协议 AA"与"ERC-4337 兼容性"分开讨论。Tempo 支持 ERC-4337 兼容性，但 WHI-302 的重要发现是 Tempo 的主要 AA 路径绕过了 4337 基础设施。
* WHI-316 在撰写声明前应验证 Mantle 的实际 AA 技术栈：EntryPoint 地址/版本、bundler、paymaster、account factory、钱包提供商及生产状态。
* WHI-316 应将 Mantle 采用类 Tempo 的 AA 视为协议/客户端变更，而非仅仅是智能合约集成。

## 来源注册表

| \# | URL | 描述 | 提取的关键数据 |
| -- | -- | -- | -- |
| 1 | [https://docs.tempo.xyz/llms.txt](https://docs.tempo.xyz/llms.txt) | Tempo 官方文档索引 | 确认了 Tempo Transactions、TIP、AccountKeychain、EIP-4337、EIP-7702、WebAuthn/P256 的相关文档页面和规范 `.md` 路径 |
| 2 | [https://docs.tempo.xyz/protocol/transactions/spec-tempo-transaction.md](https://docs.tempo.xyz/protocol/transactions/spec-tempo-transaction.md) | Tempo Transaction 官方规范 | EIP-2718 transaction 类型、字段集、签名方案、gas 成本、nonce 模型、手续费赞助、批量处理、有效窗口 |
| 3 | [https://raw.githubusercontent.com/tempoxyz/tempo/main/crates/primitives/src/transaction/tempo_transaction.rs](https://raw.githubusercontent.com/tempoxyz/tempo/main/crates/primitives/src/transaction/tempo_transaction.rs) | Tempo 节点源码 | 验证了 `TEMPO_TX_TYPE_ID = 0x76`、签名常量、`TempoTransaction` 结构体、字段名称/顺序、验证规则 |
| 4 | [https://docs.tempo.xyz/protocol/transactions/eip-4337.md](https://docs.tempo.xyz/protocol/transactions/eip-4337.md) | Tempo 与 ERC-4337 官方对比 | 原生 Tempo 功能与 bundler/EntryPoint/Paymaster 架构对比；注意 ERC-4337 EntryPoint 为兼容目的而存在 |
| 5 | [https://docs.tempo.xyz/protocol/transactions/eip-7702.md](https://docs.tempo.xyz/protocol/transactions/eip-7702.md) | Tempo 与 EIP-7702 官方对比 | `aa_authorization_list` 语义；Tempo 以 P256/WebAuthn 及原生赞助/批量/调度扩展了 7702 风格委托 |
| 6 | [https://docs.tempo.xyz/protocol/transactions/AccountKeychain.md](https://docs.tempo.xyz/protocol/transactions/AccountKeychain.md) | AccountKeychain 预编译官方规范 | 根密钥/access key 层级、到期时间、消费限额、调用范围、密钥授权行为 |
| 7 | [https://docs.tempo.xyz/guide/use-accounts/webauthn-p256-signatures.md](https://docs.tempo.xyz/guide/use-accounts/webauthn-p256-signatures.md) | WebAuthn/P256 官方指南 | 支持的签名类型、P256/WebAuthn 地址派生、passkey 引导含义 |
| 8 | [https://tips.sh/1009](https://tips.sh/1009) | TIP-1009 规范页面 | 到期 nonce 摘要/规范、`uint256.max` nonce key、30 秒到期窗口、重放保护、gas 成本、不变量 |
| 9 | [https://docs.tempo.xyz/protocol/tips/tip-1009.md](https://docs.tempo.xyz/protocol/tips/tip-1009.md) | TIP-1009 官方文档镜像 | 与 TIP 注册表相同，用作文档引用和交叉验证 |
| 10 | [https://docs.tempo.xyz/guide/tempo-transaction.md](https://docs.tempo.xyz/guide/tempo-transaction.md) | 官方集成指南 | Tempo Transactions 的推荐用法及支持的 SDK 面 |
| 11 | [https://docs.tempo.xyz/learn/tempo/modern-transactions](https://docs.tempo.xyz/learn/tempo/modern-transactions) | 官方学习页面 | 高层 AA 框架：智能账户/Account Abstraction、passkey、批量处理、赞助、调度 |
| 12 | [https://tempo.xyz/blog/tempo-transactions](https://tempo.xyz/blog/tempo-transactions) | 官方博客：介绍 Tempo Transactions | 产品背景：稳定币手续费、并发 transaction、手续费赞助、定时支付、passkey、薪资/支出/订阅用例 |
| 13 | [https://tempo.xyz/blog](https://tempo.xyz/blog) | 官方博客索引 | 验证了当前博客列表；本次未找到日期为 2026-03-12 的"Account Abstraction on Tempo" |
| 14 | [https://eips.ethereum.org/EIPS/eip-4337](https://eips.ethereum.org/EIPS/eip-4337) | ERC-4337 官方 EIP | UserOperation、EntryPoint、Bundler、Paymaster 对比基线 |
| 15 | [https://eips.ethereum.org/EIPS/eip-7702](https://eips.ethereum.org/EIPS/eip-7702) | 官方 EIP-7702 | 标准 EOA 委托对比基线 |
| 16 | [https://docs.mantle.xyz/network](https://docs.mantle.xyz/network) | Mantle 官方概述 | 本次仅验证了 Mantle 的通用 EVM 兼容扩展架构；未在此处找到 Mantle EIP-4337 官方细节 |

## 置信度评估

* 已验证 — Tempo Transaction 类型为 `0x76`，基于官方规范/源码。
* 已验证 — 当前源码字段名称包含 `fee_payer_signature`，而非显式的 `fee_payer` 地址字段。
* 已验证 — Tempo 支持 secp256k1、P256 和 WebAuthn 签名，P256/WebAuthn 地址由公钥坐标派生。
* 已验证 — Tempo 原生手续费赞助避免了原生 Tempo Transactions 对 ERC-4337 Paymaster/EntryPoint/bundler 的需求。
* 已验证 — Tempo 原生批量处理使用 `calls` 数组，具有原子执行语义和源码级验证约束。
* 已验证 — TIP-1009 到期 nonce 使用 `nonceKey = uint256.max`、`nonce = 0`、必需的 `validBefore`、最大 30 秒窗口和 tx hash 重放保护。
* 已验证 — Tempo 文档表明 ERC-4337 EntryPoint 兼容性存在，而原生 Tempo Transactions 被推荐用于更简单/低成本的集成。
* 推断 — Passkey 支持应能降低相较于助记词或合约钱包流程的引导摩擦；架构支持这一点，但转化/用户成功影响需要产品数据。
* 推断 — Mantle 采用类 Tempo 的原生 AA 需要协议/客户端/tx pool/RPC/索引器的变更，而不仅仅是智能合约。
* 不确定 — Mantle 当前的 ERC-4337 生产面、EntryPoint 版本/地址、bundler/paymaster 提供商以及钱包生态系统支持未从 Mantle 官方来源验证（本次 WHI-302 检索）。
* 不确定 — issue 中列出的日期为 2026-03-12 的"Account Abstraction on Tempo"博客在当前官方博客索引/搜索中未找到，应标记为 `[NEEDS VERIFICATION]`。

## 待解问题

* \[NEEDS VERIFICATION\] 是否存在日期为 2026-03-12 的官方"Account Abstraction on Tempo"博客文章？若存在，是否未发布、已移动、已重命名，或未纳入公开博客索引？
* \[NEEDS VERIFICATION\] Mantle 当前的官方 ERC-4337 支持面：EntryPoint 版本/地址、bundler、paymaster、account factory、钱包提供商及生产状态是什么？
* \[NEEDS VERIFICATION\] Mantle 是否有原生 AA 或 EIP-7702 路线图，可将对比从"标准 ERC-4337 假设"转变为协议/客户端层面的计划？
* \[NEEDS VERIFICATION\] 对于手续费赞助，下游对比应仅使用 `fee_payer_signature`，还是存在重新引入显式 `fee_payer` 字段的新规范/版本？
* \[NEEDS VERIFICATION\] TIP-1009 在重放缓冲区驱逐收费、容量大小和 tx hash 计算规范方面存在待解问题；WHI-317 应决定是否将其作为协议成熟度风险还是底层实现细节来呈现。
* \[NEEDS VERIFICATION\] Tempo 的 30 秒到期 nonce 窗口是否适用于跨地区、移动端或拥塞支付流程，需要在协议规范之外进行运营验证。
