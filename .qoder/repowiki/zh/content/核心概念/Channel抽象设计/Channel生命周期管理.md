# Channel生命周期管理

<cite>
**本文档引用的文件**
- [Channel.java](file://transport/src/main/java/io/netty/channel/Channel.java)
- [EventLoop.java](file://transport/src/main/java/io/netty/channel/EventLoop.java)
- [NioEventLoop.java](file://transport/src/main/java/io/netty/channel/nio/NioEventLoop.java)
- [AbstractChannel.java](file://transport/src/main/java/io/netty/channel/AbstractChannel.java)
- [DefaultChannelConfig.java](file://transport/src/main/java/io/netty/channel/DefaultChannelConfig.java)
- [AbstractNioChannel.java](file://transport/src/main/java/io/netty/channel/nio/AbstractNioChannel.java)
- [DefaultChannelPipeline.java](file://transport/src/main/java/io/netty/channel/DefaultChannelPipeline.java)
- [ChannelInboundHandler.java](file://transport/src/main/java/io/netty/channel/ChannelInboundHandler.java)
- [ChannelOutboundHandler.java](file://transport/src/main/java/io/netty/channel/ChannelOutboundHandler.java)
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
本文件面向Netty的Channel生命周期管理，系统阐述从创建、注册、激活、数据读写到关闭销毁的完整流程。重点说明：
- 生命周期状态与事件触发时机（channelRegistered、channelActive、channelInactive、channelUnregistered等）
- EventLoop在生命周期中的线程模型、任务调度与事件分发职责
- 异常处理、资源清理与内存泄漏防护要点
- 面向初学者的概念解释与面向高级开发者的调试优化建议

## 项目结构
围绕Channel生命周期的关键源码位于transport模块中，核心类包括：
- Channel接口：定义通道能力与Unsafe内部操作
- AbstractChannel：抽象实现，封装注册、绑定、连接、关闭、写缓冲等通用逻辑
- AbstractNioChannel：基于Selector的NIO通道抽象，负责注册、兴趣位变更、读/写/连接完成处理
- DefaultChannelPipeline：默认管道实现，负责事件传播与处理器生命周期回调
- ChannelInboundHandler/ChannelOutboundHandler：入站/出站处理器回调接口
- EventLoop/NioEventLoop：单线程事件循环与NIO实现，负责I/O事件轮询与任务执行
- DefaultChannelConfig：通道配置（自动读、写水位、超时等）

```mermaid
graph TB
subgraph "传输层"
A["Channel(接口)"]
B["AbstractChannel(抽象实现)"]
C["AbstractNioChannel(NIO抽象)"]
D["DefaultChannelPipeline(管道)"]
E["ChannelInboundHandler(入站回调)"]
F["ChannelOutboundHandler(出站回调)"]
end
subgraph "事件循环"
G["EventLoop(接口)"]
H["NioEventLoop(NIO实现)"]
end
A --> B
B --> C
B --> D
D --> E
D --> F
B --> G
G --> H
```

**图表来源**
- [Channel.java:77-466](file://transport/src/main/java/io/netty/channel/Channel.java#L77-L466)
- [AbstractChannel.java:42-800](file://transport/src/main/java/io/netty/channel/AbstractChannel.java#L42-L800)
- [AbstractNioChannel.java:53-592](file://transport/src/main/java/io/netty/channel/nio/AbstractNioChannel.java#L53-L592)
- [DefaultChannelPipeline.java:45-800](file://transport/src/main/java/io/netty/channel/DefaultChannelPipeline.java#L45-L800)
- [ChannelInboundHandler.java:22-76](file://transport/src/main/java/io/netty/channel/ChannelInboundHandler.java#L22-L76)
- [ChannelOutboundHandler.java:23-100](file://transport/src/main/java/io/netty/channel/ChannelOutboundHandler.java#L23-L100)
- [EventLoop.java:20-31](file://transport/src/main/java/io/netty/channel/EventLoop.java#L20-L31)
- [NioEventLoop.java:38-234](file://transport/src/main/java/io/netty/channel/nio/NioEventLoop.java#L38-L234)

**章节来源**
- [Channel.java:77-466](file://transport/src/main/java/io/netty/channel/Channel.java#L77-L466)
- [AbstractChannel.java:42-800](file://transport/src/main/java/io/netty/channel/AbstractChannel.java#L42-L800)
- [AbstractNioChannel.java:53-592](file://transport/src/main/java/io/netty/channel/nio/AbstractNioChannel.java#L53-L592)
- [DefaultChannelPipeline.java:45-800](file://transport/src/main/java/io/netty/channel/DefaultChannelPipeline.java#L45-L800)
- [ChannelInboundHandler.java:22-76](file://transport/src/main/java/io/netty/channel/ChannelInboundHandler.java#L22-L76)
- [ChannelOutboundHandler.java:23-100](file://transport/src/main/java/io/netty/channel/ChannelOutboundHandler.java#L23-L100)
- [EventLoop.java:20-31](file://transport/src/main/java/io/netty/channel/EventLoop.java#L20-L31)
- [NioEventLoop.java:38-234](file://transport/src/main/java/io/netty/channel/nio/NioEventLoop.java#L38-L234)

## 核心组件
- Channel接口：提供isOpen/isRegistered/isActive等状态查询，以及read/write/close/connect/bind等异步操作的统一入口；Unsafe子接口暴露底层I/O原语（register、bind、connect、disconnect、close、deregister、beginRead、write、flush）。
- AbstractChannel：实现注册、绑定、连接、断开、关闭、写缓冲、flush、异常处理等通用逻辑；维护outboundBuffer、eventLoop、localAddress/remoteAddress等状态；通过pipeline.fire*系列方法派发生命周期事件。
- AbstractNioChannel：基于NIO Selector的实现，负责注册到IoRegistration、兴趣位变更（add/remove read ops）、连接完成finishConnect、读/写事件处理、关闭时清理连接相关Future。
- DefaultChannelPipeline：双向链表式处理器链，负责添加/移除/替换处理器、事件转发、处理器生命周期回调（handlerAdded/Removed），并在首次注册后调用invokeHandlerAddedIfNeeded。
- ChannelInboundHandler/ChannelOutboundHandler：定义入站/出站回调，如channelRegistered、channelActive、channelInactive、channelRead、channelReadComplete、channelWritabilityChanged、exceptionCaught等。
- EventLoop/NioEventLoop：单线程事件循环，负责I/O事件轮询、任务提交与执行、Selector重建等；NioEventLoop提供register(SelectableChannel, interestOps, task)等扩展能力。
- DefaultChannelConfig：通道配置项（自动读AUTO_READ、写水位、连接超时、消息估算器等），影响生命周期行为（如autoRead=true时在注册成功后自动开始读取）。

**章节来源**
- [Channel.java:77-466](file://transport/src/main/java/io/netty/channel/Channel.java#L77-L466)
- [AbstractChannel.java:42-800](file://transport/src/main/java/io/netty/channel/AbstractChannel.java#L42-L800)
- [AbstractNioChannel.java:53-592](file://transport/src/main/java/io/netty/channel/nio/AbstractNioChannel.java#L53-L592)
- [DefaultChannelPipeline.java:45-800](file://transport/src/main/java/io/netty/channel/DefaultChannelPipeline.java#L45-L800)
- [ChannelInboundHandler.java:22-76](file://transport/src/main/java/io/netty/channel/ChannelInboundHandler.java#L22-L76)
- [ChannelOutboundHandler.java:23-100](file://transport/src/main/java/io/netty/channel/ChannelOutboundHandler.java#L23-L100)
- [EventLoop.java:20-31](file://transport/src/main/java/io/netty/channel/EventLoop.java#L20-L31)
- [NioEventLoop.java:38-234](file://transport/src/main/java/io/netty/channel/nio/NioEventLoop.java#L38-L234)
- [DefaultChannelConfig.java:44-443](file://transport/src/main/java/io/netty/channel/DefaultChannelConfig.java#L44-L443)

## 架构总览
下图展示Channel生命周期关键阶段与事件流转：

```mermaid
stateDiagram-v2
[*] --> 已创建
已创建 --> 已注册 : "register(EventLoop)"
已注册 --> 已激活 : "doRegister成功且isActive()为真<br/>或bind/connect完成后变为active"
已激活 --> 已激活 : "channelRead / channelReadComplete / channelWritabilityChanged"
已激活 --> 未激活 : "disconnect/close导致isActive=false"
未激活 --> 已注销 : "deregister()"
已注册 --> 已注销 : "deregister()"
已注销 --> [*]
```

**图表来源**
- [AbstractChannel.java:325-407](file://transport/src/main/java/io/netty/channel/AbstractChannel.java#L325-L407)
- [AbstractChannel.java:410-449](file://transport/src/main/java/io/netty/channel/AbstractChannel.java#L410-L449)
- [AbstractChannel.java:452-482](file://transport/src/main/java/io/netty/channel/AbstractChannel.java#L452-L482)
- [AbstractChannel.java:485-629](file://transport/src/main/java/io/netty/channel/AbstractChannel.java#L485-L629)
- [AbstractNioChannel.java:283-400](file://transport/src/main/java/io/netty/channel/nio/AbstractNioChannel.java#L283-L400)

## 详细组件分析

### 生命周期阶段与事件触发机制
- 初始化与注册
  - register(eventLoop, promise)：校验兼容性、设置eventLoop、必要时提交到EventLoop执行；成功后标记registered=true，调用pipeline.invokeHandlerAddedIfNeeded()并fireChannelRegistered()；若首次注册且isActive()为真则fireChannelActive()。
  - doRegister(promise)：AbstractNioChannel将unsafe注册到IoEventLoop，成功后保存registration并通知promise。
- 绑定与连接
  - bind(localAddress, promise)：doBind成功后若wasActive->active则fireChannelActive()。
  - connect(remoteAddress, localAddress, promise)：非阻塞发起连接，可能设置超时定时器；finishConnect()完成后fulfillConnectPromise()，必要时fireChannelActive()。
- 激活与去激活
  - isActive()由底层Socket状态决定；当disconnect/close导致isActive=false时，后续会fireChannelInactive()。
- 数据读写
  - beginRead()/doBeginRead()：注册读兴趣位；AbstractNioChannel.handle()中根据就绪事件顺序处理connect->write->read。
  - write()/flush()：写入outboundBuffer，flush0()调用doWrite()；NIO实现中forceFlush()确保立即尝试写出。
- 关闭与注销
  - close()：进入关闭流程，prepareToClose()获取Executor，doClose0()关闭底层资源，finally中fail/关闭outboundBuffer，fireChannelInactiveAndDeregister()。
  - deregister()：doDeregister()取消注册，随后fireChannelUnregistered()。

```mermaid
sequenceDiagram
participant App as "应用代码"
participant Ch as "Channel(接口)"
participant AC as "AbstractChannel.Unsafe"
participant EL as "EventLoop"
participant AN as "AbstractNioChannel"
participant PL as "DefaultChannelPipeline"
App->>Ch : register(eventLoop, promise)
Ch->>AC : register(eventLoop, promise)
AC->>EL : execute(register0)
EL-->>AC : 在EventLoop上执行
AC->>AN : doRegister(promise)
AN-->>AC : registration成功
AC->>PL : invokeHandlerAddedIfNeeded()
AC->>PL : fireChannelRegistered()
AC->>PL : fireChannelActive() (首次注册且isActive)
```

**图表来源**
- [AbstractChannel.java:325-407](file://transport/src/main/java/io/netty/channel/AbstractChannel.java#L325-L407)
- [AbstractNioChannel.java:463-473](file://transport/src/main/java/io/netty/channel/nio/AbstractNioChannel.java#L463-L473)
- [DefaultChannelPipeline.java:633-641](file://transport/src/main/java/io/netty/channel/DefaultChannelPipeline.java#L633-L641)

**章节来源**
- [AbstractChannel.java:325-407](file://transport/src/main/java/io/netty/channel/AbstractChannel.java#L325-L407)
- [AbstractChannel.java:410-449](file://transport/src/main/java/io/netty/channel/AbstractChannel.java#L410-L449)
- [AbstractChannel.java:452-482](file://transport/src/main/java/io/netty/channel/AbstractChannel.java#L452-L482)
- [AbstractChannel.java:485-629](file://transport/src/main/java/io/netty/channel/AbstractChannel.java#L485-L629)
- [AbstractNioChannel.java:283-400](file://transport/src/main/java/io/netty/channel/nio/AbstractNioChannel.java#L283-L400)
- [AbstractNioChannel.java:463-473](file://transport/src/main/java/io/netty/channel/nio/AbstractNioChannel.java#L463-L473)
- [DefaultChannelPipeline.java:633-641](file://transport/src/main/java/io/netty/channel/DefaultChannelPipeline.java#L633-L641)

### EventLoop的作用：线程模型、任务调度与事件分发
- 线程模型
  - EventLoop是OrderedEventExecutor+EventLoopGroup的组合，通常一个EventLoop实例服务多个Channel，保证同一Channel的事件串行化执行。
- 任务调度
  - NioEventLoop.register(SelectableChannel, interestOps, task)支持将任意SelectableChannel注册到其Selector，并在就绪时执行task.channelReady(...)；若不在EventLoop内，则submit到EventLoop执行以避免阻塞。
- 事件分发
  - AbstractNioChannel.handle(IoRegistration, IoEvent)按顺序处理CONNECT/WRITE/READ事件，确保finishConnect先于read/write，避免NotYetConnectedException。

```mermaid
classDiagram
class EventLoop {
+parent() EventLoopGroup
}
class NioEventLoop {
+selectorProvider()
+register(ch, interestOps, task)
+rebuildSelector()
+registeredChannels()
+registeredChannelsIterator()
}
class AbstractNioChannel {
+handle(registration, event)
+doRegister(promise)
+doDeregister()
+doBeginRead()
}
EventLoop <|-- NioEventLoop
AbstractNioChannel --> EventLoop : "使用"
```

**图表来源**
- [EventLoop.java:20-31](file://transport/src/main/java/io/netty/channel/EventLoop.java#L20-L31)
- [NioEventLoop.java:38-234](file://transport/src/main/java/io/netty/channel/nio/NioEventLoop.java#L38-L234)
- [AbstractNioChannel.java:424-454](file://transport/src/main/java/io/netty/channel/nio/AbstractNioChannel.java#L424-L454)

**章节来源**
- [EventLoop.java:20-31](file://transport/src/main/java/io/netty/channel/EventLoop.java#L20-L31)
- [NioEventLoop.java:38-234](file://transport/src/main/java/io/netty/channel/nio/NioEventLoop.java#L38-L234)
- [AbstractNioChannel.java:424-454](file://transport/src/main/java/io/netty/channel/nio/AbstractNioChannel.java#L424-L454)

### 数据读写与可写性变化
- 读流程
  - beginRead()/doBeginRead()：设置readPending并addAndSubmit(readOps)；AbstractNioChannel.handle()中当READ_AND_ACCEPT就绪时调用read()。
- 写流程
  - write(msg, promise)：加入outboundBuffer；flush()触发flush0()，最终调用doWrite(outboundBuffer)。
- 可写性变化
  - isWritable()/bytesBeforeUnwritable()/bytesBeforeWritable()：基于outboundBuffer计算；当水位变化时触发channelWritabilityChanged。

```mermaid
flowchart TD
Start(["开始"]) --> BeginRead["beginRead()/doBeginRead()"]
BeginRead --> AddOp["addAndSubmit(readOps)"]
AddOp --> Handle["handle(IoEvent)"]
Handle --> CheckRead{"READ就绪?"}
CheckRead --> |是| DoRead["read()"]
CheckRead --> |否| End(["结束"])
DoRead --> ReadComplete["channelReadComplete()"]
ReadComplete --> End
```

**图表来源**
- [AbstractNioChannel.java:485-495](file://transport/src/main/java/io/netty/channel/nio/AbstractNioChannel.java#L485-L495)
- [AbstractNioChannel.java:424-454](file://transport/src/main/java/io/netty/channel/nio/AbstractNioChannel.java#L424-L454)
- [AbstractChannel.java:694-708](file://transport/src/main/java/io/netty/channel/AbstractChannel.java#L694-L708)
- [AbstractChannel.java:711-760](file://transport/src/main/java/io/netty/channel/AbstractChannel.java#L711-L760)

**章节来源**
- [AbstractNioChannel.java:485-495](file://transport/src/main/java/io/netty/channel/nio/AbstractNioChannel.java#L485-L495)
- [AbstractNioChannel.java:424-454](file://transport/src/main/java/io/netty/channel/nio/AbstractNioChannel.java#L424-L454)
- [AbstractChannel.java:694-708](file://transport/src/main/java/io/netty/channel/AbstractChannel.java#L694-L708)
- [AbstractChannel.java:711-760](file://transport/src/main/java/io/netty/channel/AbstractChannel.java#L711-L760)

### 关闭与注销流程
- close()：进入关闭流程，准备关闭Executor，doClose0()关闭底层资源，finally中fail/关闭outboundBuffer，fireChannelInactiveAndDeregister()。
- deregister()：doDeregister()取消注册，随后fireChannelUnregistered()。
- shutdownOutput()：半关闭输出侧，清理outboundBuffer并触发ChannelOutputShutdownEvent。

```mermaid
sequenceDiagram
participant App as "应用代码"
participant AC as "AbstractChannel.Unsafe"
participant AN as "AbstractNioChannel"
participant PL as "DefaultChannelPipeline"
App->>AC : close(promise)
AC->>AC : prepareToClose()
AC->>AN : doClose0(promise)
AN-->>AC : 关闭完成
AC->>PL : fireChannelInactiveAndDeregister(wasActive)
AC->>PL : fireChannelInactive()
AC->>PL : fireChannelUnregistered()
```

**图表来源**
- [AbstractChannel.java:485-629](file://transport/src/main/java/io/netty/channel/AbstractChannel.java#L485-L629)
- [AbstractChannel.java:649-691](file://transport/src/main/java/io/netty/channel/AbstractChannel.java#L649-L691)
- [AbstractChannel.java:497-544](file://transport/src/main/java/io/netty/channel/AbstractChannel.java#L497-L544)

**章节来源**
- [AbstractChannel.java:485-629](file://transport/src/main/java/io/netty/channel/AbstractChannel.java#L485-L629)
- [AbstractChannel.java:649-691](file://transport/src/main/java/io/netty/channel/AbstractChannel.java#L649-L691)
- [AbstractChannel.java:497-544](file://transport/src/main/java/io/netty/channel/AbstractChannel.java#L497-L544)

### 生命周期监听器实现要点
- 入站回调
  - channelRegistered：通常在注册成功后进行初始化（如开启自动读）。
  - channelActive：连接建立后可发送握手或保活消息。
  - channelInactive：释放连接相关资源（如心跳定时任务）。
  - channelReadComplete：批量消费后的收尾逻辑。
  - channelWritabilityChanged：根据isWritable()调整发送速率。
  - exceptionCaught：记录日志、上报监控、必要时关闭通道。
- 出站回调
  - bind/connect/disconnect/close/deregister/read/write/flush：用于协议编解码、流量控制、统计等。

参考接口定义以明确回调语义与参数：
- [ChannelInboundHandler.java:22-76](file://transport/src/main/java/io/netty/channel/ChannelInboundHandler.java#L22-L76)
- [ChannelOutboundHandler.java:23-100](file://transport/src/main/java/io/netty/channel/ChannelOutboundHandler.java#L23-L100)

**章节来源**
- [ChannelInboundHandler.java:22-76](file://transport/src/main/java/io/netty/channel/ChannelInboundHandler.java#L22-L76)
- [ChannelOutboundHandler.java:23-100](file://transport/src/main/java/io/netty/channel/ChannelOutboundHandler.java#L23-L100)

## 依赖关系分析
- Channel接口依赖EventLoop（eventLoop()）与ChannelPipeline（pipeline()），并通过Unsafe暴露底层I/O能力。
- AbstractChannel依赖DefaultChannelPipeline与DefaultChannelConfig，统一管理生命周期与配置。
- AbstractNioChannel依赖NioEventLoop/IoEventLoop进行注册与事件处理。
- DefaultChannelPipeline依赖HeadContext/TailContext及用户处理器，负责事件转发与处理器生命周期回调。

```mermaid
graph LR
Channel["Channel(接口)"] --> EventLoop["EventLoop(接口)"]
Channel --> Pipeline["ChannelPipeline(接口)"]
AbstractChannel["AbstractChannel"] --> Pipeline
AbstractChannel --> Config["DefaultChannelConfig"]
AbstractNioChannel["AbstractNioChannel"] --> EventLoop
AbstractNioChannel --> AbstractChannel
DefaultChannelPipeline --> HeadTail["HeadContext/TailContext"]
```

**图表来源**
- [Channel.java:77-466](file://transport/src/main/java/io/netty/channel/Channel.java#L77-L466)
- [AbstractChannel.java:42-800](file://transport/src/main/java/io/netty/channel/AbstractChannel.java#L42-L800)
- [AbstractNioChannel.java:53-592](file://transport/src/main/java/io/netty/channel/nio/AbstractNioChannel.java#L53-L592)
- [DefaultChannelPipeline.java:45-800](file://transport/src/main/java/io/netty/channel/DefaultChannelPipeline.java#L45-L800)

**章节来源**
- [Channel.java:77-466](file://transport/src/main/java/io/netty/channel/Channel.java#L77-L466)
- [AbstractChannel.java:42-800](file://transport/src/main/java/io/netty/channel/AbstractChannel.java#L42-L800)
- [AbstractNioChannel.java:53-592](file://transport/src/main/java/io/netty/channel/nio/AbstractNioChannel.java#L53-L592)
- [DefaultChannelPipeline.java:45-800](file://transport/src/main/java/io/netty/channel/DefaultChannelPipeline.java#L45-L800)

## 性能考量
- 写缓冲与水位
  - WriteBufferWaterMark控制高/低水位，结合isWritable()/bytesBeforeUnwritable()实现背压；DefaultChannelConfig提供setWriteBufferHighWaterMark/setWriteBufferLowWaterMark。
- 自动读
  - AUTO_READ=true时，注册成功后自动beginRead()；可通过config.setAutoRead(false)手动控制读取节奏。
- 写自旋与最大消息数
  - writeSpinCount与maxMessagesPerWrite影响单次事件循环内的写次数，避免长时间占用EventLoop。
- 直接内存拷贝
  - AbstractNioChannel.newDirectBuffer/newDirectBuffer(ReferenceCounted, ByteBuf)在合适场景下转换为直接内存以减少拷贝。

**章节来源**
- [DefaultChannelConfig.java:258-292](file://transport/src/main/java/io/netty/channel/DefaultChannelConfig.java#L258-L292)
- [DefaultChannelConfig.java:332-346](file://transport/src/main/java/io/netty/channel/DefaultChannelConfig.java#L332-L346)
- [DefaultChannelConfig.java:366-420](file://transport/src/main/java/io/netty/channel/DefaultChannelConfig.java#L366-L420)
- [AbstractNioChannel.java:512-574](file://transport/src/main/java/io/netty/channel/nio/AbstractNioChannel.java#L512-L574)

## 故障排查指南
- 常见问题
  - 重复注册：AbstractChannel.AbstractUnsafe.register()检查isRegistered()，重复注册会失败并设置failure。
  - 不兼容EventLoop：isCompatible()校验类型，不匹配时报IllegalStateException。
  - 连接超时：AbstractNioChannel.connect()设置connectTimeoutFuture，超时后tryFailure并关闭通道。
  - 关闭时资源泄漏：close()中fail/关闭outboundBuffer，防止未决消息泄漏；shutdownOutput()清理输出侧。
- 定位建议
  - 关注fireExceptionCaught路径，确保异常被正确捕获与上报。
  - 检查isWritable()与水位配置，避免写爆内存。
  - 确认AUTO_READ设置与beginRead()调用时机，避免数据堆积。

**章节来源**
- [AbstractChannel.java:325-365](file://transport/src/main/java/io/netty/channel/AbstractChannel.java#L325-L365)
- [AbstractNioChannel.java:283-340](file://transport/src/main/java/io/netty/channel/nio/AbstractNioChannel.java#L283-L340)
- [AbstractChannel.java:485-629](file://transport/src/main/java/io/netty/channel/AbstractChannel.java#L485-L629)
- [AbstractChannel.java:497-544](file://transport/src/main/java/io/netty/channel/AbstractChannel.java#L497-L544)

## 结论
Netty的Channel生命周期管理以AbstractChannel为核心，结合AbstractNioChannel的NIO实现与DefaultChannelPipeline的事件分发，形成清晰的状态机与事件流。EventLoop保证单线程串行处理，避免并发问题；DefaultChannelConfig提供灵活的运行时配置。理解这些组件的职责与交互，有助于编写健壮、高性能的网络应用，并在异常与资源管理方面做到可控与可观测。

## 附录
- 关键回调参考
  - 入站：channelRegistered、channelActive、channelInactive、channelRead、channelReadComplete、channelWritabilityChanged、exceptionCaught
  - 出站：bind、connect、disconnect、close、deregister、read、write、flush
- 配置项参考
  - AUTO_READ、WRITE_BUFFER_HIGH_WATER_MARK、WRITE_BUFFER_LOW_WATER_MARK、CONNECT_TIMEOUT_MILLIS、MAX_MESSAGES_PER_WRITE、MESSAGE_SIZE_ESTIMATOR

**章节来源**
- [ChannelInboundHandler.java:22-76](file://transport/src/main/java/io/netty/channel/ChannelInboundHandler.java#L22-L76)
- [ChannelOutboundHandler.java:23-100](file://transport/src/main/java/io/netty/channel/ChannelOutboundHandler.java#L23-L100)
- [DefaultChannelConfig.java:84-165](file://transport/src/main/java/io/netty/channel/DefaultChannelConfig.java#L84-L165)