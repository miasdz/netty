# KQueue传输实现

<cite>
**本文档引用的文件**
- [KQueueEventLoopGroup.java](file://transport-classes-kqueue/src/main/java/io/netty/channel/kqueue/KQueueEventLoopGroup.java)
- [KQueueSocketChannel.java](file://transport-classes-kqueue/src/main/java/io/netty/channel/kqueue/KQueueSocketChannel.java)
- [AbstractKQueueChannel.java](file://transport-classes-kqueue/src/main/java/io/netty/channel/kqueue/AbstractKQueueChannel.java)
- [KQueueIoHandler.java](file://transport-classes-kqueue/src/main/java/io/netty/channel/kqueue/KQueueIoHandler.java)
- [KQueue.java](file://transport-classes-kqueue/src/main/java/io/netty/channel/kqueue/KQueue.java)
- [netty_kqueue_native.c](file://transport-native-kqueue/src/main/c/netty_kqueue_native.c)
- [KQueueEventLoopTest.java](file://transport-native-kqueue/src/test/java/io/netty/channel/kqueue/KQueueEventLoopTest.java)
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
本文件系统性梳理 Netty 在 macOS 与 BSD 平台上的 KQueue 高性能 I/O 传输实现。内容涵盖：
- kqueue 系统调用与事件通知机制
- KQueueEventLoopGroup 的工作原理与调度策略
- 与 epoll 的异同点及适用场景
- KQueueSocketChannel 的连接管理、I/O 操作与资源释放
- 平台兼容性、依赖要求与配置选项
- 使用示例、性能基准测试方法与最佳实践建议

## 项目结构
KQueue 相关代码主要分布在两个模块：
- transport-classes-kqueue：Java 层抽象与通道实现（事件循环、处理器、通道等）
- transport-native-kqueue：C 层 JNI 封装，直接调用 kqueue/kevent 等系统 API

```mermaid
graph TB
subgraph "Java 层"
A["KQueueEventLoopGroup<br/>事件循环组"]
B["KQueueIoHandler<br/>kqueue 事件处理器"]
C["AbstractKQueueChannel<br/>通用通道基类"]
D["KQueueSocketChannel<br/>TCP Socket 通道"]
E["KQueue.java<br/>可用性检测与特性开关"]
end
subgraph "Native 层"
N["netty_kqueue_native.c<br/>JNI 绑定与 kevent 封装"]
end
A --> B
B --> N
C --> D
C --> B
E --> N
```

**图表来源**
- [KQueueEventLoopGroup.java:38-173](file://transport-classes-kqueue/src/main/java/io/netty/channel/kqueue/KQueueEventLoopGroup.java#L38-L173)
- [KQueueIoHandler.java:49-151](file://transport-classes-kqueue/src/main/java/io/netty/channel/kqueue/KQueueIoHandler.java#L49-L151)
- [AbstractKQueueChannel.java:61-114](file://transport-classes-kqueue/src/main/java/io/netty/channel/kqueue/AbstractKQueueChannel.java#L61-L114)
- [KQueueSocketChannel.java:30-60](file://transport-classes-kqueue/src/main/java/io/netty/channel/kqueue/KQueueSocketChannel.java#L30-L60)
- [KQueue.java:24-111](file://transport-classes-kqueue/src/main/java/io/netty/channel/kqueue/KQueue.java#L24-L111)
- [netty_kqueue_native.c:95-176](file://transport-native-kqueue/src/main/c/netty_kqueue_native.c#L95-L176)

**章节来源**
- [KQueueEventLoopGroup.java:38-173](file://transport-classes-kqueue/src/main/java/io/netty/channel/kqueue/KQueueEventLoopGroup.java#L38-L173)
- [KQueueIoHandler.java:49-151](file://transport-classes-kqueue/src/main/java/io/netty/channel/kqueue/KQueueIoHandler.java#L49-L151)
- [AbstractKQueueChannel.java:61-114](file://transport-classes-kqueue/src/main/java/io/netty/channel/kqueue/AbstractKQueueChannel.java#L61-L114)
- [KQueueSocketChannel.java:30-60](file://transport-classes-kqueue/src/main/java/io/netty/channel/kqueue/KQueueSocketChannel.java#L30-L60)
- [KQueue.java:24-111](file://transport-classes-kqueue/src/main/java/io/netty/channel/kqueue/KQueue.java#L24-L111)
- [netty_kqueue_native.c:95-176](file://transport-native-kqueue/src/main/c/netty_kqueue_native.c#L95-L176)

## 核心组件
- KQueue：提供可用性检测、TCP Fast Open 客户端/服务端能力探测
- KQueueEventLoopGroup：基于 KQueueIoHandler 的多线程事件循环组
- KQueueIoHandler：封装 kqueue fd、变更/事件数组、select 策略、唤醒机制与事件分发
- AbstractKQueueChannel：统一注册、读写过滤、连接生命周期、FastOpen 数据清理、地址缓存
- KQueueSocketChannel：TCP Socket 通道，支持 TCP Fast Open 连接优化

**章节来源**
- [KQueue.java:24-111](file://transport-classes-kqueue/src/main/java/io/netty/channel/kqueue/KQueue.java#L24-L111)
- [KQueueEventLoopGroup.java:38-173](file://transport-classes-kqueue/src/main/java/io/netty/channel/kqueue/KQueueEventLoopGroup.java#L38-L173)
- [KQueueIoHandler.java:49-151](file://transport-classes-kqueue/src/main/java/io/netty/channel/kqueue/KQueueIoHandler.java#L49-L151)
- [AbstractKQueueChannel.java:61-114](file://transport-classes-kqueue/src/main/java/io/netty/channel/kqueue/AbstractKQueueChannel.java#L61-L114)
- [KQueueSocketChannel.java:30-60](file://transport-classes-kqueue/src/main/java/io/netty/channel/kqueue/KQueueSocketChannel.java#L30-L60)

## 架构总览
KQueue 传输的核心流程：应用通过 Channel 发起 I/O，事件循环由 KQueueIoHandler 驱动，底层通过 JNI 调用 kqueue/kevent 完成事件监听与分发；通道侧负责注册/取消过滤器、处理读/写/EOF/RDHUP 等事件，并维护连接状态与 FastOpen 数据一致性。

```mermaid
sequenceDiagram
participant App as "应用"
participant ELG as "KQueueEventLoopGroup"
participant H as "KQueueIoHandler"
participant CH as "AbstractKQueueChannel"
participant NATIVE as "netty_kqueue_native.c"
participant OS as "内核(kqueue)"
App->>ELG : 创建/启动事件循环
ELG->>H : newFactory() -> 创建处理器
H->>NATIVE : kqueueCreate()/keventAddUserEvent()
App->>CH : bind/connect/read/write
CH->>H : register()/submit(ops)
H->>OS : kevent(changeList, eventList, timeout)
OS-->>H : 就绪事件
H->>CH : handle(ident, filter, flags, fflags, data)
CH->>CH : 处理读/写/EOF/RDHUP/连接完成
CH-->>App : pipeline 回调
```

**图表来源**
- [KQueueEventLoopGroup.java:108-173](file://transport-classes-kqueue/src/main/java/io/netty/channel/kqueue/KQueueEventLoopGroup.java#L108-L173)
- [KQueueIoHandler.java:133-190](file://transport-classes-kqueue/src/main/java/io/netty/channel/kqueue/KQueueIoHandler.java#L133-L190)
- [netty_kqueue_native.c:95-176](file://transport-native-kqueue/src/main/c/netty_kqueue_native.c#L95-L176)
- [AbstractKQueueChannel.java:252-275](file://transport-classes-kqueue/src/main/java/io/netty/channel/kqueue/AbstractKQueueChannel.java#L252-L275)

## 详细组件分析

### KQueueEventLoopGroup 工作原理
- 职责：创建与管理多个 KQueueIoHandler 实例，提供线程池与选择策略工厂
- 关键行为：
  - 构造时确保 KQueue 可用性
  - 通过 KQueueIoHandler.newFactory(...) 注入 SelectStrategyFactory
  - 内部 KQueueEventLoop 继承 SingleThreadIoEventLoop，暴露 registeredChannels 统计

```mermaid
classDiagram
class KQueueEventLoopGroup {
+newChild(executor, ioHandlerFactory, args) IoEventLoop
}
class KQueueEventLoop {
+registeredChannels() int
+registeredChannelsIterator() Iterator~Channel~
}
class KQueueIoHandler {
+newFactory(maxEvents, selectStrategyFactory) IoHandlerFactory
+run(context) int
+wakeup() void
}
KQueueEventLoopGroup --> KQueueEventLoop : "创建"
KQueueEventLoop --> KQueueIoHandler : "持有"
```

**图表来源**
- [KQueueEventLoopGroup.java:175-222](file://transport-classes-kqueue/src/main/java/io/netty/channel/kqueue/KQueueEventLoopGroup.java#L175-L222)
- [KQueueIoHandler.java:108-151](file://transport-classes-kqueue/src/main/java/io/netty/channel/kqueue/KQueueIoHandler.java#L108-L151)

**章节来源**
- [KQueueEventLoopGroup.java:38-173](file://transport-classes-kqueue/src/main/java/io/netty/channel/kqueue/KQueueEventLoopGroup.java#L38-L173)
- [KQueueEventLoopGroup.java:175-222](file://transport-classes-kqueue/src/main/java/io/netty/channel/kqueue/KQueueEventLoopGroup.java#L175-L222)

### KQueueIoHandler 与 kqueue 事件循环
- 核心数据结构：
  - kqueueFd：内核事件队列句柄
  - changeList/eventList：变更与就绪事件数组（可动态扩容）
  - registrations：按 id 索引的注册表
- 事件循环：
  - 计算等待时间，调用 Native.keventWait(...)
  - 处理用户事件/EV_ERROR/IO 事件，分发到对应 registration.handle(...)
  - 支持 wakeup 机制，避免忙轮询
- 性能要点：
  - 最大超时限制（防止 EINVAL），默认 24 小时上限
  - 当事件数达到容量时自动扩容
  - 批量提交 ops，减少 JNI 调用次数

```mermaid
flowchart TD
Start(["进入 run"]) --> Strategy["SelectStrategy.calculateStrategy"]
Strategy --> Wait["kqueueWait(timeout)"]
Wait --> Events{"有事件?"}
Events --> |否| Cleanup["processCancelledRegistrations()"]
Events --> |是| Process["processReady(numEvents)"]
Process --> Dispatch["遍历事件 -> registration.handle(...)"]
Dispatch --> Grow{"是否达到容量?"}
Grow --> |是| Realloc["eventList.realloc(false)"]
Grow --> |否| Cleanup
Realloc --> Cleanup
Cleanup --> End(["返回已处理事件数"])
```

**图表来源**
- [KQueueIoHandler.java:167-190](file://transport-classes-kqueue/src/main/java/io/netty/channel/kqueue/KQueueIoHandler.java#L167-L190)
- [KQueueIoHandler.java:192-219](file://transport-classes-kqueue/src/main/java/io/netty/channel/kqueue/KQueueIoHandler.java#L192-L219)
- [KQueueIoHandler.java:221-299](file://transport-classes-kqueue/src/main/java/io/netty/channel/kqueue/KQueueIoHandler.java#L221-L299)

**章节来源**
- [KQueueIoHandler.java:49-151](file://transport-classes-kqueue/src/main/java/io/netty/channel/kqueue/KQueueIoHandler.java#L49-L151)
- [KQueueIoHandler.java:167-299](file://transport-classes-kqueue/src/main/java/io/netty/channel/kqueue/KQueueIoHandler.java#L167-L299)

### AbstractKQueueChannel 连接管理与 I/O 操作
- 注册与过滤器：
  - doRegister 中向 kqueue 注册 EVFILT_SOCK(RDHUP)、可选 WRITE/READ 过滤器
  - readFilter/writeFilter 控制过滤器启停，避免无效唤醒
- 连接流程：
  - connect(...) 设置超时任务，doConnect/doFinishConnect 处理非阻塞连接
  - finishConnect 成功后更新 remote/local 地址，移除 FastOpen 初始数据
- 读取与写入：
  - doReadBytes 优先使用内存地址路径，否则回退到 ByteBuffer
  - doWriteBytes 支持零拷贝直出或 NIO Buffer 路径
- 资源释放：
  - doClose 先取消 kqueue 注册再关闭 FD，避免 FD 复用导致误删
  - clearRdHup0 清除 RDHUP 标志，避免重复唤醒

```mermaid
flowchart TD
Reg["doRegister()"] --> AddSock["提交 EVFILT_SOCK(RDHUP)"]
AddSock --> MaybeWrite{"writeFilterEnabled?"}
MaybeWrite --> |是| AddWrite["提交 WRITE 过滤器"]
MaybeWrite --> |否| MaybeRead
AddWrite --> MaybeRead{"readFilterEnabled?"}
MaybeRead --> |是| AddRead["提交 READ 过滤器"]
MaybeRead --> |否| Done["注册完成"]
AddRead --> Done
```

**图表来源**
- [AbstractKQueueChannel.java:252-275](file://transport-classes-kqueue/src/main/java/io/netty/channel/kqueue/AbstractKQueueChannel.java#L252-L275)
- [AbstractKQueueChannel.java:408-420](file://transport-classes-kqueue/src/main/java/io/netty/channel/kqueue/AbstractKQueueChannel.java#L408-L420)

**章节来源**
- [AbstractKQueueChannel.java:178-220](file://transport-classes-kqueue/src/main/java/io/netty/channel/kqueue/AbstractKQueueChannel.java#L178-L220)
- [AbstractKQueueChannel.java:252-275](file://transport-classes-kqueue/src/main/java/io/netty/channel/kqueue/AbstractKQueueChannel.java#L252-L275)
- [AbstractKQueueChannel.java:333-367](file://transport-classes-kqueue/src/main/java/io/netty/channel/kqueue/AbstractKQueueChannel.java#L333-L367)
- [AbstractKQueueChannel.java:408-420](file://transport-classes-kqueue/src/main/java/io/netty/channel/kqueue/AbstractKQueueChannel.java#L408-L420)

### KQueueSocketChannel 连接优化（TCP Fast Open）
- 当启用 TCP Fast Open 且存在待发送初始数据时，使用 connectx 将首包数据随 SYN 发送
- 成功立即返回表示连接建立，失败负值表示异步连接进行中
- 连接完成后从出站缓冲移除已发送的初始数据，保证语义正确性

```mermaid
flowchart TD
Start(["doConnect0"]) --> CheckFO{"是否启用 TCP Fast Open?"}
CheckFO --> |否| Super["调用父类 doConnect0"]
CheckFO --> |是| HasData{"出站缓冲区当前为 ByteBuf 且有可读数据?"}
HasData --> |否| Super
HasData --> |是| ConnectX["socket.connectx(..., iov, true)"]
ConnectX --> Result{"返回值 > 0 ?"}
Result --> |是| Success["标记连接已建立"]
Result --> |否| Async["异步连接进行中"]
Success --> Remove["fastOpenDataSent(...) 记录已发数据"]
Async --> Remove
Remove --> End(["返回"])
```

**图表来源**
- [KQueueSocketChannel.java:83-110](file://transport-classes-kqueue/src/main/java/io/netty/channel/kqueue/KQueueSocketChannel.java#L83-L110)

**章节来源**
- [KQueueSocketChannel.java:30-60](file://transport-classes-kqueue/src/main/java/io/netty/channel/kqueue/KQueueSocketChannel.java#L30-L60)
- [KQueueSocketChannel.java:83-110](file://transport-classes-kqueue/src/main/java/io/netty/channel/kqueue/KQueueSocketChannel.java#L83-L110)

### Native 层：kqueue/kevent 封装
- 创建 kqueue 句柄、添加/触发用户事件、等待事件（支持超时与 EINTR 重试）
- 暴露常量：EVFILT_READ/WRITE/USER/SOCK、EV_ADD/ENABLE/DISABLE/DELETE/CLEAR、EV_EOF/EV_ERROR、NOTE_* 标志
- 探测 TCP Fast Open 客户端/服务端支持（sysctlbyname）

```mermaid
sequenceDiagram
participant Java as "KQueueIoHandler"
participant JNI as "netty_kqueue_native.c"
participant OS as "内核"
Java->>JNI : keventWait(fd, changeList, eventList, sec, nsec)
JNI->>OS : kevent(fd, changeList, n, eventList, m, timeout)
OS-->>JNI : 就绪事件数
JNI-->>Java : 事件数量
```

**图表来源**
- [netty_kqueue_native.c:95-176](file://transport-native-kqueue/src/main/c/netty_kqueue_native.c#L95-L176)
- [netty_kqueue_native.c:211-265](file://transport-native-kqueue/src/main/c/netty_kqueue_native.c#L211-L265)
- [netty_kqueue_native.c:275-329](file://transport-native-kqueue/src/main/c/netty_kqueue_native.c#L275-L329)

**章节来源**
- [netty_kqueue_native.c:95-176](file://transport-native-kqueue/src/main/c/netty_kqueue_native.c#L95-L176)
- [netty_kqueue_native.c:211-265](file://transport-native-kqueue/src/main/c/netty_kqueue_native.c#L211-L265)
- [netty_kqueue_native.c:275-329](file://transport-native-kqueue/src/main/c/netty_kqueue_native.c#L275-L329)

## 依赖关系分析
- Java 层依赖：
  - KQueueEventLoopGroup 依赖 KQueueIoHandler.newFactory(...)
  - AbstractKQueueChannel 依赖 KQueueIoOps/Native 常量与 BsdSocket
  - KQueueSocketChannel 依赖 BsdSocket.connectx 与 IovArray
- Native 层依赖：
  - netty_kqueue_native.c 依赖 sys/socket.h、sys/event.h、sys/sysctl.h 等
  - 通过 JNI 暴露常量与函数供 Java 层调用

```mermaid
graph LR
ELG["KQueueEventLoopGroup"] --> IOH["KQueueIoHandler"]
IOH --> NAT["netty_kqueue_native.c"]
AKC["AbstractKQueueChannel"] --> IOH
AKC --> NAT
KSC["KQueueSocketChannel"] --> AKC
KSC --> NAT
```

**图表来源**
- [KQueueEventLoopGroup.java:108-173](file://transport-classes-kqueue/src/main/java/io/netty/channel/kqueue/KQueueEventLoopGroup.java#L108-L173)
- [KQueueIoHandler.java:108-151](file://transport-classes-kqueue/src/main/java/io/netty/channel/kqueue/KQueueIoHandler.java#L108-L151)
- [AbstractKQueueChannel.java:252-275](file://transport-classes-kqueue/src/main/java/io/netty/channel/kqueue/AbstractKQueueChannel.java#L252-L275)
- [KQueueSocketChannel.java:83-110](file://transport-classes-kqueue/src/main/java/io/netty/channel/kqueue/KQueueSocketChannel.java#L83-L110)
- [netty_kqueue_native.c:95-176](file://transport-native-kqueue/src/main/c/netty_kqueue_native.c#L95-L176)

**章节来源**
- [KQueueEventLoopGroup.java:108-173](file://transport-classes-kqueue/src/main/java/io/netty/channel/kqueue/KQueueEventLoopGroup.java#L108-L173)
- [KQueueIoHandler.java:108-151](file://transport-classes-kqueue/src/main/java/io/netty/channel/kqueue/KQueueIoHandler.java#L108-L151)
- [AbstractKQueueChannel.java:252-275](file://transport-classes-kqueue/src/main/java/io/netty/channel/kqueue/AbstractKQueueChannel.java#L252-L275)
- [KQueueSocketChannel.java:83-110](file://transport-classes-kqueue/src/main/java/io/netty/channel/kqueue/KQueueSocketChannel.java#L83-L110)
- [netty_kqueue_native.c:95-176](file://transport-native-kqueue/src/main/c/netty_kqueue_native.c#L95-L176)

## 性能考量
- 事件循环
  - 使用 SelectStrategy 控制 SELECT/BUSY_WAIT/CONTINUE 分支，避免忙轮询
  - 最大超时限制避免 kevent 返回 EINVAL
  - 事件数组按需扩容，降低频繁 realloc 开销
- I/O 路径
  - 优先使用内存地址路径进行读写，减少拷贝
  - 支持 TCP Fast Open 客户端/服务端，减少握手延迟
- 资源管理
  - 先取消 kqueue 注册再关闭 FD，避免 FD 复用导致的误删
  - 批量提交 ops，减少 JNI 调用次数

[本节为通用指导，不直接分析具体文件]

## 故障排查指南
- 常见问题
  - 未加载原生库：检查 KQueue.isAvailable() 与 ensureAvailability()
  - 连接失败：关注 write 过滤器与 finishConnect 错误处理
  - 事件丢失：确认注册/取消顺序与 RDHUP 清理逻辑
- 定位方法
  - 查看 KQueue.unavailabilityCause() 获取不可用原因
  - 检查 KQueueEventLoopTest 中的事件循环行为用例
  - 观察 Native 层 keventWait 返回值与 errno

**章节来源**
- [KQueue.java:24-111](file://transport-classes-kqueue/src/main/java/io/netty/channel/kqueue/KQueue.java#L24-L111)
- [KQueueEventLoopTest.java:33-77](file://transport-native-kqueue/src/test/java/io/netty/channel/kqueue/KQueueEventLoopTest.java#L33-L77)
- [netty_kqueue_native.c:95-176](file://transport-native-kqueue/src/main/c/netty_kqueue_native.c#L95-L176)

## 结论
KQueue 传输在 macOS/BSD 平台上提供了高效的事件通知与 I/O 处理能力。通过 KQueueEventLoopGroup 与 KQueueIoHandler 的组合，结合 Native 层的 kevent 封装，实现了低延迟、高吞吐的网络 I/O。配合 TCP Fast Open、零拷贝直出与合理的资源释放策略，可在生产环境中获得稳定优异的性能表现。

[本节为总结，不直接分析具体文件]

## 附录

### 平台兼容性与依赖
- 平台：macOS 与 BSD（FreeBSD/OpenBSD/NetBSD）
- 依赖：
  - 原生库：netty-transport-native-kqueue
  - 系统头文件：sys/event.h、sys/socket.h、sys/sysctl.h
- 特性探测：
  - KQueue.isAvailable()
  - KQueue.isTcpFastOpenClientSideAvailable() / isTcpFastOpenServerSideAvailable()

**章节来源**
- [KQueue.java:24-111](file://transport-classes-kqueue/src/main/java/io/netty/channel/kqueue/KQueue.java#L24-L111)
- [netty_kqueue_native.c:275-329](file://transport-native-kqueue/src/main/c/netty_kqueue_native.c#L275-L329)

### 配置选项
- 事件循环
  - maxEvents：每轮 kevent 的最大事件数（0 表示自动扩容）
  - SelectStrategyFactory：自定义选择策略
- 通道
  - TCP_FASTOPEN_CONNECT：客户端 Fast Open 连接
  - TCP_FASTOPEN：服务端 Fast Open
  - ALLOW_HALF_CLOSURE：半关闭支持（取决于具体 ChannelConfig）

**章节来源**
- [KQueueIoHandler.java:115-151](file://transport-classes-kqueue/src/main/java/io/netty/channel/kqueue/KQueueIoHandler.java#L115-L151)
- [KQueueSocketChannel.java:83-110](file://transport-classes-kqueue/src/main/java/io/netty/channel/kqueue/KQueueSocketChannel.java#L83-L110)
- [AbstractKQueueChannel.java:369-380](file://transport-classes-kqueue/src/main/java/io/netty/channel/kqueue/AbstractKQueueChannel.java#L369-L380)

### 使用示例与最佳实践
- 示例入口
  - 参考 KQueueEventLoopTest 中的事件循环与通道创建方式
- 最佳实践
  - 合理设置线程数与 SelectStrategy
  - 开启 TCP Fast Open 以降低握手延迟
  - 使用直接内存与聚合写以减少拷贝
  - 及时关闭通道并清理注册，避免 FD 泄漏

**章节来源**
- [KQueueEventLoopTest.java:33-77](file://transport-native-kqueue/src/test/java/io/netty/channel/kqueue/KQueueEventLoopTest.java#L33-L77)

### 与 epoll 的异同与适用场景
- 相同点
  - 均为操作系统级事件通知机制，面向高并发 I/O
  - 均支持非阻塞 I/O、边缘/水平触发模式（概念等价）
- 不同点
  - kqueue 基于 BSD/macOS，epoll 基于 Linux
  - kqueue 支持 EVFILT_SOCK 与 NOTE_RDHUP 等特性
  - kevent 的变更列表与事件列表模型与 epoll_ctl/epoll_wait 不同
- 适用场景
  - macOS/BSD 服务首选 KQueue
  - Linux 服务首选 epoll
  - 跨平台代码可通过 Transport 抽象切换

[本节为概念性说明，不直接分析具体文件]