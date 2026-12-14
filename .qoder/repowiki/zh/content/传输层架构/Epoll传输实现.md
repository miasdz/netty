# Epoll传输实现

<cite>
**本文档引用的文件**
- [transport-native-epoll/pom.xml](file://transport-native-epoll/pom.xml)
- [netty_epoll_native.c](file://transport-native-epoll/src/main/c/netty_epoll_native.c)
- [netty_epoll_linuxsocket.c](file://transport-native-epoll/src/main/c/netty_epoll_linuxsocket.c)
- [EpollEventLoopGroup.java](file://transport-classes-epoll/src/main/java/io/netty/channel/epoll/EpollEventLoopGroup.java)
- [EpollSocketChannel.java](file://transport-classes-epoll/src/main/java/io/netty/channel/epoll/EpollSocketChannel.java)
- [README.md](file://README.md)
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
本文件聚焦于 Netty 在 Linux 平台上的高性能网络传输实现——基于 epoll 的原生传输。内容涵盖：
- JNI 接口与原生层（C）对 epoll、eventfd、timerfd、sendmmsg/recvmmsg、splice、sendfile 等系统调用的封装与优化
- EpollEventLoopGroup 的线程模型与事件循环机制
- EpollSocketChannel 的实现原理，包括零拷贝路径、文件描述符操作与错误处理
- 环境要求、编译配置、部署注意事项与性能调优建议
- 使用示例与常见问题排查方法

## 项目结构
Netty 的 epoll 传输由 Java 类与 C 原生代码共同组成：
- Java 侧位于 transport-classes-epoll 模块，提供 EpollEventLoopGroup、EpollSocketChannel 等高层抽象
- 原生侧位于 transport-native-epoll 模块，通过 hawtjni 构建共享库，暴露 JNI 接口给 Java 调用
- Maven profile 针对 x86_64、aarch64、riscv64 等多架构进行交叉编译与产物打包

```mermaid
graph TB
subgraph "Java 层"
A["EpollEventLoopGroup<br/>线程组"] --> B["EpollIoHandler<br/>事件处理器工厂"]
B --> C["EpollEventLoop<br/>单线程事件循环"]
C --> D["EpollSocketChannel<br/>TCP Socket 通道"]
D --> E["LinuxSocket<br/>底层 fd 封装"]
end
subgraph "JNI 层"
F["Native.java<br/>JNI 入口"] --> G["netty_epoll_native.c<br/>epoll/eventfd/timerfd/sendmmsg/recvmmsg/splice"]
H["LinuxSocket.java<br/>JNI 入口"] --> I["netty_epoll_linuxsocket.c<br/>setsockopt/getsockopt/sendfile/vsock/md5sig"]
end
subgraph "内核"
J["epoll(7)<br/>I/O 多路复用"]
K["eventfd(2)/timerfd(2)"]
L["sendmmsg(2)/recvmmsg(2)"]
M["splice(2)/sendfile(2)"]
N["setsockopt(2)/getsockopt(2)"]
end
D --> F
E --> H
F --> G
H --> I
G --> J
G --> K
G --> L
G --> M
I --> N
```

**图表来源**
- [EpollEventLoopGroup.java:33-189](file://transport-classes-epoll/src/main/java/io/netty/channel/epoll/EpollEventLoopGroup.java#L33-L189)
- [EpollSocketChannel.java:40-189](file://transport-classes-epoll/src/main/java/io/netty/channel/epoll/EpollSocketChannel.java#L40-L189)
- [netty_epoll_native.c:162-823](file://transport-native-epoll/src/main/c/netty_epoll_native.c#L162-L823)
- [netty_epoll_linuxsocket.c:176-876](file://transport-native-epoll/src/main/c/netty_epoll_linuxsocket.c#L176-L876)

**章节来源**
- [transport-native-epoll/pom.xml:114-240](file://transport-native-epoll/pom.xml#L114-L240)
- [README.md:17-39](file://README.md#L17-L39)

## 核心组件
- EpollEventLoopGroup：基于 MultiThreadIoEventLoopGroup 的高层线程组，内部使用 EpollIoHandler 创建 EpollEventLoop，负责 epoll 事件分发与任务调度
- EpollSocketChannel：基于 LinuxSocket 的 TCP Socket 通道，支持 TCP_FASTOPEN_CONNECT、TCP_MD5SIG、TCP_INFO 等高级特性
- Native/LinuxSocket：JNI 桥接层，将 Java 调用映射到 C 函数，进而调用内核系统调用
- 原生层（C）：封装 epoll_ctl/wait、eventfd/timerfd、sendmmsg/recvmmsg、splice、sendfile、setsockopt/getsockopt 等

**章节来源**
- [EpollEventLoopGroup.java:33-189](file://transport-classes-epoll/src/main/java/io/netty/channel/epoll/EpollEventLoopGroup.java#L33-L189)
- [EpollSocketChannel.java:40-189](file://transport-classes-epoll/src/main/java/io/netty/channel/epoll/EpollSocketChannel.java#L40-L189)
- [netty_epoll_native.c:162-823](file://transport-native-epoll/src/main/c/netty_epoll_native.c#L162-L823)
- [netty_epoll_linuxsocket.c:176-876](file://transport-native-epoll/src/main/c/netty_epoll_linuxsocket.c#L176-L876)

## 架构总览
下图展示了从 Java 应用到内核的系统调用路径，以及关键优化点（批量收发、零拷贝、事件轮询优化）。

```mermaid
sequenceDiagram
participant App as "应用代码"
participant ELG as "EpollEventLoopGroup"
participant EL as "EpollEventLoop"
participant CH as "EpollSocketChannel"
participant JNI as "Native/LinuxSocket(JNI)"
participant NATIVE as "netty_epoll_native.c / netty_epoll_linuxsocket.c"
participant KERN as "Linux 内核(epoll/syscalls)"
App->>ELG : 创建线程组/绑定处理器
ELG->>EL : 创建事件循环
EL->>CH : 注册 Channel 与事件
CH->>JNI : 调用 send/recv/connect 等
JNI->>NATIVE : 进入原生方法
NATIVE->>KERN : epoll_ctl/epoll_wait/sendmmsg/recvmmsg/splice/sendfile/setsockopt
KERN-->>NATIVE : 返回结果/数据
NATIVE-->>JNI : 解析结果/填充对象
JNI-->>CH : 返回给 Java 层
CH-->>EL : 触发回调/事件
EL-->>App : 用户 Handler 执行
```

**图表来源**
- [EpollEventLoopGroup.java:120-189](file://transport-classes-epoll/src/main/java/io/netty/channel/epoll/EpollEventLoopGroup.java#L120-L189)
- [EpollSocketChannel.java:134-189](file://transport-classes-epoll/src/main/java/io/netty/channel/epoll/EpollSocketChannel.java#L134-L189)
- [netty_epoll_native.c:224-426](file://transport-native-epoll/src/main/c/netty_epoll_native.c#L224-L426)
- [netty_epoll_linuxsocket.c:786-823](file://transport-native-epoll/src/main/c/netty_epoll_linuxsocket.c#L786-L823)

## 详细组件分析

### EpollEventLoopGroup 线程模型与事件循环
- 线程模型：继承自 MultiThreadIoEventLoopGroup，内部通过 EpollIoHandler.newFactory(...) 创建 EpollEventLoop；每个 EpollEventLoop 绑定一个线程，负责该线程上所有 Channel 的事件循环
- 事件循环：EpollEventLoop 驱动 epoll_wait/epoll_pwait2，结合 eventfd/timerfd 实现精确唤醒与忙轮询优化
- 选择策略：默认使用 DefaultSelectStrategyFactory，可替换为自定义 SelectStrategyFactory 以调整 epoll_wait 行为

```mermaid
classDiagram
class EpollEventLoopGroup {
+newChild(executor, factory, args)
+构造器重载...
}
class MultiThreadIoEventLoopGroup
class EpollIoHandler {
+newFactory(maxEventsAtOnce, selectStrategyFactory)
}
class EpollEventLoop {
+run()
+wakeup()
}
EpollEventLoopGroup --|> MultiThreadIoEventLoopGroup
EpollEventLoopGroup --> EpollIoHandler : "创建"
EpollEventLoopGroup --> EpollEventLoop : "newChild()"
```

**图表来源**
- [EpollEventLoopGroup.java:33-189](file://transport-classes-epoll/src/main/java/io/netty/channel/epoll/EpollEventLoopGroup.java#L33-L189)

**章节来源**
- [EpollEventLoopGroup.java:33-189](file://transport-classes-epoll/src/main/java/io/netty/channel/epoll/EpollEventLoopGroup.java#L33-L189)

### EpollSocketChannel 实现原理与零拷贝
- 连接与 Fast Open：当支持 TCP_FASTOPEN_CLIENT 且开启 connect 模式时，doConnect0 会尝试发送初始数据，若成功则走 fast-open 路径，否则回退到普通异步连接
- 关闭与 SO_LINGER：prepareToClose 中移除 fast-open 数据并处理 SO_LINGER，避免事件循环自旋
- 零拷贝路径：
  - sendfile：通过 LinuxSocket.sendFile 直接调用内核 sendfile(fd, srcFd, offset, len)，减少用户态拷贝
  - splice：通过 Native.splice0 调用 splice(fd, offIn, fdOut, offOut, len, flags)，用于管道/套接字间高效数据传输
  - UDP 分段：sendmmsg/recvmmsg 配合 UDP_SEGMENT/UDP_GRO，提升 UDP 吞吐

```mermaid
flowchart TD
Start(["doConnect0"]) --> CheckFO{"是否支持 TCP_FASTOPEN_CONNECT?"}
CheckFO --> |是| TrySend["尝试发送初始数据"]
TrySend --> SentOK{"是否发送成功?"}
SentOK --> |是| FOPath["fast-open 路径"]
SentOK --> |否| NormalConnect["普通异步连接"]
CheckFO --> |否| NormalConnect
FOPath --> End(["完成"])
NormalConnect --> End
```

**图表来源**
- [EpollSocketChannel.java:134-189](file://transport-classes-epoll/src/main/java/io/netty/channel/epoll/EpollSocketChannel.java#L134-L189)

**章节来源**
- [EpollSocketChannel.java:134-189](file://transport-classes-epoll/src/main/java/io/netty/channel/epoll/EpollSocketChannel.java#L134-L189)
- [netty_epoll_linuxsocket.c:786-823](file://transport-native-epoll/src/main/c/netty_epoll_linuxsocket.c#L786-L823)
- [netty_epoll_native.c:752-770](file://transport-native-epoll/src/main/c/netty_epoll_native.c#L752-L770)

### JNI 接口与原生内存管理
- 事件监听与等待：
  - epollCreate/epollWait/epollBusyWait0：封装 epoll_create/epoll_wait，支持非阻塞检查与忙轮询
  - epoll_pwait2：在可用时使用 epoll_pwait2 减少 syscall 开销
- 定时器与唤醒：
  - eventFd/timerFd：eventfd/timerfd 用于精确唤醒与超时控制
  - epollWait0：根据阈值与 timerfd_settime 优化 syscall 次数
- 批量收发：
  - sendmmsg0/recvmmsg0：直接调用 SYS_sendmmsg/SYS_recvmmsg，避免 GLIBC 版本依赖
  - recvmsg0：读取单条消息并填充地址与控制信息
- 套接字选项与 MD5：
  - setsockopt/getsockopt：TTL、IP_MULTICAST_*、TCP_CORK/QUICKACK/DEFER_ACCEPT、KEEPALIVE、USER_TIMEOUT、IP_FREEBIND/TRANSPARENT、UDP_GRO 等
  - TCP_MD5SIG：设置对端 IP 的 MD5 密钥
- 零拷贝：
  - splice0：内核级管道/套接字数据搬运
  - sendFile：内核级文件到套接字的数据搬运

```mermaid
flowchart TD
A["Java 调用"] --> B["JNI 方法"]
B --> C{"功能分类"}
C --> |事件循环| D["epollCreate/epollWait/epollBusyWait0"]
C --> |定时/唤醒| E["eventFd/timerFd"]
C --> |批量收发| F["sendmmsg0/recvmmsg0/recvmsg0"]
C --> |套接字选项| G["setsockopt/getsockopt"]
C --> |零拷贝| H["splice0/sendFile"]
D --> I["内核 epoll"]
E --> I
F --> I
G --> I
H --> I
```

**图表来源**
- [netty_epoll_native.c:162-823](file://transport-native-epoll/src/main/c/netty_epoll_native.c#L162-L823)
- [netty_epoll_linuxsocket.c:176-876](file://transport-native-epoll/src/main/c/netty_epoll_linuxsocket.c#L176-L876)

**章节来源**
- [netty_epoll_native.c:162-823](file://transport-native-epoll/src/main/c/netty_epoll_native.c#L162-L823)
- [netty_epoll_linuxsocket.c:176-876](file://transport-native-epoll/src/main/c/netty_epoll_linuxsocket.c#L176-L876)

### 与 NIO 传输的差异与优势
- 差异：
  - NIO 基于 JDK 的 Selector/NIO API，跨平台但存在更多 JVM 层开销
  - Epoll 直接调用内核 epoll，减少拷贝与上下文切换，适合高并发场景
- 优势：
  - 批量收发（sendmmsg/recvmmsg）降低 syscall 次数
  - 零拷贝（splice/sendfile）减少用户态拷贝
  - 精细的 epoll_wait 优化（epoll_pwait2、timerfd）降低延迟

[本节为概念性说明，不直接分析具体文件]

## 依赖关系分析
- Maven Profile 与构建：
  - linux/linux-aarch64/linux-riscv64 profile 分别处理不同架构的交叉编译与产物打包
  - 依赖 netty-transport-native-unix-common 静态库与头文件，通过 hawtjni-maven-plugin 生成共享库
  - maven-bundle-plugin 生成 OSGi Bundle 清单，maven-jar-plugin 打包 native 库与 fallback jar

```mermaid
graph LR
P["pom.xml profiles"] --> U["unix-common 静态库/头文件"]
P --> H["hawtjni-maven-plugin"]
H --> S["共享库 libnetty_transport_native_epoll_*.so"]
P --> B["maven-bundle-plugin"]
P --> J["maven-jar-plugin"]
S --> R["运行时加载"]
```

**图表来源**
- [transport-native-epoll/pom.xml:114-240](file://transport-native-epoll/pom.xml#L114-L240)
- [transport-native-epoll/pom.xml:241-413](file://transport-native-epoll/pom.xml#L241-L413)
- [transport-native-epoll/pom.xml:414-592](file://transport-native-epoll/pom.xml#L414-L592)

**章节来源**
- [transport-native-epoll/pom.xml:114-240](file://transport-native-epoll/pom.xml#L114-L240)
- [transport-native-epoll/pom.xml:241-413](file://transport-native-epoll/pom.xml#L241-L413)
- [transport-native-epoll/pom.xml:414-592](file://transport-native-epoll/pom.xml#L414-L592)

## 性能考量
- 事件循环优化：
  - epoll_pwait2：在可用时直接使用 itimerspec，减少额外 syscall
  - epollWait0：根据 millisThreshold 与 tvSec/tvNsec 决定使用 epoll_wait 或 timerfd_settime，平衡精度与开销
- 批量收发：
  - sendmmsg/recvmmsg：一次 syscall 处理多条消息，显著降低系统调用开销
- 零拷贝：
  - splice/sendfile：内核态数据搬运，避免用户态拷贝
- 套接字选项：
  - TCP_CORK/TCP_QUICKACK/TCP_DEFER_ACCEPT：优化小包与确认策略
  - TCP_NOTSENT_LOWAT：控制发送队列水位，避免拥塞
  - UDP_GRO/UDP_SEGMENT：聚合/分段优化 UDP 吞吐
- 忙轮询：
  - epollBusyWait0：在高负载下使用 CPU pause/isb 提示，降低空转功耗

[本节为通用指导，不直接分析具体文件]

## 故障排查指南
- 常见错误与定位：
  - epoll_create/epoll_ctl 失败：检查权限与内核支持，查看 errno 并通过 netty_unix_errors 抛出 ChannelException
  - eventfd/timerfd 读写异常：确保先读后写，处理 EAGAIN 重试逻辑
  - sendmmsg/recvmmsg 不支持：通过 isSupportingSendmmsg/isSupportingRecvmmsg 检测，必要时回退
  - sendfile/splice 失败：检查源/目标 fd 类型与偏移参数
- 调试建议：
  - 启用 -Xcheck:jni 并在测试中强制校验 JNI 调用
  - 使用 tcpInfo 获取 TCP 状态与统计，辅助诊断拥塞与重传问题
  - 监控 epoll_wait 耗时与唤醒频率，评估是否需要调整 SelectStrategy

**章节来源**
- [netty_epoll_native.c:162-426](file://transport-native-epoll/src/main/c/netty_epoll_native.c#L162-L426)
- [netty_epoll_linuxsocket.c:786-823](file://transport-native-epoll/src/main/c/netty_epoll_linuxsocket.c#L786-L823)
- [EpollSocketChannel.java:88-107](file://transport-classes-epoll/src/main/java/io/netty/channel/epoll/EpollSocketChannel.java#L88-L107)

## 结论
Netty 的 epoll 传输通过 JNI 与原生层深度集成 Linux 内核能力，实现了高性能的网络 I/O。其核心优势在于：
- 低延迟的事件循环与精确唤醒
- 批量收发与零拷贝减少系统调用与内存拷贝
- 丰富的套接字选项与内核特性支持
在实际部署中，需关注环境兼容性、构建配置与性能调优，以获得最佳效果。

[本节为总结性内容，不直接分析具体文件]

## 附录

### 环境要求与编译配置
- 系统要求：
  - Linux 平台，具备 epoll、eventfd、timerfd、sendmmsg/recvmmsg、splice、sendfile 等系统调用
  - JDK 8+（io_uring 需要 JDK 9+，但与 epoll 无关）
- 构建配置：
  - 使用 Maven 的 linux/linux-aarch64/linux-riscv64 profile 进行交叉编译
  - 依赖 netty-transport-native-unix-common 静态库与头文件
  - hawtjni-maven-plugin 生成共享库，maven-bundle-plugin 生成 OSGi 清单，maven-jar-plugin 打包产物

**章节来源**
- [README.md:17-39](file://README.md#L17-L39)
- [transport-native-epoll/pom.xml:114-240](file://transport-native-epoll/pom.xml#L114-L240)
- [transport-native-epoll/pom.xml:241-413](file://transport-native-epoll/pom.xml#L241-L413)
- [transport-native-epoll/pom.xml:414-592](file://transport-native-epoll/pom.xml#L414-L592)

### 使用示例与部署注意事项
- 使用方式：
  - 通过 EpollEventLoopGroup 创建线程组，配合 Bootstrap/ServerBootstrap 绑定 Channel
  - 在 Handler 中使用 writeAndFlush、read 等 API，底层自动走 epoll 路径
- 部署注意：
  - 确保运行环境与构建环境的 GLIBC 兼容（发布流程限制）
  - 在容器或受限环境中确认系统调用可用性
  - 合理设置线程数与 SelectStrategy，避免忙轮询导致 CPU 占用过高

[本节为通用指导，不直接分析具体文件]