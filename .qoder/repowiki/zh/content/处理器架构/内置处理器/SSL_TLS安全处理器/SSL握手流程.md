# SSL握手流程

<cite>
**本文档引用的文件**
- [SslHandler.java](file://handler/src/main/java/io/netty/handler/ssl/SslHandler.java)
- [SslContext.java](file://handler/src/main/java/io/netty/handler/ssl/SslContext.java)
- [SslHandshakeCompletionEvent.java](file://handler/src/main/java/io/netty/handler/ssl/SslHandshakeCompletionEvent.java)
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

## 简介
本文聚焦 Netty 中 SSL/TLS 握手流程的实现与使用，围绕 SslHandler 的状态机、事件回调、配置项以及常见失败原因展开。内容覆盖：
- TLS 握手阶段（ClientHello、ServerHello、证书交换、密钥协商）在 Netty 中的处理路径
- SslHandler 的握手状态转换（开始、进行中、完成、失败）
- 回调机制与事件通知（handshakeComplete、userEventTriggered 等）
- 握手配置选项（协议版本、密码套件、会话复用）
- 握手失败的常见原因与排查方法
- 性能优化建议

## 项目结构
SSL/TLS 相关能力集中在 handler 模块的 ssl 包中，关键类包括：
- SslContext：SSL 上下文工厂，负责创建 SSLEngine 和 SslHandler，承载协议、密码套件、证书、会话复用等配置
- SslHandler：基于 ByteToMessageDecoder 的处理器，封装 SSLEngine 的 wrap/unwrap 调用，管理握手状态机、任务调度、缓冲与 flush 策略
- SslHandshakeCompletionEvent：握手完成事件，用于通过 userEventTriggered 通知上层

```mermaid
graph TB
subgraph "Netty Handler 层"
A["SslHandler<br/>握手状态机/数据编解码"]
B["SslContext<br/>SSL 上下文/引擎工厂"]
C["SslHandshakeCompletionEvent<br/>握手完成事件"]
end
subgraph "JDK/OpenSSL 实现"
D["SSLEngine<br/>握手/加解密核心"]
E["SSLSession<br/>会话/协议/套件信息"]
end
B --> D
A --> D
A --> C
D --> E
```

图表来源
- [SslHandler.java:172-208](file://handler/src/main/java/io/netty/handler/ssl/SslHandler.java#L172-L208)
- [SslContext.java:101-176](file://handler/src/main/java/io/netty/handler/ssl/SslContext.java#L101-L176)
- [SslHandshakeCompletionEvent.java:19-39](file://handler/src/main/java/io/netty/handler/ssl/SslHandshakeCompletionEvent.java#L19-L39)

章节来源
- [SslHandler.java:172-208](file://handler/src/main/java/io/netty/handler/ssl/SslHandler.java#L172-L208)
- [SslContext.java:101-176](file://handler/src/main/java/io/netty/handler/ssl/SslContext.java#L101-L176)
- [SslHandshakeCompletionEvent.java:19-39](file://handler/src/main/java/io/netty/handler/ssl/SslHandshakeCompletionEvent.java#L19-L39)

## 核心组件
- SslContext
  - 提供服务器/客户端上下文构建入口，支持 JDK 与 OpenSSL 两种后端
  - 可配置：协议版本、密码套件、ALPN/NPN、会话缓存大小与超时、OCSP、端点校验算法等
  - 内部维护 ResumptionController 以支持会话复用
- SslHandler
  - 继承 ByteToMessageDecoder，实现 ChannelOutboundHandler
  - 管理握手状态位（如 STATE_HANDSHAKE_STARTED、STATE_FLUSHED_BEFORE_HANDSHAKE、STATE_NEEDS_FLUSH 等）
  - 协调 wrap/unwrap 循环、委托任务执行、close_notify 发送、超时控制
  - 触发用户事件：SslHandshakeCompletionEvent（成功或失败）、SslCloseCompletionEvent
- SslHandshakeCompletionEvent
  - 握手完成事件，包含 SUCCESS 单例或带 cause 的失败事件

章节来源
- [SslContext.java:101-176](file://handler/src/main/java/io/netty/handler/ssl/SslContext.java#L101-L176)
- [SslHandler.java:172-208](file://handler/src/main/java/io/netty/handler/ssl/SslHandler.java#L172-L208)
- [SslHandshakeCompletionEvent.java:19-39](file://handler/src/main/java/io/netty/handler/ssl/SslHandshakeCompletionEvent.java#L19-L39)

## 架构总览
下图展示一次典型 TLS 握手在 Netty 中的端到端流程：从连接建立、握手启动、消息收发、到握手完成或失败的事件通知。

```mermaid
sequenceDiagram
participant App as "应用代码"
participant Pipeline as "ChannelPipeline"
participant SH as "SslHandler"
participant SE as "SSLEngine"
participant Net as "网络传输"
App->>Pipeline : 连接建立/写入数据
Pipeline->>SH : channelRead/write/flush
SH->>SE : beginHandshake()/wrap()/unwrap()
SE-->>SH : HandshakeStatus(NEED_WRAP/NEED_UNWRAP/NEED_TASK/FINISHED)
SH->>Net : 写出握手记录(ClientHello/ServerHello/Certificate/KeyExchange等)
Net-->>SH : 对端握手记录
SH->>SE : unwrap()
SE-->>SH : FINISHED/NOT_HANDSHAKING
SH->>App : userEventTriggered(SslHandshakeCompletionEvent.SUCCESS)
```

图表来源
- [SslHandler.java:858-916](file://handler/src/main/java/io/netty/handler/ssl/SslHandler.java#L858-L916)
- [SslHandler.java:1755-1881](file://handler/src/main/java/io/netty/handler/ssl/SslHandler.java#L1755-L1881)
- [SslHandler.java:2262-2296](file://handler/src/main/java/io/netty/handler/ssl/SslHandler.java#L2262-L2296)

## 详细组件分析

### SslHandler 握手状态机与流程
- 握手启动
  - 当 Channel 激活且处于客户端模式时，自动发起握手；或通过 flush/write 触发 wrap 循环
  - 设置 STATE_HANDSHAKE_STARTED 标志，并可能设置 STATE_FLUSHED_BEFORE_HANDSHAKE
- 握手进行中
  - 根据 SSLEngineResult.HandshakeStatus 推进：
    - NEED_WRAP：继续 wrap，必要时产出握手记录
    - NEED_UNWRAP：需要更多入站数据，必要时触发 readIfNeeded
    - NEED_TASK：执行委托任务（如异步 I/O），通过 runDelegatedTasks 调度
    - FINISHED/NOT_HANDSHAKING：标记握手成功，触发事件
- 握手完成
  - setHandshakeSuccess 会：
    - 尝试完成 handshakePromise
    - 触发 userEventTriggered(SslHandshakeCompletionEvent.SUCCESS)
    - 若之前有读暂停，恢复 autoRead 行为
- 握手失败
  - setHandshakeFailure 会：
    - 关闭 outbound/inbound（视情况）
    - 完成 handshakePromise 为失败
    - 触发 SslHandshakeCompletionEvent(cause)
    - 清理待处理写队列与 close_notify 延迟 promise

```mermaid
flowchart TD
Start(["进入 SslHandler"]) --> CheckMode{"是否客户端模式?"}
CheckMode --> |是| BeginHS["启动握手<br/>设置 STATE_HANDSHAKE_STARTED"]
CheckMode --> |否| WaitData["等待入站数据"]
BeginHS --> LoopWrap["wrap 循环"]
WaitData --> Decode["decode/unwrap 循环"]
LoopWrap --> Status{"HandshakeStatus"}
Decode --> Status
Status --> |NEED_WRAP| DoWrap["继续 wrap"]
Status --> |NEED_UNWRAP| NeedUnwrap["readIfNeeded 获取数据"]
Status --> |NEED_TASK| RunTask["runDelegatedTasks 执行任务"]
Status --> |FINISHED/NOT_HANDSHAKING| Success["setHandshakeSuccess()<br/>触发 SUCCESS 事件"]
Status --> |异常/错误| Fail["setHandshakeFailure()<br/>触发 FAILURE 事件"]
DoWrap --> LoopWrap
NeedUnwrap --> Decode
RunTask --> Decode
Success --> End(["结束/业务数据读写"])
Fail --> End
```

图表来源
- [SslHandler.java:858-916](file://handler/src/main/java/io/netty/handler/ssl/SslHandler.java#L858-L916)
- [SslHandler.java:1755-1881](file://handler/src/main/java/io/netty/handler/ssl/SslHandler.java#L1755-L1881)
- [SslHandler.java:2262-2296](file://handler/src/main/java/io/netty/handler/ssl/SslHandler.java#L2262-L2296)
- [SslHandler.java:2301-2339](file://handler/src/main/java/io/netty/handler/ssl/SslHandler.java#L2301-L2339)

章节来源
- [SslHandler.java:858-916](file://handler/src/main/java/io/netty/handler/ssl/SslHandler.java#L858-L916)
- [SslHandler.java:1755-1881](file://handler/src/main/java/io/netty/handler/ssl/SslHandler.java#L1755-L1881)
- [SslHandler.java:2262-2296](file://handler/src/main/java/io/netty/handler/ssl/SslHandler.java#L2262-L2296)
- [SslHandler.java:2301-2339](file://handler/src/main/java/io/netty/handler/ssl/SslHandler.java#L2301-L2339)

### 回调机制与事件通知
- 握手完成事件
  - 成功：ctx.fireUserEventTriggered(SslHandshakeCompletionEvent.SUCCESS)
  - 失败：ctx.fireUserEventTriggered(new SslHandshakeCompletionEvent(cause))
- 关闭完成事件
  - 成功：ctx.fireUserEventTriggered(SslCloseCompletionEvent.SUCCESS)
  - 失败：ctx.fireUserEventTriggered(new SslCloseCompletionEvent(cause))
- 应用侧监听
  - 通过 ChannelInboundHandler.userEventTriggered(ctx, event) 捕获上述事件
  - 也可通过 handshakeFuture().addListener(...) 监听握手 Future

章节来源
- [SslHandler.java:2262-2296](file://handler/src/main/java/io/netty/handler/ssl/SslHandler.java#L2262-L2296)
- [SslHandler.java:2371-2381](file://handler/src/main/java/io/netty/handler/ssl/SslHandler.java#L2371-L2381)
- [SslHandshakeCompletionEvent.java:19-39](file://handler/src/main/java/io/netty/handler/ssl/SslHandshakeCompletionEvent.java#L19-L39)

### 握手配置选项
- 协议版本选择
  - 通过 SslContext 构建器设置支持的 TLS 版本（例如 TLSv1.2/TLSv1.3）
- 密码套件配置
  - 通过 CipherSuiteFilter 或显式列表指定优先顺序
- 会话复用
  - 服务端/客户端会话缓存大小与超时可通过 SslContext 配置
  - 内部使用 ResumptionController 进行会话验证与复用
- ALPN/NPN
  - ApplicationProtocolConfig 配置应用层协议协商
- OCSP
  - 仅在 OpenSSL 后端可用
- 端点校验算法
  - 默认启用 HTTPS 主机名校验，可通过系统属性切换为 LDAP 或关闭

章节来源
- [SslContext.java:101-176](file://handler/src/main/java/io/netty/handler/ssl/SslContext.java#L101-L176)
- [SslContext.java:498-547](file://handler/src/main/java/io/netty/handler/ssl/SslContext.java#L498-L547)

### 握手失败常见原因与排查
- 非 SSL 记录
  - 入站数据不是 TLS 记录时抛出 NotSslRecordException，并触发握手失败事件
- 传输层写入失败
  - 控制帧写入失败将导致通道关闭并触发失败事件
- 资源释放与 pending 写
  - 失败时会清理 pendingUnencryptedWrites 与 deferredCloseNotifyPromise，避免内存泄漏
- 忽略特定 IO 异常
  - ignoreException 会忽略 close_notify 后常见的 connection reset/broken pipe

章节来源
- [SslHandler.java:1611-1661](file://handler/src/main/java/io/netty/handler/ssl/SslHandler.java#L1611-L1661)
- [SslHandler.java:2341-2354](file://handler/src/main/java/io/netty/handler/ssl/SslHandler.java#L2341-L2354)
- [SslHandler.java:2356-2369](file://handler/src/main/java/io/netty/handler/ssl/SslHandler.java#L2356-L2369)
- [SslHandler.java:1475-1567](file://handler/src/main/java/io/netty/handler/ssl/SslHandler.java#L1475-L1567)

## 依赖关系分析
- SslHandler 依赖 SSLEngine 完成实际的握手与加解密
- SslContext 作为工厂，依据 Provider（JDK/OpenSSL）创建具体实现
- SslHandshakeCompletionEvent 作为事件载体，由 SslHandler 触发

```mermaid
classDiagram
class SslContext {
+newServerContext(...)
+newClientContext(...)
+defaultServerProvider()
+defaultClientProvider()
}
class SslHandler {
+write()
+flush()
+channelRead()
+handshakeFuture()
+closeOutbound()
-wrap()
-unwrap()
-setHandshakeSuccess()
-setHandshakeFailure()
}
class SslHandshakeCompletionEvent {
+SUCCESS
}
class SSLEngine {
+wrap()
+unwrap()
+getDelegatedTask()
+getHandshakeStatus()
}
SslContext --> SSLEngine : "创建/持有"
SslHandler --> SSLEngine : "调用"
SslHandler --> SslHandshakeCompletionEvent : "触发事件"
```

图表来源
- [SslContext.java:101-176](file://handler/src/main/java/io/netty/handler/ssl/SslContext.java#L101-L176)
- [SslHandler.java:172-208](file://handler/src/main/java/io/netty/handler/ssl/SslHandler.java#L172-L208)
- [SslHandshakeCompletionEvent.java:19-39](file://handler/src/main/java/io/netty/handler/ssl/SslHandshakeCompletionEvent.java#L19-L39)

章节来源
- [SslContext.java:101-176](file://handler/src/main/java/io/netty/handler/ssl/SslContext.java#L101-L176)
- [SslHandler.java:172-208](file://handler/src/main/java/io/netty/handler/ssl/SslHandler.java#L172-L208)
- [SslHandshakeCompletionEvent.java:19-39](file://handler/src/main/java/io/netty/handler/ssl/SslHandshakeCompletionEvent.java#L19-L39)

## 性能考量
- 缓冲区与分片
  - wrapDataSize 控制每次传给 SSLEngine.wrap 的数据量，有助于减少开销并匹配底层 TCP 帧大小
- 批量加密
  - 大数据量时按 MAX_PLAINTEXT_LENGTH 切分，减少分配与提升吞吐
- 写缓冲高水位
  - 当待写加密数据超过高水位时暂停 wrap，降低内存占用
- 任务调度
  - 委托任务在独立 Executor 上执行，避免阻塞 EventLoop；完成后恢复 decode/wrap 流程
- 已知问题
  - JDK 全 GC 期间可能出现 IO 线程阻塞，可通过调整会话缓存大小与超时缓解

章节来源
- [SslHandler.java:584-606](file://handler/src/main/java/io/netty/handler/ssl/SslHandler.java#L584-L606)
- [SslHandler.java:1064-1163](file://handler/src/main/java/io/netty/handler/ssl/SslHandler.java#L1064-L1163)
- [SslHandler.java:1934-1994](file://handler/src/main/java/io/netty/handler/ssl/SslHandler.java#L1934-L1994)
- [SslHandler.java:153-171](file://handler/src/main/java/io/netty/handler/ssl/SslHandler.java#L153-L171)

## 故障排查指南
- 检查是否为非 SSL 记录
  - 若入站数据不是 TLS 记录，将抛出 NotSslRecordException，需确认上游是否正确插入 SslHandler
- 查看握手失败事件
  - 通过 userEventTriggered 捕获 SslHandshakeCompletionEvent(cause)，定位根因
- 关注传输写入失败
  - 控制帧写入失败会导致通道关闭，检查网络与对端行为
- 清理 pending 写与 close_notify
  - 失败路径会释放 pendingUnencryptedWrites 与 deferredCloseNotifyPromise，确保无内存泄漏
- 忽略无害 IO 异常
  - ignoreException 会吞掉 close_notify 后的 connection reset/broken pipe，无需过度告警

章节来源
- [SslHandler.java:1611-1661](file://handler/src/main/java/io/netty/handler/ssl/SslHandler.java#L1611-L1661)
- [SslHandler.java:2341-2354](file://handler/src/main/java/io/netty/handler/ssl/SslHandler.java#L2341-L2354)
- [SslHandler.java:2356-2369](file://handler/src/main/java/io/netty/handler/ssl/SslHandler.java#L2356-L2369)
- [SslHandler.java:1475-1567](file://handler/src/main/java/io/netty/handler/ssl/SslHandler.java#L1475-L1567)

## 结论
Netty 的 SSL/TLS 握手通过 SslHandler 与 SSLEngine 紧密协作，实现了完整的握手状态机、任务调度、事件通知与资源管理。SslContext 提供了灵活的配置能力，涵盖协议版本、密码套件、会话复用与 ALPN 等。实践中应重点关注握手事件与失败路径，合理配置缓冲区与任务调度，以获得稳定且高性能的 TLS 通信体验。