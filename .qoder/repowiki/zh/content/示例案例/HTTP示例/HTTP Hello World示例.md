# HTTP Hello World示例

<cite>
**本文档引用的文件**   
- [HttpHelloWorldServer.java](file://example/src/main/java/io/netty/example/http/helloworld/HttpHelloWorldServer.java)
- [HttpHelloWorldServerInitializer.java](file://example/src/main/java/io/netty/example/http/helloworld/HttpHelloWorldServerInitializer.java)
- [HttpHelloWorldServerHandler.java](file://example/src/main/java/io/netty/example/http/helloworld/HttpHelloWorldServerHandler.java)
- [ServerUtil.java](file://example/src/main/java/io/netty/example/util/ServerUtil.java)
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
10. [附录：运行与测试](#附录运行与测试)

## 简介
本文件围绕 Netty 的 HTTP Hello World 示例，系统讲解 HTTP 服务器的启动流程、ChannelPipeline 配置、请求处理器实现等核心概念。重点说明如何使用 HttpServerCodec、HttpRequestDecoder、HttpResponseEncoder 等编解码器，解释 ChannelInitializer 的作用和管道初始化过程，并提供基本的 GET/POST 处理思路（状态码设置、响应头配置、内容类型处理）。最后给出运行与测试该示例的步骤。

## 项目结构
HTTP Hello World 示例位于 example 模块的 http/helloworld 包下，包含三个关键类：
- 服务器入口：负责创建 EventLoopGroup、ServerBootstrap、绑定端口并等待关闭
- 管道初始化器：为每个新连接构建 ChannelPipeline，添加 SSL、HTTP 编解码、压缩、Expect: 100-continue 处理及业务处理器
- 业务处理器：解析 HTTP 请求、构造响应、设置状态码与响应头、处理 Keep-Alive 与连接关闭

```mermaid
graph TB
A["HttpHelloWorldServer<br/>服务器入口"] --> B["HttpHelloWorldServerInitializer<br/>ChannelInitializer"]
B --> C["HttpHelloWorldServerHandler<br/>业务处理器"]
A --> D["ServerUtil<br/>SSL上下文构建"]
```

**图表来源**
- [HttpHelloWorldServer.java:39-62](file://example/src/main/java/io/netty/example/http/helloworld/HttpHelloWorldServer.java#L39-L62)
- [HttpHelloWorldServerInitializer.java:35-45](file://example/src/main/java/io/netty/example/http/helloworld/HttpHelloWorldServerInitializer.java#L35-L45)
- [HttpHelloWorldServerHandler.java:46-72](file://example/src/main/java/io/netty/example/http/helloworld/HttpHelloWorldServerHandler.java#L46-L72)
- [ServerUtil.java:33-44](file://example/src/main/java/io/netty/example/util/ServerUtil.java#L33-L44)

**章节来源**
- [HttpHelloWorldServer.java:1-64](file://example/src/main/java/io/netty/example/http/helloworld/HttpHelloWorldServer.java#L1-L64)
- [HttpHelloWorldServerInitializer.java:1-47](file://example/src/main/java/io/netty/example/http/helloworld/HttpHelloWorldServerInitializer.java#L1-L47)
- [HttpHelloWorldServerHandler.java:1-80](file://example/src/main/java/io/netty/example/http/helloworld/HttpHelloWorldHandler.java#L1-L80)
- [ServerUtil.java:1-46](file://example/src/main/java/io/netty/example/util/ServerUtil.java#L1-L46)

## 核心组件
- 服务器入口（HttpHelloWorldServer）
  - 根据系统属性决定是否启用 SSL 以及监听端口
  - 使用 MultiThreadIoEventLoopGroup 与 NioServerSocketChannel 创建 ServerBootstrap
  - 绑定端口后打印访问地址，并阻塞等待通道关闭
- 管道初始化器（HttpHelloWorldServerInitializer）
  - 继承 ChannelInitializer<SocketChannel>，在 initChannel 中为 SocketChannel 构建 Pipeline
  - 可选地添加 SSL 处理器
  - 添加 HttpServerCodec（内部包含 HttpRequestDecoder 与 HttpResponseEncoder）
  - 添加 HttpContentCompressor 进行响应体压缩
  - 添加 HttpServerExpectContinueHandler 处理 Expect: 100-continue
  - 添加业务处理器 HttpHelloWorldServerHandler
- 业务处理器（HttpHelloWorldServerHandler）
  - 继承 SimpleChannelInboundHandler<HttpObject>，接收 HTTP 对象
  - 当收到 HttpRequest 时，构造 FullHttpResponse，设置状态码、Content-Type、Content-Length
  - 根据请求的 keep-alive 标志设置 Connection 头，并在非 keep-alive 时关闭连接
  - 在 channelReadComplete 中 flush 输出
  - 异常捕获时打印堆栈并关闭通道

**章节来源**
- [HttpHelloWorldServer.java:39-62](file://example/src/main/java/io/netty/example/http/helloworld/HttpHelloWorldServer.java#L39-L62)
- [HttpHelloWorldServerInitializer.java:35-45](file://example/src/main/java/io/netty/example/http/helloworld/HttpHelloWorldServerInitializer.java#L35-L45)
- [HttpHelloWorldServerHandler.java:40-78](file://example/src/main/java/io/netty/example/http/helloworld/HttpHelloWorldServerHandler.java#L40-L78)

## 架构总览
下图展示了从客户端发起请求到服务端返回响应的完整调用链，包括编解码、压缩、业务处理等环节。

```mermaid
sequenceDiagram
participant Client as "客户端"
participant Server as "HttpHelloWorldServer"
participant Init as "HttpHelloWorldServerInitializer"
participant Codec as "HttpServerCodec"
participant Compress as "HttpContentCompressor"
participant Continue as "HttpServerExpectContinueHandler"
participant Handler as "HttpHelloWorldServerHandler"
Client->>Server : TCP 连接建立
Server->>Init : 为新连接初始化 Pipeline
Init->>Codec : 添加 HttpServerCodec(解码/编码)
Init->>Compress : 添加压缩处理器
Init->>Continue : 添加 Expect : 100-continue 处理
Init->>Handler : 添加业务处理器
Client->>Codec : 发送 HTTP 请求字节流
Codec-->>Continue : 解码为 HttpRequest/HttpContent
Continue-->>Handler : 转发 HTTP 对象
Handler->>Handler : 构造 FullHttpResponse(状态码/头/体)
Handler->>Compress : 写入响应(可压缩)
Compress-->>Client : 编码并写出响应字节流
```

**图表来源**
- [HttpHelloWorldServer.java:46-58](file://example/src/main/java/io/netty/example/http/helloworld/HttpHelloWorldServer.java#L46-L58)
- [HttpHelloWorldServerInitializer.java:35-45](file://example/src/main/java/io/netty/example/http/helloworld/HttpHelloWorldServerInitializer.java#L35-L45)
- [HttpHelloWorldServerHandler.java:46-72](file://example/src/main/java/io/netty/example/http/helloworld/HttpHelloWorldServerHandler.java#L46-L72)

## 详细组件分析

### 服务器启动流程（HttpHelloWorldServer）
- 读取系统属性 ssl 决定 SSL 开关；默认端口 8080，若启用 SSL 则默认 8443
- 通过 ServerUtil.buildSslContext() 构建 SslContext（未启用 SSL 时返回 null）
- 创建 MultiThreadIoEventLoopGroup(NioIoHandler.newFactory())
- 使用 ServerBootstrap 配置 SO_BACKLOG、channel 类型、全局 handler（日志）、childHandler（管道初始化器）
- 绑定端口并获取 Channel，打印访问地址，阻塞等待 closeFuture
- 在 finally 中优雅关闭 EventLoopGroup

```mermaid
flowchart TD
Start(["main 入口"]) --> ReadProps["读取系统属性 ssl/port"]
ReadProps --> BuildSSL{"是否启用 SSL?"}
BuildSSL --> |是| MakeCtx["构建 SslContext"]
BuildSSL --> |否| SkipSSL["跳过 SSL"]
MakeCtx --> Bootstrap["创建 ServerBootstrap 并配置参数"]
SkipSSL --> Bootstrap
Bootstrap --> Bind["bind(PORT).sync()"]
Bind --> Print["打印访问地址"]
Print --> Wait["等待 ch.closeFuture()"]
Wait --> Shutdown["finally 中 shutdownGracefully()"]
Shutdown --> End(["结束"])
```

**图表来源**
- [HttpHelloWorldServer.java:39-62](file://example/src/main/java/io/netty/example/http/helloworld/HttpHelloWorldServer.java#L39-L62)
- [ServerUtil.java:33-44](file://example/src/main/java/io/netty/example/util/ServerUtil.java#L33-L44)

**章节来源**
- [HttpHelloWorldServer.java:39-62](file://example/src/main/java/io/netty/example/http/helloworld/HttpHelloWorldServer.java#L39-L62)
- [ServerUtil.java:33-44](file://example/src/main/java/io/netty/example/util/ServerUtil.java#L33-L44)

### ChannelPipeline 配置（HttpHelloWorldServerInitializer）
- 继承 ChannelInitializer<SocketChannel>，在 initChannel 中为每个新连接构建 Pipeline
- 如果存在 SslContext，先添加 SSL 处理器
- 添加 HttpServerCodec（同时提供解码与编码能力）
- 添加 HttpContentCompressor（对响应体进行压缩）
- 添加 HttpServerExpectContinueHandler（处理 Expect: 100-continue）
- 添加业务处理器 HttpHelloWorldServerHandler

```mermaid
classDiagram
class HttpHelloWorldServerInitializer {
+initChannel(SocketChannel ch) void
-sslCtx : SslContext
}
class HttpHelloWorldServerHandler {
+channelRead0(ctx, msg) void
+channelReadComplete(ctx) void
+exceptionCaught(ctx, cause) void
}
HttpHelloWorldServerInitializer --> HttpHelloWorldServerHandler : "添加到 Pipeline"
```

**图表来源**
- [HttpHelloWorldServerInitializer.java:35-45](file://example/src/main/java/io/netty/example/http/helloworld/HttpHelloWorldServerInitializer.java#L35-L45)
- [HttpHelloWorldServerHandler.java:40-78](file://example/src/main/java/io/netty/example/http/helloworld/HttpHelloWorldServerHandler.java#L40-L78)

**章节来源**
- [HttpHelloWorldServerInitializer.java:35-45](file://example/src/main/java/io/netty/example/http/helloworld/HttpHelloWorldServerInitializer.java#L35-L45)

### 请求处理器实现（HttpHelloWorldServerHandler）
- 继承 SimpleChannelInboundHandler<HttpObject>，用于接收 HTTP 对象
- 当消息为 HttpRequest 时：
  - 判断 keep-alive 标志
  - 构造 DefaultFullHttpResponse，设置协议版本、状态码 OK、响应体
  - 设置 Content-Type 为 text/plain，设置 Content-Length 为响应体长度
  - 根据 keep-alive 设置 Connection 头（KEEP_ALIVE 或 CLOSE）
  - 写入响应，若非 keep-alive，则在写完成后关闭连接
- channelReadComplete 中 flush 输出
- exceptionCaught 中打印异常并关闭通道

```mermaid
flowchart TD
Enter(["channelRead0 进入"]) --> CheckType{"是否为 HttpRequest?"}
CheckType --> |否| Exit(["退出"])
CheckType --> |是| BuildResp["构造 FullHttpResponse(OK, 内容)"]
BuildResp --> SetHeaders["设置 Content-Type / Content-Length"]
SetHeaders --> KeepAlive{"keep-alive?"}
KeepAlive --> |是| SetKeepAlive["设置 Connection=KEEP_ALIVE"]
KeepAlive --> |否| SetClose["设置 Connection=CLOSE"]
SetKeepAlive --> Write["ctx.write(response)"]
SetClose --> Write
Write --> MaybeClose{"是否 keep-alive?"}
MaybeClose --> |否| CloseConn["添加 CLOSE 监听"]
MaybeClose --> |是| Done(["完成"])
CloseConn --> Done
```

**图表来源**
- [HttpHelloWorldServerHandler.java:46-72](file://example/src/main/java/io/netty/example/http/helloworld/HttpHelloWorldServerHandler.java#L46-L72)

**章节来源**
- [HttpHelloWorldServerHandler.java:40-78](file://example/src/main/java/io/netty/example/http/helloworld/HttpHelloWorldServerHandler.java#L40-L78)

### 编解码器与相关组件
- HttpServerCodec：同时提供 HttpRequestDecoder 与 HttpResponseEncoder，将字节流与 HTTP 对象互相转换
- HttpContentCompressor：对响应体进行压缩（如 gzip），提升传输效率
- HttpServerExpectContinueHandler：处理 Expect: 100-continue 语义，避免大请求体被不必要地发送

**章节来源**
- [HttpHelloWorldServerInitializer.java:35-45](file://example/src/main/java/io/netty/example/http/helloworld/HttpHelloWorldServerInitializer.java#L35-L45)

## 依赖关系分析
- HttpHelloWorldServer 依赖：
  - ServerUtil：构建 SslContext
  - ServerBootstrap、NioServerSocketChannel、MultiThreadIoEventLoopGroup：网络与线程模型
  - LoggingHandler：日志记录
  - HttpHelloWorldServerInitializer：管道初始化
- HttpHelloWorldServerInitializer 依赖：
  - SslContext：可选的 TLS 加密
  - HttpServerCodec、HttpContentCompressor、HttpServerExpectContinueHandler：HTTP 协议处理
  - HttpHelloWorldServerHandler：业务逻辑
- HttpHelloWorldServerHandler 依赖：
  - HttpObject、HttpRequest、FullHttpResponse、HttpUtil：HTTP 对象与工具
  - Unpooled：内存缓冲
  - ChannelFutureListener：异步写操作回调

```mermaid
graph LR
Server["HttpHelloWorldServer"] --> Util["ServerUtil"]
Server --> Init["HttpHelloWorldServerInitializer"]
Init --> Codec["HttpServerCodec"]
Init --> Compress["HttpContentCompressor"]
Init --> Continue["HttpServerExpectContinueHandler"]
Init --> Handler["HttpHelloWorldServerHandler"]
```

**图表来源**
- [HttpHelloWorldServer.java:39-62](file://example/src/main/java/io/netty/example/http/helloworld/HttpHelloWorldServer.java#L39-L62)
- [HttpHelloWorldServerInitializer.java:35-45](file://example/src/main/java/io/netty/example/http/helloworld/HttpHelloWorldServerInitializer.java#L35-L45)
- [HttpHelloWorldServerHandler.java:40-78](file://example/src/main/java/io/netty/example/http/helloworld/HttpHelloWorldServerHandler.java#L40-L78)
- [ServerUtil.java:33-44](file://example/src/main/java/io/netty/example/util/ServerUtil.java#L33-L44)

**章节来源**
- [HttpHelloWorldServer.java:39-62](file://example/src/main/java/io/netty/example/http/helloworld/HttpHelloWorldServer.java#L39-L62)
- [HttpHelloWorldServerInitializer.java:35-45](file://example/src/main/java/io/netty/example/http/helloworld/HttpHelloWorldServerInitializer.java#L35-L45)
- [HttpHelloWorldServerHandler.java:40-78](file://example/src/main/java/io/netty/example/http/helloworld/HttpHelloWorldServerHandler.java#L40-L78)
- [ServerUtil.java:33-44](file://example/src/main/java/io/netty/example/util/ServerUtil.java#L33-L44)

## 性能考量
- 使用 HttpContentCompressor 可减少响应体大小，降低带宽占用，但会增加 CPU 开销。可根据负载与硬件资源权衡是否启用。
- Keep-Alive 减少握手与连接建立开销，适合短小频繁请求场景。
- 合理设置 SO_BACKLOG 以应对突发连接数。
- 使用 NIO 事件循环模型，避免阻塞 I/O，提高并发处理能力。

[本节为通用指导，不直接分析具体文件]

## 故障排查指南
- 常见异常：
  - 端口占用：检查端口是否被其他进程占用，或修改端口号
  - SSL 证书问题：确认是否启用 SSL 且证书有效
  - 连接过早关闭：检查 keep-alive 与 Connection 头设置是否正确
- 调试建议：
  - 开启 LoggingHandler 查看入站出站数据
  - 在 exceptionCaught 中打印堆栈定位问题
  - 使用浏览器或 curl 验证响应头与状态码

**章节来源**
- [HttpHelloWorldServerHandler.java:74-78](file://example/src/main/java/io/netty/example/http/helloworld/HttpHelloWorldServerHandler.java#L74-L78)
- [HttpHelloWorldServer.java:46-58](file://example/src/main/java/io/netty/example/http/helloworld/HttpHelloWorldServer.java#L46-L58)

## 结论
本示例清晰展示了 Netty HTTP 服务器的基本搭建方式：通过 ServerBootstrap 配置线程模型与通道类型，使用 ChannelInitializer 构建 Pipeline，借助 HttpServerCodec 完成 HTTP 编解码，配合压缩与 Expect: 100-continue 处理，最终由业务处理器生成响应并管理连接生命周期。掌握这些核心概念后，可扩展为更复杂的 HTTP 服务。

[本节为总结性内容，不直接分析具体文件]

## 附录：运行与测试
- 编译与运行
  - 确保已安装 JDK 8+ 与 Maven
  - 在项目根目录执行构建命令，然后运行 HttpHelloWorldServer 主类
  - 默认监听 8080；如需 HTTPS，传入系统属性 ssl=true，默认监听 8443
- 测试方法
  - 使用浏览器访问 http://127.0.0.1:8080/ 或 https://127.0.0.1:8443/（启用 SSL）
  - 使用 curl 验证响应头与状态码：curl -i http://127.0.0.1:8080/
- 扩展建议
  - 在 HttpHelloWorldServerHandler 中根据 HttpRequest 的方法与路径分支处理 GET/POST
  - 对于 POST，需聚合 HttpContent 后再处理业务逻辑
  - 根据需要设置不同的 Content-Type 与状态码

[本节为操作指导，不直接分析具体文件]