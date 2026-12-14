# API参考文档

<cite>
**本文档引用的文件**
- [Bootstrap.java](file://transport/src/main/java/io/netty/bootstrap/Bootstrap.java)
- [ServerBootstrap.java](file://transport/src/main/java/io/netty/bootstrap/ServerBootstrap.java)
- [Channel.java](file://transport/src/main/java/io/netty/channel/Channel.java)
- [ByteBuf.java](file://buffer/src/main/java/io/netty/buffer/ByteBuf.java)
- [ChannelOption.java](file://transport/src/main/java/io/netty/channel/ChannelOption.java)
- [EventLoopGroup.java](file://transport/src/main/java/io/netty/channel/EventLoopGroup.java)
- [EventLoop.java](file://transport/src/main/java/io/netty/channel/EventLoop.java)
- [ChannelFuture.java](file://transport/src/main/java/io/netty/channel/ChannelFuture.java)
- [README.md](file://README.md)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能注意事项](#性能注意事项)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录](#附录)

## 简介
本API参考文档聚焦Netty的核心网络编程接口，覆盖客户端与服务端启动、通道抽象、字节缓冲、事件循环与异步结果等关键类。内容包含方法签名要点、参数说明、返回值定义、异常类型、配置选项、枚举与常量、版本兼容性、废弃标记与迁移建议，以及在线API文档生成与IDE集成支持指引。

## 项目结构
Netty采用多模块Maven工程组织，核心API位于以下模块：
- transport：Channel、Bootstrap、ServerBootstrap、EventLoop/EventLoopGroup、ChannelFuture、ChannelOption等
- buffer：ByteBuf及其相关分配器与工具
- codec/*：协议编解码扩展（HTTP、HTTP2、DNS等）
- handler/*：通用处理器（SSL、代理、压缩等）
- resolver/*：名称解析（DNS等）
- example/*：示例应用
- testsuite-*：测试套件

```mermaid
graph TB
subgraph "传输层"
B["Bootstrap<br/>客户端引导"]
SB["ServerBootstrap<br/>服务端引导"]
C["Channel<br/>通道抽象"]
CFG["ChannelConfig<br/>通道配置"]
OPT["ChannelOption<br/>通道选项"]
ELG["EventLoopGroup<br/>事件循环组"]
EL["EventLoop<br/>事件循环"]
CF["ChannelFuture<br/>异步结果"]
end
subgraph "缓冲区"
BB["ByteBuf<br/>字节缓冲"]
end
B --> C
SB --> C
C --> CFG
CFG --> OPT
C --> ELG
ELG --> EL
C --> CF
C --> BB
```

图表来源
- [Bootstrap.java:40-357](file://transport/src/main/java/io/netty/bootstrap/Bootstrap.java#L40-L357)
- [ServerBootstrap.java:40-313](file://transport/src/main/java/io/netty/bootstrap/ServerBootstrap.java#L40-L313)
- [Channel.java:30-467](file://transport/src/main/java/io/netty/channel/Channel.java#L30-L467)
- [ChannelOption.java:26-175](file://transport/src/main/java/io/netty/channel/ChannelOption.java#L26-L175)
- [EventLoopGroup.java:20-53](file://transport/src/main/java/io/netty/channel/EventLoopGroup.java#L20-L53)
- [EventLoop.java:20-31](file://transport/src/main/java/io/netty/channel/EventLoop.java#L20-L31)
- [ChannelFuture.java:26-213](file://transport/src/main/java/io/netty/channel/ChannelFuture.java#L26-L213)
- [ByteBuf.java:32-800](file://buffer/src/main/java/io/netty/buffer/ByteBuf.java#L32-L800)

章节来源
- [README.md:1-44](file://README.md#L1-L44)

## 核心组件
本节概述核心API的职责与使用要点，并给出方法签名、参数、返回值与异常的摘要。

- Bootstrap（客户端引导）
  - 作用：创建并配置客户端Channel，发起连接或绑定（UDP）。
  - 关键方法
    - remoteAddress(...)：设置远端地址；重载支持InetSocketAddress、InetAddress+端口、字符串主机名+端口。
    - connect(...)：发起连接，返回ChannelFuture；内部完成注册、可选域名解析、实际connect。
    - resolver(AddressResolverGroup) / disableResolver()：控制是否启用名称解析。
    - validate()：校验必须设置handler等前置条件。
  - 异常
    - IllegalStateException：未设置remoteAddress或handler时调用connect/connect(...)。
  - 返回值
    - ChannelFuture：表示连接操作的结果，可通过addListener监听成功/失败/取消。

- ServerBootstrap（服务端引导）
  - 作用：创建并配置ServerChannel，接受客户端连接并派发到子Channel。
  - 关键方法
    - group(parentGroup, childGroup)：分别设置父（acceptor）与子（业务处理）EventLoopGroup。
    - childHandler(ChannelHandler)：为每个子Channel设置业务处理器。
    - childOption(...) / childAttr(...)：为子Channel设置选项与属性。
    - validate()：校验childHandler已设置；若未设置childGroup则回退到parentGroup。
  - 内部流程
    - init中向ServerChannel的Pipeline添加初始化器，并在其channelRegistered后加入ServerBootstrapAcceptor，负责将接受的子Channel注册到childGroup并应用childOptions/childAttrs。
  - 异常
    - IllegalStateException：未设置childHandler或重复设置childGroup。

- Channel（通道抽象）
  - 作用：对网络套接字或可I/O组件的统一抽象，提供状态查询、配置访问、I/O操作与Pipeline管理。
  - 关键方法
    - isOpen()/isRegistered()/isActive()：通道状态。
    - localAddress()/remoteAddress()：本地/远端地址。
    - pipeline()：获取管道。
    - write/writeAndFlush/read/close/connect/bind/disconnect/deregister：所有I/O均为异步，返回ChannelFuture。
    - isWritable()/bytesBeforeUnwritable()/bytesBeforeWritable()：写缓冲水位控制。
    - Unsafe：内部实现使用的Unsafe接口，用户代码不应直接调用。
  - 线程模型
    - I/O操作在IO线程执行；避免在ChannelHandler中阻塞等待（如await），以免死锁。

- ByteBuf（字节缓冲）
  - 作用：零拷贝友好的字节序列抽象，支持随机与顺序读写、切片/复制、与NIO ByteBuffer互转、流式转换等。
  - 关键概念
    - readerIndex/writerIndex/capacity/maxCapacity：索引与容量管理。
    - readableBytes()/writableBytes()/maxWritableBytes()：可读/可写字节数。
    - ensureWritable(...)/capacity(int)：扩容策略与上限检查。
    - get*/set*系列：按绝对索引读写基本类型，含Little Endian变体。
    - discardReadBytes()/clear()/markReaderIndex/resetReaderIndex()：内存回收与指针复位。
  - 异常
    - IndexOutOfBoundsException：越界访问或非法索引设置。

- ChannelOption（通道选项）
  - 作用：类型安全的通道配置键，具体支持取决于ChannelConfig与传输实现。
  - 常用常量
    - CONNECT_TIMEOUT_MILLIS、AUTO_READ、SO_*、IP_*、TCP_NODELAY、TCP_FASTOPEN_CONNECT/TCP_FASTOPEN、WRITE_BUFFER_WATER_MARK等。
  - 废弃项
    - WRITE_BUFFER_HIGH_WATER_MARK/WRITE_BUFFER_LOW_WATER_MARK → 改用WRITE_BUFFER_WATER_MARK。
    - MAX_MESSAGES_PER_READ → 改用MaxMessagesRecvByteBufAllocator.maxMessagesPerRead(int)。
    - DATAGRAM_CHANNEL_ACTIVE_ON_REGISTRATION（Datagram专用）。

- EventLoopGroup / EventLoop（事件循环）
  - EventLoopGroup：选择EventLoop、注册Channel。
  - EventLoop：单个Channel的事件处理单元，继承OrderedEventExecutor与EventLoopGroup。

- ChannelFuture（异步结果）
  - 作用：表示异步I/O操作的结果，支持监听、同步等待、取消等。
  - 重要约定
    - 推荐优先使用addListener而非await，避免阻塞IO线程。
    - await超时不等于I/O超时；I/O超时应通过ChannelOption.CONNECT_TIMEOUT_MILLIS等配置。
    - 禁止在ChannelHandler内调用await，防止死锁。

章节来源
- [Bootstrap.java:40-357](file://transport/src/main/java/io/netty/bootstrap/Bootstrap.java#L40-L357)
- [ServerBootstrap.java:40-313](file://transport/src/main/java/io/netty/bootstrap/ServerBootstrap.java#L40-L313)
- [Channel.java:30-467](file://transport/src/main/java/io/netty/channel/Channel.java#L30-L467)
- [ByteBuf.java:32-800](file://buffer/src/main/java/io/netty/buffer/ByteBuf.java#L32-L800)
- [ChannelOption.java:26-175](file://transport/src/main/java/io/netty/channel/ChannelOption.java#L26-L175)
- [EventLoopGroup.java:20-53](file://transport/src/main/java/io/netty/channel/EventLoopGroup.java#L20-L53)
- [EventLoop.java:20-31](file://transport/src/main/java/io/netty/channel/EventLoop.java#L20-L31)
- [ChannelFuture.java:26-213](file://transport/src/main/java/io/netty/channel/ChannelFuture.java#L26-L213)

## 架构总览
下图展示客户端与服务端启动的关键交互流程，包括Bootstrap/ServerBootstrap、Channel、EventLoopGroup、ChannelFuture的关系。

```mermaid
sequenceDiagram
participant App as "应用"
participant BS as "Bootstrap/ServerBootstrap"
participant CH as "Channel"
participant ELG as "EventLoopGroup"
participant EL as "EventLoop"
participant F as "ChannelFuture"
App->>BS : 配置group/handler/options
App->>BS : connect()/bind()
BS->>CH : 创建并注册Channel
CH->>ELG : register(channel)
ELG-->>F : 返回ChannelFuture
Note over ELG,EL : 由EventLoop调度后续I/O
BS->>CH : doConnect/doBind(必要时先域名解析)
CH-->>F : 完成连接/绑定
App->>F : addListener/await
```

图表来源
- [Bootstrap.java:118-273](file://transport/src/main/java/io/netty/bootstrap/Bootstrap.java#L118-L273)
- [ServerBootstrap.java:132-174](file://transport/src/main/java/io/netty/bootstrap/ServerBootstrap.java#L132-L174)
- [Channel.java:243-333](file://transport/src/main/java/io/netty/channel/Channel.java#L243-L333)
- [EventLoopGroup.java:25-52](file://transport/src/main/java/io/netty/channel/EventLoopGroup.java#L25-L52)
- [ChannelFuture.java:26-213](file://transport/src/main/java/io/netty/channel/ChannelFuture.java#L26-L213)

## 详细组件分析

### Bootstrap（客户端引导）
- 职责
  - 配置远程地址、名称解析、ChannelInitializer等。
  - 发起连接，内部完成注册、可选域名解析、实际connect。
- 关键方法
  - remoteAddress(...)：设置远端地址。
  - connect(...)：发起连接，返回ChannelFuture。
  - resolver(AddressResolverGroup) / disableResolver()：控制名称解析。
  - validate()：确保handler已设置。
- 异常
  - IllegalStateException：未设置remoteAddress或handler。
- 返回值
  - ChannelFuture：连接结果。

```mermaid
flowchart TD
Start(["调用 connect(...)"]) --> Validate["validate() 校验必要配置"]
Validate --> CheckRemote{"remoteAddress 是否为空?"}
CheckRemote --> |是| ThrowErr["抛出 IllegalStateException"]
CheckRemote --> |否| InitReg["initAndRegister() 创建并注册Channel"]
InitReg --> RegDone{"注册是否已完成?"}
RegDone --> |是| DoConn["doResolveAndConnect0(...)"]
RegDone --> |否| Pending["PendingRegistrationPromise 等待注册完成"]
Pending --> DoConn
DoConn --> Resolver{"是否需要域名解析?"}
Resolver --> |否| DoConnect["doConnect(remote, local, promise)"]
Resolver --> |是| Resolve["resolver.resolve(remote)"]
Resolve --> Resolved{"解析是否立即完成?"}
Resolved --> |是| DoConnect
Resolved --> |否| Wait["等待解析完成回调"]
Wait --> DoConnect
DoConnect --> Done(["返回 ChannelFuture"])
```

图表来源
- [Bootstrap.java:118-273](file://transport/src/main/java/io/netty/bootstrap/Bootstrap.java#L118-L273)

章节来源
- [Bootstrap.java:40-357](file://transport/src/main/java/io/netty/bootstrap/Bootstrap.java#L40-L357)

### ServerBootstrap（服务端引导）
- 职责
  - 配置父/子EventLoopGroup、子Channel的处理器与选项。
  - 在ServerChannel上安装Accept逻辑，将接受的子Channel注册到childGroup并应用childOptions/childAttrs。
- 关键方法
  - group(parentGroup, childGroup)：分别设置父/子EventLoopGroup。
  - childHandler(ChannelHandler)：为子Channel设置处理器。
  - childOption(...) / childAttr(...)：为子Channel设置选项与属性。
  - validate()：校验childHandler；未设置childGroup时回退到parentGroup。
- 内部流程
  - init中向ServerChannel Pipeline添加ChannelInitializer，在其channelRegistered后加入ServerBootstrapAcceptor，负责注册子Channel并应用配置。
- 异常
  - IllegalStateException：未设置childHandler或重复设置childGroup。

```mermaid
classDiagram
class ServerBootstrap {
+group(EventLoopGroup parent, EventLoopGroup child)
+childHandler(ChannelHandler)
+childOption(ChannelOption, Object)
+childAttr(AttributeKey, Object)
+validate()
+clone()
+config()
}
class ServerBootstrapAcceptor {
+channelRead(ctx, msg)
+exceptionCaught(ctx, cause)
}
ServerBootstrap --> ServerBootstrapAcceptor : "在Pipeline中添加"
```

图表来源
- [ServerBootstrap.java:40-313](file://transport/src/main/java/io/netty/bootstrap/ServerBootstrap.java#L40-L313)

章节来源
- [ServerBootstrap.java:40-313](file://transport/src/main/java/io/netty/bootstrap/ServerBootstrap.java#L40-L313)

### Channel（通道抽象）
- 职责
  - 统一抽象I/O能力：状态查询、配置访问、I/O操作、Pipeline管理。
- 关键方法
  - 状态：isOpen()/isRegistered()/isActive()
  - 地址：localAddress()/remoteAddress()
  - I/O：write/writeAndFlush/read/close/connect/bind/disconnect/deregister
  - 写缓冲：isWritable()/bytesBeforeUnwritable()/bytesBeforeWritable()
  - 配置：getOption/setOption
  - Unsafe：内部实现使用，用户不应直接调用
- 线程模型
  - I/O操作在IO线程执行；避免在ChannelHandler中阻塞等待（如await），以免死锁。

```mermaid
classDiagram
class Channel {
+id()
+eventLoop()
+parent()
+config()
+isOpen()
+isRegistered()
+isActive()
+metadata()
+localAddress()
+remoteAddress()
+closeFuture()
+isWritable()
+bytesBeforeUnwritable()
+bytesBeforeWritable()
+unsafe()
+pipeline()
+alloc()
+getOption(option)
+setOption(option, value)
+read()
+flush()
+write(msg)
+writeAndFlush(msg)
+deregister()
+close()
+disconnect()
+connect(remote, local)
+bind(local)
}
class Unsafe {
+recvBufAllocHandle()
+localAddress()
+remoteAddress()
+register(eventLoop, promise)
+bind(localAddress, promise)
+connect(remote, local, promise)
+disconnect(promise)
+close(promise)
+closeForcibly()
+deregister(promise)
+beginRead()
+write(msg, promise)
+flush()
+voidPromise()
+outboundBuffer()
}
Channel --> Unsafe : "内部实现"
```

图表来源
- [Channel.java:30-467](file://transport/src/main/java/io/netty/channel/Channel.java#L30-L467)

章节来源
- [Channel.java:30-467](file://transport/src/main/java/io/netty/channel/Channel.java#L30-L467)

### ByteBuf（字节缓冲）
- 职责
  - 提供高效、灵活的字节序列抽象，支持随机/顺序读写、切片/复制、与NIO互转、流式转换等。
- 关键概念
  - 索引：readerIndex/writerIndex/capacity/maxCapacity
  - 容量：ensureWritable(...)/capacity(int)
  - 读写：get*/set*系列（含Little Endian变体）
  - 内存管理：discardReadBytes()/clear()/markReaderIndex/resetReaderIndex()
  - 视图：duplicate/slice/readSlice及retained*变体
- 异常
  - IndexOutOfBoundsException：越界访问或非法索引设置

```mermaid
flowchart TD
A["写入数据"] --> B["writerIndex 前进"]
C["读取数据"] --> D["readerIndex 前进"]
E["丢弃已读"] --> F["discardReadBytes()<br/>移动可读区到起始位置"]
G["扩容"] --> H["ensureWritable(min)<br/>可能触发 capacity(newCapacity)"]
I["重置索引"] --> J["clear()/setIndex(r,w)"]
```

图表来源
- [ByteBuf.java:32-800](file://buffer/src/main/java/io/netty/buffer/ByteBuf.java#L32-L800)

章节来源
- [ByteBuf.java:32-800](file://buffer/src/main/java/io/netty/buffer/ByteBuf.java#L32-L800)

### ChannelOption（通道选项）
- 作用
  - 类型安全的通道配置键，具体支持取决于ChannelConfig与传输实现。
- 常用常量
  - CONNECT_TIMEOUT_MILLIS、AUTO_READ、SO_*、IP_*、TCP_NODELAY、TCP_FASTOPEN_CONNECT/TCP_FASTOPEN、WRITE_BUFFER_WATER_MARK等。
- 废弃项与迁移
  - WRITE_BUFFER_HIGH_WATER_MARK/WRITE_BUFFER_LOW_WATER_MARK → 改用WRITE_BUFFER_WATER_MARK。
  - MAX_MESSAGES_PER_READ → 改用MaxMessagesRecvByteBufAllocator.maxMessagesPerRead(int)。
  - DATAGRAM_CHANNEL_ACTIVE_ON_REGISTRATION（Datagram专用）。

章节来源
- [ChannelOption.java:26-175](file://transport/src/main/java/io/netty/channel/ChannelOption.java#L26-L175)

### EventLoopGroup / EventLoop（事件循环）
- EventLoopGroup
  - next()：选择下一个EventLoop。
  - register(channel/promise)：注册Channel，返回ChannelFuture。
- EventLoop
  - 继承EventLoopGroup与OrderedEventExecutor，代表单个Channel的事件处理单元。

章节来源
- [EventLoopGroup.java:20-53](file://transport/src/main/java/io/netty/channel/EventLoopGroup.java#L20-L53)
- [EventLoop.java:20-31](file://transport/src/main/java/io/netty/channel/EventLoop.java#L20-L31)

### ChannelFuture（异步结果）
- 作用
  - 表示异步I/O操作的结果，支持监听、同步等待、取消等。
- 重要约定
  - 推荐优先使用addListener而非await，避免阻塞IO线程。
  - await超时不等于I/O超时；I/O超时应通过ChannelOption.CONNECT_TIMEOUT_MILLIS等配置。
  - 禁止在ChannelHandler内调用await，防止死锁。

章节来源
- [ChannelFuture.java:26-213](file://transport/src/main/java/io/netty/channel/ChannelFuture.java#L26-L213)

## 依赖关系分析
- Bootstrap/ServerBootstrap依赖Channel、ChannelPipeline、EventLoopGroup、ChannelOption、ChannelFuture。
- Channel依赖EventLoop、ChannelConfig、ChannelPipeline、ByteBufAllocator/ByteBuf。
- ChannelOption作为配置键被ChannelConfig消费。
- EventLoopGroup/EventLoop贯穿注册与I/O调度。

```mermaid
graph LR
Bootstrap --> Channel
ServerBootstrap --> Channel
Channel --> EventLoopGroup
EventLoopGroup --> EventLoop
Channel --> ChannelFuture
Channel --> ChannelOption
Channel --> ByteBuf
```

图表来源
- [Bootstrap.java:40-357](file://transport/src/main/java/io/netty/bootstrap/Bootstrap.java#L40-L357)
- [ServerBootstrap.java:40-313](file://transport/src/main/java/io/netty/bootstrap/ServerBootstrap.java#L40-L313)
- [Channel.java:30-467](file://transport/src/main/java/io/netty/channel/Channel.java#L30-L467)
- [ChannelOption.java:26-175](file://transport/src/main/java/io/netty/channel/ChannelOption.java#L26-L175)
- [EventLoopGroup.java:20-53](file://transport/src/main/java/io/netty/channel/EventLoopGroup.java#L20-L53)
- [EventLoop.java:20-31](file://transport/src/main/java/io/netty/channel/EventLoop.java#L20-L31)
- [ChannelFuture.java:26-213](file://transport/src/main/java/io/netty/channel/ChannelFuture.java#L26-L213)

## 性能注意事项
- 优先使用addListener进行异步回调，避免在IO线程中使用await造成阻塞与潜在死锁。
- 合理设置CONNECT_TIMEOUT_MILLIS以控制连接超时，而不是依赖await超时。
- 使用WRITE_BUFFER_WATER_MARK替代已废弃的高/低水位选项，以获得更一致的写缓冲行为。
- 使用MaxMessagesRecvByteBufAllocator.maxMessagesPerRead(int)替代MAX_MESSAGES_PER_READ，提升批量读取的可控性。
- 谨慎使用discardReadBytes与ensureWritable，避免频繁扩容与内存拷贝。

[本节为通用指导，不直接分析具体文件]

## 故障排查指南
- 连接失败
  - 检查是否设置了remoteAddress与handler；未设置会抛出IllegalStateException。
  - 确认CONNECT_TIMEOUT_MILLIS配置合理。
- 名称解析失败
  - 检查resolver配置或禁用解析；解析失败会关闭Channel并失败ChannelFuture。
- 写缓冲不可写
  - 使用isWritable()/bytesBeforeUnwritable()监控；调整WRITE_BUFFER_WATER_MARK。
- 事件循环阻塞
  - 避免在ChannelHandler中调用await；改用addListener。

章节来源
- [Bootstrap.java:118-273](file://transport/src/main/java/io/netty/bootstrap/Bootstrap.java#L118-L273)
- [ChannelFuture.java:67-163](file://transport/src/main/java/io/netty/channel/ChannelFuture.java#L67-L163)
- [ChannelOption.java:90-146](file://transport/src/main/java/io/netty/channel/ChannelOption.java#L90-L146)

## 结论
本文档系统梳理了Netty核心API的使用方式、参数与返回值、异常类型、配置选项与废弃迁移建议，并结合架构图与流程图帮助理解Bootstrap/ServerBootstrap、Channel、ByteBuf、EventLoopGroup/EventLoop、ChannelFuture之间的协作关系。遵循异步非阻塞最佳实践与合理的配置，可获得稳定且高性能的网络服务。

[本节为总结，不直接分析具体文件]

## 附录

### 在线API文档生成与IDE集成
- 官方文档站点与Wiki提供在线API与教程入口。
- 构建与开发请参考开发者指南；JDK 8及以上运行Netty 4.2，io_uring原生传输需要JDK 9+。

章节来源
- [README.md:1-44](file://README.md#L1-L44)