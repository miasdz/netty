---
kind: error_handling
name: Netty 错误处理体系：异常层次、堆栈优化与 Pipeline 传播
category: error_handling
scope:
    - '**'
source_files:
    - transport/src/main/java/io/netty/channel/ChannelException.java
    - transport/src/main/java/io/netty/channel/ChannelPipelineException.java
    - transport/src/main/java/io/netty/channel/EventLoopException.java
    - transport/src/main/java/io/netty/channel/group/ChannelGroupException.java
    - transport/src/main/java/io/netty/channel/DefaultChannelPipeline.java
    - common/src/main/java/io/netty/util/concurrent/RejectedExecutionHandler.java
    - common/src/main/java/io/netty/util/concurrent/RejectedExecutionHandlers.java
    - codec-http2/src/main/java/io/netty/handler/codec/http2/Http2Exception.java
    - codec-base/src/main/java/io/netty/handler/codec/CodecException.java
    - codec-base/src/main/java/io/netty/handler/codec/DecoderException.java
    - codec-base/src/main/java/io/netty/handler/codec/EncoderException.java
    - codec-base/src/main/java/io/netty/handler/codec/TooLongFrameException.java
---

## 1. 整体方法

Netty 采用「分层 RuntimeException + 协议专用 Checked Exception + Pipeline 事件传播」的混合模式，核心思路是：

- **运行时异常为主**：`ChannelException`（`io.netty.channel`）继承 `RuntimeException`，是所有 I/O 相关异常的根。它通过内部静态工厂 `newStatic(message, clazz, method)` 配合 `ThrowableUtil.unknownStackTrace()` 构造，避免在热点路径上填充完整堆栈。
- **协议层使用 Checked Exception**：HTTP/2 的 `Http2Exception`（`io.netty.handler.codec.http2`）、QUIC 的 `QuicException`（`io.netty.handler.codec.quic`）等继承自 `java.lang.Exception`，携带协议语义（如 `Http2Error`、`ShutdownHint`），由上层显式捕获并转换为 HTTP/2 GOAWAY / RST_STREAM 帧。
- **Pipeline 作为统一出口**：所有未处理的异常最终通过 `DefaultChannelPipeline.fireExceptionCaught(Throwable)` 沿 handler chain 向下游传递，若到达 tail 仍未被消费则记录日志并关闭 channel。
- **拒绝执行策略**：`RejectedExecutionHandler` 接口（`io.netty.util.concurrent`）提供 `reject()`（直接抛 `RejectedExecutionException`）和 `backoff(retries, backoffAmount, unit)`（退避重试）两种默认策略，由 `SingleThreadEventExecutor` 及其子类统一注入。

## 2. 关键文件与包

| 文件 | 职责 |
|---|---|
| `transport/src/main/java/io/netty/channel/ChannelException.java` | I/O 异常根类，含 `StacklessChannelException` 子类和 `newStatic` 工厂 |
| `transport/src/main/java/io/netty/channel/ChannelPipelineException.java` | Pipeline 操作失败时抛出 |
| `transport/src/main/java/io/netty/channel/EventLoopException.java` | EventLoop 相关异常 |
| `transport/src/main/java/io/netty/channel/group/ChannelGroupException.java` | ChannelGroup 操作异常，实现 `Iterable<Map.Entry<Channel, Throwable>>` |
| `transport/src/main/java/io/netty/channel/DefaultChannelPipeline.java` | `fireExceptionCaught` 入口、tail 兜底逻辑 |
| `common/src/main/java/io/netty/util/concurrent/RejectedExecutionHandler.java` | 任务拒绝策略接口 |
| `common/src/main/java/io/netty/util/concurrent/RejectedExecutionHandlers.java` | `reject()` / `backoff(...)` 工厂 |
| `codec-http2/src/main/java/io/netty/handler/codec/http2/Http2Exception.java` | HTTP/2 协议异常，含 `StreamException`、`HeaderListSizeException`、`CompositeStreamException`、`ShutdownHint` |
| `codec-base/src/main/java/io/netty/handler/codec/CodecException.java` | Codec 层异常根（`DecoderException` / `EncoderException` 的父类） |
| `codec-base/src/main/java/io/netty/handler/codec/TooLongFrameException.java` | 超长帧异常基类 |
| `common/src/main/java/io/netty/util/internal/ThrowableUtil.java` | `unknownStackTrace` 工具（供各异常复用） |

## 3. 架构与约定

### 3.1 异常层次

```text
RuntimeException
├── ChannelException          (transport)
│   ├── ChannelPipelineException
│   ├── EventLoopException
│   └── TimeoutException      (handler/timeout)
├── CodecException            (codec-base)
│   ├── DecoderException
│   │   ├── TooLongFrameException
│   │   │   ├── TooLongHttpContentException
│   │   │   ├── TooLongHttpHeaderException
│   │   │   └── TooLongHttpLineException
│   │   └── CorruptedFrameException
│   │       └── InvalidChunkExtensionException
│   └── EncoderException
│       └── CompressionException
└── ...                       (其他业务异常)
```

HTTP/2 与 QUIC 不走此树，而是各自定义 `Http2Exception extends Exception`、`QuicException extends Exception`，并通过 `newStatic(clazz, method)` 工厂复用 `ThrowableUtil` 的无堆栈构造。

### 3.2 无堆栈优化

`ChannelException.newStatic`、`Http2Exception.newStatic`、`SpdyProtocolException.newStatic`、`QpackException.newStatic` 等均采用同一模式：

1. 调用私有构造函数（传入 `shared=true`，内部以 `super(message, cause, false, true)` 抑制堆栈）；
2. 再调用 `ThrowableUtil.unknownStackTrace(exception, clazz, method)` 补回一个精简的 `UnknownCause` 信息。

对应的 `StacklessChannelException`、`StacklessHttp2Exception` 均重写 `fillInStackTrace()` 返回 `this`，注释明确说明目的是「不通过 native 调用填充堆栈，从而避免 ClassLoader 泄漏」。这是 Netty 在高并发下控制内存占用的关键设计。

### 3.3 Pipeline 异常传播

`DefaultChannelPipeline.fireExceptionCaught(Throwable)` 的行为：

- 若当前线程就是 event loop 线程，直接调用 `head.exceptionCaught(head, cause)`；
- 否则通过 `executor.execute(() -> fireExceptionCaught(cause))` 异步调度到 event loop 执行，保证异常处理与 I/O 同线程。
- 若异常到达 pipeline tail 仍未被任何 handler 消费，会打印警告日志并关闭 channel（见 `DefaultChannelPipeline` 中 tail 的 `exceptionCaught` 实现）。

因此，用户代码必须实现自己的 `ChannelInboundHandler.exceptionCaught(ChannelHandlerContext, Throwable)` 来消费异常，否则连接会被静默关闭。

### 3.4 任务拒绝策略

`RejectedExecutionHandler` 是 Netty 对 `java.util.concurrent.RejectedExecutionHandler` 的适配，仅暴露 `rejected(Runnable task, SingleThreadEventExecutor executor)` 一个方法。默认实现 `RejectedExecutionHandlers.reject()` 直接抛 `RejectedExecutionException`；`backoff(...)` 在非 event loop 线程上会循环 `wakeup(false)` + `LockSupport.parkNanos` 重试，最多 `retries` 次，最终仍抛 `RejectedExecutionException`。所有 `EventLoopGroup` 构造器（`NioEventLoopGroup`、`EpollEventLoopGroup`、`KQueueEventLoopGroup` 等）都默认注入 `RejectedExecutionHandlers.reject()`。

## 4. 观察到的约定与约束

- **I/O 异常一律为 `RuntimeException`**：`ChannelException` 及其全部子类均为非受检异常，调用方无需声明或捕获，但应通过 `exceptionCaught` 处理器消费。
- **协议级错误使用 Checked Exception**：HTTP/2、QUIC、SPDY 等协议异常继承 `java.lang.Exception`，强制调用方处理，因为需要决定发送何种协议错误帧（GOAWAY/RST_STREAM）以及是否关闭连接。
- **热点异常走 `newStatic` 工厂**：所有高频抛出的异常都应通过 `XxxException.newStatic(clazz, method)` 而非直接 `new`，以获得无堆栈优化；直接 `new` 会在 `ChannelException` 中触发 `assert shared` 失败。
- **异常必须经 Pipeline 传播**：框架内部通过 `ctx.fireExceptionCaught(...)` 或 `pipeline().fireExceptionCaught(...)` 统一派发，禁止绕过 pipeline 直接抛给调用者（pipeline 外的 I/O 回调除外）。
- **拒绝执行统一由 `RejectedExecutionHandlers` 提供**：新增 `EventLoopGroup` 时应复用 `reject()` 或 `backoff(...)`，不要自行实现丢弃策略。
- **`ChannelGroupException` 需实现 `Iterable<Entry<Channel, Throwable>>`**：该接口约定允许遍历组内每个 channel 的失败原因，属于已实现的契约。

## 5. 适用性判断

本仓库是一个 Java 网络框架，错误处理是其核心关注点之一：定义了完整的异常层次、统一的 Pipeline 传播机制、协议级 Checked Exception 以及高性能的无堆栈异常构造。因此本类别完全适用，且证据充分（多个模块一致的模式）。