# Discard示例详解

<cite>
**本文档引用的文件**
- [DiscardServer.java](file://example/src/main/java/io/netty/example/discard/DiscardServer.java)
- [DiscardServerHandler.java](file://example/src/main/java/io/netty/example/discard/DiscardServerHandler.java)
- [DiscardClient.java](file://example/src/main/java/io/netty/example/discard/DiscardClient.java)
- [DiscardClientHandler.java](file://example/src/main/java/io/netty/example/discard/DiscardClientHandler.java)
- [EchoServer.java](file://example/src/main/java/io/netty/example/echo/EchoServer.java)
- [EchoServerHandler.java](file://example/src/main/java/io/netty/example/echo/EchoServerHandler.java)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能考量](#性能考量)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录](#附录)

## 简介
本文件围绕 Netty 的 Discard（丢弃）示例，系统讲解服务端与客户端的实现原理、数据流与控制流、以及与 Echo（回显）示例的差异。重点包括：
- DiscardServer 如何接收连接并配置 Pipeline；
- DiscardServerHandler 中“只读不处理”的丢弃模式实现；
- DiscardClient 的连接管理与持续发送机制；
- 在高并发场景下该模式的适用性与优化建议；
- 运行与测试方法、常见问题定位思路。

## 项目结构
Discard 示例位于 example 模块的 discard 包中，包含服务端、客户端及其对应的 ChannelHandler。与之对比的 Echo 示例位于 echo 包中。

```mermaid
graph TB
subgraph "Discard 示例"
DS["DiscardServer<br/>启动与绑定端口"]
DSH["DiscardServerHandler<br/>channelRead0 丢弃数据"]
DC["DiscardClient<br/>连接与循环发送"]
DCH["DiscardClientHandler<br/>生成流量与监听回调"]
end
subgraph "Echo 示例对比"
ES["EchoServer<br/>启动与绑定端口"]
ESH["EchoServerHandler<br/>读取后写回"]
end
DS --> DSH
DC --> DCH
DCH --> |"TCP 连接"| DS
DSH --> |"无响应丢弃"| DCH
ES --> ESH
```

图表来源
- [DiscardServer.java:35-71](file://example/src/main/java/io/netty/example/discard/DiscardServer.java#L35-L71)
- [DiscardServerHandler.java:24-37](file://example/src/main/java/io/netty/example/discard/DiscardServerHandler.java#L24-L37)
- [DiscardClient.java:34-76](file://example/src/main/java/io/netty/example/discard/DiscardClient.java#L34-L76)
- [DiscardClientHandler.java:26-75](file://example/src/main/java/io/netty/example/discard/DiscardClientHandler.java#L26-L75)
- [EchoServer.java:36-75](file://example/src/main/java/io/netty/example/echo/EchoServer.java#L36-L75)
- [EchoServerHandler.java:25-44](file://example/src/main/java/io/netty/example/echo/EchoServerHandler.java#L25-L44)

章节来源
- [DiscardServer.java:35-71](file://example/src/main/java/io/netty/example/discard/DiscardServer.java#L35-L71)
- [DiscardClient.java:34-76](file://example/src/main/java/io/netty/example/discard/DiscardClient.java#L34-L76)

## 核心组件
- DiscardServer：负责创建 EventLoopGroup、NioServerSocketChannel、Pipeline 初始化（可选 SSL）、绑定端口并等待关闭。
- DiscardServerHandler：继承 SimpleChannelInboundHandler<Object>，仅重写 channelRead0 为空实现，即“收到即丢弃”，并在异常时关闭连接。
- DiscardClient：负责创建 Bootstrap、NioSocketChannel、Pipeline 初始化（可选 SSL）、建立连接并阻塞等待关闭。
- DiscardClientHandler：在 channelActive 时构造固定大小的直接缓冲区，通过 writeAndFlush + 回调递归持续发送；对收到的任何响应进行忽略；异常时打印堆栈并关闭通道。

章节来源
- [DiscardServer.java:35-71](file://example/src/main/java/io/netty/example/discard/DiscardServer.java#L35-L71)
- [DiscardServerHandler.java:24-37](file://example/src/main/java/io/netty/example/discard/DiscardServerHandler.java#L24-L37)
- [DiscardClient.java:34-76](file://example/src/main/java/io/netty/example/discard/DiscardClient.java#L34-L76)
- [DiscardClientHandler.java:26-75](file://example/src/main/java/io/netty/example/discard/DiscardClientHandler.java#L26-L75)

## 架构总览
下图展示了 Discard 示例的整体交互流程：客户端持续发送固定大小的零填充缓冲区，服务端接收到数据后不做任何处理（丢弃），因此不会向客户端返回任何内容。

```mermaid
sequenceDiagram
participant Client as "DiscardClient"
participant CHandler as "DiscardClientHandler"
participant Server as "DiscardServer"
participant SHandler as "DiscardServerHandler"
Client->>Server : 建立 TCP 连接
Note over Client,Server : 可选 TLS 握手若启用
Client->>CHandler : channelActive()
CHandler->>CHandler : 分配 directBuffer(SIZE) 并写入零
CHandler->>Server : writeAndFlush(重复引用)
Server->>SHandler : channelRead0(msg)
SHandler-->>SHandler : 丢弃消息空实现
Note over SHandler,Client : 服务端不写回任何数据
CHandler->>CHandler : trafficGenerator 回调触发
CHandler->>Server : 再次 writeAndFlush(...)
loop 持续发送
Server->>SHandler : channelRead0(msg)
SHandler-->>SHandler : 丢弃
end
```

图表来源
- [DiscardClient.java:51-75](file://example/src/main/java/io/netty/example/discard/DiscardClient.java#L51-L75)
- [DiscardClientHandler.java:31-75](file://example/src/main/java/io/netty/example/discard/DiscardClientHandler.java#L31-L75)
- [DiscardServer.java:43-69](file://example/src/main/java/io/netty/example/discard/DiscardServer.java#L43-L69)
- [DiscardServerHandler.java:26-36](file://example/src/main/java/io/netty/example/discard/DiscardServerHandler.java#L26-L36)

## 详细组件分析

### DiscardServer 分析
- 功能要点
  - 使用 MultiThreadIoEventLoopGroup 与 NioIoHandler.newFactory() 构建事件循环组。
  - 使用 ServerBootstrap 绑定 NioServerSocketChannel，设置 LoggingHandler 便于观察事件。
  - childHandler 中为每个 SocketChannel 添加可选 SSL 处理器和 DiscardServerHandler。
  - 绑定端口默认 8009，可通过 JVM 参数 port 覆盖。
  - 优雅关闭：finally 中调用 group.shutdownGracefully()。
- 关键路径
  - main -> new MultiThreadIoEventLoopGroup -> ServerBootstrap.bind(PORT).sync() -> closeFuture().sync()
- 可配置项
  - 端口：System.getProperty("port", "8009")
  - SSL：由 ServerUtil.buildSslContext() 决定，若不为空则插入 SSL 处理器

```mermaid
flowchart TD
Start(["main 入口"]) --> BuildGroup["创建 MultiThreadIoEventLoopGroup"]
BuildGroup --> BuildBS["构建 ServerBootstrap"]
BuildBS --> SetChannel["设置 NioServerSocketChannel"]
SetChannel --> AddLogging["添加 LoggingHandler"]
AddLogging --> ChildInit["childHandler 初始化 Pipeline"]
ChildInit --> MaybeSSL{"是否启用 SSL?"}
MaybeSSL --> |是| AddSSL["添加 SSL 处理器"]
MaybeSSL --> |否| AddHandler["添加 DiscardServerHandler"]
AddSSL --> AddHandler
AddHandler --> Bind["bind(PORT).sync()"]
Bind --> WaitClose["等待 closeFuture().sync()"]
WaitClose --> Shutdown["group.shutdownGracefully()"]
Shutdown --> End(["退出"])
```

图表来源
- [DiscardServer.java:39-70](file://example/src/main/java/io/netty/example/discard/DiscardServer.java#L39-L70)

章节来源
- [DiscardServer.java:35-71](file://example/src/main/java/io/netty/example/discard/DiscardServer.java#L35-L71)

### DiscardServerHandler 分析
- 功能要点
  - 继承 SimpleChannelInboundHandler<Object>，重写 channelRead0 为空实现，表示“收到即丢弃”。
  - exceptionCaught 打印异常并关闭连接，避免资源泄漏。
- 设计意图
  - 作为压力测试或吞吐基准的服务端，最小化业务逻辑开销，专注于 I/O 吞吐能力评估。

```mermaid
classDiagram
class DiscardServerHandler {
+channelRead0(ctx, msg) void
+exceptionCaught(ctx, cause) void
}
```

图表来源
- [DiscardServerHandler.java:24-37](file://example/src/main/java/io/netty/example/discard/DiscardServerHandler.java#L24-L37)

章节来源
- [DiscardServerHandler.java:24-37](file://example/src/main/java/io/netty/example/discard/DiscardServerHandler.java#L24-L37)

### DiscardClient 分析
- 功能要点
  - 使用 Bootstrap 与 NioSocketChannel 发起连接。
  - 支持可选 SSL：当系统属性 ssl 存在时，使用 InsecureTrustManagerFactory 构建客户端 SSLContext。
  - 连接成功后阻塞等待 closeFuture().sync()。
- 关键路径
  - main -> new MultiThreadIoEventLoopGroup -> Bootstrap.connect(HOST, PORT).sync() -> closeFuture().sync()
- 可配置项
  - host：默认 127.0.0.1
  - port：默认 8009
  - size：默认 256（每次发送的数据大小）
  - ssl：存在即启用

```mermaid
flowchart TD
Start(["main 入口"]) --> BuildGroup["创建 MultiThreadIoEventLoopGroup"]
BuildGroup --> BuildBoot["构建 Bootstrap"]
BuildBoot --> SetChannel["设置 NioSocketChannel"]
SetChannel --> ChildInit["initChannel 初始化 Pipeline"]
ChildInit --> MaybeSSL{"是否启用 SSL?"}
MaybeSSL --> |是| AddSSL["添加 SSL 处理器"]
MaybeSSL --> |否| AddHandler["添加 DiscardClientHandler"]
AddSSL --> AddHandler
AddHandler --> Connect["connect(HOST, PORT).sync()"]
Connect --> WaitClose["等待 closeFuture().sync()"]
WaitClose --> Shutdown["group.shutdownGracefully()"]
Shutdown --> End(["退出"])
```

图表来源
- [DiscardClient.java:41-75](file://example/src/main/java/io/netty/example/discard/DiscardClient.java#L41-L75)

章节来源
- [DiscardClient.java:34-76](file://example/src/main/java/io/netty/example/discard/DiscardClient.java#L34-L76)

### DiscardClientHandler 分析
- 功能要点
  - channelActive 时分配 directBuffer(SIZE) 并写入零字节，随后调用 generateTraffic() 开始发送。
  - generateTraffic 使用 ctx.writeAndFlush(content.retainedDuplicate()) 发送数据的 retained duplicate，减少拷贝与引用计数操作。
  - 通过 ChannelFutureListener 在成功时继续递归发送，失败时打印堆栈并关闭通道。
  - channelInactive 释放 content 引用，避免内存泄漏。
  - channelRead0 为空实现，忽略服务端可能返回的任何数据（理论上不应有）。
- 设计意图
  - 以恒定速率产生网络负载，用于压测服务端吞吐与延迟。

```mermaid
flowchart TD
Start(["channelActive"]) --> Alloc["分配 directBuffer(SIZE) 并写入零"]
Alloc --> Gen["generateTraffic()"]
Gen --> Write["writeAndFlush(retainedDuplicate)"]
Write --> Listener{"future.isSuccess()?"}
Listener --> |是| Gen
Listener --> |否| Close["打印异常并关闭通道"]
Close --> End(["结束"])
```

图表来源
- [DiscardClientHandler.java:31-75](file://example/src/main/java/io/netty/example/discard/DiscardClientHandler.java#L31-L75)

章节来源
- [DiscardClientHandler.java:26-75](file://example/src/main/java/io/netty/example/discard/DiscardClientHandler.java#L26-L75)

### 与 Echo 示例的差异与选择依据
- 行为差异
  - EchoServerHandler 在 channelRead 中将原始消息写回（ctx.write(msg)），并在 channelReadComplete 中 flush。
  - DiscardServerHandler 在 channelRead0 中不做任何处理，不写回任何数据。
- 应用场景
  - Echo：适合验证协议编解码、链路连通性、端到端往返延迟等。
  - Discard：适合纯 I/O 吞吐压测、服务端最大吞吐能力评估、网络栈性能基准。
- 代码对比要点
  - EchoServerHandler 重写了 channelRead 与 channelReadComplete，而 DiscardServerHandler 仅重写 channelRead0 且为空。
  - EchoServer 设置了 SO_BACKLOG 选项，DiscardServer 未显式设置（可使用相同方式调整）。

```mermaid
classDiagram
class EchoServerHandler {
+channelRead(ctx, msg) void
+channelReadComplete(ctx) void
+exceptionCaught(ctx, cause) void
}
class DiscardServerHandler {
+channelRead0(ctx, msg) void
+exceptionCaught(ctx, cause) void
}
```

图表来源
- [EchoServerHandler.java:25-44](file://example/src/main/java/io/netty/example/echo/EchoServerHandler.java#L25-L44)
- [DiscardServerHandler.java:24-37](file://example/src/main/java/io/netty/example/discard/DiscardServerHandler.java#L24-L37)

章节来源
- [EchoServer.java:36-75](file://example/src/main/java/io/netty/example/echo/EchoServer.java#L36-L75)
- [EchoServerHandler.java:25-44](file://example/src/main/java/io/netty/example/echo/EchoServerHandler.java#L25-L44)
- [DiscardServer.java:35-71](file://example/src/main/java/io/netty/example/discard/DiscardServer.java#L35-L71)
- [DiscardServerHandler.java:24-37](file://example/src/main/java/io/netty/example/discard/DiscardServerHandler.java#L24-L37)

## 依赖关系分析
- 运行时依赖
  - transport-nio：NioServerSocketChannel、NioSocketChannel、NioIoHandler
  - handler：LoggingHandler、SimpleChannelInboundHandler、ChannelFutureListener
  - ssl：SslContext、SslContextBuilder、InsecureTrustManagerFactory（可选）
- 组件耦合
  - DiscardServer 与 DiscardServerHandler 通过 Pipeline 组合，松耦合。
  - DiscardClient 与 DiscardClientHandler 通过 Pipeline 组合，松耦合。
  - 两者通过 TCP 套接字通信，无共享状态。

```mermaid
graph LR
A["DiscardServer"] --> B["DiscardServerHandler"]
C["DiscardClient"] --> D["DiscardClientHandler"]
D --> |"TCP 连接"| A
B --> |"丢弃无响应"| D
```

图表来源
- [DiscardServer.java:43-69](file://example/src/main/java/io/netty/example/discard/DiscardServer.java#L43-L69)
- [DiscardServerHandler.java:24-37](file://example/src/main/java/io/netty/example/discard/DiscardServerHandler.java#L24-L37)
- [DiscardClient.java:51-75](file://example/src/main/java/io/netty/example/discard/DiscardClient.java#L51-L75)
- [DiscardClientHandler.java:31-75](file://example/src/main/java/io/netty/example/discard/DiscardClientHandler.java#L31-L75)

章节来源
- [DiscardServer.java:35-71](file://example/src/main/java/io/netty/example/discard/DiscardServer.java#L35-L71)
- [DiscardClient.java:34-76](file://example/src/main/java/io/netty/example/discard/DiscardClient.java#L34-L76)

## 性能考量
- 高并发优势
  - Discard 服务端几乎无业务逻辑，CPU 占用低，I/O 吞吐瓶颈主要在网络栈与内核缓冲，适合评估极限吞吐。
  - 客户端使用 retainedDuplicate 减少对象创建与拷贝，降低 GC 压力，提升持续发送效率。
- 关键优化点
  - 合理设置 EventLoop 线程数与队列长度，避免任务堆积。
  - 调整 SO_BACKLOG（参考 EchoServer 的设置方式）以应对突发连接。
  - 根据 CPU 核数与网络带宽调优 send/recv buffer 大小。
  - 在启用 SSL 时注意加解密带来的额外开销，必要时单独进行明文与加密两种场景的基准对比。
- 监控与度量
  - 使用 LoggingHandler 观察事件与异常。
  - 结合操作系统工具（如 ss、netstat、sar、perf）与 JVM 指标（GC、线程池）综合评估。

[本节为通用指导，不直接分析具体文件]

## 故障排查指南
- 常见问题
  - 端口冲突：确保本地未被占用，或通过 JVM 参数修改端口。
  - SSL 配置错误：确认服务端与客户端 SSL 上下文一致；开发环境可使用 InsecureTrustManagerFactory 快速验证。
  - 连接被拒绝：检查防火墙、SELinux、主机名解析与端口映射。
  - 内存泄漏：确保 channelInactive 释放缓冲区引用；避免在 Handler 中持有长生命周期对象。
- 定位步骤
  - 开启 LoggingHandler 查看连接建立、读写与异常事件。
  - 在 exceptionCaught 中打印堆栈，定位异常来源。
  - 使用 netstat/ss 观察连接状态与 TIME_WAIT 数量。
  - 逐步缩小范围：先禁用 SSL，再降低 SIZE，最后降低并发，定位瓶颈。

章节来源
- [DiscardServerHandler.java:32-36](file://example/src/main/java/io/netty/example/discard/DiscardServerHandler.java#L32-L36)
- [DiscardClientHandler.java:53-57](file://example/src/main/java/io/netty/example/discard/DiscardClientHandler.java#L53-L57)
- [DiscardClient.java:43-49](file://example/src/main/java/io/netty/example/discard/DiscardClient.java#L43-L49)

## 结论
Discard 示例通过极简的服务端逻辑与稳定的客户端流量生成，提供了评估 Netty 网络栈吞吐能力的理想基线。相比 Echo 示例，Discard 更适用于纯 I/O 性能测试与高并发场景下的稳定性验证。通过合理的参数调优与监控手段，可在不同硬件与网络环境下获得可靠的基准结果。

[本节为总结，不直接分析具体文件]

## 附录

### 运行与测试方法
- 启动服务端
  - 运行 DiscardServer，默认监听 8009 端口；如需启用 SSL，请提供相应证书与密钥（由 ServerUtil.buildSslContext 决定）。
- 启动客户端
  - 运行 DiscardClient，默认连接 127.0.0.1:8009，每次发送 256 字节；可通过 JVM 参数 host/port/size/ssl 控制。
- 观察日志
  - 服务端已添加 LoggingHandler，可查看连接与事件；客户端可根据需要添加日志处理器。
- 停止服务
  - 正常退出会触发 group.shutdownGracefully()，优雅关闭所有线程。

章节来源
- [DiscardServer.java:39-70](file://example/src/main/java/io/netty/example/discard/DiscardServer.java#L39-L70)
- [DiscardClient.java:41-75](file://example/src/main/java/io/netty/example/discard/DiscardClient.java#L41-L75)

### 配置选项说明
- 服务端
  - port：JVM 属性，默认 8009
  - SSL：由 ServerUtil.buildSslContext 决定
- 客户端
  - host：JVM 属性，默认 127.0.0.1
  - port：JVM 属性，默认 8009
  - size：JVM 属性，默认 256（每次发送的字节数）
  - ssl：存在即启用，使用 InsecureTrustManagerFactory

章节来源
- [DiscardServer.java:37-42](file://example/src/main/java/io/netty/example/discard/DiscardServer.java#L37-L42)
- [DiscardClient.java:36-49](file://example/src/main/java/io/netty/example/discard/DiscardClient.java#L36-L49)

### 性能基准与优化建议
- 基准思路
  - 固定客户端 SIZE 与并发连接数，记录单位时间内的发送量与服务端接收量。
  - 分别测试明文与 SSL 两种场景，对比加解密开销。
- 优化建议
  - 调整 EventLoop 线程数与队列容量，避免任务排队。
  - 调整 SO_BACKLOG（参考 EchoServer 的设置方式）以应对突发连接。
  - 根据 CPU 与网络带宽调优 send/recv buffer。
  - 使用 retainedDuplicate 减少对象创建与拷贝（已在客户端实现）。
  - 监控 GC 与线程池，避免频繁分配导致抖动。

[本节为通用指导，不直接分析具体文件]