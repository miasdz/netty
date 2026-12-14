# NIO传输实现

<cite>
**本文档引用的文件**   
- [NioEventLoopGroup.java](file://transport/src/main/java/io/netty/channel/nio/NioEventLoopGroup.java)
- [NioEventLoop.java](file://transport/src/main/java/io/netty/channel/nio/NioEventLoop.java)
- [AbstractNioChannel.java](file://transport/src/main/java/io/netty/channel/nio/AbstractNioChannel.java)
- [NioSocketChannel.java](file://transport/src/main/java/io/netty/channel/socket/nio/NioSocketChannel.java)
- [NioServerSocketChannel.java](file://transport/src/main/java/io/netty/channel/socket/nio/NioServerSocketChannel.java)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能考虑](#性能考虑)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录](#附录)

## 简介
本文件系统性梳理 Netty 基于 Java NIO 的传输实现，重点覆盖：
- Selector 机制与 Channel 注册、事件监听与处理流程
- NioEventLoopGroup 的工作机制、线程模型与任务调度策略
- NioSocketChannel 与 NioServerSocketChannel 的连接建立、数据读写、关闭处理等细节
- NIO 传输的配置选项、性能调优参数与常见问题解决方案
- 使用示例与与其他传输的性能对比思路

## 项目结构
Netty 的 NIO 传输位于 transport 模块的 channel.nio 与 channel.socket.nio 包中。关键类职责如下：
- NioEventLoopGroup：多路复用 I/O 事件循环组，负责创建和管理 NioEventLoop
- NioEventLoop：单线程事件循环，封装 Selector 轮询与任务调度
- AbstractNioChannel：所有基于 Selector 的 Channel 抽象基类，统一注册、去注册、兴趣位变更、连接超时等逻辑
- NioSocketChannel：客户端 SocketChannel 的 NIO 实现
- NioServerSocketChannel：服务端 ServerSocketChannel 的 NIO 实现

```mermaid
graph TB
subgraph "事件循环层"
ELG["NioEventLoopGroup"]
EL["NioEventLoop"]
end
subgraph "通道抽象层"
ANC["AbstractNioChannel"]
NSC["NioSocketChannel"]
NSSC["NioServerSocketChannel"]
end
ELG --> EL
EL --> ANC
ANC --> NSC
ANC --> NSSC
```

**图表来源**
- [NioEventLoopGroup.java:37-182](file://transport/src/main/java/io/netty/channel/nio/NioEventLoopGroup.java#L37-L182)
- [NioEventLoop.java:38-234](file://transport/src/main/java/io/netty/channel/nio/NioEventLoop.java#L38-L234)
- [AbstractNioChannel.java:50-592](file://transport/src/main/java/io/netty/channel/nio/AbstractNioChannel.java#L50-L592)
- [NioSocketChannel.java:54-533](file://transport/src/main/java/io/netty/channel/socket/nio/NioSocketChannel.java#L54-L533)
- [NioServerSocketChannel.java:43-252](file://transport/src/main/java/io/netty/channel/socket/nio/NioServerSocketChannel.java#L43-L252)

**章节来源**
- [NioEventLoopGroup.java:37-182](file://transport/src/main/java/io/netty/channel/nio/NioEventLoopGroup.java#L37-L182)
- [NioEventLoop.java:38-234](file://transport/src/main/java/io/netty/channel/nio/NioEventLoop.java#L38-L234)
- [AbstractNioChannel.java:50-592](file://transport/src/main/java/io/netty/channel/nio/AbstractNioChannel.java#L50-L592)
- [NioSocketChannel.java:54-533](file://transport/src/main/java/io/netty/channel/socket/nio/NioSocketChannel.java#L54-L533)
- [NioServerSocketChannel.java:43-252](file://transport/src/main/java/io/netty/channel/socket/nio/NioServerSocketChannel.java#L43-L252)

## 核心组件
- NioEventLoopGroup：提供多 EventLoop 实例，内部通过 NioIoHandler 工厂创建 NioEventLoop；支持自定义线程数、线程工厂、SelectorProvider、选择策略、拒绝策略和任务队列工厂。还提供 rebuildSelectors() 用于规避 epoll 100% CPU 问题。
- NioEventLoop：单线程事件循环，负责将 SelectableChannel 注册到 Selector，并在就绪时分发 CONNECT/WRITE/READ_AND_ACCEPT 等事件；暴露 register(SelectableChannel, interestOps, task) 以支持外部通道注册。
- AbstractNioChannel：统一处理非阻塞模式设置、注册/去注册、兴趣位变更（add/remove）、读挂起标志、连接超时、finishConnect、flush 控制、关闭清理等。
- NioSocketChannel：实现客户端连接、异步 connect、doReadBytes/doWriteBytes、文件区域传输、写聚合优化（gather write）与 SO_SNDBUF 自适应调整、输入输出关闭等。
- NioServerSocketChannel：实现服务端绑定、accept 新连接并包装为 NioSocketChannel、配置项透传至底层 JDK ChannelOption。

**章节来源**
- [NioEventLoopGroup.java:37-182](file://transport/src/main/java/io/netty/channel/nio/NioEventLoopGroup.java#L37-L182)
- [NioEventLoop.java:38-234](file://transport/src/main/java/io/netty/channel/nio/NioEventLoop.java#L38-L234)
- [AbstractNioChannel.java:50-592](file://transport/src/main/java/io/netty/channel/nio/AbstractNioChannel.java#L50-L592)
- [NioSocketChannel.java:54-533](file://transport/src/main/java/io/netty/channel/socket/nio/NioSocketChannel.java#L54-L533)
- [NioServerSocketChannel.java:43-252](file://transport/src/main/java/io/netty/channel/socket/nio/NioServerSocketChannel.java#L43-L252)

## 架构总览
下图展示了从应用调用到 NIO 内核的关键路径：EventLoopGroup 创建 EventLoop，Channel 在 EventLoop 上注册到 Selector，事件就绪后由 NioEventLoop 分发到 AbstractNioChannel 的 Unsafe 处理逻辑，最终落到具体 Channel 的 doXxx 方法。

```mermaid
sequenceDiagram
participant App as "应用代码"
participant ELG as "NioEventLoopGroup"
participant EL as "NioEventLoop"
participant CH as "AbstractNioChannel"
participant SC as "NioSocketChannel/NioServerSocketChannel"
participant SEL as "JDK Selector"
App->>ELG : 创建/获取 EventLoop
App->>CH : 创建 Channel 并 bind/connect
CH->>EL : register(Unsafe)
EL->>SEL : 注册 SelectableChannel + interestOps
Note over SEL : 系统事件就绪通知
SEL-->>EL : 返回就绪事件
EL->>CH : handle(IoRegistration, IoEvent)
CH->>SC : finishConnect()/read()/write()
SC-->>App : 回调 Pipeline 处理器
```

**图表来源**
- [NioEventLoopGroup.java:85-129](file://transport/src/main/java/io/netty/channel/nio/NioEventLoopGroup.java#L85-L129)
- [NioEventLoop.java:76-138](file://transport/src/main/java/io/netty/channel/nio/NioEventLoop.java#L76-L138)
- [AbstractNioChannel.java:463-495](file://transport/src/main/java/io/netty/channel/nio/AbstractNioChannel.java#L463-L495)
- [AbstractNioChannel.java:424-453](file://transport/src/main/java/io/netty/channel/nio/AbstractNioChannel.java#L424-L453)
- [NioSocketChannel.java:308-333](file://transport/src/main/java/io/netty/channel/socket/nio/NioSocketChannel.java#L308-L333)
- [NioServerSocketChannel.java:147-176](file://transport/src/main/java/io/netty/channel/socket/nio/NioServerSocketChannel.java#L147-L176)

## 详细组件分析

### NioEventLoopGroup 与 NioEventLoop：线程模型与任务调度
- 线程模型
  - NioEventLoopGroup 继承自多线程事件循环组，内部通过 NioIoHandler.newFactory(...) 创建 NioEventLoop
  - 每个 NioEventLoop 运行在一个独立线程上，维护一个 Selector，负责多路复用 I/O 事件
- 任务调度
  - 支持主任务队列与尾部任务队列（tailTaskQueue），通过 EventLoopTaskQueueFactory 注入
  - 拒绝策略默认 RejectedExecutionHandlers.reject()
- Selector 重建
  - rebuildSelectors() 遍历所有子 EventLoop 重建 Selector，规避 epoll 100% CPU 缺陷
- 外部通道注册
  - register(SelectableChannel, interestOps, NioTask) 允许将任意 SelectableChannel 注册到当前 EventLoop 的 Selector，并在就绪时回调 NioTask.channelReady

```mermaid
classDiagram
class NioEventLoopGroup {
+rebuildSelectors()
+newChild(executor, factory, args)
}
class NioEventLoop {
+register(ch, interestOps, task)
+rebuildSelector()
+registeredChannels()
+unwrappedSelector()
}
NioEventLoopGroup --> NioEventLoop : "创建/管理"
```

**图表来源**
- [NioEventLoopGroup.java:85-182](file://transport/src/main/java/io/netty/channel/nio/NioEventLoopGroup.java#L85-L182)
- [NioEventLoop.java:49-155](file://transport/src/main/java/io/netty/channel/nio/NioEventLoop.java#L49-L155)

**章节来源**
- [NioEventLoopGroup.java:37-182](file://transport/src/main/java/io/netty/channel/nio/NioEventLoopGroup.java#L37-L182)
- [NioEventLoop.java:38-234](file://transport/src/main/java/io/netty/channel/nio/NioEventLoop.java#L38-L234)

### AbstractNioChannel：注册、兴趣位与事件分发
- 非阻塞初始化
  - 构造时将底层 SelectableChannel 设置为非阻塞
- 注册与去注册
  - doRegister 将 Unsafe 作为 attachment 提交给 EventLoop.register，成功后保存 IoRegistration
  - doDeregister 取消注册并将 registration 置空
- 兴趣位变更
  - addAndSubmit/removeAndSubmit 安全地提交兴趣位变更，避免重复提交
- 读挂起与自动清除
  - clearReadPending 确保在读完或不再需要读时移除 READ 兴趣位
- 连接与超时
  - connect 流程包含立即成功/异步完成分支，支持连接超时定时任务
  - finishConnect 在事件就绪时被调用，完成后触发 pipeline 激活或失败回调
- 事件分发
  - handle 按顺序处理 CONNECT -> WRITE -> READ_AND_ACCEPT，避免 NotYetConnectedException 并优先尝试 flush 释放内存

```mermaid
flowchart TD
Start(["事件就绪"]) --> CheckConn{"是否 CONNECT?"}
CheckConn --> |是| FinishConn["remove OP_CONNECT<br/>unsafe.finishConnect()"]
CheckConn --> |否| CheckWrite{"是否 WRITE?"}
FinishConn --> CheckWrite
CheckWrite --> |是| ForceFlush["forceFlush()"]
CheckWrite --> |否| CheckRead{"是否 READ/ACCEPT?"}
ForceFlush --> CheckRead
CheckRead --> |是| DoRead["read()"]
CheckRead --> |否| End(["结束"])
DoRead --> End
```

**图表来源**
- [AbstractNioChannel.java:424-453](file://transport/src/main/java/io/netty/channel/nio/AbstractNioChannel.java#L424-L453)

**章节来源**
- [AbstractNioChannel.java:85-128](file://transport/src/main/java/io/netty/channel/nio/AbstractNioChannel.java#L85-L128)
- [AbstractNioChannel.java:154-224](file://transport/src/main/java/io/netty/channel/nio/AbstractNioChannel.java#L154-L224)
- [AbstractNioChannel.java:283-399](file://transport/src/main/java/io/netty/channel/nio/AbstractNioChannel.java#L283-L399)
- [AbstractNioChannel.java:463-495](file://transport/src/main/java/io/netty/channel/nio/AbstractNioChannel.java#L463-L495)

### NioSocketChannel：连接、读写与关闭
- 连接建立
  - doConnect 先可选本地绑定，再发起非阻塞 connect；若未立即完成则提交 CONNECT 操作
  - doFinishConnect 调用 finishConnect 完成连接
- 数据读取
  - doReadBytes 通过 RecvByteBufAllocator 估算读取大小，直接写入 ByteBuf
- 数据写入
  - doWrite 采用 gather write 优化，根据 SO_SNDBUF 动态调整最大聚合字节数，减少系统调用次数
  - 当缓冲区为空时清除 OP_WRITE，否则标记 incompleteWrite
- 关闭处理
  - shutdownOutput/shutdownInput/shutdown 组合调用，必要时在 close 前取消 key 以避免 spin loop（SO_LINGER 场景）

```mermaid
sequenceDiagram
participant App as "应用"
participant NSC as "NioSocketChannel"
participant ANC as "AbstractNioChannel"
participant JDK as "SocketChannel"
App->>NSC : connect(remote, local)
NSC->>NSC : doConnect()
NSC->>JDK : connect()
alt 未完成
NSC->>ANC : addAndSubmit(CONNECT)
else 已完成
NSC->>ANC : fulfillConnectPromise()
end
Note over JDK : 系统就绪
ANC->>NSC : doFinishConnect()
NSC->>JDK : finishConnect()
NSC-->>App : ChannelActive
App->>NSC : read/write
NSC->>JDK : doReadBytes/doWriteBytes
```

**图表来源**
- [NioSocketChannel.java:308-333](file://transport/src/main/java/io/netty/channel/socket/nio/NioSocketChannel.java#L308-L333)
- [NioSocketChannel.java:347-444](file://transport/src/main/java/io/netty/channel/socket/nio/NioSocketChannel.java#L347-L444)
- [NioSocketChannel.java:451-470](file://transport/src/main/java/io/netty/channel/socket/nio/NioSocketChannel.java#L451-L470)

**章节来源**
- [NioSocketChannel.java:54-533](file://transport/src/main/java/io/netty/channel/socket/nio/NioSocketChannel.java#L54-L533)

### NioServerSocketChannel：接受连接与配置
- 绑定与监听
  - doBind 调用底层 ServerSocketChannel.bind(localAddress, backlog)
- 接受连接
  - doReadMessages 调用 accept，成功则包装为 NioSocketChannel 加入列表
- 配置项
  - 内部 Config 类将 NioChannelOption 透传到 JDK ChannelOption，支持 get/setOptions

```mermaid
flowchart TD
Bind["doBind(local)"] --> Listen["底层 ServerSocketChannel.bind(backlog)"]
Listen --> Accept{"有连接到达?"}
Accept --> |是| NewCh["accept() -> new NioSocketChannel"]
Accept --> |否| Wait["等待事件"]
NewCh --> Return["返回新 Channel"]
```

**图表来源**
- [NioServerSocketChannel.java:147-176](file://transport/src/main/java/io/netty/channel/socket/nio/NioServerSocketChannel.java#L147-L176)

**章节来源**
- [NioServerSocketChannel.java:43-252](file://transport/src/main/java/io/netty/channel/socket/nio/NioServerSocketChannel.java#L43-L252)

## 依赖关系分析
- NioEventLoopGroup 依赖 NioIoHandler 工厂创建 NioEventLoop
- NioEventLoop 依赖 NioIoHandler 进行 Selector 管理与注册
- AbstractNioChannel 依赖 IoEventLoop/IoRegistration 完成注册与兴趣位提交
- NioSocketChannel/NioServerSocketChannel 依赖 JDK NIO Channel 与 SocketUtils 工具类

```mermaid
graph LR
ELG["NioEventLoopGroup"] --> |newFactory| NIH["NioIoHandler"]
ELG --> EL["NioEventLoop"]
EL --> |register| ANC["AbstractNioChannel"]
ANC --> NSC["NioSocketChannel"]
ANC --> NSSC["NioServerSocketChannel"]
```

**图表来源**
- [NioEventLoopGroup.java:85-129](file://transport/src/main/java/io/netty/channel/nio/NioEventLoopGroup.java#L85-L129)
- [NioEventLoop.java:49-138](file://transport/src/main/java/io/netty/channel/nio/NioEventLoop.java#L49-L138)
- [AbstractNioChannel.java:463-495](file://transport/src/main/java/io/netty/channel/nio/AbstractNioChannel.java#L463-L495)
- [NioSocketChannel.java:54-533](file://transport/src/main/java/io/netty/channel/socket/nio/NioSocketChannel.java#L54-L533)
- [NioServerSocketChannel.java:43-252](file://transport/src/main/java/io/netty/channel/socket/nio/NioServerSocketChannel.java#L43-L252)

**章节来源**
- [NioEventLoopGroup.java:37-182](file://transport/src/main/java/io/netty/channel/nio/NioEventLoopGroup.java#L37-L182)
- [NioEventLoop.java:38-234](file://transport/src/main/java/io/netty/channel/nio/NioEventLoop.java#L38-L234)
- [AbstractNioChannel.java:50-592](file://transport/src/main/java/io/netty/channel/nio/AbstractNioChannel.java#L50-L592)
- [NioSocketChannel.java:54-533](file://transport/src/main/java/io/netty/channel/socket/nio/NioSocketChannel.java#L54-L533)
- [NioServerSocketChannel.java:43-252](file://transport/src/main/java/io/netty/channel/socket/nio/NioServerSocketChannel.java#L43-L252)

## 性能考虑
- 写聚合与 SO_SNDBUF 自适应
  - NioSocketChannel 根据 SO_SNDBUF 计算最大聚合写入字节数，并在实际写入结果基础上动态调整，降低系统调用开销
- 写自旋与 OP_WRITE 管理
  - doWrite 使用 writeSpinCount 限制同一次事件循环中的写尝试次数，避免长时间占用事件循环
- 连接超时与取消
  - AbstractNioChannel 在异步连接时设置超时任务，取消连接时及时清理定时器与 Promise
- Selector 重建
  - NioEventLoopGroup.rebuildSelectors() 可规避特定平台（如 epoll）的 100% CPU 缺陷

[本节为通用指导，不直接分析具体文件]

## 故障排查指南
- 连接超时
  - 检查 connectTimeoutMillis 配置与网络状况；确认超时任务未被提前取消
- 写半包与背压
  - 关注 incompleteWrite 与 OP_WRITE 状态；适当调整 writeSpinCount 与 SO_SNDBUF
- 读忙轮询
  - 确保读完数据后调用 clearReadPending 移除 READ 兴趣位，避免空转
- 关闭卡住
  - 在 SO_LINGER > 0 场景下，prepareToClose 会取消 key 并切换到全局执行器，避免事件循环死锁

**章节来源**
- [AbstractNioChannel.java:305-335](file://transport/src/main/java/io/netty/channel/nio/AbstractNioChannel.java#L305-L335)
- [AbstractNioChannel.java:417-421](file://transport/src/main/java/io/netty/channel/nio/AbstractNioChannel.java#L417-L421)
- [NioSocketChannel.java:451-470](file://transport/src/main/java/io/netty/channel/socket/nio/NioSocketChannel.java#L451-L470)

## 结论
Netty 的 NIO 传输通过 NioEventLoopGroup/NioEventLoop 将多路复用与单线程事件循环解耦，配合 AbstractNioChannel 的统一抽象，实现了高效的连接生命周期管理、事件分发与资源清理。NioSocketChannel 与 NioServerSocketChannel 在此基础上提供了完善的连接、读写与关闭语义，并通过写聚合、写自旋、连接超时与 Selector 重建等机制保障高吞吐与稳定性。

[本节为总结性内容，不直接分析具体文件]

## 附录
- 使用示例（概念性步骤）
  - 服务端：创建 NioEventLoopGroup -> 创建 NioServerSocketChannel -> bind -> 添加 ChannelInitializer -> 启动
  - 客户端：创建 NioEventLoopGroup -> 创建 NioSocketChannel -> connect -> 添加 ChannelInitializer -> 发送/接收数据
- 与其他传输的性能对比思路
  - 基准测试维度：吞吐量、延迟、CPU 占用、GC 压力
  - 对比对象：NIO vs Epoll/KQueue vs io_uring（视平台而定）
  - 关键参数：线程数、SO_SNDBUF/SO_RCVBUF、TCP_NODELAY、写聚合阈值、选择策略

[本节为概念性内容，不直接分析具体文件]