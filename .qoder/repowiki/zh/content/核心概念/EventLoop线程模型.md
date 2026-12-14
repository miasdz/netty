# EventLoop线程模型

<cite>
**本文档引用的文件**
- [EventLoop.java](file://transport/src/main/java/io/netty/channel/EventLoop.java)
- [SingleThreadEventLoop.java](file://transport/src/main/java/io/netty/channel/SingleThreadEventLoop.java)
- [SingleThreadIoEventLoop.java](file://transport/src/main/java/io/netty/channel/SingleThreadIoEventLoop.java)
- [NioEventLoop.java](file://transport/src/main/java/io/netty/channel/nio/NioEventLoop.java)
- [NioIoHandler.java](file://transport/src/main/java/io/netty/channel/nio/NioIoHandler.java)
- [MultithreadEventLoopGroup.java](file://transport/src/main/java/io/netty/channel/MultithreadEventLoopGroup.java)
- [DefaultEventLoopGroup.java](file://transport/src/main/java/io/netty/channel/DefaultEventLoopGroup.java)
- [DefaultEventLoop.java](file://transport/src/main/java/io/netty/channel/DefaultEventLoop.java)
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
本文件面向Netty的EventLoop线程模型，系统性阐述其设计思想、单线程执行模型、任务调度机制与事件循环主循环。重点解析NioEventLoop的实现原理、任务队列管理、Selector多路复用与事件分发流程，并通过时序图展示事件处理流程。文档同时覆盖线程安全保证、任务优先级（普通任务与尾部任务）、批量处理机制、线程池配置、性能调优与故障恢复策略，既适合初学者建立整体认知，也为高级开发者提供扩展与定制指导。

## 项目结构
围绕EventLoop的核心代码集中在transport模块的channel包中，关键类包括：
- EventLoop接口：定义事件循环对外能力
- SingleThreadEventLoop：单线程EventLoop抽象基类，封装任务队列与尾部任务
- SingleThreadIoEventLoop：结合IoHandler的单线程IO事件循环，实现run()主循环与IO/任务时间预算控制
- NioEventLoop：基于NIO Selector的事件循环（已标记为Deprecated），演示注册SelectableChannel与重建Selector等能力
- NioIoHandler：NIO IO处理器，负责Selector创建、select轮询、选中键处理、唤醒与销毁
- MultithreadEventLoopGroup / DefaultEventLoopGroup：多线程EventLoop组，负责线程数默认值与子EventLoop创建
- DefaultEventLoop：通用单线程EventLoop实现（非IO场景）

```mermaid
graph TB
subgraph "事件循环层"
EL["EventLoop(接口)"]
STEL["SingleThreadEventLoop"]
STIEL["SingleThreadIoEventLoop"]
NEL["NioEventLoop"]
DEL["DefaultEventLoop"]
end
subgraph "IO处理器层"
NIH["NioIoHandler"]
end
subgraph "组与工厂"
MELG["MultithreadEventLoopGroup"]
DELG["DefaultEventLoopGroup"]
end
EL --> STEL
STEL --> STIEL
STIEL --> NIH
NEL --> STIEL
DEL --> STEL
MELG --> DELG
DELG --> DEL
```

图表来源
- [EventLoop.java:20-30](file://transport/src/main/java/io/netty/channel/EventLoop.java#L20-L30)
- [SingleThreadEventLoop.java:31-100](file://transport/src/main/java/io/netty/channel/SingleThreadEventLoop.java#L31-L100)
- [SingleThreadIoEventLoop.java:33-120](file://transport/src/main/java/io/netty/channel/SingleThreadIoEventLoop.java#L33-L120)
- [NioEventLoop.java:38-62](file://transport/src/main/java/io/netty/channel/nio/NioEventLoop.java#L38-L62)
- [NioIoHandler.java:54-126](file://transport/src/main/java/io/netty/channel/nio/NioIoHandler.java#L54-L126)
- [MultithreadEventLoopGroup.java:29-82](file://transport/src/main/java/io/netty/channel/MultithreadEventLoopGroup.java#L29-L82)
- [DefaultEventLoopGroup.java:21-75](file://transport/src/main/java/io/netty/channel/DefaultEventLoopGroup.java#L21-L75)
- [DefaultEventLoop.java:23-63](file://transport/src/main/java/io/netty/channel/DefaultEventLoop.java#L23-L63)

章节来源
- [EventLoop.java:20-30](file://transport/src/main/java/io/netty/channel/EventLoop.java#L20-L30)
- [SingleThreadEventLoop.java:31-100](file://transport/src/main/java/io/netty/channel/SingleThreadEventLoop.java#L31-L100)
- [SingleThreadIoEventLoop.java:33-120](file://transport/src/main/java/io/netty/channel/SingleThreadIoEventLoop.java#L33-L120)
- [NioEventLoop.java:38-62](file://transport/src/main/java/io/netty/channel/nio/NioEventLoop.java#L38-L62)
- [NioIoHandler.java:54-126](file://transport/src/main/java/io/netty/channel/nio/NioIoHandler.java#L54-L126)
- [MultithreadEventLoopGroup.java:29-82](file://transport/src/main/java/io/netty/channel/MultithreadEventLoopGroup.java#L29-L82)
- [DefaultEventLoopGroup.java:21-75](file://transport/src/main/java/io/netty/channel/DefaultEventLoopGroup.java#L21-L75)
- [DefaultEventLoop.java:23-63](file://transport/src/main/java/io/netty/channel/DefaultEventLoop.java#L23-L63)

## 核心组件
- EventLoop接口：声明事件循环对外能力，继承OrderedEventExecutor与EventLoopGroup，表示一个EventLoop既是有序执行器也是EventLoop组的父级。
- SingleThreadEventLoop：单线程EventLoop抽象基类，维护普通任务队列与尾部任务队列（tailTasks），提供executeAfterEventLoopIteration用于在每次迭代末尾执行的任务，以及hasTasks/pendingTasks统计。
- SingleThreadIoEventLoop：在单线程基础上集成IoHandler，实现run()主循环，按ioRatio与maxTaskProcessingQuantumNs平衡IO与任务处理；提供register/wakeup/cleanup等生命周期方法；内部使用MPSC队列存储任务。
- NioEventLoop：基于NIO Selector的事件循环（Deprecated），暴露register(SelectableChannel, interestOps, task)与rebuildSelector等能力，内部委托给SingleThreadIoEventLoop与NioIoHandler。
- NioIoHandler：NIO IO处理器，负责Selector创建、select轮询、选中键处理、唤醒、销毁与异常恢复（如Selector过早返回触发重建）。
- MultithreadEventLoopGroup / DefaultEventLoopGroup：多线程EventLoop组，默认线程数为CPU核数×2，支持自定义ThreadFactory/Executor，并委派next().register进行注册。
- DefaultEventLoop：通用单线程EventLoop实现，适用于非IO场景，run()循环取任务执行。

章节来源
- [EventLoop.java:20-30](file://transport/src/main/java/io/netty/channel/EventLoop.java#L20-L30)
- [SingleThreadEventLoop.java:31-100](file://transport/src/main/java/io/netty/channel/SingleThreadEventLoop.java#L31-L100)
- [SingleThreadEventLoop.java:132-176](file://transport/src/main/java/io/netty/channel/SingleThreadEventLoop.java#L132-L176)
- [SingleThreadIoEventLoop.java:33-120](file://transport/src/main/java/io/netty/channel/SingleThreadIoEventLoop.java#L33-L120)
- [SingleThreadIoEventLoop.java:201-253](file://transport/src/main/java/io/netty/channel/SingleThreadIoEventLoop.java#L201-L253)
- [SingleThreadIoEventLoop.java:363-371](file://transport/src/main/java/io/netty/channel/SingleThreadIoEventLoop.java#L363-L371)
- [NioEventLoop.java:38-62](file://transport/src/main/java/io/netty/channel/nio/NioEventLoop.java#L38-L62)
- [NioEventLoop.java:76-138](file://transport/src/main/java/io/netty/channel/nio/NioEventLoop.java#L76-L138)
- [NioEventLoop.java:144-155](file://transport/src/main/java/io/netty/channel/nio/NioEventLoop.java#L144-L155)
- [NioIoHandler.java:54-126](file://transport/src/main/java/io/netty/channel/nio/NioIoHandler.java#L54-L126)
- [NioIoHandler.java:418-496](file://transport/src/main/java/io/netty/channel/nio/NioIoHandler.java#L418-L496)
- [MultithreadEventLoopGroup.java:29-82](file://transport/src/main/java/io/netty/channel/MultithreadEventLoopGroup.java#L29-L82)
- [DefaultEventLoopGroup.java:21-75](file://transport/src/main/java/io/netty/channel/DefaultEventLoopGroup.java#L21-L75)
- [DefaultEventLoop.java:23-63](file://transport/src/main/java/io/netty/channel/DefaultEventLoop.java#L23-L63)

## 架构总览
下图展示了从EventLoopGroup到具体EventLoop与IoHandler的调用链，以及事件循环主循环如何交替执行IO与任务。

```mermaid
sequenceDiagram
participant App as "应用代码"
participant Group as "MultithreadEventLoopGroup"
participant EL as "SingleThreadIoEventLoop"
participant IH as "NioIoHandler"
participant SEL as "Selector"
App->>Group : register(channel)
Group->>EL : next().register(channel)
EL->>IH : register(handle)
IH->>SEL : channel.register(selector, ops, attachment)
Note over EL,IH : 注册完成后，后续事件由事件循环驱动
loop 事件循环主循环
EL->>IH : run(context)
IH->>SEL : select(timeout)
SEL-->>IH : selectedKeys
IH->>IH : processSelectedKeys()
IH-->>EL : handledCount
EL->>EL : runAllTasks(taskQuantumNs)
end
```

图表来源
- [MultithreadEventLoopGroup.java:71-92](file://transport/src/main/java/io/netty/channel/MultithreadEventLoopGroup.java#L71-L92)
- [SingleThreadIoEventLoop.java:201-253](file://transport/src/main/java/io/netty/channel/SingleThreadIoEventLoop.java#L201-L253)
- [NioIoHandler.java:418-496](file://transport/src/main/java/io/netty/channel/nio/NioIoHandler.java#L418-L496)

## 详细组件分析

### 单线程执行模型与任务调度
- 单线程模型：SingleThreadEventLoop及其子类确保所有提交的任务都在同一线程顺序执行，避免并发竞争，简化状态管理。
- 任务队列：使用无界或受限的MPSC队列（PlatformDependent.newMpscQueue），支持高并发生产者（其他线程submit）与单消费者（事件循环线程take/run）。
- 尾部任务：executeAfterEventLoopIteration将任务加入tailTasks，在每轮任务批处理结束后统一执行，常用于清理、统计、回调等“收尾”逻辑。
- 任务优先级：普通任务优先于尾部任务执行；pendingTasks统计包含普通任务与尾部任务数量。
- 批量处理：runAllTasks按时间预算（taskQuantumNs）批量执行任务，避免长时间阻塞IO。

```mermaid
flowchart TD
Start(["进入事件循环"]) --> RunIO["runIo() 执行IO处理"]
RunIO --> Budget["计算任务处理预算<br/>taskQuantumNs"]
Budget --> RunTasks["runAllTasks(taskQuantumNs)"]
RunTasks --> TailTasks["afterRunningAllTasks()<br/>执行尾部任务"]
TailTasks --> Shutdown{"confirmShutdown()?"}
Shutdown --> |否| RunIO
Shutdown --> |是| End(["退出循环"])
```

图表来源
- [SingleThreadIoEventLoop.java:201-253](file://transport/src/main/java/io/netty/channel/SingleThreadIoEventLoop.java#L201-L253)
- [SingleThreadEventLoop.java:132-176](file://transport/src/main/java/io/netty/channel/SingleThreadEventLoop.java#L132-L176)

章节来源
- [SingleThreadEventLoop.java:31-100](file://transport/src/main/java/io/netty/channel/SingleThreadEventLoop.java#L31-L100)
- [SingleThreadEventLoop.java:132-176](file://transport/src/main/java/io/netty/channel/SingleThreadEventLoop.java#L132-L176)
- [SingleThreadIoEventLoop.java:201-253](file://transport/src/main/java/io/netty/channel/SingleThreadIoEventLoop.java#L201-L253)
- [SingleThreadIoEventLoop.java:363-371](file://transport/src/main/java/io/netty/channel/SingleThreadIoEventLoop.java#L363-L371)

### NioEventLoop与NioIoHandler实现原理
- NioEventLoop：作为Deprecated实现，主要暴露register(SelectableChannel, interestOps, NioTask)与rebuildSelector等方法，内部通过SingleThreadIoEventLoop与NioIoHandler完成注册与事件处理。
- NioIoHandler：
  - Selector创建与优化：openSelector尝试替换JDK内部selectedKeys集合以提升性能，失败则回退。
  - select轮询：根据SelectStrategy决定SELECT/BUSY_WAIT/CONTINUE，结合wakenUp原子标志减少不必要的wakeup开销。
  - 选中键处理：processSelectedKeysOptimized/Plain遍历SelectionKey，调用handle.handle(readyOps)触发业务处理。
  - 唤醒与销毁：wakeup在非事件循环线程时设置wakenUp并selector.wakeup；prepareToDestroy关闭所有注册项。
  - 异常恢复：当Selector过早返回或抛出异常时，自动重建Selector并重试。

```mermaid
classDiagram
class EventLoop {
+parent() EventLoopGroup
}
class SingleThreadEventLoop {
+executeAfterEventLoopIteration(task)
+removeAfterEventLoopIterationTask(task) boolean
+hasTasks() boolean
+pendingTasks() int
}
class SingleThreadIoEventLoop {
+getIoRatio() int
+setIoRatio(int)
+run() void
+register(handle) Future~IoRegistration~
+wakeup(inEventLoop) void
+cleanup() void
}
class NioEventLoop {
+register(ch, interestOps, task) void
+rebuildSelector() void
+registeredChannels() int
}
class NioIoHandler {
+register(handle) IoRegistration
+run(context) int
+wakeup() void
+destroy() void
+prepareToDestroy() void
}
EventLoop <|-- SingleThreadEventLoop
SingleThreadEventLoop <|-- SingleThreadIoEventLoop
SingleThreadIoEventLoop <|-- NioEventLoop
SingleThreadIoEventLoop --> NioIoHandler : "委托IO处理"
```

图表来源
- [EventLoop.java:20-30](file://transport/src/main/java/io/netty/channel/EventLoop.java#L20-L30)
- [SingleThreadEventLoop.java:31-100](file://transport/src/main/java/io/netty/channel/SingleThreadEventLoop.java#L31-L100)
- [SingleThreadIoEventLoop.java:33-120](file://transport/src/main/java/io/netty/channel/SingleThreadIoEventLoop.java#L33-L120)
- [NioEventLoop.java:38-62](file://transport/src/main/java/io/netty/channel/nio/NioEventLoop.java#L38-L62)
- [NioIoHandler.java:54-126](file://transport/src/main/java/io/netty/channel/nio/NioIoHandler.java#L54-L126)

章节来源
- [NioEventLoop.java:76-138](file://transport/src/main/java/io/netty/channel/nio/NioEventLoop.java#L76-L138)
- [NioEventLoop.java:144-155](file://transport/src/main/java/io/netty/channel/nio/NioEventLoop.java#L144-L155)
- [NioIoHandler.java:143-234](file://transport/src/main/java/io/netty/channel/nio/NioIoHandler.java#L143-L234)
- [NioIoHandler.java:418-496](file://transport/src/main/java/io/netty/channel/nio/NioIoHandler.java#L418-L496)
- [NioIoHandler.java:510-597](file://transport/src/main/java/io/netty/channel/nio/NioIoHandler.java#L510-L597)
- [NioIoHandler.java:600-628](file://transport/src/main/java/io/netty/channel/nio/NioIoHandler.java#L600-L628)

### 事件处理流程时序图
以下时序图展示一次典型的IO事件从注册到处理的完整流程。

```mermaid
sequenceDiagram
participant Client as "客户端"
participant Group as "MultithreadEventLoopGroup"
participant EL as "SingleThreadIoEventLoop"
participant IH as "NioIoHandler"
participant SEL as "Selector"
participant Handle as "IoHandle"
Client->>Group : register(channel)
Group->>EL : next().register(channel)
EL->>IH : register(handle)
IH->>SEL : channel.register(selector, ops, attachment)
Note over EL,IH : 注册成功，等待事件就绪
loop 事件循环
EL->>IH : run(context)
IH->>SEL : select(timeout)
SEL-->>IH : selectedKeys
IH->>IH : processSelectedKeys()
IH->>Handle : handle(readyOps)
Handle-->>IH : 处理完成
IH-->>EL : handledCount
EL->>EL : runAllTasks(taskQuantumNs)
end
```

图表来源
- [MultithreadEventLoopGroup.java:71-92](file://transport/src/main/java/io/netty/channel/MultithreadEventLoopGroup.java#L71-L92)
- [SingleThreadIoEventLoop.java:201-253](file://transport/src/main/java/io/netty/channel/SingleThreadIoEventLoop.java#L201-L253)
- [NioIoHandler.java:418-496](file://transport/src/main/java/io/netty/channel/nio/NioIoHandler.java#L418-L496)
- [NioIoHandler.java:510-597](file://transport/src/main/java/io/netty/channel/nio/NioIoHandler.java#L510-L597)

### 任务提交、执行与取消示例路径
- 任务提交：通过SingleThreadEventLoop/SingleThreadIoEventLoop的execute/submit机制将任务加入MPSC队列；尾部任务通过executeAfterEventLoopIteration加入tailTasks。
- 任务执行：事件循环run()中runIo()后调用runAllTasks(taskQuantumNs)，按预算批量执行任务；afterRunningAllTasks执行尾部任务。
- 任务取消：对于注册相关的IoRegistration，可通过cancel()取消；对于尾部任务，可使用removeAfterEventLoopIterationTask移除。

章节来源
- [SingleThreadEventLoop.java:132-176](file://transport/src/main/java/io/netty/channel/SingleThreadEventLoop.java#L132-L176)
- [SingleThreadIoEventLoop.java:201-253](file://transport/src/main/java/io/netty/channel/SingleThreadIoEventLoop.java#L201-L253)
- [SingleThreadIoEventLoop.java:373-402](file://transport/src/main/java/io/netty/channel/SingleThreadIoEventLoop.java#L373-L402)

### 线程安全保证
- 单线程串行化：所有任务在单一事件循环线程顺序执行，天然避免竞态条件。
- 原子操作：wakenUp使用AtomicBoolean防止重复wakeup；numRegistrations使用AtomicInteger计数注册项。
- 队列安全：MPSC队列支持多线程生产者与单消费者，保证高吞吐下的线程安全。
- 状态检查：registerForIo0在shutdown状态下拒绝新注册，避免资源泄漏。

章节来源
- [SingleThreadIoEventLoop.java:83-86](file://transport/src/main/java/io/netty/channel/SingleThreadIoEventLoop.java#L83-L86)
- [SingleThreadIoEventLoop.java:320-339](file://transport/src/main/java/io/netty/channel/SingleThreadIoEventLoop.java#L320-L339)
- [NioIoHandler.java:614-619](file://transport/src/main/java/io/netty/channel/nio/NioIoHandler.java#L614-L619)

### 任务优先级与批量处理机制
- 优先级：普通任务先于尾部任务执行；尾部任务在每轮任务批处理结束后统一执行。
- 批量处理：runAllTasks按taskQuantumNs预算批量执行任务，避免长时间阻塞IO；ioRatio控制IO与任务的时间比例。

章节来源
- [SingleThreadEventLoop.java:132-176](file://transport/src/main/java/io/netty/channel/SingleThreadEventLoop.java#L132-L176)
- [SingleThreadIoEventLoop.java:201-253](file://transport/src/main/java/io/netty/channel/SingleThreadIoEventLoop.java#L201-L253)

### 线程池配置与性能调优
- 线程数默认值：MultithreadEventLoopGroup默认线程数为CPU核数×2，可通过系统属性io.netty.eventLoopThreads调整。
- IO比率：SingleThreadIoEventLoop.setIoRatio控制IO与任务的时间比例，默认100表示不主动平衡，仅受maxTaskProcessingQuantumNs限制。
- 任务量子：maxTaskProcessingQuantumNs限制单次任务批处理的最大时长，避免任务饥饿IO。
- 队列容量：DEFAULT_MAX_PENDING_TASKS控制最大待处理任务数，超过阈值触发RejectedExecutionHandler。

章节来源
- [MultithreadEventLoopGroup.java:37-46](file://transport/src/main/java/io/netty/channel/MultithreadEventLoopGroup.java#L37-L46)
- [SingleThreadIoEventLoop.java:39-49](file://transport/src/main/java/io/netty/channel/SingleThreadIoEventLoop.java#L39-L49)
- [SingleThreadIoEventLoop.java:265-279](file://transport/src/main/java/io/netty/channel/SingleThreadIoEventLoop.java#L265-L279)
- [SingleThreadEventLoop.java:36-38](file://transport/src/main/java/io/netty/channel/SingleThreadEventLoop.java#L36-L38)

### 故障恢复策略
- Selector过早返回：NioIoHandler检测到多次过早返回时自动重建Selector，避免CPU空转。
- 异常处理：handleLoopException记录异常并短暂休眠，防止连续失败导致CPU飙升。
- 关闭流程：prepareToDestroy关闭所有注册项，确保资源释放；cleanup销毁IoHandler。

章节来源
- [NioIoHandler.java:697-703](file://transport/src/main/java/io/netty/channel/nio/NioIoHandler.java#L697-L703)
- [NioIoHandler.java:498-508](file://transport/src/main/java/io/netty/channel/nio/NioIoHandler.java#L498-L508)
- [NioIoHandler.java:600-612](file://transport/src/main/java/io/netty/channel/nio/NioIoHandler.java#L600-L612)
- [SingleThreadIoEventLoop.java:347-350](file://transport/src/main/java/io/netty/channel/SingleThreadIoEventLoop.java#L347-L350)

## 依赖关系分析
EventLoop体系依赖关系如下：
- MultithreadEventLoopGroup依赖DefaultEventLoopGroup创建DefaultEventLoop实例
- SingleThreadEventLoop为所有单线程EventLoop的基础，提供任务队列与尾部任务
- SingleThreadIoEventLoop在SingleThreadEventLoop基础上集成IoHandler，实现IO与任务平衡
- NioEventLoop基于SingleThreadIoEventLoop与NioIoHandler，提供NIO相关能力
- NioIoHandler依赖Selector与SelectStrategy，实现多路复用与事件分发

```mermaid
graph LR
MELG["MultithreadEventLoopGroup"] --> DELG["DefaultEventLoopGroup"]
DELG --> DEL["DefaultEventLoop"]
STEL["SingleThreadEventLoop"] --> STIEL["SingleThreadIoEventLoop"]
STIEL --> NIH["NioIoHandler"]
NEL["NioEventLoop"] --> STIEL
```

图表来源
- [MultithreadEventLoopGroup.java:71-92](file://transport/src/main/java/io/netty/channel/MultithreadEventLoopGroup.java#L71-L92)
- [DefaultEventLoopGroup.java:72-75](file://transport/src/main/java/io/netty/channel/DefaultEventLoopGroup.java#L72-L75)
- [DefaultEventLoop.java:23-63](file://transport/src/main/java/io/netty/channel/DefaultEventLoop.java#L23-L63)
- [SingleThreadEventLoop.java:31-100](file://transport/src/main/java/io/netty/channel/SingleThreadEventLoop.java#L31-L100)
- [SingleThreadIoEventLoop.java:33-120](file://transport/src/main/java/io/netty/channel/SingleThreadIoEventLoop.java#L33-L120)
- [NioEventLoop.java:38-62](file://transport/src/main/java/io/netty/channel/nio/NioEventLoop.java#L38-L62)

章节来源
- [MultithreadEventLoopGroup.java:29-82](file://transport/src/main/java/io/netty/channel/MultithreadEventLoopGroup.java#L29-L82)
- [DefaultEventLoopGroup.java:21-75](file://transport/src/main/java/io/netty/channel/DefaultEventLoopGroup.java#L21-L75)
- [DefaultEventLoop.java:23-63](file://transport/src/main/java/io/netty/channel/DefaultEventLoop.java#L23-L63)
- [SingleThreadEventLoop.java:31-100](file://transport/src/main/java/io/netty/channel/SingleThreadEventLoop.java#L31-L100)
- [SingleThreadIoEventLoop.java:33-120](file://transport/src/main/java/io/netty/channel/SingleThreadIoEventLoop.java#L33-L120)
- [NioEventLoop.java:38-62](file://transport/src/main/java/io/netty/channel/nio/NioEventLoop.java#L38-L62)

## 性能考量
- IO比率调优：将ioRatio设为低于100的值可让任务处理预算与IO耗时成比例，避免任务积压导致响应延迟。
- 任务量子限制：合理设置maxTaskProcessingQuantumMs，平衡任务批处理与IO响应性。
- 队列容量：根据业务峰值调整maxPendingTasks，避免过多任务堆积导致内存压力。
- Selector优化：NioIoHandler尝试替换JDK内部selectedKeys集合以提升性能，失败则回退。
- 唤醒优化：wakenUp原子标志减少不必要的selector.wakeup调用，降低唤醒开销。

[本节为通用性能建议，不直接分析具体文件]

## 故障排查指南
- 事件循环卡顿：检查runAllTasks是否因任务过长阻塞，调整ioRatio或maxTaskProcessingQuantumMs。
- Selector异常：关注handleLoopException日志，确认是否触发Selector重建；必要时检查系统属性io.netty.selectorAutoRebuildThreshold。
- 注册失败：确认是否在shutdown状态下注册，registerForIo0会拒绝新注册。
- 尾部任务未执行：检查executeAfterEventLoopIteration是否正确调用，以及afterRunningAllTasks是否被触发。

章节来源
- [NioIoHandler.java:498-508](file://transport/src/main/java/io/netty/channel/nio/NioIoHandler.java#L498-L508)
- [SingleThreadIoEventLoop.java:320-339](file://transport/src/main/java/io/netty/channel/SingleThreadIoEventLoop.java#L320-L339)
- [SingleThreadEventLoop.java:132-176](file://transport/src/main/java/io/netty/channel/SingleThreadEventLoop.java#L132-L176)

## 结论
Netty的EventLoop线程模型以单线程串行执行为核心，结合MPSC队列与尾部任务机制，实现了高内聚、低耦合的事件处理框架。NioEventLoop与NioIoHandler协同工作，通过Selector多路复用与智能唤醒策略，保障高效IO处理。通过ioRatio、maxTaskProcessingQuantumMs与队列容量等参数，用户可根据业务特性进行性能调优。异常恢复与关闭流程确保了系统的健壮性与资源安全。

[本节为总结性内容，不直接分析具体文件]

## 附录
- 术语解释：
  - EventLoop：事件循环，负责I/O事件与任务的顺序执行
  - IoHandler：IO处理器，封装底层I/O细节（如Selector）
  - IoHandle：I/O句柄抽象，代表可注册的I/O对象
  - IoOps：I/O操作描述，如读/写/连接等
- 扩展指导：
  - 自定义IoHandler：实现IoHandler接口，集成不同I/O模型（如epoll、io_uring）
  - 自定义EventLoop：继承SingleThreadEventLoop或SingleThreadIoEventLoop，扩展任务调度策略
  - 性能监控：通过pendingTasks与activeIoTimeNanos观察负载与IO占比

[本节为概念性内容，不直接分析具体文件]