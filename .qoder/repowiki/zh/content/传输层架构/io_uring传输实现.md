# io_uring传输实现

<cite>
**本文档引用的文件**
- [IoUring.java](file://transport-classes-io_uring/src/main/java/io/netty/channel/uring/IoUring.java)
- [AbstractIoUringChannel.java](file://transport-classes-io_uring/src/main/java/io/netty/channel/uring/AbstractIoUringChannel.java)
- [IoUringSocketChannel.java](file://transport-classes-io_uring/src/main/java/io/netty/channel/uring/IoUringSocketChannel.java)
- [IoUringBufferRing.java](file://transport-classes-io_uring/src/main/java/io/netty/channel/uring/IoUringBufferRing.java)
- [IoUringIoOps.java](file://transport-classes-io_uring/src/main/java/io/netty/channel/uring/IoUringIoOps.java)
- [netty_io_uring_native.c](file://transport-native-io_uring/src/main/c/netty_io_uring_native.c)
- [syscall.c](file://transport-native-io_uring/src/main/c/syscall.c)
- [README.md（Java类模块）](file://transport-classes-io_uring/README.md)
- [README.md（原生模块）](file://transport-native-io_uring/README.md)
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
10. [附录：使用示例与对比](#附录使用示例与对比)

## 简介
本文件系统性梳理 Netty 对 Linux 内核 io_uring 的传输层实现，重点包括：
- io_uring 提交队列、完成队列与工作队列机制在 Netty 中的映射
- IoUringEventLoopGroup 的创新设计思路与系统调用批处理
- IoUringSocketChannel 的技术实现：缓冲区环、预注册文件、异步操作与零拷贝路径
- 系统要求、内核配置、编译安装与运行时环境准备
- 使用示例、性能测试方法与与传统传输的对比要点

io_uring 是 Linux 内核提供的高性能异步 I/O 接口，通过用户态提交的请求队列和内核返回的完成队列，将大量系统调用合并为一次进入内核的批次，显著降低上下文切换与拷贝开销。Netty 的 io_uring 传输在 Java 层封装了 Ring Buffer、IoOps 构造、事件分发与生命周期管理，并在 C 层直接调用内核 syscalls，实现端到端的高效数据通路。

## 项目结构
Netty 的 io_uring 传输由两个主要模块组成：
- transport-classes-io_uring：Java 侧抽象与 Channel 实现，包含 IoUring 能力探测、IoUringIoOps、AbstractIoUringChannel、IoUringSocketChannel、缓冲区环等
- transport-native-io_uring：C 侧 JNI 绑定，负责 io_uring ring 创建、mmap、io_uring_enter、register/unregister、buf_ring 管理等

```mermaid
graph TB
subgraph "Java 层"
A["IoUring<br/>能力探测与默认参数"]
B["AbstractIoUringChannel<br/>通用通道逻辑"]
C["IoUringSocketChannel<br/>TCP Socket 通道"]
D["IoUringBufferRing<br/>接收缓冲区环"]
E["IoUringIoOps<br/>SQE 描述对象"]
end
subgraph "C 层 JNI"
F["netty_io_uring_native.c<br/>ring/mmap/enter/register"]
G["syscall.c<br/>io_uring_setup/enter/register"]
end
A --> E
B --> E
C --> E
D --> F
B --> F
C --> F
F --> G
```

**图表来源**
- [IoUring.java:30-227](file://transport-classes-io_uring/src/main/java/io/netty/channel/uring/IoUring.java#L30-L227)
- [AbstractIoUringChannel.java:77-800](file://transport-classes-io_uring/src/main/java/io/netty/channel/uring/AbstractIoUringChannel.java#L77-L800)
- [IoUringSocketChannel.java:40-272](file://transport-classes-io_uring/src/main/java/io/netty/channel/uring/IoUringSocketChannel.java#L40-L272)
- [IoUringBufferRing.java:28-329](file://transport-classes-io_uring/src/main/java/io/netty/channel/uring/IoUringBufferRing.java#L28-L329)
- [IoUringIoOps.java:24-507](file://transport-classes-io_uring/src/main/java/io/netty/channel/uring/IoUringIoOps.java#L24-L507)
- [netty_io_uring_native.c:98-513](file://transport-native-io_uring/src/main/c/netty_io_uring_native.c#L98-L513)
- [syscall.c:23-47](file://transport-native-io_uring/src/main/c/syscall.c#L23-L47)

**章节来源**
- [README.md（Java类模块）:1-4](file://transport-classes-io_uring/README.md#L1-L4)
- [README.md（原生模块）:1-64](file://transport-native-io_uring/README.md#L1-L64)

## 核心组件
- IoUring：静态能力探测、特性开关、默认 Ring/CQ 大小、内存地址获取工具
- AbstractIoUringChannel：通用异步通道基类，统一处理 poll/read/write/connect/close 状态机与取消
- IoUringSocketChannel：TCP Socket 通道，支持 SEND_ZC、SENDMSG_ZC 零拷贝路径与批量合并
- IoUringBufferRing：接收缓冲区环，支持批量分配、增量扩展、尾指针更新与回收
- IoUringIoOps：io_uring SQE 的 Java 表示，封装 opcode、flags、fd、union 字段与 user_data
- netty_io_uring_native.c：JNI 入口，负责 ring 创建、mmap、io_uring_enter、register/unregister、buf_ring 管理
- syscall.c：底层 syscalls 封装（setup/enter/register）

这些组件共同实现了“提交-执行-完成”的闭环，并通过特性探测与开关控制不同内核版本的可用能力。

**章节来源**
- [IoUring.java:30-227](file://transport-classes-io_uring/src/main/java/io/netty/channel/uring/IoUring.java#L30-L227)
- [AbstractIoUringChannel.java:77-800](file://transport-classes-io_uring/src/main/java/io/netty/channel/uring/AbstractIoUringChannel.java#L77-L800)
- [IoUringSocketChannel.java:40-272](file://transport-classes-io_uring/src/main/java/io/netty/channel/uring/IoUringSocketChannel.java#L40-L272)
- [IoUringBufferRing.java:28-329](file://transport-classes-io_uring/src/main/java/io/netty/channel/uring/IoUringBufferRing.java#L28-L329)
- [IoUringIoOps.java:24-507](file://transport-classes-io_uring/src/main/java/io/netty/channel/uring/IoUringIoOps.java#L24-L507)
- [netty_io_uring_native.c:98-513](file://transport-native-io_uring/src/main/c/netty_io_uring_native.c#L98-L513)
- [syscall.c:23-47](file://transport-native-io_uring/src/main/c/syscall.c#L23-L47)

## 架构总览
下图展示从应用调用到内核执行的完整流程，以及完成回调如何回到 Netty 的事件循环。

```mermaid
sequenceDiagram
participant App as "应用代码"
participant Channel as "IoUringSocketChannel"
participant Base as "AbstractIoUringChannel"
participant Ops as "IoUringIoOps"
participant Native as "netty_io_uring_native.c"
participant Kernel as "Linux io_uring"
App->>Channel : write()/flush()
Channel->>Base : scheduleWriteIfNeeded(...)
Base->>Ops : newSendZc/newSendmsgZc/newWritev(...)
Base->>Native : registration.submit(ops)
Native->>Kernel : io_uring_enter(to_submit, ...)
Note over Kernel : 内核执行发送/接收/连接等操作
Kernel-->>Native : 完成队列(CQE)
Native-->>Base : handle(IoRegistration, IoEvent)
Base->>Channel : writeComplete()/readComplete()
Channel->>App : 回调/Promise 通知
```

**图表来源**
- [AbstractIoUringChannel.java:415-467](file://transport-classes-io_uring/src/main/java/io/netty/channel/uring/AbstractIoUringChannel.java#L415-L467)
- [IoUringSocketChannel.java:113-194](file://transport-classes-io_uring/src/main/java/io/netty/channel/uring/IoUringSocketChannel.java#L113-L194)
- [IoUringIoOps.java:419-430](file://transport-classes-io_uring/src/main/java/io/netty/channel/uring/IoUringIoOps.java#L419-L430)
- [netty_io_uring_native.c:182-193](file://transport-native-io_uring/src/main/c/netty_io_uring_native.c#L182-L193)

## 详细组件分析

### IoUring：能力探测与默认参数
- 启动时探测内核版本、功能位与特性标志，如 SEND_ZC、SENDMSG_ZC、MULTISHOT、RECVSEND_BUNDLE、BUFFER_RING 等
- 根据系统属性设置默认 Ring 大小、CQ 大小、pending ops 初始容量
- 提供 isAvailable()、featureString() 等诊断方法

```mermaid
flowchart TD
Start(["初始化"]) --> CheckNative["检查是否禁用原生传输"]
CheckNative --> |否| GetVersion["读取内核版本并校验"]
GetVersion --> CreateProbe["创建临时 Ring 并 Probe 特性"]
CreateProbe --> SetFlags["设置各特性开关与启用标志"]
SetFlags --> Defaults["计算默认 Ring/CQ/pendingOps 容量"]
Defaults --> Log["输出可用性日志"]
CheckNative --> |是| Fail["标记不可用原因"]
Log --> End(["就绪"])
Fail --> End
```

**图表来源**
- [IoUring.java:66-227](file://transport-classes-io_uring/src/main/java/io/netty/channel/uring/IoUring.java#L66-L227)

**章节来源**
- [IoUring.java:30-227](file://transport-classes-io_uring/src/main/java/io/netty/channel/uring/IoUring.java#L30-L227)

### AbstractIoUringChannel：通用异步通道
- 维护多种 poll 与 IO 状态掩码，跟踪 pending read/write/connect
- 统一调度 doBeginRead/doWrite/flush/close/shutdownOutput
- 内部 AbstractUringUnsafe 处理各类完成事件（recv/send/writev/splice/connect/poll_add/async_cancel/close）
- 支持延迟关闭、取消未完成的 poll/read/write/connect 操作

```mermaid
classDiagram
class AbstractIoUringChannel {
-short opsId
-byte ioState
-short numOutstandingWrites
-short numOutstandingReads
+doBeginRead()
+doWrite(in)
+scheduleWriteIfNeeded(in, submitAndRunNow)
+submitAndRunNow()
+registration()
+close(promise, cause, closeCause)
+cancelOps(cancelConnect)
}
class AbstractUringUnsafe {
-long writeId
-byte writeOpCode
+handle(registration, event)
+prepareToDiscardOutboundMessages(buffer)
+retainWriteBuffers(buffer)
+releaseWriteBuffers(buffers, data)
+scheduleWriteMultiple(in)
+scheduleWriteSingle(msg)
}
AbstractIoUringChannel --> AbstractUringUnsafe : "持有"
```

**图表来源**
- [AbstractIoUringChannel.java:77-800](file://transport-classes-io_uring/src/main/java/io/netty/channel/uring/AbstractIoUringChannel.java#L77-L800)

**章节来源**
- [AbstractIoUringChannel.java:77-800](file://transport-classes-io_uring/src/main/java/io/netty/channel/uring/AbstractIoUringChannel.java#L77-L800)

### IoUringSocketChannel：TCP Socket 通道与零拷贝
- 单消息写：当内核支持 SEND_ZC 且长度满足阈值时，走 SEND_ZC 零拷贝路径
- 多消息写：当内核支持 SENDMSG_ZC 且达到阈值时，尝试合并小缓冲为大缓冲，减少 iovec 数量；否则回退到 WRITEV
- 零拷贝完成处理：区分 NOTIF/MORE 标志，正确释放或保留 ByteBuf 引用，避免提前释放导致内核引用悬挂

```mermaid
flowchart TD
WStart(["开始写入"]) --> Single{"单消息?"}
Single --> |是| ZCSingle{"支持 SEND_ZC 且长度>=阈值?"}
ZCSingle --> |是| SendZc["newSendZc(...)"]
ZCSingle --> |否| NormalSingle["普通写入"]
Single --> |否| Multi{"支持 SENDMSG_ZC 且达到阈值?"}
Multi --> |是| Merge["扫描并合并小缓冲"]
Merge --> Alloc{"分配合并缓冲成功?"}
Alloc --> |是| SendmsgZc["newSendmsgZc(...)"]
Alloc --> |否| Writev["newWritev(...)"]
Multi --> |否| Writev
SendZc --> Complete["writeComplete 处理"]
SendmsgZc --> Complete
Writev --> Complete
NormalSingle --> Complete
Complete --> End(["结束"])
```

**图表来源**
- [IoUringSocketChannel.java:113-194](file://transport-classes-io_uring/src/main/java/io/netty/channel/uring/IoUringSocketChannel.java#L113-L194)
- [IoUringSocketChannel.java:214-272](file://transport-classes-io_uring/src/main/java/io/netty/channel/uring/IoUringSocketChannel.java#L214-L272)

**章节来源**
- [IoUringSocketChannel.java:40-272](file://transport-classes-io_uring/src/main/java/io/netty/channel/uring/IoUringSocketChannel.java#L40-L272)

### IoUringBufferRing：接收缓冲区环
- 通过 mmap 映射 buf_ring 结构，维护 tail 字段与 entries 数组
- 支持批量填充（batchAllocation）与增量扩展（expand），按需增长环形缓冲区
- useBuffer 返回已读数据的切片，自动更新 writerIndex 并回收/复用槽位
- 结合 RECVSEND_BUNDLE 与 MORE 标志，正确处理跨多个 ring entry 的连续数据

```mermaid
flowchart TD
Init(["初始化"]) --> Fill["fill(startBid, batchSize)"]
Fill --> Tail["更新 tail 字段"]
Tail --> Use["useBuffer(bid, read, more)"]
Use --> Slice["返回 retainedSlice(writerIndex, len)"]
Slice --> Recycle{"需要回收/扩展?"}
Recycle --> |是| Expand["expand() 并 fill(...)"]
Recycle --> |否| Next["nextBid(bid, allocatedBuffers)"]
Expand --> Next
Next --> Done(["完成"])
```

**图表来源**
- [IoUringBufferRing.java:75-119](file://transport-classes-io_uring/src/main/java/io/netty/channel/uring/IoUringBufferRing.java#L75-L119)
- [IoUringBufferRing.java:221-301](file://transport-classes-io_uring/src/main/java/io/netty/channel/uring/IoUringBufferRing.java#L221-L301)

**章节来源**
- [IoUringBufferRing.java:28-329](file://transport-classes-io_uring/src/main/java/io/netty/channel/uring/IoUringBufferRing.java#L28-L329)

### IoUringIoOps：SQE 描述对象
- 对应内核 struct io_uring_sqe，封装 opcode、flags、fd、union1..6、user_data 等字段
- 提供 newSendZc、newSendmsgZc、newWritev、newRecv、newAccept、newConnect、newSplice 等工厂方法
- 用于 AbstractIoUringChannel 与 IoUringSocketChannel 构建并提交给内核

```mermaid
classDiagram
class IoUringIoOps {
-byte opcode
-byte flags
-short ioPrio
-int fd
-long union1
-long union2
-int len
-int union3
-long data
-short personality
-short union4
-int union5
-long union6
+opcode()
+userData()
+newSendZc(fd, addr, len, flags, data, zcFlags)
+newSendmsgZc(fd, flags, msgFlags, address, data)
+newWritev(fd, flags, writevFlags, address, length, data)
+newRecv(fd, flags, ioPrio, recvFlags, address, length, data, bid)
+newAccept(fd, flags, acceptFlags, ioPrio, addrAddr, lenAddr, data)
+newConnect(fd, flags, addrAddr, addrLen, data)
+newSplice(fd_in, off_in, fd_out, off_out, nbytes, splice_flags, data)
}
```

**图表来源**
- [IoUringIoOps.java:24-507](file://transport-classes-io_uring/src/main/java/io/netty/channel/uring/IoUringIoOps.java#L24-L507)

**章节来源**
- [IoUringIoOps.java:24-507](file://transport-classes-io_uring/src/main/java/io/netty/channel/uring/IoUringIoOps.java#L24-L507)

### netty_io_uring_native.c：JNI 与内核交互
- 创建 ring：io_uring_setup，mmap SQ/CQ/SQEs，设置头指针与 mask
- 提交与轮询：io_uring_enter，支持 EINTR 重试
- 注册/注销：IOWQ_MAX_WORKERS、RING_FDS、PBUF_RING 等
- 缓冲区环：register_buf_ring、buf_ring_size、unregister_buf_ring
- 常量与偏移：提供 PAGE_SIZE、AF_*、SOCKADDR_*、IOVEC、MSGBHDR、CMSGHDR 等布局信息

```mermaid
flowchart TD
Setup["io_uring_setup(entries, p)"] --> Mmap["io_uring_mmap(ring_fd, p, sq, cq)"]
Mmap --> InitArray["初始化 SQ array 与头指针"]
InitArray --> Enter["io_uring_enter(ring_fd, to_submit, min_complete, flags)"]
Enter --> Register["register_iowq_max_workers / register_ring_fds / register_buf_ring"]
Register --> Exit["netty_io_uring_ring_buffer_exit(...)"]
```

**图表来源**
- [netty_io_uring_native.c:98-180](file://transport-native-io_uring/src/main/c/netty_io_uring_native.c#L98-L180)
- [netty_io_uring_native.c:182-193](file://transport-native-io_uring/src/main/c/netty_io_uring_native.c#L182-L193)
- [netty_io_uring_native.c:439-513](file://transport-native-io_uring/src/main/c/netty_io_uring_native.c#L439-L513)

**章节来源**
- [netty_io_uring_native.c:98-513](file://transport-native-io_uring/src/main/c/netty_io_uring_native.c#L98-L513)

### syscall.c：底层系统调用封装
- 定义 __NR_io_uring_* 编号并提供 sys_io_uring_setup/enter/register 封装
- 保证在不同内核头下的可移植性

**章节来源**
- [syscall.c:23-47](file://transport-native-io_uring/src/main/c/syscall.c#L23-L47)

## 依赖关系分析
- Java 层依赖：
  - IoUring 探测特性后，AbstractIoUringChannel 基于特性选择 poll/read/write 策略
  - IoUringSocketChannel 依据 SEND_ZC/SENDMSG_ZC 能力选择零拷贝路径
  - IoUringBufferRing 依赖 Native.buf_ring 注册与 tail 更新
- C 层依赖：
  - netty_io_uring_native.c 依赖 syscall.c 提供的 io_uring_* 系统调用
  - 所有 ring/mmap/register 操作最终通过 syscalls 与内核交互

```mermaid
graph LR
Java["Java 层"] --> |调用| Native["C 层 JNI"]
Native --> |syscalls| Kernel["Linux io_uring"]
Java --> |构造| Ops["IoUringIoOps"]
Java --> |管理| Channel["AbstractIoUringChannel / IoUringSocketChannel"]
Java --> |管理| Ring["IoUringBufferRing"]
Native --> |mmap/register| Ring
```

**图表来源**
- [IoUring.java:30-227](file://transport-classes-io_uring/src/main/java/io/netty/channel/uring/IoUring.java#L30-L227)
- [AbstractIoUringChannel.java:77-800](file://transport-classes-io_uring/src/main/java/io/netty/channel/uring/AbstractIoUringChannel.java#L77-L800)
- [IoUringSocketChannel.java:40-272](file://transport-classes-io_uring/src/main/java/io/netty/channel/uring/IoUringSocketChannel.java#L40-L272)
- [IoUringBufferRing.java:28-329](file://transport-classes-io_uring/src/main/java/io/netty/channel/uring/IoUringBufferRing.java#L28-L329)
- [netty_io_uring_native.c:98-513](file://transport-native-io_uring/src/main/c/netty_io_uring_native.c#L98-L513)
- [syscall.c:23-47](file://transport-native-io_uring/src/main/c/syscall.c#L23-L47)

**章节来源**
- [IoUring.java:30-227](file://transport-classes-io_uring/src/main/java/io/netty/channel/uring/IoUring.java#L30-L227)
- [AbstractIoUringChannel.java:77-800](file://transport-classes-io_uring/src/main/java/io/netty/channel/uring/AbstractIoUringChannel.java#L77-L800)
- [IoUringSocketChannel.java:40-272](file://transport-classes-io_uring/src/main/java/io/netty/channel/uring/IoUringSocketChannel.java#L40-L272)
- [IoUringBufferRing.java:28-329](file://transport-classes-io_uring/src/main/java/io/netty/channel/uring/IoUringBufferRing.java#L28-L329)
- [netty_io_uring_native.c:98-513](file://transport-native-io_uring/src/main/c/netty_io_uring_native.c#L98-L513)
- [syscall.c:23-47](file://transport-native-io_uring/src/main/c/syscall.c#L23-L47)

## 性能考量
- 系统调用批处理：通过 io_uring_enter 一次性提交多个 SQE，减少进入内核次数
- 零拷贝路径：SEND_ZC/SENDMSG_ZC 避免内核态拷贝，降低 CPU 占用与内存带宽压力
- 缓冲区环：接收路径使用 buf_ring 批量分配与回收，减少分配开销与碎片
- 特性开关：根据内核能力动态启用 MULTISHOT、RECVSEND_BUNDLE、ENTER_NO_IOWAIT 等优化
- 合并小缓冲：SENDMSG_ZC 前对相邻小缓冲进行合并，减少 iovec 数量，提升吞吐

[本节为通用性能指导，不直接分析具体文件]

## 故障排查指南
- 常见错误：创建 ring 失败并提示 Cannot allocate memory
  - 原因：memlock 限制过小
  - 解决：提高当前用户的 memlock 上限（ulimit -l）
- 诊断方法：
  - 使用 IoUring.isAvailable() 与 featureString() 查看能力与不可用原因
  - 检查内核版本与 CONFIG_IO_URING=y 是否启用
  - 确认 Java 版本 >= 9（io_uring 原生传输要求）

**章节来源**
- [README.md（原生模块）:37-64](file://transport-native-io_uring/README.md#L37-L64)
- [IoUring.java:229-251](file://transport-classes-io_uring/src/main/java/io/netty/channel/uring/IoUring.java#L229-L251)

## 结论
Netty 的 io_uring 传输通过 Java 层的抽象与 C 层的 JNI 绑定，充分利用内核的提交/完成队列机制，实现高吞吐、低延迟的网络 I/O。其关键优势在于：
- 系统调用批处理与零拷贝路径
- 缓冲区环与批量分配
- 特性探测与动态开关
在实际部署中，需确保内核版本与配置满足要求，并根据业务负载调整 Ring/CQ 大小与零拷贝阈值以获得最佳性能。

[本节为总结性内容，不直接分析具体文件]

## 附录：使用示例与对比

### 系统要求与内核配置
- 处理器：x86-64 / aarch64 / riscv64
- 内核：至少 5.14，且编译时启用 CONFIG_IO_URING=y
- Java：>= 9
- 运行环境：必要时提高 memlock 限制

**章节来源**
- [README.md（原生模块）:5-13](file://transport-native-io_uring/README.md#L5-L13)

### 依赖引入方式
- Maven：指定 classifier linux-x86_64（或 aarch_64）
- Gradle：dependencies 中添加 netty-transport-native-io_uring 与 classifier

**章节来源**
- [README.md（原生模块）:15-35](file://transport-native-io_uring/README.md#L15-L35)

### 使用示例（概念性说明）
- 服务端：
  - 使用 IoUringEventLoopGroup 作为 EventLoop 组
  - 绑定端口并设置 TCP_FASTOPEN（若内核支持）
  - 自定义 ServerBootstrap 的 ChannelInitializer，注册业务 Handler
- 客户端：
  - 使用 IoUringEventLoopGroup 创建 Bootstrap
  - 连接目标地址并发送/接收数据
- 注意：
  - 确保 IoUring.isAvailable() 为 true
  - 合理设置 writeZeroCopyThreshold 与 Ring/CQ 大小

[本节为概念性说明，不直接分析具体文件]

### 与传统传输的对比要点
- 上下文切换：io_uring 通过批处理减少 enter/exit 次数
- 拷贝开销：SEND_ZC/SENDMSG_ZC 避免内核态拷贝
- 内存管理：buf_ring 批量分配与回收，降低 GC 压力
- 可扩展性：MULTISHOT、RECVSEND_BUNDLE 提升高并发场景吞吐

[本节为通用对比指导，不直接分析具体文件]