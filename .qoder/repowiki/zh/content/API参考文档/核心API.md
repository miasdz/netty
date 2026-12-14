# 核心API

<cite>
**本文档引用的文件**
- [Bootstrap.java](file://transport/src/main/java/io/netty/bootstrap/Bootstrap.java)
- [ServerBootstrap.java](file://transport/src/main/java/io/netty/bootstrap/ServerBootstrap.java)
- [AbstractBootstrap.java](file://transport/src/main/java/io/netty/bootstrap/AbstractBootstrap.java)
- [Channel.java](file://transport/src/main/java/io/netty/channel/Channel.java)
- [ChannelPipeline.java](file://transport/src/main/java/io/netty/channel/ChannelPipeline.java)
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
本文件面向Netty核心API的使用者与扩展开发者，系统性梳理Bootstrap、ServerBootstrap、Channel、ChannelPipeline等关键接口的完整规范。内容涵盖类继承关系、接口方法签名、参数与返回值语义、异常处理机制、异步Future/Promise结果处理、事件监听机制，以及常见配置选项与初始化流程的最佳实践和陷阱规避建议。

## 项目结构
围绕网络I/O的引导与通道生命周期管理，核心代码位于transport模块：
- bootstrap包提供客户端与服务端的启动器（Bootstrap、ServerBootstrap）及其抽象基类（AbstractBootstrap）。
- channel包定义通道抽象（Channel）与管道模型（ChannelPipeline），是Netty I/O事件流转的核心。

```mermaid
graph TB
subgraph "引导层"
AB["AbstractBootstrap"]
B["Bootstrap"]
SB["ServerBootstrap"]
end
subgraph "通道层"
CH["Channel"]
CP["ChannelPipeline"]
end
AB --> B
AB --> SB
B --> CH
SB --> CH
CH --> CP
```

图表来源
- [AbstractBootstrap.java:48-55](file://transport/src/main/java/io/netty/bootstrap/AbstractBootstrap.java#L48-L55)
- [Bootstrap.java:40-47](file://transport/src/main/java/io/netty/bootstrap/Bootstrap.java#L40-L47)
- [ServerBootstrap.java:40-44](file://transport/src/main/java/io/netty/bootstrap/ServerBootstrap.java#L40-L44)
- [Channel.java:30-77](file://transport/src/main/java/io/netty/channel/Channel.java#L30-L77)
- [ChannelPipeline.java:30-209](file://transport/src/main/java/io/netty/channel/ChannelPipeline.java#L30-L209)

章节来源
- [AbstractBootstrap.java:48-55](file://transport/src/main/java/io/netty/bootstrap/AbstractBootstrap.java#L48-L55)
- [Bootstrap.java:40-47](file://transport/src/main/java/io/netty/bootstrap/Bootstrap.java#L40-L47)
- [ServerBootstrap.java:40-44](file://transport/src/main/java/io/netty/bootstrap/ServerBootstrap.java#L40-L44)
- [Channel.java:30-77](file://transport/src/main/java/io/netty/channel/Channel.java#L30-L77)
- [ChannelPipeline.java:30-209](file://transport/src/main/java/io/netty/channel/ChannelPipeline.java#L30-L209)

## 核心组件
- Bootstrap：用于创建并连接客户端Channel，支持远程地址解析、本地地址绑定、Handler装配、Option/Attribute设置、异步connect。
- ServerBootstrap：用于启动服务端ServerChannel，区分父组（acceptor）与子组（child），为每个子Channel装配childHandler、childOptions、childAttrs。
- Channel：对底层Socket或组件的统一抽象，暴露状态查询、配置访问、I/O操作（read/write/connect/bind/close等）、Pipeline访问、Unsafe内部操作。
- ChannelPipeline：拦截器链，负责入站/出站事件的顺序处理与转发，提供Handler的增删改查及上下文访问。

章节来源
- [Bootstrap.java:40-47](file://transport/src/main/java/io/netty/bootstrap/Bootstrap.java#L40-L47)
- [ServerBootstrap.java:40-44](file://transport/src/main/java/io/netty/bootstrap/ServerBootstrap.java#L40-L44)
- [Channel.java:30-77](file://transport/src/main/java/io/netty/channel/Channel.java#L30-L77)
- [ChannelPipeline.java:30-209](file://transport/src/main/java/io/netty/channel/ChannelPipeline.java#L30-L209)

## 架构总览
下图展示了从应用调用到I/O线程执行的关键交互路径，包括Bootstrap/ServerBootstrap的初始化、注册、连接/绑定、以及ChannelPipeline的事件流转。

```mermaid
sequenceDiagram
participant App as "应用代码"
participant BS as "Bootstrap/ServerBootstrap"
participant AB as "AbstractBootstrap"
participant CH as "Channel"
participant EL as "EventLoop"
participant CP as "ChannelPipeline"
App->>BS : 配置(group/handler/options/attrs)
App->>BS : connect()/bind()
BS->>AB : initAndRegister()
AB->>CH : newChannel() + init(channel)
AB->>EL : register(channel)
EL-->>AB : ChannelFuture(已注册)
AB-->>BS : ChannelFuture
BS->>CH : connect()/bind() (在EL上执行)
CH->>CP : 触发pipeline事件
CP-->>App : 通过Handler回调/Listener通知
```

图表来源
- [AbstractBootstrap.java:324-359](file://transport/src/main/java/io/netty/bootstrap/AbstractBootstrap.java#L324-L359)
- [Bootstrap.java:163-255](file://transport/src/main/java/io/netty/bootstrap/Bootstrap.java#L163-L255)
- [ServerBootstrap.java:132-174](file://transport/src/main/java/io/netty/bootstrap/ServerBootstrap.java#L132-L174)
- [ChannelPipeline.java:30-209](file://transport/src/main/java/io/netty/channel/ChannelPipeline.java#L30-L209)

## 详细组件分析

### Bootstrap（客户端引导）
- 职责
  - 设置远程地址（支持字符串、InetAddress、SocketAddress）。
  - 可选启用/禁用名称解析（resolver/disableResolver）。
  - 发起connect，内部完成Channel创建、注册、解析、连接。
  - 在init中装配用户handler、设置channel options/attributes、调用扩展点。
- 关键方法
  - remoteAddress(...)：设置远端地址。
  - resolver(AddressResolverGroup) / disableResolver()：控制DNS解析行为。
  - connect(...)：多种重载，最终委托doResolveAndConnect/doResolveAndConnect0/doConnect。
  - validate()：校验group、channelFactory、handler是否设置。
  - clone()/clone(EventLoopGroup)：复制配置以复用。
- 异步与异常
  - 所有connect返回ChannelFuture；失败时关闭Channel并设置cause。
  - 未设置remoteAddress将抛出IllegalStateException。
  - 解析失败会关闭Channel并将异常传播至Promise。
- 使用要点
  - 必须设置group、channelClass或channelFactory、handler。
  - 若不需要DNS解析，可disableResolver以提升性能。
  - 建议在validate后调用connect，确保配置完整。

```mermaid
flowchart TD
Start(["connect入口"]) --> Validate["validate()"]
Validate --> CheckRemote{"remoteAddress为空?"}
CheckRemote --> |是| ThrowErr["抛出IllegalStateException"]
CheckRemote --> |否| InitReg["initAndRegister()"]
InitReg --> RegDone{"注册完成?"}
RegDone --> |是| DoConn["doResolveAndConnect0(...)"]
RegDone --> |否| WaitReg["等待注册完成"]
WaitReg --> DoConn
DoConn --> ResolverCheck{"需要解析?"}
ResolverCheck --> |否| DoConnect["doConnect(...)"]
ResolverCheck --> |是| Resolve["resolver.resolve(...)"]
Resolve --> ResOK{"解析成功?"}
ResOK --> |是| DoConnect
ResOK --> |否| Fail["关闭Channel并设置失败原因"]
DoConnect --> End(["返回ChannelFuture"])
Fail --> End
```

图表来源
- [Bootstrap.java:118-158](file://transport/src/main/java/io/netty/bootstrap/Bootstrap.java#L118-L158)
- [Bootstrap.java:163-255](file://transport/src/main/java/io/netty/bootstrap/Bootstrap.java#L163-L255)
- [Bootstrap.java:275-302](file://transport/src/main/java/io/netty/bootstrap/Bootstrap.java#L275-L302)

章节来源
- [Bootstrap.java:40-47](file://transport/src/main/java/io/netty/bootstrap/Bootstrap.java#L40-L47)
- [Bootstrap.java:66-113](file://transport/src/main/java/io/netty/bootstrap/Bootstrap.java#L66-L113)
- [Bootstrap.java:118-158](file://transport/src/main/java/io/netty/bootstrap/Bootstrap.java#L118-L158)
- [Bootstrap.java:163-255](file://transport/src/main/java/io/netty/bootstrap/Bootstrap.java#L163-L255)
- [Bootstrap.java:275-302](file://transport/src/main/java/io/netty/bootstrap/Bootstrap.java#L275-L302)

### ServerBootstrap（服务端引导）
- 职责
  - 区分parent group（acceptor）与child group（业务Channel）。
  - 为每个新接受的子Channel装配childHandler、childOptions、childAttrs。
  - 在init中插入ServerBootstrapAcceptor，负责接受连接后的后续处理。
- 关键方法
  - group(parentGroup, childGroup)：分别设置父/子EventLoopGroup。
  - childOption(childOption, value) / childAttr(key, value)：设置子Channel的Option/Attribute。
  - childHandler(handler)：设置子Channel的业务Handler。
  - validate()：校验childHandler与childGroup（未设置则回退到parentGroup）。
- 内部逻辑
  - init(Channel)：设置父Channel的options/attrs，插入ChannelInitializer，再在EventLoop上添加ServerBootstrapAcceptor。
  - ServerBootstrapAcceptor.channelRead：为子Channel添加childHandler、设置childOptions/childAttrs、注册到childGroup。
  - exceptionCaught：自动读关闭与恢复策略，避免雪崩。
- 使用要点
  - 必须设置childHandler；childGroup未设置时会警告并使用parentGroup。
  - 注意childOptions的顺序可能影响校验，按文档注释保持顺序。

```mermaid
classDiagram
class AbstractBootstrap {
+group(EventLoopGroup)
+option(K,V)
+attr(K,V)
+register()
+bind(...)
+init(Channel)*
}
class ServerBootstrap {
+group(parentGroup, childGroup)
+childOption(K,V)
+childAttr(K,V)
+childHandler(handler)
+validate()
+init(Channel)
}
class ServerBootstrapAcceptor {
+channelRead(ctx,msg)
+exceptionCaught(ctx,cause)
}
AbstractBootstrap <|-- ServerBootstrap
ServerBootstrap --> ServerBootstrapAcceptor : "内部类"
```

图表来源
- [AbstractBootstrap.java:48-55](file://transport/src/main/java/io/netty/bootstrap/AbstractBootstrap.java#L48-L55)
- [ServerBootstrap.java:40-44](file://transport/src/main/java/io/netty/bootstrap/ServerBootstrap.java#L40-L44)
- [ServerBootstrap.java:132-174](file://transport/src/main/java/io/netty/bootstrap/ServerBootstrap.java#L132-L174)
- [ServerBootstrap.java:189-275](file://transport/src/main/java/io/netty/bootstrap/ServerBootstrap.java#L189-L275)

章节来源
- [ServerBootstrap.java:40-44](file://transport/src/main/java/io/netty/bootstrap/ServerBootstrap.java#L40-L44)
- [ServerBootstrap.java:68-91](file://transport/src/main/java/io/netty/bootstrap/ServerBootstrap.java#L68-L91)
- [ServerBootstrap.java:93-130](file://transport/src/main/java/io/netty/bootstrap/ServerBootstrap.java#L93-L130)
- [ServerBootstrap.java:132-174](file://transport/src/main/java/io/netty/bootstrap/ServerBootstrap.java#L132-L174)
- [ServerBootstrap.java:176-187](file://transport/src/main/java/io/netty/bootstrap/ServerBootstrap.java#L176-L187)
- [ServerBootstrap.java:189-275](file://transport/src/main/java/io/netty/bootstrap/ServerBootstrap.java#L189-L275)

### Channel（通道抽象）
- 职责
  - 统一表示一个网络套接字或具备I/O能力的组件。
  - 暴露通道状态（isOpen/isRegistered/isActive）、配置（config）、元数据（metadata）、地址信息（local/remote）。
  - 提供I/O操作（read/write/writeAndFlush/connect/bind/close/disconnect/deregister）与Pipeline访问。
  - 提供Unsafe内部操作（仅实现者使用）。
- 关键方法与语义
  - eventLoop()：获取绑定的EventLoop。
  - pipeline()：获取ChannelPipeline。
  - isWritable()/bytesBeforeUnwritable()/bytesBeforeWritable()：写缓冲水位线相关。
  - Unsafe接口：register/bind/connect/disconnect/close/deregister/beginRead/write/flush等。
- 异步与异常
  - 所有I/O操作返回ChannelFuture/ChannelPromise，需通过addListener或同步阻塞方式处理结果。
  - 资源释放需调用close/close(promise)，确保句柄等资源正确回收。
- 使用要点
  - 不要在非I/O线程直接调用Unsafe方法（除文档列出的例外）。
  - 合理设置WriteBufferWaterMark，结合isWritable进行背压控制。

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
+getOption(K)
+setOption(K,V)
+read()
+flush()
+writeAndFlush(msg,promise)
+write(msg,promise)
+deregister(promise)
+close(promise)
+disconnect(promise)
+connect(remote,local,promise)
+bind(local,promise)
+newPromise()
+newProgressivePromise()
+newSucceededFuture()
+newFailedFuture(cause)
+voidPromise()
}
class Unsafe {
+recvBufAllocHandle()
+localAddress()
+remoteAddress()
+register(eventLoop,promise)
+bind(local,promise)
+connect(remote,local,promise)
+disconnect(promise)
+close(promise)
+closeForcibly()
+deregister(promise)
+beginRead()
+write(msg,promise)
+flush()
+voidPromise()
+outboundBuffer()
}
Channel <|.. Unsafe : "内部接口"
```

图表来源
- [Channel.java:77-210](file://transport/src/main/java/io/netty/channel/Channel.java#L77-L210)
- [Channel.java:212-358](file://transport/src/main/java/io/netty/channel/Channel.java#L212-L358)
- [Channel.java:360-465](file://transport/src/main/java/io/netty/channel/Channel.java#L360-L465)

章节来源
- [Channel.java:30-77](file://transport/src/main/java/io/netty/channel/Channel.java#L30-L77)
- [Channel.java:77-210](file://transport/src/main/java/io/netty/channel/Channel.java#L77-L210)
- [Channel.java:212-358](file://transport/src/main/java/io/netty/channel/Channel.java#L212-L358)
- [Channel.java:360-465](file://transport/src/main/java/io/netty/channel/Channel.java#L360-L465)

### ChannelPipeline（管道与事件流）
- 职责
  - 维护ChannelHandler列表，实现拦截器模式，控制入站/出站事件的处理顺序。
  - 提供Handler的增删改查、上下文访问、事件触发（fire*）与Outbound操作转发。
- 关键方法
  - addFirst/addLast/addBefore/addAfter/remove/replace/get/context/names/toMap等。
  - fireChannelRegistered/fireChannelActive/fireChannelRead/fireExceptionCaught等入站事件。
  - flush/read/close等出站操作转发。
- 事件流规则
  - 入站事件自下而上（Bottom-Up），出站事件自上而下（Top-Down）。
  - 跳过未实现的相应接口Handler以减少栈深。
- 线程安全
  - Pipeline线程安全，可在任意时刻添加/移除Handler。
- 使用要点
  - 典型链路：Decoder -> Encoder -> Business Handler。
  - 注意Handler命名唯一性，避免重复导致IllegalArgumentException。

```mermaid
flowchart TD
InStart["入站事件进入"] --> BottomUp["自下而上遍历Inbound Handlers"]
BottomUp --> NextIn{"下一个Inbound Handler存在?"}
NextIn --> |是| FireNext["ctx.fireIN_EVT()"]
FireNext --> BottomUp
NextIn --> |否| DiscardOrLog["丢弃或日志记录"]
OutStart["出站操作"] --> TopDown["自上而下遍历Outbound Handlers"]
TopDown --> NextOut{"下一个Outbound Handler存在?"}
NextOut --> |是| CallNext["ctx.OUT_EVT()"]
CallNext --> TopDown
NextOut --> |否| IOThread["由I/O线程执行实际IO"]
```

图表来源
- [ChannelPipeline.java:30-209](file://transport/src/main/java/io/netty/channel/ChannelPipeline.java#L30-L209)
- [ChannelPipeline.java:208-644](file://transport/src/main/java/io/netty/channel/ChannelPipeline.java#L208-L644)

章节来源
- [ChannelPipeline.java:30-209](file://transport/src/main/java/io/netty/channel/ChannelPipeline.java#L30-L209)
- [ChannelPipeline.java:208-644](file://transport/src/main/java/io/netty/channel/ChannelPipeline.java#L208-L644)

## 依赖关系分析
- Bootstrap/ServerBootstrap均继承AbstractBootstrap，共享group、channelFactory、options、attrs、handler等通用配置与initAndRegister流程。
- Bootstrap侧重客户端connect流程，包含名称解析与连接。
- ServerBootstrap在服务端场景增加childGroup/childHandler/childOptions/childAttrs，并通过内部ServerBootstrapAcceptor处理子Channel的注册与装配。
- Channel作为I/O抽象，持有Pipeline，所有I/O操作最终委托给Pipeline与底层Unsafe实现。
- ChannelPipeline作为事件分发中心，串联各ChannelHandler，决定事件流向。

```mermaid
graph LR
AB["AbstractBootstrap"] --> B["Bootstrap"]
AB --> SB["ServerBootstrap"]
B --> CH["Channel"]
SB --> CH
CH --> CP["ChannelPipeline"]
```

图表来源
- [AbstractBootstrap.java:48-55](file://transport/src/main/java/io/netty/bootstrap/AbstractBootstrap.java#L48-L55)
- [Bootstrap.java:40-47](file://transport/src/main/java/io/netty/bootstrap/Bootstrap.java#L40-L47)
- [ServerBootstrap.java:40-44](file://transport/src/main/java/io/netty/bootstrap/ServerBootstrap.java#L40-L44)
- [Channel.java:77-210](file://transport/src/main/java/io/netty/channel/Channel.java#L77-L210)
- [ChannelPipeline.java:208-644](file://transport/src/main/java/io/netty/channel/ChannelPipeline.java#L208-L644)

章节来源
- [AbstractBootstrap.java:48-55](file://transport/src/main/java/io/netty/bootstrap/AbstractBootstrap.java#L48-L55)
- [Bootstrap.java:40-47](file://transport/src/main/java/io/netty/bootstrap/Bootstrap.java#L40-L47)
- [ServerBootstrap.java:40-44](file://transport/src/main/java/io/netty/bootstrap/ServerBootstrap.java#L40-L44)
- [Channel.java:77-210](file://transport/src/main/java/io/netty/channel/Channel.java#L77-L210)
- [ChannelPipeline.java:208-644](file://transport/src/main/java/io/netty/channel/ChannelPipeline.java#L208-L644)

## 性能注意事项
- 名称解析开销：若目标地址已解析或无需DNS解析，使用disableResolver以避免额外开销。
- 写缓冲水位线：利用isWritable/bytesBeforeUnwritable/bytesBeforeWritable进行背压控制，避免内存暴涨。
- 事件循环隔离：所有I/O操作应在EventLoop线程执行，避免跨线程直接调用Unsafe。
- Handler顺序：入站/出站Handler顺序影响处理效率，尽量精简链路，减少不必要的转发。
- 资源释放：及时close/close(promise)，防止句柄泄漏。

[本节为通用指导，不直接分析具体文件]

## 故障排查指南
- 未设置必要配置
  - Bootstrap.connect()在未设置remoteAddress时抛出IllegalStateException。
  - AbstractBootstrap.validate()要求group、channelFactory已设置；Bootstrap.validate()还要求handler已设置。
- 解析失败
  - Bootstrap.doResolveAndConnect0在解析失败时关闭Channel并将异常写入Promise。
- 服务端异常处理
  - ServerBootstrapAcceptor.exceptionCaught会临时关闭自动读取并在1秒后恢复，避免雪崩；同时继续向下游传递异常。
- Option设置失败
  - AbstractBootstrap.setChannelOption在未知Option或设置失败时记录警告；可通过系统属性io.netty.bootstrap.closeOnSetOptionFailure决定是否关闭Channel。

章节来源
- [Bootstrap.java:118-158](file://transport/src/main/java/io/netty/bootstrap/Bootstrap.java#L118-L158)
- [Bootstrap.java:163-255](file://transport/src/main/java/io/netty/bootstrap/Bootstrap.java#L163-L255)
- [Bootstrap.java:275-302](file://transport/src/main/java/io/netty/bootstrap/Bootstrap.java#L275-L302)
- [AbstractBootstrap.java:223-231](file://transport/src/main/java/io/netty/bootstrap/AbstractBootstrap.java#L223-L231)
- [AbstractBootstrap.java:477-501](file://transport/src/main/java/io/netty/bootstrap/AbstractBootstrap.java#L477-L501)
- [ServerBootstrap.java:176-187](file://transport/src/main/java/io/netty/bootstrap/ServerBootstrap.java#L176-L187)
- [ServerBootstrap.java:262-275](file://transport/src/main/java/io/netty/bootstrap/ServerBootstrap.java#L262-L275)

## 结论
Netty的核心API围绕Bootstrap/ServerBootstrap的引导流程、Channel的I/O抽象与ChannelPipeline的事件分发机制构建。理解其继承关系、方法语义、异步结果处理与异常传播，有助于编写高性能、可维护的网络服务。实践中应重视配置校验、名称解析优化、写缓冲水位线与资源释放，并结合Pipeline设计清晰的入站/出站处理链路。

[本节为总结，不直接分析具体文件]

## 附录
- 常见初始化流程（客户端）
  - 设置group、channelClass或channelFactory、handler。
  - 设置remoteAddress（或直接在connect传入）。
  - 可选：resolver/disableResolver、option、attr。
  - 调用connect并处理ChannelFuture结果。
- 常见初始化流程（服务端）
  - 设置parentGroup（acceptor）与childGroup（业务Channel）。
  - 设置childHandler、childOption、childAttr。
  - 调用bind并处理ChannelFuture结果。
- 最佳实践
  - 始终在validate之后执行connect/bind。
  - 使用ChannelFutureListener或Promise进行异步结果处理。
  - 在Pipeline中遵循“解码-编码-业务”的顺序。
  - 谨慎修改Option顺序，避免相互依赖导致的校验失败。
- 常见陷阱
  - 忘记设置handler或remoteAddress导致IllegalStateException。
  - 在非I/O线程调用Unsafe方法引发并发问题。
  - 忽略close导致句柄泄漏。
  - 服务端未设置childGroup导致回退到parentGroup并产生警告。

[本节为补充说明，不直接分析具体文件]