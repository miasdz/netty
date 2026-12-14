# Reactor模式架构

<cite>
**本文档引用的文件**
- [EventLoop.java](file://transport/src/main/java/io/netty/channel/EventLoop.java)
- [EventLoopGroup.java](file://transport/src/main/java/io/netty/channel/EventLoopGroup.java)
- [MultithreadEventLoopGroup.java](file://transport/src/main/java/io/netty/channel/MultithreadEventLoopGroup.java)
- [SingleThreadIoEventLoop.java](file://transport/src/main/java/io/netty/channel/SingleThreadIoEventLoop.java)
- [MultiThreadIoEventLoopGroup.java](file://transport/src/main/java/io/netty/channel/MultiThreadIoEventLoopGroup.java)
- [NioEventLoop.java](file://transport/src/main/java/io/netty/channel/nio/NioEventLoop.java)
- [NioEventLoopGroup.java](file://transport/src/main/java/io/netty/channel/nio/NioEventLoopGroup.java)
- [NioIoHandler.java](file://transport/src/main/java/io/netty/channel/nio/NioIoHandler.java)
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

## 简介
本技术文档围绕Netty的Reactor模式架构展开，系统阐述Reactor模式的核心理念、单线程与多线程Reactor的差异、事件循环机制的工作原理，并结合Netty源码深入解析EventLoopGroup的设计、EventLoop的职责以及事件分发机制。文档提供架构图与流程图，帮助初学者建立概念理解，同时为高级开发者提供实现细节与优化建议。

## 项目结构
Netty的Reactor相关代码集中在transport模块中，采用分层抽象：
- 接口层：定义EventLoop、EventLoopGroup等核心契约
- 通用实现层：提供单线程与多线程EventLoopGroup基类
- NIO适配层：基于JDK NIO Selector的具体实现

```mermaid
graph TB
subgraph "接口层"
EL["EventLoop"]
ELG["EventLoopGroup"]
end
subgraph "通用实现层"
MTELG["MultithreadEventLoopGroup"]
STEL["SingleThreadIoEventLoop"]
MTIELG["MultiThreadIoEventLoopGroup"]
end
subgraph "NIO适配层"
NEL["NioEventLoop"]
NELG["NioEventLoopGroup"]
NIH["NioIoHandler"]
end
ELG --> EL
MTELG --> ELG
MTIELG --> MTELG
STEL --> EL
NEL --> STEL
NELG --> MTIELG
NIH --> STEL
```

**图表来源**
- [EventLoop.java:20-30](file://transport/src/main/java/io/netty/channel/EventLoop.java#L20-L30)
- [EventLoopGroup.java:20-52](file://transport/src/main/java/io/netty/channel/EventLoopGroup.java#L20-L52)
- [MultithreadEventLoopGroup.java:29-100](file://transport/src/main/java/io/netty/channel/MultithreadEventLoopGroup.java#L29-L100)
- [SingleThreadIoEventLoop.java:33-404](file://transport/src/main/java/io/netty/channel/SingleThreadIoEventLoop.java#L33-L404)
- [MultiThreadIoEventLoopGroup.java:29-248](file://transport/src/main/java/io/netty/channel/MultiThreadIoEventLoopGroup.java#L29-L248)
- [NioEventLoop.java:38-234](file://transport/src/main/java/io/netty/channel/nio/NioEventLoop.java#L38-L234)
- [NioEventLoopGroup.java:37-182](file://transport/src/main/java/io/netty/channel/nio/NioEventLoopGroup.java#L37-L182)
- [NioIoHandler.java:54-821](file://transport/src/main/java/io/netty/channel/nio/NioIoHandler.java#L54-L821)

**章节来源**
- [EventLoop.java:20-30](file://transport/src/main/java/io/netty/channel/EventLoop.java#L20-L30)
- [EventLoopGroup.java:20-52](file://transport/src/main/java/io/netty/channel/EventLoopGroup.java#L20-L52)
- [MultithreadEventLoopGroup.java:29-100](file://transport/src/main/java/io/netty/channel/MultithreadEventLoopGroup.java#L29-L100)
- [SingleThreadIoEventLoop.java:33-404](file://transport/src/main/java/io/netty/channel/SingleThreadIoEventLoop.java#L33-L404)
- [MultiThreadIoEventLoopGroup.java:29-248](file://transport/src/main/java/io/netty/channel/MultiThreadIoEventLoopGroup.java#L29-L248)
- [NioEventLoop.java:38-234](file://transport/src/main/java/io/netty/channel/nio/NioEventLoop.java#L38-L234)
- [NioEventLoopGroup.java:37-182](file://transport/src/main/java/io/netty/channel/nio/NioEventLoopGroup.java#L37-L182)
- [NioIoHandler.java:54-821](file://transport/src/main/java/io/netty/channel/nio/NioIoHandler.java#L54-L821)

## 核心组件
- EventLoop：负责Channel的I/O操作调度，通常一个EventLoop实例处理多个Channel
- EventLoopGroup：管理一组EventLoop，提供next()选择策略和register注册能力
- MultithreadEventLoopGroup：多线程EventLoopGroup抽象基类，默认线程数=CPU*2（可配置）
- SingleThreadIoEventLoop：单线程事件循环，统一在一条线程上执行I/O与任务队列
- MultiThreadIoEventLoopGroup：多线程EventLoopGroup实现，内部创建并管理多个SingleThreadIoEventLoop
- NioEventLoop/NioEventLoopGroup：基于JDK NIO Selector的具体实现（已标记为Deprecated，推荐使用新的IoHandler抽象）
- NioIoHandler：封装Selector生命周期、select轮询、键集合优化、异常恢复与重建等

**章节来源**
- [EventLoop.java:20-30](file://transport/src/main/java/io/netty/channel/EventLoop.java#L20-L30)
- [EventLoopGroup.java:20-52](file://transport/src/main/java/io/netty/channel/EventLoopGroup.java#L20-L52)
- [MultithreadEventLoopGroup.java:29-100](file://transport/src/main/java/io/netty/channel/MultithreadEventLoopGroup.java#L29-L100)
- [SingleThreadIoEventLoop.java:33-404](file://transport/src/main/java/io/netty/channel/SingleThreadIoEventLoop.java#L33-L404)
- [MultiThreadIoEventLoopGroup.java:29-248](file://transport/src/main/java/io/netty/channel/MultiThreadIoEventLoopGroup.java#L29-L248)
- [NioEventLoop.java:38-234](file://transport/src/main/java/io/netty/channel/nio/NioEventLoop.java#L38-L234)
- [NioEventLoopGroup.java:37-182](file://transport/src/main/java/io/netty/channel/nio/NioEventLoopGroup.java#L37-L182)
- [NioIoHandler.java:54-821](file://transport/src/main/java/io/netty/channel/nio/NioIoHandler.java#L54-L821)

## 架构总览
下图展示从应用层到底层Selector的事件处理流程，包括线程模型、事件循环与I/O多路复用。

```mermaid
sequenceDiagram
participant App as "应用代码"
participant Group as "EventLoopGroup"
participant Loop as "EventLoop(单线程)"
participant Handler as "IoHandler(NioIoHandler)"
participant Selector as "JDK Selector"
App->>Group : register(Channel)
Group->>Loop : next().register(...)
Loop->>Handler : register(handle)
Handler->>Selector : channel.register(selector, ops)
Note over Selector : 多路复用就绪事件
loop 事件循环
Loop->>Handler : run(context)
Handler->>Selector : select(timeout)
Selector-->>Handler : 就绪SelectionKey集合
Handler->>Handler : processSelectedKeys()
Handler->>Loop : handle(IoOps)
Loop->>Loop : runAllTasks(按ioRatio预算)
end
```

**图表来源**
- [EventLoopGroup.java:20-52](file://transport/src/main/java/io/netty/channel/EventLoopGroup.java#L20-L52)
- [SingleThreadIoEventLoop.java:201-253](file://transport/src/main/java/io/netty/channel/SingleThreadIoEventLoop.java#L201-L253)
- [NioIoHandler.java:418-496](file://transport/src/main/java/io/netty/channel/nio/NioIoHandler.java#L418-L496)
- [NioIoHandler.java:510-597](file://transport/src/main/java/io/netty/channel/nio/NioIoHandler.java#L510-L597)

## 详细组件分析

### EventLoop与EventLoopGroup
- EventLoop继承自OrderedEventExecutor与EventLoopGroup，保证同一Channel的任务顺序执行
- EventLoopGroup提供next()选择下一个EventLoop，以及register注册Channel的能力
- MultithreadEventLoopGroup默认线程数为CPU*2，可通过-Dio.netty.eventLoopThreads覆盖

```mermaid
classDiagram
class EventLoop {
+parent() EventLoopGroup
}
class EventLoopGroup {
+next() EventLoop
+register(channel) ChannelFuture
+register(promise) ChannelFuture
}
class MultithreadEventLoopGroup {
-DEFAULT_EVENT_LOOP_THREADS int
+newDefaultThreadFactory() ThreadFactory
+register(channel) ChannelFuture
}
EventLoop <|.. EventLoopGroup : "扩展"
MultithreadEventLoopGroup ..|> EventLoopGroup : "实现"
```

**图表来源**
- [EventLoop.java:20-30](file://transport/src/main/java/io/netty/channel/EventLoop.java#L20-L30)
- [EventLoopGroup.java:20-52](file://transport/src/main/java/io/netty/channel/EventLoopGroup.java#L20-L52)
- [MultithreadEventLoopGroup.java:29-100](file://transport/src/main/java/io/netty/channel/MultithreadEventLoopGroup.java#L29-L100)

**章节来源**
- [EventLoop.java:20-30](file://transport/src/main/java/io/netty/channel/EventLoop.java#L20-L30)
- [EventLoopGroup.java:20-52](file://transport/src/main/java/io/netty/channel/EventLoopGroup.java#L20-L52)
- [MultithreadEventLoopGroup.java:29-100](file://transport/src/main/java/io/netty/channel/MultithreadEventLoopGroup.java#L29-L100)

### SingleThreadIoEventLoop：单线程事件循环
- 单线程执行run()主循环：先runIo()处理I/O，再runAllTasks()处理任务队列
- ioRatio控制I/O与任务的资源分配比例；maxTaskProcessingQuantumNs限制任务处理时间片
- register()将IoHandle注册到底层IoHandler，并在关闭时清理

```mermaid
flowchart TD
Start(["进入run()"]) --> Init["初始化IoHandler"]
Init --> RunIO["runIo() -> IoHandler.run(context)"]
RunIO --> CalcBudget["计算任务处理预算<br/>基于ioRatio与activeIoTimeNanos"]
CalcBudget --> ShutdownCheck{"是否正在关闭?"}
ShutdownCheck --> |是| PrepareDestroy["IoHandler.prepareToDestroy()"]
ShutdownCheck --> |否| RunTasks["runAllTasks(taskQuantumNs)"]
PrepareDestroy --> RunTasks
RunTasks --> Confirm{"confirmShutdown()或canSuspend()"}
Confirm --> |继续| RunIO
Confirm --> |结束| Cleanup["IoHandler.destroy()"]
```

**图表来源**
- [SingleThreadIoEventLoop.java:201-253](file://transport/src/main/java/io/netty/channel/SingleThreadIoEventLoop.java#L201-L253)
- [SingleThreadIoEventLoop.java:255-350](file://transport/src/main/java/io/netty/channel/SingleThreadIoEventLoop.java#L255-L350)

**章节来源**
- [SingleThreadIoEventLoop.java:33-404](file://transport/src/main/java/io/netty/channel/SingleThreadIoEventLoop.java#L33-L404)

### MultiThreadIoEventLoopGroup：多线程事件组
- 维护多个SingleThreadIoEventLoop实例，通过EventExecutorChooserFactory选择具体EventLoop
- newChild()工厂方法创建SingleThreadIoEventLoop，支持自定义IoHandlerFactory
- setIoRatio()批量设置所有子EventLoop的I/O比率

```mermaid
classDiagram
class MultiThreadIoEventLoopGroup {
+newChild(executor, handlerFactory, args) IoEventLoop
+setIoRatio(ratio) void
+next() IoEventLoop
}
class SingleThreadIoEventLoop {
+run() void
+register(handle) Future~IoRegistration~
+setIoRatio(ratio) void
}
MultiThreadIoEventLoopGroup --> SingleThreadIoEventLoop : "创建与管理"
```

**图表来源**
- [MultiThreadIoEventLoopGroup.java:29-248](file://transport/src/main/java/io/netty/channel/MultiThreadIoEventLoopGroup.java#L29-L248)
- [SingleThreadIoEventLoop.java:33-404](file://transport/src/main/java/io/netty/channel/SingleThreadIoEventLoop.java#L33-L404)

**章节来源**
- [MultiThreadIoEventLoopGroup.java:29-248](file://transport/src/main/java/io/netty/channel/MultiThreadIoEventLoopGroup.java#L29-L248)

### NioEventLoop与NioEventLoopGroup：NIO实现（已弃用）
- NioEventLoop封装Selector注册、兴趣位设置、epoll问题修复（rebuildSelector）
- NioEventLoopGroup提供多种构造方式，内部委托给MultiThreadIoEventLoopGroup
- 推荐迁移至基于IoHandler的新API（NioIoHandler）

```mermaid
classDiagram
class NioEventLoop {
+selectorProvider() SelectorProvider
+register(ch, interestOps, task) void
+rebuildSelector() void
+registeredChannelsIterator() Iterator~Channel~
}
class NioEventLoopGroup {
+rebuildSelectors() void
+newChild(executor, handlerFactory, args) IoEventLoop
}
NioEventLoopGroup --> NioEventLoop : "创建"
```

**图表来源**
- [NioEventLoop.java:38-234](file://transport/src/main/java/io/netty/channel/nio/NioEventLoop.java#L38-L234)
- [NioEventLoopGroup.java:37-182](file://transport/src/main/java/io/netty/channel/nio/NioEventLoopGroup.java#L37-L182)

**章节来源**
- [NioEventLoop.java:38-234](file://transport/src/main/java/io/netty/channel/nio/NioEventLoop.java#L38-L234)
- [NioEventLoopGroup.java:37-182](file://transport/src/main/java/io/netty/channel/nio/NioEventLoopGroup.java#L37-L182)

### NioIoHandler：Selector与事件分发
- openSelector()打开Selector并进行selectedKeys优化（反射替换Set）
- run()根据SelectStrategy决定SELECT/BUSY_WAIT/CONTINUE，调用select()阻塞等待
- processSelectedKeys()遍历就绪键，触发对应IoHandle.handle()
- wakeup()非阻塞唤醒Selector，prepareToDestroy()在关闭时清理所有注册

```mermaid
flowchart TD
S(["run()入口"]) --> Strategy["SelectStrategy.calculateStrategy()"]
Strategy --> |SELECT| DoSelect["select(context, wakenUp)"]
Strategy --> |BUSY_WAIT| DoSelect
Strategy --> |CONTINUE| ReturnZero["返回0"]
DoSelect --> Process["processSelectedKeys()"]
Process --> Handle["registration.handle(k.readyOps())"]
Handle --> Report["reportActiveIoTime()"]
Report --> End(["返回handled计数"])
```

**图表来源**
- [NioIoHandler.java:418-496](file://transport/src/main/java/io/netty/channel/nio/NioIoHandler.java#L418-L496)
- [NioIoHandler.java:510-597](file://transport/src/main/java/io/netty/channel/nio/NioIoHandler.java#L510-L597)
- [NioIoHandler.java:614-628](file://transport/src/main/java/io/netty/channel/nio/NioIoHandler.java#L614-L628)

**章节来源**
- [NioIoHandler.java:54-821](file://transport/src/main/java/io/netty/channel/nio/NioIoHandler.java#L54-L821)

## 依赖关系分析
- EventLoopGroup依赖EventLoop进行任务调度
- MultithreadEventLoopGroup依赖SingleThreadIoEventLoop作为具体事件循环
- NioEventLoopGroup依赖NioEventLoop与NioIoHandler完成NIO适配
- NioIoHandler依赖JDK Selector进行I/O多路复用

```mermaid
graph LR
ELG["EventLoopGroup"] --> EL["EventLoop"]
MTELG["MultithreadEventLoopGroup"] --> STEL["SingleThreadIoEventLoop"]
MTIELG["MultiThreadIoEventLoopGroup"] --> STEL
NELG["NioEventLoopGroup"] --> NEL["NioEventLoop"]
NEL --> NIH["NioIoHandler"]
NIH --> SEL["JDK Selector"]
```

**图表来源**
- [EventLoopGroup.java:20-52](file://transport/src/main/java/io/netty/channel/EventLoopGroup.java#L20-L52)
- [MultithreadEventLoopGroup.java:29-100](file://transport/src/main/java/io/netty/channel/MultithreadEventLoopGroup.java#L29-L100)
- [MultiThreadIoEventLoopGroup.java:29-248](file://transport/src/main/java/io/netty/channel/MultiThreadIoEventLoopGroup.java#L29-L248)
- [NioEventLoopGroup.java:37-182](file://transport/src/main/java/io/netty/channel/nio/NioEventLoopGroup.java#L37-L182)
- [NioEventLoop.java:38-234](file://transport/src/main/java/io/netty/channel/nio/NioEventLoop.java#L38-L234)
- [NioIoHandler.java:54-821](file://transport/src/main/java/io/netty/channel/nio/NioIoHandler.java#L54-L821)

**章节来源**
- [EventLoopGroup.java:20-52](file://transport/src/main/java/io/netty/channel/EventLoopGroup.java#L20-L52)
- [MultithreadEventLoopGroup.java:29-100](file://transport/src/main/java/io/netty/channel/MultithreadEventLoopGroup.java#L29-L100)
- [MultiThreadIoEventLoopGroup.java:29-248](file://transport/src/main/java/io/netty/channel/MultiThreadIoEventLoopGroup.java#L29-L248)
- [NioEventLoopGroup.java:37-182](file://transport/src/main/java/io/netty/channel/nio/NioEventLoopGroup.java#L37-L182)
- [NioEventLoop.java:38-234](file://transport/src/main/java/io/netty/channel/nio/NioEventLoop.java#L38-L234)
- [NioIoHandler.java:54-821](file://transport/src/main/java/io/netty/channel/nio/NioIoHandler.java#L54-L821)

## 性能考虑
- 线程数选择：默认CPU*2，可通过-Dio.netty.eventLoopThreads调整，避免热点竞争
- I/O与任务平衡：ioRatio控制I/O与任务的时间预算比例，防止长任务阻塞I/O响应
- 任务队列：使用无锁MPSC队列，减少并发开销
- Selector优化：替换selectedKeys为高性能Set，减少GC压力
- 异常恢复：当Selector频繁提前返回时自动重建Selector，避免CPU空转

[本节为通用指导，不直接分析具体文件]

## 故障排查指南
- Selector异常：NioIoHandler在run()中捕获IOException后重建Selector并记录日志
- 过早唤醒：wakenUp标志与selectNow()配合避免不必要的阻塞
- 关闭流程：prepareToDestroy()确保所有注册被清理，避免资源泄漏
- 线程中断：select()检测到Thread.interrupted()时记录调试日志并退出循环

**章节来源**
- [NioIoHandler.java:470-508](file://transport/src/main/java/io/netty/channel/nio/NioIoHandler.java#L470-L508)
- [NioIoHandler.java:614-628](file://transport/src/main/java/io/netty/channel/nio/NioIoHandler.java#L614-L628)
- [NioIoHandler.java:600-612](file://transport/src/main/java/io/netty/channel/nio/NioIoHandler.java#L600-L612)
- [NioIoHandler.java:678-691](file://transport/src/main/java/io/netty/channel/nio/NioIoHandler.java#L678-L691)

## 结论
Netty的Reactor模式通过EventLoopGroup与EventLoop的抽象，实现了高内聚、低耦合的事件驱动架构。单线程EventLoop保证同一Channel的任务顺序执行，多线程EventLoopGroup提供水平扩展能力。NIO实现层封装了Selector的生命周期管理与性能优化，为上层业务提供了稳定高效的I/O处理能力。合理配置线程数、ioRatio与任务队列，结合异常恢复机制，可在高并发场景下获得优异的性能表现。

[本节为总结性内容，不直接分析具体文件]