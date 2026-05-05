# [章节] Tempo Zones — 私有执行环境

## 第一节：执行摘要

理解 Tempo Zones 最好的方式，是将其视为附着于 Tempo Mainnet 的私有 validium 式执行环境：它将 zone 内的活动保留在公链之外，同时通过主网合约锚定资金、状态承诺以及提款结算。核心权衡是明确的：用户获得企业友好的隐私性和互操作性，但需要信任 zone 排序器/运营方来保障隐私、活跃性、排序和数据可用性，而有效性证明则防范无效状态转换。对于下游策略工作而言，最重要的注意事项是：Tempo 官方证明页面表示 zone prover 尚未上线，因此目前关于证明的结论描述的是规划中的架构，而非经过生产验证的系统。

## 第二节：核心发现

* Tempo Zones 目前处于早期阶段，仅限测试网；官方文档警告应预期破坏性变更，不得在生产环境中使用 Zones。\[来源：[https://docs.tempo.xyz/protocol/zones.md](https://docs.tempo.xyz/protocol/zones.md)\]
* 一个 Tempo Zone 是一条独立的 Tempo 链/私有 validium，拥有自己的排序器，且不会在 Tempo Mainnet 上发布任何 zone 交易数据；排序器向主网提交状态承诺和证明。\[来源：[https://docs.tempo.xyz/protocol/zones/architecture.md](https://docs.tempo.xyz/protocol/zones/architecture.md)\]
* Zone Portal 是权威的主网桥接/结算合约：负责锁定存款、追踪已证明的批次以及处理提款。\[来源：[https://docs.tempo.xyz/protocol/zones/architecture.md](https://docs.tempo.xyz/protocol/zones/architecture.md)\]
* 隐私模型依赖排序器信任，而非来自运营方的密码学隐私：排序器可以看到 zone 的交易、余额和关系，可以暂停、审查或重排序交易，但有效性证明旨在防止盗窃或伪造状态转换。\[来源：[https://docs.tempo.xyz/protocol/zones/architecture.md](https://docs.tempo.xyz/protocol/zones/architecture.md)\]
* Tempo 采用双层隐私模型：执行层限制使 TIP-20 的 `balanceOf` 和 `allowance` 保持私有，而 RPC 层限制则阻止原始存储读取、完整区块交易访问、内存池观察和跨账户查询。\[来源：[https://docs.tempo.xyz/protocol/zones/accounts.md](https://docs.tempo.xyz/protocol/zones/accounts.md)；[https://docs.tempo.xyz/protocol/zones/rpc.md](https://docs.tempo.xyz/protocol/zones/rpc.md)\]
* 存款可用排序器的 secp256k1 加密密钥对 zone 接收方和备注进行加密；代币、发送方和金额在 Tempo Mainnet 上仍然公开，因为 portal 必须托管资金并进行核算。\[来源：[https://docs.tempo.xyz/protocol/zones/bridging.md](https://docs.tempo.xyz/protocol/zones/bridging.md)\]
* 提款通过 `senderTag = keccak256(abi.encodePacked(sender, txHash))` 保护发送方隐私；用户可通过揭示盲化 `txHash` 进行选择性披露，`encryptedSender` 可向另一个 zone 排序器自动化披露。\[来源：[https://docs.tempo.xyz/protocol/zones/bridging.md](https://docs.tempo.xyz/protocol/zones/bridging.md)\]
* 可组合提款允许提款通过 `ZoneMessenger` 调用 Tempo Mainnet 合约；失败的转账/回调会将资金弹回 zone，从而不会阻塞提款队列。\[来源：[https://docs.tempo.xyz/protocol/zones/bridging.md](https://docs.tempo.xyz/protocol/zones/bridging.md)；[https://github.com/tempoxyz/zones/blob/main/specs/ref-impls/src/zone/ZonePortal.sol](https://github.com/tempoxyz/zones/blob/main/specs/ref-impls/src/zone/ZonePortal.sol)\]
* Zone 证明计划围绕纯 Rust 状态转换函数构建，可在 SP1 ZKVM 和 SGX/TDX TEE 模式下运行，但官方证明页面明确指出 zone prover 尚未上线。\[来源：[https://docs.tempo.xyz/protocol/zones/proving.md](https://docs.tempo.xyz/protocol/zones/proving.md)\]
* Zones 将所有面向用户的 TIP-20 转账/授权操作固定为 100,000 gas，以消除基于 gas 的存储状态旁路通道；通过 `CREATE`/`CREATE2` 进行的合约创建目前已禁用。\[来源：[https://docs.tempo.xyz/protocol/zones/execution.md](https://docs.tempo.xyz/protocol/zones/execution.md)\]
* 代币合规是一项首要设计约束：TIP-20 发行方通过 TIP-403 制定的策略会在各 zone 中镜像/执行，主网上的发行方策略变更会影响 zone 的提款/存款。\[来源：[https://docs.tempo.xyz/protocol/zones.md](https://docs.tempo.xyz/protocol/zones.md)；[https://docs.tempo.xyz/protocol/tip403/spec.md](https://docs.tempo.xyz/protocol/tip403/spec.md)\]
* 官方博客将 Zones 定位为面向薪资发放、财库管理、结算和代币化存款的企业隐私解决方案，同时保持对 Tempo Mainnet 流动性和基础设施的访问能力。\[来源：[https://tempo.xyz/blog/privacy-on-tempo](https://tempo.xyz/blog/privacy-on-tempo)\]

## 第三节：技术深入分析

### 3.1 Tempo Zone 是什么

Tempo Zone 是附着于 Tempo Mainnet 的私有执行环境。从架构上看，它更类似于 L2 validium，而非普通应用合约：zone 作为一条独立链运行，拥有自己的 EIP-155 链 ID、自己的排序器、自己的私有状态，以及部署在 zone 内部的系统合约。与将交易数据发布到基础层的 rollup 不同，官方文档称不会在 Tempo Mainnet 上发布任何 zone 数据；主网只能看到承诺、证明/认证、存款、提款和桥接侧元数据。\[来源：[https://docs.tempo.xyz/protocol/zones/architecture.md](https://docs.tempo.xyz/protocol/zones/architecture.md)\]

这赋予了 Zones 两个同时并存的用途：

* 隐私性：余额、交易、历史记录和关系对公开观察者和普通 RPC 用户不可见。
* 水平扩展：每个新 zone 增加独立的区块空间，而不会拥塞 Tempo Mainnet。\[来源：[https://tempo.xyz/blog/introducing-tempo-zones](https://tempo.xyz/blog/introducing-tempo-zones)\]

不可回避的权衡是：排序器/运营方能看到 zone 的活动，并被信任来保障隐私、包容性、排序、活跃性和数据可用性。有效性证明解决的是正确性问题，而非运营方保密性或审查问题。\[来源：[https://docs.tempo.xyz/protocol/zones/architecture.md](https://docs.tempo.xyz/protocol/zones/architecture.md)\]

### 3.2 Tempo Zones 技术架构图

```mermaid
flowchart LR
  User["User / wallet"]

  subgraph Mainnet["Tempo Mainnet"]
    ZF["ZoneFactory"]
    ZP["ZonePortal\nlocks funds, verifies batches, queues withdrawals"]
    ZM["ZoneMessenger\ncallback execution"]
    DEX["Tempo Stablecoin DEX"]
    TIP403["TIP-403 policy registry"]
  end

  subgraph Zone["Tempo Zone chain"]
    Seq["Zone sequencer/operator"]
    TS["TempoState\nmainnet view"]
    ZI["ZoneInbox\ndeposit processing"]
    ZO["ZoneOutbox\nwithdrawal requests"]
    ZC["ZoneConfig"]
    PT["Private TIP-20 tokens"]
  end

  User -->|deposit TIP-20| ZP
  ZP -->|deposit queue events| Seq
  Seq -->|advanceTempo| TS
  Seq -->|mint credited funds| ZI
  ZI --> PT
  User -->|private tx via scoped RPC| Seq
  Seq -->|private execution| PT
  User -->|withdraw request| ZO
  Seq -->|submitBatch proof / attestation| ZP
  ZP -->|process withdrawal| ZM
  ZM -->|optional callback| DEX
  DEX -->|optional deposit to another zone| ZP
  TIP403 -->|policy reads mirrored into zone proofs| TS
```

### 3.3 主要合约与数据流

主网侧：

* `ZoneFactory` 以确定性地址部署 Zone Portal 和 Zone Messenger 合约。\[来源：[https://docs.tempo.xyz/protocol/zones/architecture.md](https://docs.tempo.xyz/protocol/zones/architecture.md)\]
* `ZonePortal` 是桥接和结算中心：负责锁定存款、验证证明提交、追踪存款/提款队列并处理提款。\[来源：[https://docs.tempo.xyz/protocol/zones/architecture.md](https://docs.tempo.xyz/protocol/zones/architecture.md)\]
* `ZoneMessenger` 执行提款回调，使提款可以原子性地与主网合约交互。如果回调执行失败，提款流程可以失败而不阻塞队列。\[来源：[https://docs.tempo.xyz/protocol/zones/bridging.md](https://docs.tempo.xyz/protocol/zones/bridging.md)\]

Zone 侧：

* `TempoState` 存储 zone 对已终结的 Tempo Mainnet 状态的视图。
* `ZoneInbox` 处理来自主网 portal 的存款，并在 zone 侧铸造代币。
* `ZoneOutbox` 销毁 zone 侧代币，并记录提款请求。
* `ZoneConfig` 从主网状态读取排序器和代币注册表配置。

源代码库的参考实现与这些高层合约相匹配：`ZonePortal.sol` 包含 `depositEncrypted`、`processWithdrawal`、`submitBatch`、代币启用/暂停控制以及排序器加密密钥管理；`PrivateZoneToken.sol` 实现余额/授权限制以及固定 gas 的转账/授权包装器。\[来源：[https://github.com/tempoxyz/zones/blob/main/specs/ref-impls/src/zone/ZonePortal.sol](https://github.com/tempoxyz/zones/blob/main/specs/ref-impls/src/zone/ZonePortal.sol)；[https://github.com/tempoxyz/zones/blob/main/specs/ref-impls/src/zone/PrivateZoneToken.sol](https://github.com/tempoxyz/zones/blob/main/specs/ref-impls/src/zone/PrivateZoneToken.sol)\]

### 3.4 隐私模型分析

#### 优势

* 公开观察者、区块浏览器和索引器无法看到 zone 内部的余额、转账、交易历史或交易对手方。\[来源：[https://docs.tempo.xyz/protocol/zones.md](https://docs.tempo.xyz/protocol/zones.md)\]
* 合约层隐私通过普通 TIP-20 读取方法阻止链上泄露：`balanceOf(account)` 仅对 `account` 或排序器成功；`allowance(owner, spender)` 仅对 owner、spender 或排序器成功。\[来源：[https://docs.tempo.xyz/protocol/zones/accounts.md](https://docs.tempo.xyz/protocol/zones/accounts.md)\]
* RPC 层隐私阻止存储探测、完整交易区块视图、内存池观察、未授权的交易/收据查找，以及与已认证账户无关的日志。\[来源：[https://docs.tempo.xyz/protocol/zones/rpc.md](https://docs.tempo.xyz/protocol/zones/rpc.md)\]
* 时序保护要求在授权检查前获取数据的限定方法具有至少 100 毫秒的最低响应时间，以减少存在性探测旁路通道。\[来源：[https://docs.tempo.xyz/protocol/zones/rpc.md](https://docs.tempo.xyz/protocol/zones/rpc.md)\]
* 通过对面向用户的 TIP-20 转账和授权固定 100,000 gas 定价，减少了基于 gas 的旁路通道。\[来源：[https://docs.tempo.xyz/protocol/zones/execution.md](https://docs.tempo.xyz/protocol/zones/execution.md)\]
* 加密存款在主网上隐藏了接收方和备注，提款发送方标签则对公共主网观察者隐藏了 zone 发送方。\[来源：[https://docs.tempo.xyz/protocol/zones/bridging.md](https://docs.tempo.xyz/protocol/zones/bridging.md)\]

#### 局限性

* 排序器的隐私依赖信任，而非技术隐藏：运营方可以看到所有 zone 活动。\[来源：[https://docs.tempo.xyz/protocol/zones/architecture.md](https://docs.tempo.xyz/protocol/zones/architecture.md)\]
* 排序器的活跃性和包容性依赖信任：排序器可以暂停、审查或重排序。\[来源：[https://docs.tempo.xyz/protocol/zones/architecture.md](https://docs.tempo.xyz/protocol/zones/architecture.md)\]
* 数据可用性依赖排序器：官方架构文档称，如果没有排序器，重建 zone 状态是不可能的。\[来源：[https://docs.tempo.xyz/protocol/zones/architecture.md](https://docs.tempo.xyz/protocol/zones/architecture.md)\]
* 存款会在 Tempo Mainnet 上暴露代币、发送方和金额；提款会暴露资金离开了某个 zone；博客还提到，通过主网路由的 zone 间转账会暴露金额/来源 zone/目标 zone。\[来源：[https://docs.tempo.xyz/protocol/zones/bridging.md](https://docs.tempo.xyz/protocol/zones/bridging.md)；[https://tempo.xyz/blog/introducing-tempo-zones](https://tempo.xyz/blog/introducing-tempo-zones)\]
* 证明系统尚未上线，因此当前实现风险无法视为已解决。\[来源：[https://docs.tempo.xyz/protocol/zones/proving.md](https://docs.tempo.xyz/protocol/zones/proving.md)\]

### 3.5 账户与 RPC 访问控制

Tempo 明确表示，执行层隐私和 RPC 层隐私都是必需的。仅有执行层隐私可以被原始存储读取所绕过；仅有 RPC 层隐私可以被读取并返回其他用户状态的合约所绕过。\[来源：[https://docs.tempo.xyz/protocol/zones/accounts.md](https://docs.tempo.xyz/protocol/zones/accounts.md)\]

RPC 请求需要由调用方的 Tempo 账户密钥签名的短期授权令牌。令牌包含 `TempoZoneRPC` 域分隔符、规范版本、zone ID、链 ID、签发时间戳和过期时间戳；源代码确认了这种打包令牌结构和验证方式。\[来源：[https://docs.tempo.xyz/protocol/zones/rpc.md](https://docs.tempo.xyz/protocol/zones/rpc.md)；[https://github.com/tempoxyz/zones/blob/main/crates/rpc/src/auth/token.rs](https://github.com/tempoxyz/zones/blob/main/crates/rpc/src/auth/token.rs)\]

API 设计有意保守：

* 跨账户余额/nonce/交易查询返回虚拟值或 null，而非显式的存在性泄漏。
* 原始状态和 debug/admin/txpool API 仅供排序器使用或已禁用。
* 日志仅过滤出涉及已认证账户的 TIP-20 事件。
* 区块头通过省略交易并将 `logsBloom` 置零进行脱敏。

### 3.6 桥接机制

存款：

1. 用户在 Tempo Mainnet 的 `ZonePortal` 中存入受支持的 TIP-20。
2. Portal 验证代币可用性、扣除存款手续费、锁定资金，并将存款追加到队列。
3. 排序器观察主网存款事件，并通过 `ZoneInbox.advanceTempo()` 在 zone 内处理它们。
4. 批次证明验证必须确认存款处理的正确性。\[来源：[https://docs.tempo.xyz/protocol/zones/bridging.md](https://docs.tempo.xyz/protocol/zones/bridging.md)\]

加密存款用密文替换 `(to, memo)`。公开桥接数据仍为代币、发送方和金额。排序器发布带有持有证明的 secp256k1 加密密钥，用户使用 ECIES/AES-256-GCM 对 zone 接收方/备注进行加密。`ZonePortal.sol` 参考实现在将加密存款入队之前，会验证密钥索引、临时公钥、密文大小、手续费和代币状态。\[来源：[https://docs.tempo.xyz/protocol/zones/bridging.md](https://docs.tempo.xyz/protocol/zones/bridging.md)；[https://github.com/tempoxyz/zones/blob/main/specs/ref-impls/src/zone/ZonePortal.sol](https://github.com/tempoxyz/zones/blob/main/specs/ref-impls/src/zone/ZonePortal.sol)\]

提款：

1. 用户通过 `ZoneOutbox` 销毁 zone 侧资金，并指定主网接收方、可选回调和备用接收方。
2. 排序器最终确定提款批次，并通过 `ZonePortal.submitBatch` 提交证明/认证。
3. 排序器在 Tempo Mainnet 上处理最旧队列槽位的提款。
4. 失败的提款从队列中弹出，并为 `fallbackRecipient` 重新存入同一 zone。\[来源：[https://docs.tempo.xyz/protocol/zones/bridging.md](https://docs.tempo.xyz/protocol/zones/bridging.md)\]

### 3.7 可组合提款流程图

```mermaid
sequenceDiagram
  participant U as User in Zone A
  participant ZA as Zone A Outbox
  participant S as Zone Sequencer
  participant P as Zone A Portal on Tempo Mainnet
  participant M as ZoneMessenger
  participant D as Mainnet Stablecoin DEX / Target Contract
  participant ZB as Zone B Portal

  U->>ZA: Burn zone token + request withdrawal(callbackData, fallbackRecipient)
  S->>ZA: finalizeWithdrawalBatch()
  S->>P: submitBatch(proof or TEE attestation)
  P->>P: verify transition + enqueue withdrawals
  S->>P: processWithdrawal(next withdrawal)
  alt Simple withdrawal
    P->>U: Transfer token on mainnet recipient
  else Callback withdrawal
    P->>M: relayMessage(token, senderTag, target, amount, gasLimit, callbackData)
    M->>D: transferFrom(portal, target, amount) + onWithdrawalReceived(...)
    D->>ZB: Optional swap result deposit into Zone B
  end
  alt Transfer/callback fails
    P->>P: enqueue bounce-back deposit for fallbackRecipient
  end
```

这一流程是核心互操作性理念：一个 zone 可以私密提款，在主网流动性上进行兑换，然后存入另一个 zone，而无需向公共观察者暴露原始 zone 地址。主要注意事项是，zone 运营方和桥接元数据仍然比公众看到更多信息。\[来源：[https://docs.tempo.xyz/protocol/zones/bridging.md](https://docs.tempo.xyz/protocol/zones/bridging.md)；[https://tempo.xyz/blog/introducing-tempo-zones](https://tempo.xyz/blog/introducing-tempo-zones)\]

### 3.8 证明系统

官方文档描述了通过有效性证明进行结算，但也警告 prover 尚未上线。计划中的 prover 实现了一个 `no_std` Rust 状态转换函数，可在 SP1 ZKVM 或 SGX/TDX 等 TEE 内运行。\[来源：[https://docs.tempo.xyz/protocol/zones/proving.md](https://docs.tempo.xyz/protocol/zones/proving.md)\]

批次提交包含：

* zone 提交的 Tempo 区块号。
* 用于祖先模式的可选近期 Tempo 区块号。
* zone 区块哈希转换。
* 存款队列转换。
* 提款队列哈希。
* 验证器配置。
* 证明或 TEE 认证。

验证器检查区块哈希转换、Tempo 状态承诺、锚定区块哈希、提款批次数据、存款处理以及排序器受益方。祖先证明的设计目的是防止非活跃 zone 在其提交的 Tempo 区块超出 EIP-2935 近期区块哈希窗口时陷入卡死。\[来源：[https://docs.tempo.xyz/protocol/zones/proving.md](https://docs.tempo.xyz/protocol/zones/proving.md)\]

风险说明：由于 prover 尚未上线，任何对比矩阵都应将设计层面的安全属性与已部署的安全属性区分开来。\[来源：[https://docs.tempo.xyz/protocol/zones/proving.md](https://docs.tempo.xyz/protocol/zones/proving.md)\]

### 3.9 执行环境与 gas 机制

每笔 zone 交易都包含一个 `feeToken`；任何已启用的 USD TIP-20 代币均可支付 zone gas，排序器直接接受已启用的代币，无需 Fee AMM。存款收取 `FIXED_DEPOSIT_GAS × zoneGasRate`，其中 `FIXED_DEPOSIT_GAS = 100,000`；提款收取 `gasLimit × tempoGasRate`。\[来源：[https://docs.tempo.xyz/protocol/zones/execution.md](https://docs.tempo.xyz/protocol/zones/execution.md)\]

所有面向用户的 TIP-20 转账和授权操作的 gas 精确固定为 100,000，以避免存储状态泄漏。合约创建目前已禁用，每个 zone 运行一组固定的系统合约/预部署合约。代币使用与其 Tempo Mainnet 对应合约相同的地址；`ZoneInbox` 在存款时铸造，`ZoneOutbox` 在提款时销毁。\[来源：[https://docs.tempo.xyz/protocol/zones/execution.md](https://docs.tempo.xyz/protocol/zones/execution.md)\]

### 3.10 与 Aztec / ZKsync 隐私方案的对比

| 维度 | Tempo Zones | Aztec | ZKsync Prividium |
| -- | -- | -- | -- |
| 主要隐私模型 | 运营方信任型私有 validium；公开观察者/RPC 用户无法看到内部活动，但排序器可以。 | 密码学优先的隐私 L2，具有私有/公开状态和私有/公开执行；私有函数在客户端执行。 | 许可型 Validium 链，交易数据/状态保留在私有数据库的链下；零知识证明/状态根锚定到 Ethereum。 |
| 开发者模型 | Tempo/EVM 兼容的 zone，当前有限制，例如禁用 `CREATE`/`CREATE2` 和固定系统合约。 | 使用 [Aztec.nr/Noir](http://Aztec.nr/Noir) 和私有/公开函数注解的 Aztec 专用技术栈；不是即插即用的 EVM 隐私层。 | 具有 Proxy RPC、角色、权限和许可产品条款的 ZK Stack 企业部署模型。 |
| 运营方信任 | 对隐私、活跃性、排序和数据可用性高度依赖信任。 | 对排序器的隐私信任度较低（因为私有函数在用户设备上执行，私有状态加密给用户），但公开执行仍使用排序器基础设施。 | 由许可链运营方进行高度操作控制；通过私有基础设施和 Proxy RPC 实施隐私和访问控制，证明/状态根发布到 Ethereum。 |
| 公开数据 | 主网可见存款/提款/证明/承诺；zone 内部数据不发布。 | Ethereum 根据 Aztec 协议设计接收 rollup 数据/证明；私有状态用 notes/nullifiers 表示，而非公开账户余额。 | 文档称仅状态根和 ZK 证明是公开的；交易输入、地址和 calldata 不公开，也不可从公开数据推断。 |
| 企业适配性 | 如果企业接受已知运营方能看到活动，则适配性强；针对稳定币流动性、合规性和主流用户体验进行了优化。 | 密码学隐私更强，但开发者/钱包/证明复杂度可能更高。 | 企业模式非常接近：私有许可 validium 配合 ZK 证明和许可访问；产品/许可和 ZK Stack 假设有所不同。 |

来源：Tempo Zones 文档和博客；Aztec 关于私有/公开状态和私有函数的文档；ZKsync Prividium 文档。\[来源：[https://docs.tempo.xyz/protocol/zones.md](https://docs.tempo.xyz/protocol/zones.md)；[https://tempo.xyz/blog/privacy-on-tempo](https://tempo.xyz/blog/privacy-on-tempo)；[https://docs.aztec.network/developers/docs/foundational-topics/state_management](https://docs.aztec.network/developers/docs/foundational-topics/state_management)；[https://docs.aztec.network/developers/docs/aztec-nr/framework-description/functions/how_to_define_functions](https://docs.aztec.network/developers/docs/aztec-nr/framework-description/functions/how_to_define_functions)；[https://docs.zksync.io/zk-stack/prividium/config/users](https://docs.zksync.io/zk-stack/prividium/config/users)；[https://docs.zksync.io/zk-stack/prividium/architecture](https://docs.zksync.io/zk-stack/prividium/architecture)\]

### 3.11 对 Mantle 参考价值的评估

只有当 Mantle 希望服务于公开交易可见性构成障碍的企业稳定币/支付工作流时，类 Zones 层才对 Mantle 具有战略相关性。这一需求假设\[需要核实\]。这一架构理念值得追踪，因为它将隐私、流动性访问和发行方策略执行整合为一个连贯的产品界面，而非将隐私视为独立的密码学功能。

对 Mantle 而言，最有价值的经验未必是"复制 Tempo Zones"，而是其关注点分离的思路：

* 公共结算和流动性保留在主链/L2 上。
* 私密业务工作流在隔离执行域中运行。
* Portal 合约负责托管、退出、证明和回调。
* RPC/访问控制是隐私边界的一部分，而非事后补充。
* 发行方/合规策略随代币一起传播。

"Mantle Zone"概念可能需要：Mantle 托管的 portal/结算合约、独立的私有执行链或应用链、排序器/运营方模型、有效性/TEE 认证验证器、接入 Mantle 流动性的桥接/路由器，以及发行方/合规框架。上述每个 Mantle 特定组件\[均需核实\]，尤其是 OP Stack 兼容性、可用的稳定币流动性路由、合规原语以及运营方/治理假设。

## 第四节：Mantle 相关性说明

### 企业级隐私是 Mantle 的战略需求吗？

\[需要核实\] 本研究支持以下观点：企业级隐私是 Tempo 目标支付工作流的战略需求，尤其是薪资发放、支付处理、代币化存款、财库管理和结算。但它并不能证明 Mantle 存在同样的需求。WHI-316 应验证 Mantle 的目标客户细分、稳定币支付雄心，以及公开交易可见性是否实际上阻碍了潜在客户。

如果 Mantle 正在寻求企业稳定币、财库或支付平台的采用\[需要核实\]，类 Zones 的隐私产品可能成为高杠杆的差异化优势。如果 Mantle 的近期战略是 DeFi/社区流动性而非受监管的企业流量\[需要核实\]，这可能比稳定币手续费支付、备注、虚拟地址、入金通道和流动性改进的优先级更低。

### "Mantle Zone"在架构上会是什么样子？

一个合理的 Mantle 适配方案如下所示，所有 Mantle 特定的可行性假设均标注\[需要核实\]：

* Mantle L2 上的 `MantleZonePortal` 托管白名单稳定币，追踪存款、证明/认证和提款。\[需要核实\]
* 私有执行链/应用链使用独立的链 ID、独立的排序器/运营方和限定范围的 RPC。\[需要核实\]
* Zone 侧代币合约在可能的情况下镜像标准 Mantle 代币地址，具有私有余额/授权语义。\[需要核实\]
* Mantle 上的验证器合约接受用于状态转换的 ZK 证明或 TEE 认证。\[需要核实\]
* 提款可在存入另一个类 zone 环境之前调用 Mantle 流动性场所或桥接路由器。\[需要核实\]
* 如果 Mantle 希望发行方定义的合规控制延伸到 zones 中，则需要一个等同于 TIP-403 的代币策略层。\[需要核实\]

### WHI-315 对比矩阵说明

* 将 Tempo Zones 作为私有 validium/应用链模型进行对比，而非普通 L2 rollup。
* 按观察者区分隐私保证：公开观察者 vs RPC 用户 vs zone 排序器/运营方 vs 代币发行方/监管机构。
* 将"prover 未上线"列为成熟度/风险行。
* 将数据可用性/运营方恢复列为主要缺陷行。
* 将可组合提款列为差异化互操作性功能，尤其是路由：Zone A -> 主网 DEX -> Zone B。
* 将代币策略镜像/TIP-403 作为功能的一部分，而非附注。

### WHI-316 战略建议说明

* 在验证企业需求之前，不要推荐 Mantle 隐私层。将需求标注为\[需要核实\]。
* 如果推荐隐私层，首先按优先级排列更简单的支付原语：稳定币手续费支付、转账备注、虚拟地址、稳定币入金和流动性/入金通道改进。
* 将 Tempo Zones 视为设计模式：私有执行域 + 公共流动性/结算 + 限定范围的 RPC + 发行方策略控制。
* Mantle 的近期建议可能是"开展企业隐私的探索/PoC"，而非"立即构建 Zones"，除非 WHI-318/319 证明了强劲的支付工作负载需求和流动性准备就绪。

## 第五节：来源注册表

| \# | URL | 描述 | 提取的关键数据 |
| -- | -- | -- | -- |
| 1 | [https://docs.tempo.xyz/llms.txt](https://docs.tempo.xyz/llms.txt) | 用于识别相关 Tempo 页面的官方文档索引。 | Zones 概述、架构、账户、桥接、执行、证明、RPC、TIP-20/TIP-403 页面。 |
| 2 | [https://docs.tempo.xyz/protocol/zones.md](https://docs.tempo.xyz/protocol/zones.md) | Tempo Zones 概述。 | 测试网/早期开发状态、私有执行环境、portal 托管、排序器信任、合规性、互操作性。 |
| 3 | [https://docs.tempo.xyz/protocol/zones/architecture.md](https://docs.tempo.xyz/protocol/zones/architecture.md) | Zones 架构规范。 | Validium 模型、主网不发布 zone 数据、合约架构、链 ID 派生、信任模型、DA/活跃性注意事项。 |
| 4 | [https://docs.tempo.xyz/protocol/zones/accounts.md](https://docs.tempo.xyz/protocol/zones/accounts.md) | 账户隐私规范。 | 合约层余额/授权限制，以及为何执行+RPC 隐私都是必需的。 |
| 5 | [https://docs.tempo.xyz/protocol/zones/rpc.md](https://docs.tempo.xyz/protocol/zones/rpc.md) | RPC 隐私规范。 | 认证令牌、方法限定、受限/禁用方法、时序旁路通道缓解、事件过滤。 |
| 6 | [https://docs.tempo.xyz/protocol/zones/bridging.md](https://docs.tempo.xyz/protocol/zones/bridging.md) | 存款/提款/可组合性规范。 | 加密存款、提款队列、可组合回调、弹回、发送方承诺。 |
| 7 | [https://docs.tempo.xyz/protocol/zones/proving.md](https://docs.tempo.xyz/protocol/zones/proving.md) | Zone 证明规范。 | Prover 未上线、批次字段、验证器接口、状态转换函数、ZKVM/TEE 模式、祖先证明。 |
| 8 | [https://docs.tempo.xyz/protocol/zones/execution.md](https://docs.tempo.xyz/protocol/zones/execution.md) | 执行和 gas 规范。 | 手续费代币机制、存款/提款手续费、TIP-20 用户操作固定 100,000 gas、禁用合约创建。 |
| 9 | [https://docs.tempo.xyz/protocol/tip403/spec.md](https://docs.tempo.xyz/protocol/tip403/spec.md) | TIP-403 策略注册表规范。 | 白名单/黑名单策略注册表、代币转账授权、发行方策略机制。 |
| 10 | [https://tips.sh/](https://tips.sh/) | 官方 Tempo Improvement Proposal 索引。 | TIP 状态概览；用于确认相关协议提案和当前测试网/主网/草案状态。 |
| 11 | [https://tips.sh/1011](https://tips.sh/1011) | TIP-1011 Access Key 权限。 | Access key 可携带消费/调用范围；与 RPC 认证/access key 假设相关。 |
| 12 | [https://tempo.xyz/blog/introducing-tempo-zones](https://tempo.xyz/blog/introducing-tempo-zones) | 官方 Zones 发布博客。 | EVM 兼容私有链、水平扩展、运营方信任、测试网可用性、FAQ 可见性/信任说明。 |
| 13 | [https://tempo.xyz/blog/privacy-on-tempo](https://tempo.xyz/blog/privacy-on-tempo) | 官方隐私战略博客。 | 企业用例、薪资发放示例、运营方/非托管框架、分阶段生产计划。 |
| 14 | [https://github.com/tempoxyz/zones](https://github.com/tempoxyz/zones) | 官方 Zones 源代码库。 | 节点、RPC、预编译和 Solidity 参考实现的公开源代码树。 |
| 15 | [https://github.com/tempoxyz/zones/blob/main/specs/ref-impls/src/zone/ZonePortal.sol](https://github.com/tempoxyz/zones/blob/main/specs/ref-impls/src/zone/ZonePortal.sol) | Zone Portal 参考合约。 | 加密存款密钥处理、processWithdrawal 弹回、submitBatch 验证流程。 |
| 16 | [https://github.com/tempoxyz/zones/blob/main/specs/ref-impls/src/zone/PrivateZoneToken.sol](https://github.com/tempoxyz/zones/blob/main/specs/ref-impls/src/zone/PrivateZoneToken.sol) | 私有代币参考合约。 | `balanceOf`/`allowance` 访问限制以及固定 gas 的转账/授权包装器。 |
| 17 | [https://github.com/tempoxyz/zones/blob/main/crates/rpc/src/auth/token.rs](https://github.com/tempoxyz/zones/blob/main/crates/rpc/src/auth/token.rs) | RPC 认证令牌源码。 | `TempoZoneRPC` 令牌字段、zone/链重放保护、签发/过期验证。 |
| 18 | [https://docs.tempo.xyz/learn/tempo/privacy.md](https://docs.tempo.xyz/learn/tempo/privacy.md) | Tempo 隐私概述。 | 选择性隐私定位，以及 Zones 作为锚定到 Tempo 的原生 validium 链。 |
| 19 | [https://docs.aztec.network/developers/docs/foundational-topics/state_management](https://docs.aztec.network/developers/docs/foundational-topics/state_management) | Aztec 官方文档。 | 混合公有/私有状态模型、加密私有状态。 |
| 20 | [https://docs.aztec.network/developers/docs/aztec-nr/framework-description/functions/how_to_define_functions](https://docs.aztec.network/developers/docs/aztec-nr/framework-description/functions/how_to_define_functions) | Aztec 官方文档。 | 私有函数在用户设备上执行；公开函数在排序器上执行。 |
| 21 | [https://docs.zksync.io/zk-stack/prividium/config/users](https://docs.zksync.io/zk-stack/prividium/config/users) | ZKsync Prividium 官方文档。 | 私有许可 Validium、敏感数据保留在公链外、ZK 证明/状态根在 Ethereum 上、许可产品。 |
| 22 | [https://docs.zksync.io/zk-stack/prividium/architecture](https://docs.zksync.io/zk-stack/prividium/architecture) | ZKsync Prividium 架构文档。 | 私有 ZKsync 链、自有排序器/prover、Proxy RPC、权限管理、通过 ZKsync Gateway 在 Ethereum 上最终确定。 |

## 第六节：可信度评估

* ✅ **已核实** — Tempo Zones 处于早期开发/仅限测试网阶段；这在官方文档中有直接说明。\[来源：[https://docs.tempo.xyz/protocol/zones.md](https://docs.tempo.xyz/protocol/zones.md)\]
* ✅ **已核实** — Zones 是具有独立排序器的私有 validium 式链，不在 Tempo Mainnet 上发布任何 zone 交易数据。\[来源：[https://docs.tempo.xyz/protocol/zones/architecture.md](https://docs.tempo.xyz/protocol/zones/architecture.md)\]
* ✅ **已核实** — 排序器/运营方能看到所有 zone 活动，并被信任来保障隐私、活跃性、排序、包容性和数据可用性。\[来源：[https://docs.tempo.xyz/protocol/zones/architecture.md](https://docs.tempo.xyz/protocol/zones/architecture.md)\]
* ✅ **已核实** — Zone Portal 在参考实现中锁定主网资金、处理存款/提款并验证批次。\[来源：[https://docs.tempo.xyz/protocol/zones/architecture.md](https://docs.tempo.xyz/protocol/zones/architecture.md)；[https://github.com/tempoxyz/zones/blob/main/specs/ref-impls/src/zone/ZonePortal.sol](https://github.com/tempoxyz/zones/blob/main/specs/ref-impls/src/zone/ZonePortal.sol)\]
* ✅ **已核实** — 合约层私有余额/授权和 RPC 层限定是官方设计要求。\[来源：[https://docs.tempo.xyz/protocol/zones/accounts.md](https://docs.tempo.xyz/protocol/zones/accounts.md)；[https://docs.tempo.xyz/protocol/zones/rpc.md](https://docs.tempo.xyz/protocol/zones/rpc.md)\]
* ✅ **已核实** — 加密存款和带标签的提款发送方在官方文档中有规范，并部分反映在源码中。\[来源：[https://docs.tempo.xyz/protocol/zones/bridging.md](https://docs.tempo.xyz/protocol/zones/bridging.md)；[https://github.com/tempoxyz/zones/blob/main/specs/ref-impls/src/zone/ZonePortal.sol](https://github.com/tempoxyz/zones/blob/main/specs/ref-impls/src/zone/ZonePortal.sol)\]
* ✅ **已核实** — 面向用户的 TIP-20 操作固定 100,000 gas 和禁用合约创建是官方 zone 执行规则。\[来源：[https://docs.tempo.xyz/protocol/zones/execution.md](https://docs.tempo.xyz/protocol/zones/execution.md)\]
* ✅ **已核实** — Zone prover 尚未上线；ZKVM/TEE 状态转换函数是规划中的设计。\[来源：[https://docs.tempo.xyz/protocol/zones/proving.md](https://docs.tempo.xyz/protocol/zones/proving.md)\]
* ✅ **已核实** — Tempo 官方博客将 Zones 定位于企业隐私和稳定币工作流。\[来源：[https://tempo.xyz/blog/privacy-on-tempo](https://tempo.xyz/blog/privacy-on-tempo)\]
* ⚠️ **推断** — Tempo Zones 是企业稳定币隐私的强参考设计，因为它们将隐私、合规性、流动性访问和用户体验整合在一起。这是对多个官方来源的综合，而非引用单一直接声明。
* ⚠️ **推断** — ZKsync Prividium 是所列替代方案中最接近的对比，因为它同样是具有受限 RPC 和证明/状态根的许可私有 Validium。这基于 ZKsync 官方文档，但产品成熟度/许可细节需要单独的策略审查。
* ❓ **不确定** — Mantle 是否具有足够的企业稳定币/隐私需求来支撑类 Zones 产品。\[需要核实\]
* ❓ **不确定** — Mantle 实现是否能与 OP Stack、Mantle 的 DA/安全模型以及当前的稳定币/流动性架构良好兼容。\[需要核实\]
* ❓ **不确定** — Tempo 在上线后的生产级 prover/审计/安全状况；官方文档仅描述了规划中的证明和当前测试网状态。\[需要核实\]

## 第七节：待解问题

1. Tempo 的 zone prover 生产上线时间线是什么？首个生产部署将使用 SP1、SGX/TDX，还是两者兼用？\[需要核实\]
2. 如果 zone 排序器消失、扣留数据或拒绝处理提款，经过审计的逃脱/恢复方案是什么？\[需要核实\]
3. Tempo 将如何在不削弱隐私的前提下，向企业客户、审计人员和监管机构披露或认证运营方行为？\[需要核实\]
4. 跨 zone 兑换/转账的确切元数据泄漏是什么：代币、金额、来源 zone、目标 zone、时间、手续费以及运营方日志？\[需要核实\]
5. 发行方 TIP-403 策略更新是否始终能在不出现竞态条件、过时状态风险或提款 griefing 的情况下镜像到 zones 中？\[需要核实\]
6. 对于 WHI-315：如果该功能仅限测试网且 prover 未上线，对比矩阵应如何对 Tempo Zones 进行评分？\[需要核实\]
7. 对于 WHI-316：企业隐私是否真的是 Mantle 客户的首要需求，还是稳定币原生手续费/备注/虚拟地址/流动性能先行提供更多价值？\[需要核实\]
8. 最小化的 Mantle PoC 应包含哪些内容：portal 合约、限定范围的 RPC、私有代币合约、TEE 验证器、ZK 证明，还是仅需企业探索原型？\[需要核实\]
9. Mantle 是否拥有或希望建立等同于 TIP-403 的稳定币发行方策略注册表？\[需要核实\]
10. Mantle 是否更适合与现有隐私技术栈（如 Aztec/ZKsync Prividium）合作，而非构建原生类 Zones 层？\[需要核实\]
