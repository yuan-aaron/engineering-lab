# Dragonfly URMA 适配技术设计


Dragonfly 在 `dfdaemon` 的 Peer 间 Piece 下载链路中增加了可选的 URMA 传输。调度器照常选择 Parent，Child 先通过现有 TCP Piece 端口发现能力，再通过 URMA RM（Reliable Message）READ 把 Piece 读入本地注册缓冲区。Storage 继续负责写文件、校验摘要和提交 Piece 元数据。URMA 路径失败时，Child 可通过原有 TCP 路径重读同一个 Piece。设计目标是提高 Peer 间大块数据传输的效率，端到端收益需结合 CPU、校验和磁盘写入一起测量。 [Piece 下载入口](../dragonfly-client/src/resource/piece.rs) · [Storage 完成流程](../dragonfly-client-storage/src/lib.rs)

## 1. 背景与设计目标

Dragonfly 将下载任务划分为 Piece。Scheduler 提供候选 Parent，`dfdaemon` 的 Task 层分发 Piece 下载并向调度器报告结果，Piece 层负责本地占位、限流及下载完成提交。原有 Peer 路径从 Parent 的 TCP 或 QUIC 服务读取 Piece 字节流，再交给 Storage 写入目标文件；Parent 不可用时仍由原有任务和调度逻辑处理重试及回源。URMA 在这个边界内接入，与原有下载共用 Piece ID、摘要、状态和统计口径。 [Task 调度与下载](../dragonfly-client/src/resource/task.rs) · [Piece 协议选择](../dragonfly-client/src/resource/piece.rs) · [流式下载器](../dragonfly-client/src/resource/piece_downloader.rs)

在具备 UB（UnifiedBus）设备的节点间，适配目标是利用 UMDK 的 URMA 接口，让设备直接把 Parent 源内存读入 Child 的注册缓冲区，降低搬运大块 Piece 的 CPU 与提交开销。设备发现、远端访问及内存注册局限在 dfdaemon 的传输和 Storage 适配层。混部以现有 TCP Piece 地址为共同入口，能力缺失、传输失败或本地存储阶段失败均可按第 12 节回退。 [openEuler UMDK 说明](https://docs.openeuler.org/en/docs/24.03_LTS_SP3/server/releasenotes/key_features.html) · [启动与降级](../dragonfly-client/src/bin/dfdaemon/main.rs)

## 2. 技术选型

| 选型 | 机制与实现依据 |
| --- | --- |
| TCP、QUIC、URMA | 当前 TCP/QUIC 下载器把 Piece 作为流交给 Storage。URMA 先注册内存，再由 Child 投递 READ WR，设备经 UB 读写两端内存，完成通知由 JFC 返回。文件写入和摘要仍由 Child CPU 与 Linux Storage 路径执行 |
| RC 与 RM | RC 的应用模型是成对绑定连接端点，RM 用本地 Jetty 和导入的 Target 寻址多个远端。当前分支只接受 RM，数据 Jetty 由进程内各 lane 共享，每个 Child lane 持有自己的远端 Target。RM 是传输模式，CTP/RTP 是 TP 类型，RM+CTP 仍有 provider 层的路径资源 |
| SEND/RECV 与 READ | SEND/RECV 需要发送侧投递以及接收侧提供 RECV 槽。单侧 READ 由 Child 控制数据投递窗口，Parent 提供已注册的不可变数据；数据端点因此无需为每个 Piece 投递 SEND 或 RECV。代价是要管理 Segment、读权限、预算及撤权 |
| TCP 与 SEND/RECV 控制 | TCP 可复用成熟的有序流、超时和断链处理，也是尚未交换描述符时双方已有的通路。SEND/RECV 允许握手后的控制消息经 UB 传输，以独立的端点、缓冲区、完成队列和重排逻辑换取减少控制流量经 TCP 栈的机会 |
| 逐 Piece 与 Cached Region | 逐 Piece 注册把发布范围限制在当前 Piece，适合边下载边上传。Cached Region 将一个已完成文件范围的注册开销摊到多次传输上，代价是持续占用注册内存及扩大 provider 注册范围 |
| file 与 anonymous backing | file backing 使用只读文件映射，在地址满足对齐时直接注册，减少源侧复制。anonymous backing 首次为 Region 复制一份不可变匿名映射，承担建缓存时的 memcpy 和匿名内存占用，可用于验证 provider 对不同 backing 的性能差异 |

旧 SEND/RECV 数据通路曾为数据分片管理 TX/RX、预投递与 credit；本基线在 `dba17f4` 后以 RM READ 承载 Piece 数据，`ff3814a` 增加的是可选的 SEND/RECV **控制**通路。RC 的成对连接模型只作为设计对照。吞吐选型需要按第 13 节的测量口径比较。 [URMA API 术语](https://docs.openeuler.org/zh/docs/24.03_LTS_SP4/unifiedbus/unifiedbus/urma/URMA%20API%20Guide.ch.html) · [当前配置枚举](../dragonfly-client-config/src/dfdaemon.rs) · [C Shim 资源与操作实现](../dragonfly-client-storage/src/urma/ffi/shim.c)

## 3. 整体架构设计

```mermaid
flowchart TB
    Scheduler["Dragonfly Scheduler"]
    subgraph Business["dfdaemon 业务层"]
        Task["Task 与 Piece"]
        DL["Downloader"]
        Storage["Storage · 文件与 Piece 元数据"]
        TCP["TCP Piece 服务与下载器"]
    end
    subgraph Transport["dfdaemon URMA 通信层"]
        Client["URMA Child Client"]
        Server["URMA Parent Server"]
        Control["Control Transport · TCP 或 SEND/RECV"]
        Transfer["ChildTransfer 与 ParentTransfer"]
        Fabric["Fabric Handle 与 Runtime"]
        Lane["ReadLaneControl 与 PeerTarget"]
        Admit["WR Admission"]
        Complete["Completion Router"]
        Source["Source Registry 与 Region Cache"]
        Dest["Destination Owner 与 Buffer Pool"]
        Worker["Source Worker"]
    end
    subgraph Native["本机与设备"]
        FFI["Rust FFI 与 C Shim"]
        UMDK["UMDK / liburma"]
        UB["UB Provider 与设备"]
    end
    Scheduler --> Task --> DL
    DL --> TCP
    DL --> Client
    Client --> Control
    Server --> Control
    Control --> Transfer
    Client --> Lane
    Server --> Lane
    Server --> Storage
    Transfer --> Fabric
    Transfer -->|Child lease| Storage
    TCP --> Storage
    Fabric --> Lane
    Fabric --> Admit
    Fabric --> Complete
    Fabric --> Source
    Fabric --> Dest
    Source --> Worker
    Worker --> FFI
    Fabric --> FFI --> UMDK --> UB
```

| 层与模块 | 职责、依赖和所有权 | 源码 |
| --- | --- | --- |
| Scheduler、Task、Piece | Task 调用 Scheduler、选择 Parent 并驱动并发 Piece，Piece 管理下载占位、限流、失败后的 TCP 选路。业务状态由 Storage 持久化 | [task.rs](../dragonfly-client/src/resource/task.rs) · [piece.rs](../dragonfly-client/src/resource/piece.rs) |
| Downloader | `URMADownloader` 持有 Parent 能力、失败退避和 READ client 缓存，通过普通 TCP Piece 地址发现能力，通过 Fabric facade 连接 | [piece_downloader.rs](../dragonfly-client/src/resource/piece_downloader.rs) |
| URMA Client/Server | `UrmaReadClient` 按 Parent 管理 `ReadLaneSession`，创建 Child 传输并交付 lease；`UrmaServerHandler` 接受连接、查 Storage 源、维护待清理 Source 记录 | [urma_read.rs](../dragonfly-client-storage/src/client/urma_read.rs) · [server/urma.rs](../dragonfly-client-storage/src/server/urma.rs) |
| 控制与传输状态机 | `ReadLaneControl` 管理帧读写、路由和传输槽，`ChildTransfer` / `ParentTransfer` 驱动业务状态与终止握手，通过 FabricHandle 提交 native 操作 | [read_control.rs](../dragonfly-client-storage/src/urma/read_control.rs) · [Child](../dragonfly-client-storage/src/urma/read_transfer/child.rs) · [Parent](../dragonfly-client-storage/src/urma/read_transfer/parent.rs) |
| Fabric、Runtime、Peer | `UrmaFabricHandle` 是可克隆的异步门面，owner 中的 `UrmaRuntime` 持有 Context、共享本地端点、`PeerTarget`、控制端点和注册资源。lane 是应用控制会话及本地 Peer 索引，Target 是导入的远端 native 句柄 | [fabric.rs](../dragonfly-client-storage/src/urma/fabric.rs) · [runtime.rs](../dragonfly-client-storage/src/urma/runtime.rs) · [lane.rs](../dragonfly-client-storage/src/urma/lane.rs) |
| WR 准入与完成 | `ReadWrCredits` 管理全局和 per-peer credit，`ReadChildOwner` 跟踪尚未退休的 WR，`CompletionRouter` 批量轮询并交由 `ReadOwners` 按身份路由 | [wr_admission.rs](../dragonfly-client-storage/src/urma/wr_admission.rs) · [completion.rs](../dragonfly-client-storage/src/urma/completion.rs) · [read_table.rs](../dragonfly-client-storage/src/urma/read_table.rs) |
| 内存注册与 worker | `ReadOwnerRegistry` 统一管理预算与回收凭证，`ReadSourceCache` 管理 Region 和逻辑 Source lease，`ReadBufferPool` 复用本地 Destination。开启 worker 时，具体 Source native 对象由所属 worker 保存 | [read_registry.rs](../dragonfly-client-storage/src/urma/read_registry.rs) · [read_source_cache.rs](../dragonfly-client-storage/src/urma/read_source_cache.rs) · [destination_pool.rs](../dragonfly-client-storage/src/urma/destination_pool.rs) · [read_source_workers.rs](../dragonfly-client-storage/src/urma/read_source_workers.rs) |
| Storage 与 native 边界 | Storage 消费已完成的 Destination lease；Rust FFI 封装 C 持有的 URMA 资源，C Shim 负责 ABI、参数校验、调用 liburma 和 WR 对象留存 | [Storage](../dragonfly-client-storage/src/lib.rs) · [Linux 写入](../dragonfly-client-storage/src/content_linux.rs) · [FFI](../dragonfly-client-storage/src/urma/ffi/mod.rs) · [C Shim](../dragonfly-client-storage/src/urma/ffi/shim.c) |

## 4. URMA 底层资源模型

| 资源 | 创建、持有和回收 |
| --- | --- |
| Device、EID、Context | `dfurma_runtime_open` 调用 `urma_init`，按 `device` 查找 Device，用 `eidIndex` 创建本地 Context。Device 属性用于核对 RM、TP、队列深度和最大 READ 等能力。Context 由 Fabric owner 持有，依赖资源和 SourceContext 引用全部清理后关闭 |
| JFC | Runtime 启动时建立共享数据 send/receive JFC；数据 READ 的常规 CQE 从 send JFC 取。SEND/RECV 为每个启用的 lane 建独立的 send/receive JFC。JFC 的销毁晚于引用它的端点 |
| Jetty、JFS、JFR | 首次 `create_peer_target` 创建共享数据 Jetty。Shim 单独建 JFR，由 Jetty 使用共享 JFR 配置，再用 JFS 配置创建 Jetty；这里的“共享 JFR”表示 Jetty 引用单独创建的 JFR 对象。数据 JFS 承载 Child READ，Parent 客户端方向无需数据 RECV；启用 SEND/RECV 则每 lane 另建控制 Jetty、JFS/JFR。普通单 Peer 关闭保留共享数据端点 |
| Remote Target | Child 在握手后通过 `connect_peer_target` 导入 Parent 数据 Jetty，Parent 不导入 Child 的数据 Jetty。SEND/RECV 两端各自导入对端的控制 Jetty。CTP 走 TP 查询与 `urma_import_jetty_ex`，特定查询失败分支允许尝试自动 import；RTP 用普通 import。Target 等所属 peer 的资源和 WR 引用退休后 unimport |
| Segment 与 Token | Parent 注册具 READ 权限的 Source Segment，描述符包括 EID、UASID、VA、长度、token ID 和属性，并用每项 Source 的 token value 导入。Shim 为 Runtime 复用一个延迟分配的 token ID。Child 导入远端 Segment 使用 `URMA_SEG_NOMAP`，本地 Destination Segment 则以 local-only 权限注册。源 backing 和 Token 在验证撤权后才最终释放 |
| SGE、WR、CQE | 每次 READ 生成一个本地 SGE 和一个远端 SGE，记录地址、长度和 Segment 引用，由 JFS 提交 READ WR。Shim 在 Jetty 的预分配 arena 中保留 WR 及关联引用，完成时按 `user_ctx` 和 CQE 形状验证，回收 WR 并归还 credit。SEND/RECV 使用自己的 WR arena 和 CQ |

[Runtime 初始化及 Peer 创建](../dragonfly-client-storage/src/urma/runtime.rs) · [Jetty 和 Target](../dragonfly-client-storage/src/urma/lane.rs) · [Context、Segment、WR 和 CQE](../dragonfly-client-storage/src/urma/ffi/shim.c) · [控制端点](../dragonfly-client-storage/src/urma/native_control.rs)

```mermaid
flowchart TD
    Proc["dfdaemon 进程"] --> F["一个活跃 Fabric 与 Context"]
    F --> EP["共享数据 Jetty · JFS/JFR 与数据 JFC"]
    F --> Peer["PeerTarget · 本地 ID 与 generation"]
    Peer --> Lane["应用 READ lane · session generation"]
    Peer --> RT["Child 持有的远端数据 Target"]
    Lane --> Ctrl["可选独立控制 Jetty、Target 和 JFC"]
    Lane --> T["Piece Transfer"]
    T --> A["Parent 源 lease"]
    A --> B["专用 Source 或共享 Region Segment"]
    T --> D["Child owner · local Segment 与 imported Segment"]
    D --> WR["一个或多个 READ WR"]
    RT --> WR
    EP --> WR
    WR --> CQE["数据 send JFC 上的 CQE"]
```

## 5. 初始化与线程模型

1. dfdaemon 读取并校验配置，Cargo 的 `urma` feature 决定是否编入 storage URMA 模块、native shim 及下载路径。常规 TCP Piece 服务持有 `CapabilityRegistry`，并随原有流程启动。设置 `storage.server.urma.enable` 后，启动流程另外派生 URMA Parent Server。 [dfdaemon/main.rs](../dragonfly-client/src/bin/dfdaemon/main.rs) · [build.rs](../dragonfly-client-storage/build.rs) · [配置](../dragonfly-client-config/src/dfdaemon.rs)
2. Parent 校验 `device`、`fabricTag`、`read` 和 provider 发布门禁，再用 `spawn_blocking` 获取或启动 Fabric。Child 的 `URMADownloader` 随 Piece 组件构造，首次尝试时才惰性启动。进程级 `SHARED_FABRIC` 使用弱引用复用配置兼容且 Ready 的 Fabric。owner 打开 Context、查询设备、建 JFC、初始化 registry、credit 和 worker 后报告 Ready。共享数据 Jetty 延迟至第一个 Peer，控制端点按 lane 建立。Parent 成功监听后才发布能力，退出时撤下。 [Server 启动](../dragonfly-client-storage/src/server/urma.rs) · [Child 初始化](../dragonfly-client/src/resource/piece_downloader.rs) · [Fabric 单例入口](../dragonfly-client-storage/src/urma/fabric.rs)
3. Tokio 负责监听、Socket 控制、Piece 子任务及传输计时。异步侧通过有界 command 队列（默认 16）向 `dragonfly-urma-fabric` owner 发命令，oneshot 返回结果，watch 推送进度/就绪状态。owner 每轮最多处理 16 条命令，推进 worker 回执、回收、控制和数据 CQE；命令入队会唤醒 owner。等待中的设备进度通过短间隔轮询推进，完全空闲时可以阻塞等待命令。 [run_owner 与队列](../dragonfly-client-storage/src/urma/fabric.rs) · [poll_once](../dragonfly-client-storage/src/urma/runtime.rs)
4. Context、Jetty、Target、CQ 和 READ WR 留在 owner，Tokio 拿到的是身份、描述符、guard 和只读 lease。Source worker 接收窄化的 `SourceContext`、文件句柄或未注册 backing，以及 owner 分配的 ID；worker 保存其注册的 native Source，返回描述符与结果，后续清理回到同一 worker。C 层用引用计数阻止过早关闭 Context。Storage 则把 CRC32 和定位写入提交给 Tokio blocking pool，两项操作只读同一 lease。 [SourceContext](../dragonfly-client-storage/src/urma/ffi/read/source.rs) · [Worker 生命周期](../dragonfly-client-storage/src/urma/read_source_workers.rs) · [Storage blocking 路径](../dragonfly-client-storage/src/content_linux.rs)

```mermaid
flowchart LR
    Async["Tokio async · Parent、Child、控制协议"] -->|有界 command 与唤醒| Owner["Fabric owner · native handles、registry、CQ polling"]
    Owner -->|oneshot 回执与 watch 进度| Async
    Owner -->|SourceContext 加注册或清理 Job| Worker["Source workers · 线程本地 native Source"]
    Worker -->|描述符、完成结果与唤醒| Owner
    Owner -->|已完成 lease| Async
    Async -->|稳定的只读内存范围| Block["Tokio blocking pool · CRC32 与定位写入"]
    Block -->|完成| Async
    Owner <-->|post 与 poll| Provider["liburma / UB Provider"]
    Worker -->|注册与清理| Provider
```

## 6. 能力发现与控制协议

1. Parent 的 URMA Fabric 和 rendezvous TCP 监听器就绪后，在现有 TCP Piece 服务发布 URMA 能力和 READ 端口。Child 通过调度返回的 Parent TCP 地址发送 `Discover`，随后连接发现到的 READ 端口。设备传输类型、TP 类型与 `fabricTag` 必须匹配。RM 是当前支持的传输模式，TP 默认使用 `ctp`，也可配置为 `rtp`。 [能力发现](../dragonfly-client-storage/src/client/urma_discovery.rs) · [Parent 服务](../dragonfly-client-storage/src/server/urma.rs) · [能力匹配](../dragonfly-client-storage/src/urma/rendezvous.rs)
2. Child 与 Parent 通过 TCP 交换 Jetty 描述符并协商 READ 能力，后续 Piece 可以复用同一条 Parent lane。传输控制帧默认走 TCP。两端均配置 `controlTransport: sendrecv` 时，握手后的控制帧改走 URMA SEND/RECV，发现和描述符握手仍走 TCP，Piece 数据仍走 RM READ。 [Child 连接](../dragonfly-client-storage/src/client/urma_read.rs) · [READ 握手](../dragonfly-client-storage/src/urma/read_control.rs)
3. Child 先发送包含 Piece 定位及期望长度的 `BufferReady`。Parent 确认 Piece 可用并返回 `SegmentOffer`，Child 校验 Offer 后才通过 owner 申请本地注册缓冲区并导入源 Segment。READ 受协商的单次 WR 上限、per-Piece 窗口、per-peer credit 和共享 JFS credit 约束。 [Parent 传输](../dragonfly-client-storage/src/urma/read_transfer/parent.rs) · [Child 传输](../dragonfly-client-storage/src/urma/read_transfer/child.rs) · [WR 准入](../dragonfly-client-storage/src/urma/wr_admission.rs)
4. Child 确认所有 READ WR 均已完成后发送 `ReadDone`。Parent 完成源租约收尾并回复 `Done`。随后 Child 把目标缓冲区租约交给 Storage，直接从该缓冲区计算 CRC32 并按偏移写文件。写入与 CRC32 可以并行，提交元数据时比对 Parent 提供的摘要。Storage 消费完缓冲区后回收租约。 [写入与队列限流](../dragonfly-client-storage/src/content_linux.rs) · [摘要与元数据提交](../dragonfly-client-storage/src/lib.rs)

### 6.1 能力发现、会话与消息格式

- 现有 TCP Piece server 通过 peek 识别 DFUR magic，区分探测和常规 Piece 协议。发现协议 DFUR v4：`Discover` 无业务负载，`Capability` 返回 `UrmaCapability`、兼容用的 port 和 READ port。缺少 READ port 的旧响应按 `0` 处理。能力匹配检查传输类型、RM、TP、非空且相同的 Fabric Tag 及有效消息大小。 [TCP 探测处理](../dragonfly-client-storage/src/server/tcp.rs) · [发现编解码](../dragonfly-client-storage/src/urma/rendezvous.rs)
- `URMADownloader` 以 Parent TCP 地址缓存成功发现（60 秒）和 READ client，按 Parent 串行化首次建连。发现缓存只在创建 client 时用；已建 lane 可复用。Child 按 420 秒空闲判断替换旧 client，Parent 的控制会话空闲期限多一个 control timeout。失败清理和退避见第 12 节。 [下载缓存](../dragonfly-client/src/resource/piece_downloader.rs) · [空闲窗口](../dragonfly-client-storage/src/urma/mod.rs)
- READ 握手及控制使用 DFUR v7。TCP 上的 `Connect` / `Connected` 交换 `ReadLaneCapability`、session generation 和 Jetty 描述符，控制模式也必须匹配。Jetty 描述符格式 v2，源 Segment 描述符格式 v1，分别演进。共同包络带 magic、版本、帧类型和 payload 长度，读端检查长度及尾部。`ReadLaneControl` 按 transfer 路由，验证 session、transfer、metadata generation 和相应帧的 Segment generation，结束后的 tombstone 处理迟到帧。当前 `metadata_generation` 由 transfer ID 派生，用于协议身份校验，Storage 元数据的新鲜度由业务读取及文件实例准入检查承担。 [握手与路由](../dragonfly-client-storage/src/urma/read_control.rs) · [公共包络](../dragonfly-client-storage/src/rendezvous.rs) · [版本及传输状态](../dragonfly-client-storage/src/urma/read_protocol.rs) · [传输身份构造](../dragonfly-client-storage/src/client/urma_read.rs) · [JettyDescriptor](../dragonfly-client-storage/src/urma/lane.rs)

| 控制帧 | 主要字段及作用 |
| --- | --- |
| `BufferReady` | 传输身份、Child 接受的长度、Piece kind、Task ID、Piece number |
| `SegmentOffer` | 传输身份、Segment 描述符和 token、Segment generation、源 Segment 内偏移、Piece 文件偏移、Piece 长度和摘要、协商的 READ 上限 |
| `ReadDone` / `Done` | `ReadDone` 回报 Segment generation、完成长度和 READ WR 数量；`Done` 确认同一传输与 Segment generation 的 Parent 收尾 |
| `Cancel` / `CancelDrained` / `Cancelled` | 携带传输身份和适用的 Segment generation；`CancelDrained` 报告已接受及已退休 WR 数，Parent 验证后按租约策略收尾 |

### 6.2 TCP Control

```mermaid
sequenceDiagram
    participant C as Child dfdaemon
    participant P as Parent dfdaemon
    participant S as Child Storage
    C->>P: TCP Piece 端口 Discover
    P-->>C: URMA 能力和 READ 端口
    C->>P: TCP READ 握手与描述符交换
    C->>P: BufferReady
    P-->>C: SegmentOffer
    C->>P: URMA RM READ
    Note over C: 等待全部 READ 完成
    C->>P: ReadDone
    P-->>C: Done
    C->>S: 交付已读缓冲区租约
    Note over S: 写文件、计算摘要并提交 Piece 元数据
```

TCP 模式在 rendezvous 连接上直接运行 `ReadLaneControl::spawn(stream, ...)`，由异步 reader/writer 驱动帧分派。Parent 对每条连接调度多个已接受的传输，Child 的数据 READ 仍由独立 JFC 推进。 [Client 接线](../dragonfly-client-storage/src/client/urma_read.rs) · [Server 接线](../dragonfly-client-storage/src/server/urma.rs)

### 6.3 SEND/RECV Control

```mermaid
sequenceDiagram
    participant C as Child lane
    participant P as Parent lane
    participant CO as Child NativeControl
    participant PO as Parent NativeControl
    C->>CO: 注册控制 Buffer、预投递 32 个 RECV
    C->>P: TCP Connect，携带数据和控制描述符
    P->>PO: 注册控制 Buffer、预投递 RECV、导入对端控制 Jetty
    P-->>C: TCP Connected，返回两个描述符
    C->>CO: 导入 Parent 控制 Jetty
    C->>CO: 编码控制帧并投递 SEND
    CO->>PO: 控制包经 UB
    Note over CO: SEND CQE 后归还 TX slot
    PO-->>P: RECV CQE 后复制内容、按序交付 lane
    Note over PO: 消费后按背压重投递 RECV
    Note over C,P: 原 TCP 连接用于感知会话断开
```

`NativeControl` 每端有 32 个 4 KiB RX 槽和 1 个 4 KiB TX 槽，总注册量 132 KiB，单独计入 `controlBytes`。send/receive JFC 请求深度 16/64，控制 JFS/JFR 深度 8/32，当前发送仍受单 TX 槽约束。`sendrecv_control::spawn` 将 `ReadLaneControl` 接到 bridge，控制包用 16 字节的 session 和序号头，`PacketOrder` 约束重排窗口并拒绝旧会话、重复或超窗的包。RECV 的 CQE 验证、复制和重投递都通过专用控制端点完成；TCP 连接用于探测 EOF，控制 credit 和缓冲区与 READ 数据资源隔离。 [桥接、分包与重排](../dragonfly-client-storage/src/urma/sendrecv_control.rs) · [槽、CQE 和控制退役](../dragonfly-client-storage/src/urma/native_control.rs)

## 7. Parent 数据路径

`UrmaServerHandler::handle_read_lane` 从 `ReadLaneControl::accept_transfer` 取得已准入的 `BufferReady`，对每笔传输启动带超时的 `serve_read_transfer`。handler 根据 locator 得到 Piece ID，先尝试 `prepare_cached_source`，否则按 Piece kind 查询元数据并打开专用源。打开源的 Storage 路径等到 Piece 完成，校验接受长度、映射偏移及区间。普通 TCP Parent 有上传带宽 limiter。当前 URMA Parent 通过连接和 lane 传输并发、Source 预算及 Child 的 WR 窗口限制压力，`serve_read_transfer` 没有按上传字节获取 TCP 上传 limiter 的步骤。Child 仍先通过原有下载限流。 [URMA Parent handler](../dragonfly-client-storage/src/server/urma.rs) · [TCP 上传限流](../dragonfly-client-storage/src/server/tcp.rs) · [Child Piece 入口](../dragonfly-client/src/resource/piece.rs)

逐 Piece 路径通过 `open_piece_source` 取得 `MappedPiece` 或 reader。开启 `mmapContent` 后优先尝试映射，失败走 reader；reader 收齐 Piece 写入 Rust backing。Shim 能直接注册对齐的映射地址，否则分配按页对齐的 staging、memcpy，再注册。Cached 路径通过 `read_cache_source` 绑定当前打开的文件和 Piece，再由 owner 查询 Region，首次注册前扫描全文件 Piece 记录。file 和 anonymous 的准备工作在 Source worker 执行。 [Parent 源选择](../dragonfly-client-storage/src/server/urma.rs) · [Storage 准入](../dragonfly-client-storage/src/read_storage_source.rs) · [Backing 实现](../dragonfly-client-storage/src/urma/ffi/read/source.rs) · [Shim 注册](../dragonfly-client-storage/src/urma/ffi/shim.c)

`ParentTransfer::accept` 绑定传输身份、Piece 偏移和摘要。专用 Source 先预约预算，再由 owner 或 worker 注册和导出描述符。Cached Source 为当前 peer 获取 Piece lease，复用 Region 描述符并在 Offer 中携带 Piece 相对 Segment 的偏移。两条路径都在可能发出 `SegmentOffer` 之前记录已暴露状态，再等待匹配的 `ReadDone` 或完整 `CancelDrained`。`finish` 按 Source 类型归还资源并回复 `Done` 或 `Cancelled`，具体回收门槛见第 11 节。 [ParentTransfer](../dragonfly-client-storage/src/urma/read_transfer/parent.rs) · [专用 Source owner](../dragonfly-client-storage/src/urma/read_source_owner.rs) · [Cached lease](../dragonfly-client-storage/src/urma/read_source_cache.rs)

### 7.1 逐 Piece 注册

```mermaid
flowchart LR
    M["已完成 Piece 与文件偏移"] --> D{"mmapContent 且映射成功"}
    D -->|是| MM["mmap 只读 Piece"]
    D -->|否| R["reader 收齐 Piece"]
    MM -->|地址对齐| Reg["预约与注册专用 Source Segment"]
    MM -->|地址未对齐| CP["对齐 staging 与 memcpy"]
    R --> CP --> Reg
    Reg --> Offer["导出描述符 · SegmentOffer"]
    Offer --> DMA["设备 READ DMA 到 Child"]
    DMA --> Done["ReadDone"]
    Done --> Free["验证撤权条件 · unregister 并释放"]
    Free --> End["Done"]
```

### 7.2 Cached Source 与 file backing

```mermaid
flowchart LR
    F["完整落盘的普通 Task"] --> C{"Region 已就绪"}
    C -->|首次| M["Source Worker mmap Region"]
    M --> R["注册 Source Segment · 对齐 VA 直接注册"]
    C -->|命中| L["按 Piece 获取 lease"]
    R --> L --> O["SegmentOffer · Region 描述符加 Piece 偏移"]
    O --> DMA["设备 READ DMA 到 Child"]
    DMA --> Done["ReadDone · 归还本次 lease · Done"]
    Done --> E["空闲或容量压力触发安全回收"]
    E --> U["满足撤权条件后 unregister · 释放映射与文件引用"]
```

### 7.3 Cached Source 与 anonymous backing

```mermaid
flowchart LR
    F["完整落盘的普通 Task"] --> C{"Region 已就绪"}
    C -->|首次| M["Source Worker mmap 文件 Region"]
    M --> CP["mmap 匿名内存 · memcpy 一次 · 切为只读"]
    CP --> R["直接注册匿名映射"]
    R --> L["按 Piece 获取 lease"]
    C -->|命中| L
    L --> O["SegmentOffer · Region 描述符加 Piece 偏移"]
    O --> DMA["设备 READ DMA 到 Child"]
    DMA --> Done["ReadDone · 归还本次 lease · Done"]
    Done --> U["缓存退役且撤权后 unregister · 释放匿名映射"]
```

## 8. Child 数据路径

1. 常规 Task 的远端 Piece 子任务调用 `Piece::download_from_parent`。该入口申请本地 Piece 下载占位，已有完成 Piece 可直接返回，否则通过下载限流。在 `download.protocol: urma`、有 Parent TCP 地址且已编入 feature 的条件下，调用 `download_piece_from_parent_over_urma`。持久及持久缓存路径分别传入对应的 `PieceKind`。 [Task 并发入口](../dragonfly-client/src/resource/task.rs) · [Piece 下载入口](../dragonfly-client/src/resource/piece.rs)
2. `URMADownloader::download_piece_lease` 经 `read_client` 获取或建立 Parent client，调用 `UrmaReadClient::download_piece`。Client 保留一条可复用的 lane，按本次请求打开传输路由并生成身份，然后执行 `ChildTransfer::run_transport_only`。 [Downloader](../dragonfly-client/src/resource/piece_downloader.rs) · [Client](../dragonfly-client-storage/src/client/urma_read.rs)
3. `ChildTransfer::run_inner` 先发送 `BufferReady`，收到 `SegmentOffer` 后由 `ChildReadState` 检查身份、版本、长度、源区间和 READ 上限等。接着以 `create_read_child` 命令进入 owner：registry 预约 Destination，生产调用的 allocation bytes 取 Piece 长度，`ReadBufferPool` 复用或新建本地 Segment，native 再通过该 peer 的 Target 导入远端 Source Segment。创建失败分为可证明的拒绝和保留 owner 的不确定失败。 [Child 状态机](../dragonfly-client-storage/src/urma/read_protocol.rs) · [Child 传输](../dragonfly-client-storage/src/urma/read_transfer/child.rs) · [创建与回滚](../dragonfly-client-storage/src/urma/read_table.rs)
4. `drive_read_notifications` 根据已接受字节的位置及可用窗口构造 READ 切片，向 owner 提交 `post_read_child_batch`。owner 执行单条 native post、登记 completion 路由并批量 poll CQE，通过 watch 通知已接受及已退休的 WR/字节。正常搬运结束后 `drain_read_child_for_lease` 停止提交并 unimport 远端 Segment，`publish_read_child_lease` 得到只读范围。Child 发送 `ReadDone`，收到匹配的 `Done`、关闭控制路由后，才把 `UrmaReadPieceLease` 交给 Storage。 [READ 驱动](../dragonfly-client-storage/src/urma/read_transfer/child.rs) · [owner 执行与交付](../dragonfly-client-storage/src/urma/runtime.rs)
5. `Storage::download_piece_from_parent_finished_urma_read_lease` 按 Piece kind 选择文件，`write_read_lease_to_path` 并行运行 CRC32 和定位写入。写端准备一个 `IoSlice` 调 `write_all_vectored_at`，由 `pwritev` 写到目标文件偏移，处理短写和 `EINTR`，随后触发既有 writeback。Storage 等待这两项工作结束，先 `recycle` lease，再按写入结果和摘要提交 Piece 元数据、唤醒等待者。Parent 摘要为空时沿用既有行为，记录告警并保存本地计算的摘要。 [Storage 收尾](../dragonfly-client-storage/src/lib.rs) · [CRC、pwritev 与 writeback](../dragonfly-client-storage/src/content_linux.rs)

```mermaid
sequenceDiagram
    participant P as Piece 与 Downloader
    participant C as ChildTransfer 与 lane
    participant R as Parent
    participant F as Fabric owner 与 registry
    participant U as C Shim 与 Provider
    participant S as Storage
    P->>C: 获取或复用 lane，打开 transfer
    C->>R: BufferReady
    R-->>C: SegmentOffer
    C->>F: 校验后提交 create_read_child
    F->>U: 准备 local-only Segment，导入远端 Source
    loop 按窗口补充 READ
        C->>F: post_read_child_batch
        F->>U: 逐条 post READ，登记 user_ctx
        U-->>F: DMA 完成后的 CQE，由 owner 批量轮询
        F-->>C: watch 推送接受、退休及 credit 状态
    end
    C->>F: drain，unimport，发布只读 lease
    C->>R: ReadDone
    R-->>C: Done
    C-->>P: 交付 lease 和 Piece 元数据
    P->>S: 校验与写入
    par CRC32
        S->>S: blocking worker 读取 lease
    and pwritev
        S->>S: 等待写入许可后按偏移写文件
    end
    S->>F: recycle，可用注册返回池
    S->>S: 摘要检查、提交元数据并通知
```

## 9. 内存管理与注册缓存

| 策略 | 适用范围 | 开销与回收 |
| --- | --- | --- |
| `piece`（默认） | 普通 Piece、Persistent Piece 和 Persistent Cache Piece。下载中的 Task 可发布已完成的 Piece | 逐 Piece 注册。启用 `mmapContent` 且映射成功时直接注册映射，否则通过缓冲区准备源数据。每笔传输完成后回收专用注册 |
| `cached` + `file` | 启用 `mmapContent` 且完整落盘的普通 Task | 优先直接注册对齐的只读文件映射。多个 Piece 传输共享 Region，首次注册开销由后续请求摊薄 |
| `cached` + `anonymous` | 与 `cached` + `file` 相同 | 首次注册前将 Region 内容复制到匿名内存。复制耗时和匿名内存占用需要纳入成本，注册继续计入 Source 预算 |

### 9.1 Source 准入、Key 与 Region 几何

- `read_cache_source` 先确认当前请求是已完成的普通磁盘 Piece，检查 Task 的 `piece_length`、`content_length` 与当前 Piece 编号/偏移/长度，打开同一个常规文件并核对长度。lookup miss 后，`file_is_complete_for_cache` 检查 Piece 数量、编号连续性、完成状态、偏移和长度（含短尾 Piece），并排除仍由内存 Piece cache 提供的记录。Range 下载可能标记 Task 完成，完成时间本身无法证明全文件覆盖。 [Storage 准入](../dragonfly-client-storage/src/read_storage_source.rs)
- `FileKey = (kind, task, ReadFileIdentity)`，其中 `ReadFileIdentity` 为已打开文件的 `(st_dev, st_ino)`。保留的打开文件避免同一路径被替换后命中旧 inode，缓存要求同一 key 的文件长、Piece 长和 Region 上限一致。首次注册与后续 mmap 使用该文件实例，映射前检查当前大小；保持完成数据不可变是 Storage 对 native 的契约。 [缓存 Key 和 geometry](../dragonfly-client-storage/src/urma/read_source_cache.rs) · [文件实例与 mmap](../dragonfly-client-storage/src/read_source_file.rs)
- `ReadRegionLayout::new` 以文件长 `F`、常规 Piece 长 `P` 和上限 `M` 计算窗口。若 `F <= M`，窗口长为 `F`。否则窗口长为 `floor(M / P) * P`。按请求偏移所在窗口裁切，尾窗口截到文件结尾。几何不支持时走逐 Piece，`select` 还检查完成范围和已占用区间，避免重叠注册。生产首次准入提供已验证的整文件范围。2.5 GiB 文件使用 32 MiB Piece 和 1 GiB Region 上限时，会按需形成 1 GiB、1 GiB 和 512 MiB 三个窗口。READ WR 大小由两端 READ 限制决定，和 Region 大小独立，即使两个 Piece 复用同一个 Segment，各自也只提交本次 Piece 长度。 [ReadRegionLayout](../dragonfly-client-storage/src/read_region.rs) · [生产首次准入](../dragonfly-client-storage/src/server/urma.rs)

### 9.2 首次注册、复用和回收

`ReadSourceCache::claim` 由 owner 串行执行，选择范围、预约物理预算、记录 claim 期间没有 native 调用或异步等待。只有建条目的 claim 可派发注册，其余请求通过同一条目的 watch 等待 `Ready`，避免并发重复注册。请求取消只取消等待，注册与回收仍由 cache/registry 跟踪。温命中复用该文件实例的完成性和描述符，不过仍先检查当前 Piece 可用性并打开文件，以排除被替换的路径。 [缓存 claim](../dragonfly-client-storage/src/urma/read_source_cache.rs) · [Owner 派发](../dragonfly-client-storage/src/urma/runtime.rs) · [Facade 等待](../dragonfly-client-storage/src/urma/fabric.rs)

```mermaid
sequenceDiagram
    participant P as Parent handler
    participant S as Storage
    participant O as Fabric owner 与 cache
    participant W as Source Worker
    P->>S: 等待 Piece 完成并打开当前文件
    P->>O: 仅 lookup
    O-->>P: SourceCacheMiss
    P->>S: 核对全文件 Piece 覆盖
    P->>O: claim，携带完整范围
    O->>O: 预约 Source bytes 与 entry，登记 Registering
    O->>W: 按 file 或 anonymous 准备并注册
    W-->>O: native 结果与描述符
    O-->>P: watch 通知 Ready
    P->>O: acquire lease 并在发送前标记 exposed
```

```mermaid
sequenceDiagram
    participant P as Parent handler
    participant S as Storage
    participant O as Fabric owner 与 cache
    P->>S: 验证当前 Piece 并打开文件
    P->>O: 用文件身份 lookup
    O-->>P: Ready Region
    P->>O: 获取并标记 lease
    P->>P: 用 Region 描述符与 Piece 相对偏移构造 Offer
    P->>O: 本次 READ drain 后归还 lease
    Note over O: Region 保持已注册
```

```mermaid
sequenceDiagram
    participant A as Child A 对应的 Parent Transfer
    participant O as Fabric owner 与 cache
    participant B as Child B 对应的 Parent Transfer
    A->>O: claim Region
    B->>O: 请求同一个 Region
    Note over O: 一份物理注册，两个请求可等待同一 watch
    O-->>A: Ready，按 A 的身份获取 lease
    O-->>B: Ready，按 B 的身份获取 lease
    A->>O: A 的 READ drain 后归还 A lease
    Note over O,B: B lease 仍阻止物理回收
    B->>O: B 的 READ drain 后归还 B lease
```

每笔 Cached Source lease 绑定 Region、peer generation、传输身份和实际 Piece 范围。暴露前失败可撤销本次逻辑 charge。暴露后状态不确定时，Region 退出准入、lease 保留，直到相应传输的 drain 获得验证。正常归还只减少该 peer 的 charge，其他 lease 继续持有 Region。容量不足时 `claim_cached_source` 启动一项无 lease 的 LRU Region 回收，本次返回 `SourceCacheCapacity`。Parent 若已有至少一个 Piece 的物理字节余量就切到逐 Piece，否则短暂等待清理，受半个传输超时的等待窗口约束；其他不确定错误走传输失败路径。owner 同时在维护循环中回收已空闲 420 秒、无 lease 的 Ready Region。 [容量压力与 lease](../dragonfly-client-storage/src/urma/read_table.rs) · [短时重试](../dragonfly-client-storage/src/server/urma.rs) · [空闲回收](../dragonfly-client-storage/src/urma/runtime.rs)

```mermaid
sequenceDiagram
    participant O as Fabric owner 与 cache
    participant W as Source Worker
    participant U as UMDK Provider
    O->>O: Ready 且零 lease，命中 LRU 或空闲条件
    O->>O: Retiring，停止新租约
    O->>W: 满足门槛后派发 cached_cleanup
    W->>U: unregister Segment
    U-->>W: native 结果
    alt 注销成功
        W->>W: 依撤权契约释放 backing 和 token 引用
        W-->>O: verified retirement
        O->>O: 删除条目和描述符，归还物理预算
    else 回收失败
        W-->>O: 清理失败
        O->>O: 保留 owner 和预算，按清理策略推进
    end
```

Storage GC 可照常 unlink：映射及打开文件延迟旧 inode 的释放，路径重建由新 inode 产生新 Cache Key。当前回收通过容量、空闲维护和 shutdown 驱动，GC 没有直接的 Region 注销回调。file backing 可能延迟实际磁盘空间回收，anonymous backing 释放临时文件映射后，cache 仍可持有同一个打开文件。当前分支依赖完成数据的不可变约定，同一 inode 的外部覆盖或 truncate 超出此保证。 [打开文件生命周期](../dragonfly-client-storage/src/read_source_file.rs) · [anonymous backing](../dragonfly-client-storage/src/urma/ffi/read/source.rs) · [GC 后的空闲回收测试](../dragonfly-client-storage/src/urma/runtime.rs)

### 9.3 Destination Pool、预算与隔离

Destination 先按 peer 预约 active owner，再使用 `ReadBufferPool::take`。池按精确分配长度维护仍注册的空闲 Segment，命中把空闲占用转给活跃 owner。miss 时按最大尺寸优先淘汰空闲段，为活跃和新申请的字节留空间，再调用 native 分配并注册。归还只接收已经完成清理和 CPU 消费的 lease；池留存达到上限时关闭 Segment。池没有 per-peer 空闲 charge，活跃加留存的字节共同受 Destination 上限控制。native 关闭失败时，保留 handle 和占用。 [Destination Pool](../dragonfly-client-storage/src/urma/destination_pool.rs) · [Child owner](../dragonfly-client-storage/src/urma/read_child_owner.rs)

| 预算维度 | 记账模型 |
| --- | --- |
| 进程物理预算 | `totalBytes` 与 Source/Destination 分区同时检查字节、条目。逐 Piece Source 按其注册量计一笔，Cached Region 的物理注册无论共享给多少 peer 只计一笔 |
| per-peer 预算 | 专用 Source/Destination 按 owner 计费，共享 Source 按该 peer 实际借用的 Piece 字节和 lease 条目计费。Region 准入与 lease 准入各自可能失败 |
| 条目 | 各 `ReadCapacity` 的 entries 为 `floor(配置字节 / 64KiB)`，每次注册或适用的 lease 实际占一项。64 KiB 是容量换算单位；native 分配与注册范围按请求与对齐约束决定 |
| Quarantine | 保留资源继续占原有 charge。quarantine bytes/entries 是停止新准入的阈值，达到阈值不能以强制注销释放容量。清理凭证成立后才归还 |
| 控制注册 | 独立 `controlBytes` 记账，按每个在册控制端点固定 132 KiB 计算 |

[预算定义与回收](../dragonfly-client-storage/src/urma/read_registry.rs) · [容量换算](../dragonfly-client-storage/src/urma/runtime.rs)

## 10. 并发模型与 WR 管理

Task 为调度得到的 Piece 子任务使用 `download.concurrentPieceCount` 限制并发。Parent 的 `maxConcurrentTransfers` 同时用于接受连接的 semaphore 和 lane 的传输准入；每条 lane 可有多笔在途 Piece。Child 传输窗口 `maxOutstandingPerPiece` 限本 Piece 在途 WR；`ReadWrCredits` 再按 `min(maxOutstandingPerPeer, shared JFS depth)` 限同一 peer 所有 Piece，并以共享 JFS 深度限制全进程。配置的共享数据 JFC 深度默认各 4096，启动时验证设备能力；数据 JFS 有效深度取配置值与设备 `max_jfs_depth` 的较小值。某 peer 的一笔 CQE 可以唤醒不同 peer 上等待共享 credit 的任务。 [Task 并发](../dragonfly-client/src/resource/task.rs) · [Parent 准入](../dragonfly-client-storage/src/server/urma.rs) · [共享端点与深度](../dragonfly-client-storage/src/urma/runtime.rs) · [WR credits](../dragonfly-client-storage/src/urma/wr_admission.rs)

`effective_max_read_size` 取两端通告值的较小值，每端通告值也受软件配置和 provider 能力约束。调度端从尚未接受的字节起按 `min(剩余字节, effective_max_read_size)` 构造 WR。本地 SGE 偏移跟踪已接受长度，远端 SGE 再加 Offer 的 `source_offset`。

| 32 MiB Piece 的有效 READ 上限 | READ WR 数 | 默认单 Piece 窗口 8 下的行为 |
| --- | --- | --- |
| 32 MiB 或以上 | 1 | 需要一个 WR credit |
| 16 MiB | 2 | credit 充足时可同时在途 |
| 4 MiB | 8 | 单 Piece 窗口可容纳全部；仍受 peer 和全局额度约束 |
| 2 MiB | 16 | 最多 8 个同时在途，CQE 归还 credit 后继续补充 |

若同一 peer 有 16 个 32 MiB Piece，且有效上限为 4 MiB，每笔最多申请 8 个在途 WR。默认 per-peer 上限 64，实际共享深度至少 64 时，这批 Piece 合计至多占 64 个在途 WR。得到 credit 的 Piece 数随时序与其他 peer 的占用变化，当前实现通过进度通知和重试推进，没有按 Piece 配额保证严格公平性。 [WR 切分与通知](../dragonfly-client-storage/src/urma/read_transfer/child.rs) · [范围偏移和计数](../dragonfly-client-storage/src/urma/read_child_owner.rs)

- **Post batch。** 一条 owner command 带多个长度，`ReadOwners::post_batch` 循环调用 native 单 WR 提交。当前批量化省去每 WR 一次异步命令往返。遇到 credit 不足时返回已接受前缀（允许 0），driver 从当前 `accepted_bytes` 等待并继续。native post 失败分明确拒绝和返回状态不确定，已接受前缀不会重新提交，尚可能在设备上的 WR 保留句柄与路由。 [批量提交](../dragonfly-client-storage/src/urma/read_table.rs) · [C post 与 bad_wr](../dragonfly-client-storage/src/urma/ffi/shim.c)
- **CQE 与退休。** 数据 `CompletionRouter` 按最多 16 条轮询。READ `user_ctx` 使用保留命名空间和单调序号，`ReadOwners` 登记对应的 owner、Jetty、长度。CQE 以有效 context、send JFC、事件类型、方向及本地 Jetty 校验，长度来自登记的 WR，状态决定成功或失败。provider 实测形状可报告 opcode 与 completion length 为 0。按身份处理的方式支持乱序完成；重复或不匹配 CQE 不能释放另一条 WR。合法退休后删除路由、回收 WR/credit、更新字节数，通知等待同一 peer 或共享 JFS 的传输。 [批量轮询](../dragonfly-client-storage/src/urma/completion.rs) · [路由校验](../dragonfly-client-storage/src/urma/read_table.rs) · [owner 身份与退休](../dragonfly-client-storage/src/urma/read_child_owner.rs)
- **独立慢路径。** Source worker 数决定 native 源操作的并行度，cache claim、逻辑准入及结果归属仍由 owner 串行处理。Storage `maxConcurrentStorageWrites` 只限制定位写入，CRC32 可以先执行。增加 READ 深度仍可能让完成后等待 Storage 的 Destination lease 占满内存预算，因此需要同时观察写入许可排队、阻塞线程池排队与 Destination 占用。 [Source workers](../dragonfly-client-storage/src/urma/read_source_workers.rs) · [定位写入许可](../dragonfly-client-storage/src/content_linux.rs)

## 11. 资源生命周期与正确性

### 11.1 所有者、结束条件与销毁顺序

| 生命周期 | 持有者与释放条件 |
| --- | --- |
| Fabric | 进程共享门面发起启动和停止，owner 拥有 native Runtime。关闭时首先停止准入，推进控制端点、peer、缓存和 worker 退休；可证明安全时释放共享 Jetty、JFC、空闲 Destination Pool 和 Context。状态不确定时保留 Runtime，保持单 Runtime 门禁 |
| Peer / Lane | lane 承载控制消息和 active transfer。停止 lane 后 Runtime 将对应 Peer 标记 draining，待其 owner、Target 引用及控制端点清理完成才回收 Peer ID。peer ID 重用增加 generation。普通 Peer 退休继续保留共享数据 Jetty |
| Transfer | Child/Parent 各自验证会话、transfer、metadata 和 Segment generation。完成或取消后，控制路由结束并记录 tombstone，对迟到或重复帧按状态处理 |
| 专用 Source | `SourceLease` 跟踪从未发布到暴露、Child drain 和撤权的过程。满足 provider 注销条件后 unregister，再经释放阶段归还 backing、token 引用及预算 |
| Cached Region | Cache entry 拥有物理注册，transfer 持有逻辑 lease。交互完成只归还该 lease，Region 清理要求禁止新租约、无活跃/保留 lease、注册结果已知，以及通过 provider 撤权门禁 |
| Imported Segment | 每个 Child owner 持有远端 Segment import；停止提交并验证所有在途 WR 已退休后才 unimport。unimport 失败保留 import 及相关 Target/Segment 引用 |
| Destination | Child owner 持有 local Segment。unimport 后才能发布 CPU lease；Storage 完成所有读取后回收为可复用 pool entry，或明确注销释放。丢弃未回收 lease 保留占用，避免 blocking worker 还在读取 |
| READ WR | 接受后持有句柄、credit、读写 Segment 和端点引用，匹配 CQE 退休它。完成错误可证明该 WR 退休，但其传输不能发布成功结果。状态不确定时保留 WR 或其守护状态并停止该传输的继续提交 |

[Fabric 停机顺序](../dragonfly-client-storage/src/urma/runtime.rs) · [Source lease](../dragonfly-client-storage/src/urma/read_source_lease.rs) · [Child owner](../dragonfly-client-storage/src/urma/read_child_owner.rs) · [Destination lease](../dragonfly-client-storage/src/client/urma_read.rs) · [状态与 tombstone](../dragonfly-client-storage/src/urma/read_protocol.rs)

### 11.2 完成语义和 Provider 契约

一条 CQE 只退休一条 WR，Piece 传输成功要求精确覆盖 Piece 长度、全部 WR 退休且无错误。随后停止 post、unimport Source、发布只读 Destination，再发送 `ReadDone`。Parent 收到匹配的 `ReadDone` 后按 Source 策略收尾并发送 `Done`。Child 收到 `Done` 后才把 lease 交给 Storage。真正的业务完成发生在定位写入、摘要检查和元数据提交之后。控制帧成功或 DMA 完成也不能代替磁盘写入或 writeback 策略。

远端访问撤权需要部署方验证 provider 的 unregister 前置条件以及旧授权在撤权后失效。当前发布开关 `providerRevocationValidated` 是部署方确认，代码依据该确认调用两阶段注销/释放。超时、EOF、协作式 drain 和从本地队列删除路由只能分别描述通信、协议或本地状态。专用 Source 的异常回收通过 Parent lane 关闭入口和 provider 契约推进，`close_lane` 回执本身是本地退休调用结果，Runtime 最终删除 `PeerTarget` 仍依赖持有者门槛。对于 Cached Source，Offer 里同时有 Region 的 provider 描述符和 Piece 的协议范围，当前物理授权粒度是 Region，部署依赖受信 peer 遵守 Piece 范围和会话协议。 `fabricTag` 用于兼容性分组，部署层负责可信边界。 [Parent 注销和释放](../dragonfly-client-storage/src/urma/read_transfer/parent.rs) · [Parent 失败清理](../dragonfly-client-storage/src/server/urma.rs) · [Peer 回收](../dragonfly-client-storage/src/urma/runtime.rs) · [Offer 范围](../dragonfly-client-storage/src/urma/read_protocol.rs) · [Shim 注销与最终释放](../dragonfly-client-storage/src/urma/ffi/shim.c)

Guard 与 handoff 把异步请求取消纳入清理流程。native 可能已接受请求时，丢掉 oneshot receiver 不会删除 owner。晚到的注册/分配结果由 owner 或 worker 归档，能够验证清理才归还费用。未知 WR、未能关闭的 import、已暴露且未验证 drain 的 Source 和底层不确定错误会保留相应 bundle；强制释放这类内存可能使设备访问已复用的地址，或者令 CPU blocking worker 读到失效指针。 [Handoff 与 guard](../dragonfly-client-storage/src/urma/read_handoff.rs) · [worker 回执与 orphan 清理](../dragonfly-client-storage/src/urma/runtime.rs)

### 11.3 Source Segment 状态机

```mermaid
stateDiagram-v2
    [*] --> Reserved
    Reserved --> Registering: dispatch native
    Registering --> Released: verified rejection
    Registering --> Ready: descriptor available
    Registering --> Retained: ownership uncertain
    Ready --> Exposed: publish transfer lease
    Exposed --> Ready: cached lease drained
    Exposed --> Retiring: dedicated lease drained
    Exposed --> Retained: exposure uncertain
    Ready --> Retiring: cache eviction with zero leases
    Retained --> Retiring: ownership and drain gates satisfied
    Retiring --> Unregistered: provider contract and unregister success
    Retiring --> Retained: cleanup uncertain
    Unregistered --> Released: verified release of backing and charge
    Released --> [*]
```

图中的 `Exposed` 是 transfer lease 的状态。Cached Region 本身可以保持 `Ready` 并服务其他 lease；`Retained` 只有重新获得足够的清理证据时才进入可回收状态。

### 11.4 Destination Buffer 状态机

```mermaid
stateDiagram-v2
    [*] --> Reserved
    Reserved --> LocalRegistered: pool hit or new registration
    LocalRegistered --> Reading: remote Segment imported
    Reading --> Drained: all accepted WRs retired
    Drained --> Unimported: remote unimport succeeds
    Unimported --> Published: successful immutable span
    Published --> Recyclable: Storage stops reading and recycles
    Recyclable --> Pooled: pool accepts Segment
    Recyclable --> Released: verified close
    Pooled --> LocalRegistered: next exact size hit
    Pooled --> Released: verified eviction or shutdown
    Reserved --> Released: clean creation rejection
    LocalRegistered --> Retained: uncertain creation or cleanup
    Reading --> Retained: unresolved completion
    Drained --> Retained: unimport failed
    Published --> Retained: lease dropped without recycle
    Retained --> Released: verified cleanup where possible
```

### 11.5 Transfer 状态机

```mermaid
stateDiagram-v2
    [*] --> WaitingOffer: BufferReady
    WaitingOffer --> Reading: matching SegmentOffer
    Reading --> WaitingDone: drain and unimport then ReadDone
    WaitingDone --> TransportComplete: matching Done
    TransportComplete --> PieceComplete: Storage write and metadata commit
    WaitingOffer --> Cancelling: timeout or protocol error
    Reading --> Cancelling: timeout or failed work
    Cancelling --> TransferCancelled: matching cancellation terminal
    Cancelling --> LaneFailed: missing drain proof or broken control
    WaitingDone --> LaneFailed: missing or invalid Done
    TransportComplete --> TCPFallback: Storage failure
    TransferCancelled --> TCPFallback: Piece attempt failed
    LaneFailed --> TCPFallback: Piece attempt failed
```

## 12. 异常处理与 TCP 回退

普通 TCP Piece 客户端由业务层选择，URMA 的失败资源在 Fabric 中独立收尾。回退保留本次 Piece 占位，以 TCP 结果覆写整个区间，避免复用失败的部分写入。TCP 也失败时交由原有 Task 重试和调度机制处理。缺少可用的 TCP Piece 地址时走原有 Piece 路由条件。 [Piece 回退入口](../dragonfly-client/src/resource/piece.rs)

| 失败阶段 | 资源处理与隔离 | Child 业务动作 |
| --- | --- | --- |
| Feature 缺失、设备或 Fabric 初始化失败、Parent 监听失败 | Parent 只有监听和 Fabric 就绪后才宣布能力；失败保留常规 TCP 服务。可回滚的 native 初始化资源在启动路径清理 | 选择 TCP；Child 初始化失败存在 300 秒重试间隔 |
| 发现超时、旧 Peer、Fabric Tag / TP / 控制模式或版本不兼容 | 尚无 Piece Source/Destination；握手阶段若已创建 lane/控制端点，由 guard 请求退役 | TCP。明确的能力不兼容按 60 秒处理 |
| Source 预算或注册失败 | 缓存几何、完整性、可处理的容量拒绝可改用专用 Piece。已知失败可撤销 reservation；结果不明保留 owner、文件和预算，避免再次注册重叠范围 | 可靠的缓存降级可继续 URMA；传输失败则 TCP |
| Destination 分配或 Segment import 失败 | 已知拒绝撤销 reservation，并归还或关闭已准备的 Destination；部分建立但清理状态不明进入隔离 | 终止本次 URMA，走 TCP |
| WR credit 不足／部分接受 batch | 对已接受前缀保留路由，等待 CQE 归还额度后从已接受字节继续。单纯额度不足不会隔离 | 保持 URMA 直到完成或超时 |
| native post 明确拒绝／接受状态不明 | 已接受前缀继续跟踪；Shim 只在 `bad_wr` 明确指出拒绝时安全归还该未投递对象。状态不明保留句柄和 credit；遇到丢失句柄则阻止后续提交 | 停止该尝试、推进清理，再由 TCP 重试 |
| CQE error 或身份不匹配 | 可匹配的错误 CQE 退休该 WR，并标记本次读取失败；身份或队列形状不匹配时保留相应资源，错误可以升级为 Fabric failure | 无成功 lease，TCP |
| READ 超时、断开控制、丢失终止帧 | Child 停止提交、尝试 retire/unimport，能验证 WR drain 时才发送适用的 `CancelDrained`，已发布本地 lease 的失败分支另走 recycle。Parent 专用 Source 进入 retained ledger，Cached 暴露 lease 没有 drain 证据时阻止 Region 回收 | 可以通过 TCP 重读，native 清理继续遵循原先的凭证 |
| CRC mismatch、Storage 写入失败 | Storage 等待读 lease 的阻塞任务并尝试回收，保留 Piece 下载占位，无成功提交。CRC 不匹配或写入失败可能留下部分或完整写入的文件区间 | TCP 重写完整 Piece，并经既有校验与提交路径 |
| Peer 退休 | 停止该 lane 与控制端点，阻止该 generation 新工作，等待对应 WR、owner 及 Target 引用。控制端点单独处理 SEND 退休与预投 RECV 的销毁条件 | 后续请求可换 lane；本次下载失败仍可 TCP |
| Fabric failure／进程 Shutdown | 发布失败或停止就绪状态，撤下 Parent 能力、停止新准入、推进缓存及队列；停机可对共享 Jetty 发 ERROR 并轮询 flush 事件，最后按依赖关系销毁。无法证明安全时保留资源、报告清理失败 | 存活的业务流程继续用 TCP；失败 Fabric 回收后才具备重建条件 |

Downloader 对一般传输失败删除 READ client 与发现缓存，按 Parent 退避（2 秒起、最高 60 秒），成功后清除。只有实际返回 `Error::Busy` 的分支跳过淘汰和退避；当前 Source 容量错误可在 Parent 内部转逐 Piece，跨控制链路传播的失败可能表现为断链或其他错误。数据 Credit 不足由 owner 进度驱动，本身无需 TCP 重试。 [Downloader 分类与退避](../dragonfly-client/src/resource/piece_downloader.rs) · [错误传递与 lane](../dragonfly-client-storage/src/server/urma.rs) · [取消清理](../dragonfly-client-storage/src/urma/read_transfer/child.rs) · [Runtime 停机](../dragonfly-client-storage/src/urma/runtime.rs)

## 13. 性能设计与测量口径

```mermaid
flowchart TB
    subgraph TCP["Linux TCP Piece"]
        TFile["Parent 文件页缓存"] --> TSend["sendfile 系统调用 · 内核 Socket"]
        TSend -->|NIC 传输| TRx["Child 内核 Socket"]
        TRx -->|Socket 读取 · 内核到用户态| TUser["Piece 流缓冲区"]
        TUser --> TWrite["CRC 与定位写入 · 用户态到文件页缓存"]
    end
    subgraph Exact["URMA Piece"]
        EFile["Parent 文件"] --> EMap["mmap 或 reader · 可能需要 staging memcpy"]
        EMap --> EReg["每 Piece 注册与描述符发布"]
        EReg -->|UB READ DMA| EBuf["Child 注册缓冲区"]
        EBuf --> EWrite["同一缓冲区做 CRC 与 pwritev"]
    end
    subgraph Cached["URMA Cached"]
        CFile["完整 Parent 文件"] --> CMap["首次 mmap · anonymous 再 memcpy"]
        CMap --> CReg["每 Region 注册一次 · 命中只取 lease"]
        CReg -->|UB READ DMA| CBuf["Child 注册缓冲区"]
        CBuf --> CWrite["同一缓冲区做 CRC 与 pwritev"]
    end
```

Linux Parent 的 TCP 主路径已用 `sendfile_range` 从文件页缓存向 Socket 发送。比较时应纳入 TCP 接收侧、URMA 注册/撤权、UB 搬运与两种 Child 写入路径的实际成本。URMA 的 DMA 结束于 Child 注册内存，文件写入仍经过 Storage、系统调用和内核缓存。 [Linux TCP sendfile](../dragonfly-client-storage/src/server/tcp.rs) · [流写入与 READ lease 写入](../dragonfly-client-storage/src/content_linux.rs)

| 优化 | 收益来源与适用条件 | 观测重点 |
| --- | --- | --- |
| RM READ 与多 Piece 并发 | Parent 无需投递 Piece 数据 SEND，Child 按窗口驱动设备搬运；多 Piece 补齐在途请求，覆盖控制、设备和队列等待 | WR 在途深度、完成速率、Parent/Child CPU 和失败率 |
| 大 WR 与批量调度 | 同样字节数需要更少的 post、CQE 路由和 credit 操作。一个 command 可带多条 WR，减少 async/owner 往返；有限窗口避免排队和设备队列耗尽 | `read_wr_count`、post 次数、CQE 批次、队列等待；按 Piece 大小及设备上限分组 |
| mmap、Cached Source 与 backing | 对齐 mmap 可省 C staging memcpy。缓存命中复用 native Segment，将 token/注册、撤权固定成本摊到多个读取；anonymous 的首次 memcpy 与潜在 provider 差异要单列 | `source_backing`、`register_alloc_ns`、`register_copy_ns`、`register_seg_ns`、`revoke_ns`、注册占用、冷/热路径 |
| Source worker | 将可能缺页、拷贝或阻塞的源注册和回收移出 CQ owner，减小慢操作阻塞控制和 READ 进度的概率；受 provider 同一 Context 并发契约约束 | worker queue、准备与注册耗时、CQE 进度、backing 类型 |
| Destination Pool 与 lane 复用 | 同尺寸 buffer 命中省分配和再注册，代价是空闲注册字节保留；lane 复用摊薄发现、描述符交换和 Target import | pool hit/miss、Destination 占用、session reused 与冷/热延迟 |
| CRC 与 Storage Write 并行 | 已完成的不可变 Destination lease 可同时给 CRC 和定位写入读取。写入 semaphore 约束磁盘压力，CRC/写入仍可能争抢内存带宽 | `digest_ns`、`pwrite_admission_ns`、`pwrite_blocking_queue_ns`、`pwrite_ns`、`pwrite_calls` |
| TCP 对比 SEND/RECV 控制 | SEND/RECV 将握手后的小帧搬到 UB，代价是每 lane 的 CQ、缓冲区、copy/reorder 和 owner 调度。piece 数据 READ 相同，应固定 backing、窗口和拓扑再比较 | 控制帧时延、owner CPU、端点数量和注册预算、`wait_read_done_ns` |

性能报告应分别展示 native、带控制和缓存的纯传输、dfdaemon 端到端三组口径。纯传输探针的排除项和端到端对照见第 15 节。该提交中的测试入口支持下述对照，实测数字需来自同一软硬件配置和 workload，并附运行日志。

## 14. 构建、配置与部署

启用 `urma` Cargo feature 需要 Linux、C 编译器与 `libclang`，以及目标 UMDK 的 `urma_api.h` 和 `liburma.so`。若 UMDK 装在自定义目录，通过 `UMDK_INCLUDE_DIR` 和 `UMDK_LIB_DIR` 指定构建路径，并确保运行时动态链接器能加载 `liburma.so`。 [构建脚本](../dragonfly-client-storage/build.rs)

```bash
cargo build -p dragonfly-client --release --bin dfdaemon --features urma
```

以下是同一节点同时充当 Child 和 Parent 的配置片段。`providerRevocationValidated: true` 表示部署方已经在目标 provider、驱动和固件组合上确认撤销语义，默认值为 `false`。设备名与 EID 索引按节点填写，互通节点使用一致的 `fabricTag`、`tpType` 和 `controlTransport`。 [配置定义](../dragonfly-client-config/src/dfdaemon.rs) · [Parent 发布门禁](../dragonfly-client-storage/src/server/urma.rs)

```yaml
download:
  protocol: urma
storage:
  server:
    urma:
      enable: true
      device: "<本机 URMA 设备名>"
      eidIndex: 0
      fabricTag: "<同一 Fabric 的标识>"
      transportMode: rm
      tpType: ctp
      port: 4008
      read:
        providerRevocationValidated: true
        controlTransport: tcp
        registration:
          mode: piece
```

仅承担 Child 角色的节点可以将 `storage.server.urma.enable` 保持为 `false`，并保留 `download.protocol: urma`、设备、Fabric 和 `read` 配置。Parent 启用 Region 缓存时，将 `mmapContent` 设为 `true`，将 `read.registration.mode` 设为 `cached`，并按需设置 `backing` 和 `maxRegionBytes`。回滚时将 `download.protocol` 改回 `tcp`，并将 `storage.server.urma.enable` 改为 `false` 后重启。 [启动流程](../dragonfly-client/src/bin/dfdaemon/main.rs) · [Child 配置读取](../dragonfly-client/src/resource/piece_downloader.rs) · [Cached Source 准入](../dragonfly-client-storage/src/server/urma.rs)

| 关键参数 | 默认值 | 关联与用途 |
| --- | --- | --- |
| `download.protocol` / `download.concurrentPieceCount` | `tcp` / `8` | 前者选择 Child 下载路径，后者是 Task 层 Piece 并发；加大并发需要检查 Destination 和 WR credit |
| `enable` / `port` / `eidIndex` | `false` / `4008` / `0` | Parent 发布开关、TCP rendezvous 监听端口、本地设备 EID 索引。双机正常传输需连通普通 TCP Piece 端口与 rendezvous 端口 |
| `transportMode` / `tpType` / `read.controlTransport` | `rm` / `ctp` / `tcp` | RM 是当前支持模式。两端配置兼容的传输类型、TP 和控制通道；变更 SEND/RECV 时按成对或成组切换 |
| `read` / `read.providerRevocationValidated` | 缺省 / `false` | Child 使用 URMA 需要 `read`，Parent 额外需要撤权验证通过。不能仅通过 Child 成功收包宣告门禁满足 |
| `transferTimeout` / `maxConcurrentTransfers` | `30s` / `64` | 前者进入发现、握手、传输和相关清理时限，允许 `1s` 到 `10m`；后者设置连接和 lane 传输准入 |
| `read.totalBytes` / `read.sourceBytes` / `read.destinationBytes` | `32GiB` / `16GiB` / `16GiB` | Source 与 Destination 之和应在 total 以内，Destination 池留存也纳入物理占用评估 |
| `read.perPeerSourceBytes` / `read.perPeerDestinationBytes` / `read.quarantineBytes` | `8GiB` / `8GiB` / `1GiB` | per-peer 不得超过对应分区。quarantine 达阈值停止新准入，保留项继续占原预算 |
| `read.maxOutstandingPerPeer` / `read.maxOutstandingPerPiece` | `64` / `8` | 根据实际 JFS 深度、Piece 并发与切片数配置。提高其中一个上限时，其他 credit 仍生效 |
| `read.maxReadSize` / `read.maxJfsSge` | `u32::MAX` 字节 / `4` | 软件 READ 大小上限和通告的 SGE 能力上限。单 WR 受双方 provider 和协议限制，当前实际 READ 使用单个源 SGE 和单个目标 SGE |
| `read.maxConcurrentStorageWrites` / `read.controlBytes` | `1024` / `16MiB` | 单独限制定位写入与控制缓冲。SEND/RECV 的配置最少覆盖一个 132 KiB 控制端点，多 lane 需要相应预算 |
| `mmapContent` / `read.registration.mode` / `read.registration.backing` | `false` / `piece` / `file` | mmap 影响逐 Piece backing 选择，也是 Cached 准入所需条件。backing 仅影响 Cached 的物理数据来源 |
| `read.registration.maxRegionBytes` / `read.sourceWorkers` | `1GiB` / `0` | Region 上限需结合 Piece 几何与 Source 预算；`0` 在 Piece 模式用 Fabric owner，在 Cached 模式自动启用一个 Source worker，`1–16` 可显式设置 |

逐 Piece 是最小灰度组合，用相同设备和目标文件验证回退后，再比较 Cached 与两种控制通道。对每次配置变更记录 provider 版本、Source/Destination 实际用量、并发、WR credit 和 fallback。旧 SEND/RECV 数据面的 `maxRegisteredBytes`、`txRegisteredBytes`、`maxInflightChunks` 等字段只用于兼容反序列化，RM READ 依上表的 `read` 配置生效。 [参数定义及校验](../dragonfly-client-config/src/dfdaemon.rs) · [Runtime 约束](../dragonfly-client-storage/src/urma/runtime.rs)

## 15. 测试验证与当前限制

### 15.1 源码测试覆盖

| 范围 | 现有测试与断言 | 源码 |
| --- | --- | --- |
| 配置与发现 | 默认禁用、RM/CTP 默认值、read 配置解析、Cached/anonymous 和 worker 选项、控制预算、v4 广告缺失 READ 端口兼容 | [配置测试](../dragonfly-client-config/src/dfdaemon.rs) · [发现测试](../dragonfly-client-storage/src/urma/rendezvous.rs) |
| 协议、状态机、路由 | Offer 边界和版本、错误会话和代际、迟到终止帧、取消及 drain、控制数据包重排、错队列或错误本地 Jetty | [状态测试](../dragonfly-client-storage/src/urma/read_protocol.rs) · [控制重排](../dragonfly-client-storage/src/urma/sendrecv_control.rs) · [CQE 路由](../dragonfly-client-storage/src/urma/read_table.rs) |
| 预算、并发、清理 | 多 Piece 争用共享 credit、部分接受、未知注册/WR 保留、cancel receiver 不销毁 owner、pool 命中和淘汰、跨 peer lease 阻止回收、空闲/停机退役 | [ReadOwners 测试](../dragonfly-client-storage/src/urma/read_table.rs) · [缓存测试](../dragonfly-client-storage/src/urma/read_source_cache.rs) · [Pool 测试](../dragonfly-client-storage/src/urma/destination_pool.rs) · [Runtime 测试](../dragonfly-client-storage/src/urma/runtime.rs) |
| Storage 与 C Shim | 部分 Range、短尾 Piece、重建 inode、定位写入并发和短写处理；C shim 用可控 provider 替身覆盖 Segment/Token/WR 及失败清理，`main` 有 14 组用例 | [Storage 缓存准入](../dragonfly-client-storage/src/read_storage_source.rs) · [Linux 写入](../dragonfly-client-storage/src/content_linux.rs) · [C shim 离线测试](../dragonfly-client-storage/tests/urma_read_shim_test.c) |

### 15.2 真机与基准矩阵

| 验证层 | 方法 | 记录项 |
| --- | --- | --- |
| 功能与混部 | 两台真实 URMA 节点验证三类 Piece 的传输。分别验证旧 Peer、协商不匹配、传输中断和 TCP 回退 | 最终文件摘要、Piece 完成状态、回退结果、资源保留与回收情况 |
| Provider 生命周期 | 在计划部署的版本组合上验证正常完成、取消和断连后的资源清理，以及源 Segment 撤销后的访问隔离 | 设备、驱动、固件和 UMDK 版本，测试证据及资源回收结果 |
| 纯 READ | 双机运行 `rm_read_native_bandwidth`（B）与 `rm_read_cached_piece_bandwidth`（C）。B 测 native READ，C 加入 Cached 租约、Piece 状态机和 SEND/RECV 控制。两者的计时均排除 CRC 和 Storage 写入 | GiB/s、Gbps、WR 深度、CQ 完成耗时，分别记录 `file` 与 `anonymous` backing |
| `dfdaemon` 端到端 | 固定文件、Piece 大小、并发、磁盘与硬件，对比 TCP、RM READ `piece`、RM READ `cached`。Cached 下分别记录首次注册和命中场景，单独对比 TCP 与 SEND/RECV 控制 | 任务吞吐、Piece P50/P99、CPU、注册内存、缓存命中、回退率，以及注册、READ、CRC 和写入各阶段耗时 |

真机连通性入口为 `rm_read_memory_to_memory_session`。双机带宽探针通过 `URMA_BW_ROLE`、`URMA_BW_ADDR`、`URMA_BW_DEVICE`、`URMA_BW_FILE` 等变量配置两端，测试名需显式执行 `-- --ignored --nocapture`。端到端可按 `task_id`、`piece_id` 关联日志，使用 `register_ns`、`read_completion_ns`、`digest_ns`、`pwrite_admission_ns` 和 `pwrite_ns` 定位耗时。交付评审时附双机实测数据和 provider 撤销验证记录。 [连通性测试](../dragonfly-client-storage/src/urma/read_session_harness.rs) · [带宽探针](../dragonfly-client-storage/src/urma/read_bandwidth_probe.rs) · [READ 日志](../dragonfly-client-storage/src/client/urma_read.rs) · [写入日志](../dragonfly-client-storage/src/content_linux.rs)

```bash
cargo test -p dragonfly-client-storage --features urma rm_read_memory_to_memory_session -- --ignored --nocapture
cargo test -p dragonfly-client-storage --features urma rm_read_native_bandwidth -- --ignored --nocapture
cargo test -p dragonfly-client-storage --features urma rm_read_cached_piece_bandwidth -- --ignored --nocapture
```

前一个入口验证受控会话内的数据完整性与协作生命周期，可按 harness 的设备、EID 和 Parent/Child 环境变量运行。B/C 按探针要求准备文件与双机角色，报告相同的 `URMA_BW_PIECE_BYTES`、`URMA_BW_REGION_BYTES`、`URMA_BW_DEPTH`、测量时长与 backing。结果行 `URMA_BW_RESULT` 包含完成字节、耗时和带宽，计入 drain。B 另有 `URMA_BW_NATIVE` 统计，包含空 CQ poll、平均在途 WR 和 post 到 CQE 的主机侧耗时。C 固定使用 SEND/RECV 控制，B/C 的差值还包括软件状态机、控制和调度路径，因此 TCP/SEND/RECV 控制的单因素比较放在 E2E 组。 [harness 角色与结束校验](../dragonfly-client-storage/src/urma/read_session_harness.rs) · [探针参数、计时与模式](../dragonfly-client-storage/src/urma/read_bandwidth_probe.rs)

### 15.3 评审限制与待验证项

- **Provider 契约。** 在计划部署的 provider、设备、驱动、固件和 UMDK 组合上验证 RM+CTP/RTP 的导入与 READ、CQE `user_ctx` 及错误完成语义、控制预投递 RECV 的销毁语义、共享 Context 上不同 Segment 的并发操作，以及 unregister 后的授权隔离。内存到内存 harness 的协作式 `ReadDone` 验证只覆盖其测试会话。 [C Shim 与 provider 交互](../dragonfly-client-storage/src/urma/ffi/shim.c) · [控制销毁](../dragonfly-client-storage/src/urma/native_control.rs) · [真机 harness](../dragonfly-client-storage/src/urma/read_session_harness.rs)
- **适配范围。** 当前 Fabric 为进程级单配置、共享单个数据端点；Cached 仅适用于可证明完整落盘的普通 Task。Region 授权范围与 Storage GC 行为见第 9、11 节。上线评审应将共享 JFS 饱和、缓存压力和长时间 retained 的行为纳入混部及容量验证。
- **性能证据。** 当前分支内的交付材料提供探针与阶段日志，评审时需要附可比的双机端到端数据。优化顺序以实测瓶颈为依据。若 owner 调度或 CQ 轮询成为瓶颈，再评估多端点分片或其他进度推进方式；若注册内存或 GC 成为瓶颈，先测 Region 大小、backing、回收等待及驻留量，再评估更细的准入或淘汰。若 Storage 首先饱和，优先测写入许可、线程池排队和 writeback。
