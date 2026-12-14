# HTTP协议示例

<cite>
**本文档引用的文件**
- [HttpHelloWorldServer.java](file://example/src/main/java/io/netty/example/http/helloworld/HttpHelloWorldServer.java)
- [HttpHelloWorldServerInitializer.java](file://example/src/main/java/io/netty/example/http/helloworld/HttpHelloWorldServerInitializer.java)
- [HttpHelloWorldServerHandler.java](file://example/src/main/java/io/netty/example/http/helloworld/HttpHelloWorldServerHandler.java)
- [HttpStaticFileServer.java](file://example/src/main/java/io/netty/example/http/file/HttpStaticFileServer.java)
- [HttpStaticFileServerInitializer.java](file://example/src/main/java/io/netty/example/http/file/HttpStaticFileServerInitializer.java)
- [HttpStaticFileServerHandler.java](file://example/src/main/java/io/netty/example/http/file/HttpStaticFileServerHandler.java)
- [HttpUploadServer.java](file://example/src/main/java/io/netty/example/http/upload/HttpUploadServer.java)
- [HttpUploadServerInitializer.java](file://example/src/main/java/io/netty/example/http/upload/HttpUploadServerInitializer.java)
- [HttpUploadServerHandler.java](file://example/src/main/java/io/netty/example/http/upload/HttpUploadServerHandler.java)
- [WebSocketServer.java](file://example/src/main/java/io/netty/example/http/websocketx/server/WebSocketServer.java)
- [WebSocketServerInitializer.java](file://example/src/main/java/io/netty/example/http/websocketx/server/WebSocketServerInitializer.java)
- [WebSocketFrameHandler.java](file://example/src/main/java/io/netty/example/http/websocketx/server/WebSocketFrameHandler.java)
- [HttpServerCodec.java](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpServerCodec.java)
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
本示例文档基于 Netty 官方示例，系统性地展示 HTTP 服务器与客户端的完整实现路径，覆盖请求处理、响应生成、静态文件服务、HTTP/1.1 与 HTTP/2 支持、WebSocket 升级处理，以及 RESTful API、文件上传下载、代理服务器等应用场景。同时给出连接池、限流、监控等生产级特性的实践建议。

## 项目结构
示例代码位于 example 模块的 http 子包下，按功能划分为 helloworld、file、upload、websocketx 等目录；HTTP 编解码能力由 codec-http 提供。

```mermaid
graph TB
subgraph "HTTP 示例"
A["helloworld<br/>基础HTTP服务器"]
B["file<br/>静态文件服务"]
C["upload<br/>表单与文件上传"]
D["websocketx<br/>WebSocket服务端"]
end
subgraph "HTTP 编解码"
E["HttpServerCodec<br/>HttpRequestDecoder + HttpResponseEncoder"]
end
A --> E
B --> E
C --> E
D --> E
```

**图表来源**
- [HttpHelloWorldServer.java:34-63](file://example/src/main/java/io/netty/example/http/helloworld/HttpHelloWorldServer.java#L34-L63)
- [HttpStaticFileServer.java:29-56](file://example/src/main/java/io/netty/example/http/file/HttpStaticFileServer.java#L29-L56)
- [HttpUploadServer.java:32-59](file://example/src/main/java/io/netty/example/http/upload/HttpUploadServer.java#L32-L59)
- [WebSocketServer.java:48-75](file://example/src/main/java/io/netty/example/http/websocketx/server/WebSocketServer.java#L48-L75)
- [HttpServerCodec.java:34-64](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpServerCodec.java#L34-L64)

**章节来源**
- [HttpHelloWorldServer.java:34-63](file://example/src/main/java/io/netty/example/http/helloworld/HttpHelloWorldServer.java#L34-L63)
- [HttpStaticFileServer.java:29-56](file://example/src/main/java/io/netty/example/http/file/HttpStaticFileServer.java#L29-L56)
- [HttpUploadServer.java:32-59](file://example/src/main/java/io/netty/example/http/upload/HttpUploadServer.java#L32-L59)
- [WebSocketServer.java:48-75](file://example/src/main/java/io/netty/example/http/websocketx/server/WebSocketServer.java#L48-L75)
- [HttpServerCodec.java:34-64](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpServerCodec.java#L34-L64)

## 核心组件
- HttpHelloWorldServer：最小化 HTTP 服务器启动入口，绑定端口、配置 EventLoopGroup、SSL 上下文与 Pipeline。
- HttpHelloWorldServerInitializer：组装 Pipeline，包含 SSL、HttpServerCodec、压缩、Expect-Continue 处理器与业务 Handler。
- HttpHelloWorldServerHandler：处理 HttpRequest，构造 FullHttpResponse，设置 Content-Type、Content-Length、Keep-Alive/CLOSE。
- HttpStaticFileServer / Initializer / Handler：静态文件服务，支持目录列表、重定向、缓存头（Date/Expires/Cache-Control/Last-Modified）、If-Modified-Since 校验、零拷贝 DefaultFileRegion 或 ChunkedWrite。
- HttpUploadServer / Initializer / Handler：表单与 multipart 上传解析，流式读取 HttpContent，支持分块传输与临时文件清理。
- WebSocketServer / Initializer / FrameHandler：HTTP 到 WebSocket 的升级流程，握手完成后移除索引页处理器，进入帧处理。

**章节来源**
- [HttpHelloWorldServer.java:34-63](file://example/src/main/java/io/netty/example/http/helloworld/HttpHelloWorldServer.java#L34-L63)
- [HttpHelloWorldServerInitializer.java:27-46](file://example/src/main/java/io/netty/example/http/helloworld/HttpHelloWorldServerInitializer.java#L27-L46)
- [HttpHelloWorldServerHandler.java:37-79](file://example/src/main/java/io/netty/example/http/helloworld/HttpHelloWorldServerHandler.java#L37-L79)
- [HttpStaticFileServer.java:29-56](file://example/src/main/java/io/netty/example/http/file/HttpStaticFileServer.java#L29-L56)
- [HttpStaticFileServerInitializer.java:26-45](file://example/src/main/java/io/netty/example/http/file/HttpStaticFileServerInitializer.java#L26-L45)
- [HttpStaticFileServerHandler.java:107-232](file://example/src/main/java/io/netty/example/http/file/HttpStaticFileServerHandler.java#L107-L232)
- [HttpUploadServer.java:32-59](file://example/src/main/java/io/netty/example/http/upload/HttpUploadServer.java#L32-L59)
- [HttpUploadServerInitializer.java:27-51](file://example/src/main/java/io/netty/example/http/upload/HttpUploadServerInitializer.java#L27-L51)
- [HttpUploadServerHandler.java:66-199](file://example/src/main/java/io/netty/example/http/upload/HttpUploadServerHandler.java#L66-L199)
- [WebSocketServer.java:48-75](file://example/src/main/java/io/netty/example/http/websocketx/server/WebSocketServer.java#L48-L75)
- [WebSocketServerInitializer.java:29-54](file://example/src/main/java/io/netty/example/http/websocketx/server/WebSocketServerInitializer.java#L29-L54)
- [WebSocketFrameHandler.java:29-54](file://example/src/main/java/io/netty/example/http/websocketx/server/WebSocketFrameHandler.java#L29-L54)

## 架构总览
下图展示了从 TCP 连接到 HTTP 应用处理的典型 Pipeline 链路，以及 WebSocket 升级后的帧处理分支。

```mermaid
sequenceDiagram
participant Client as "客户端"
participant Server as "Netty服务器"
participant Codec as "HttpServerCodec"
participant Agg as "HttpObjectAggregator(可选)"
participant WS as "WebSocketServerProtocolHandler(可选)"
participant Biz as "业务Handler"
Client->>Server : TCP连接
Server->>Codec : 解码HTTP请求
Codec-->>Agg : 聚合请求体(可选)
Agg-->>Biz : FullHttpRequest/HttpObject
Biz-->>Client : HTTP响应
Note over Biz,WS : 若请求为WebSocket升级
Biz->>WS : 触发握手
WS-->>Biz : HandshakeComplete事件
Biz->>Biz : 移除索引页处理器
Biz-->>Client : WebSocket帧双向通信
```

**图表来源**
- [HttpHelloWorldServerInitializer.java:35-45](file://example/src/main/java/io/netty/example/http/helloworld/HttpHelloWorldServerInitializer.java#L35-L45)
- [HttpStaticFileServerInitializer.java:34-44](file://example/src/main/java/io/netty/example/http/file/HttpStaticFileServerInitializer.java#L34-L44)
- [HttpUploadServerInitializer.java:35-50](file://example/src/main/java/io/netty/example/http/upload/HttpUploadServerInitializer.java#L35-L50)
- [WebSocketServerInitializer.java:41-53](file://example/src/main/java/io/netty/example/http/websocketx/server/WebSocketServerInitializer.java#L41-L53)
- [WebSocketFrameHandler.java:46-53](file://example/src/main/java/io/netty/example/http/websocketx/server/WebSocketFrameHandler.java#L46-L53)

## 详细组件分析

### 基础HTTP服务器（Hello World）
- 启动流程：创建 EventLoopGroup、ServerBootstrap、绑定端口、等待关闭。
- Pipeline：SSL -> HttpServerCodec -> 压缩 -> Expect-Continue -> 业务Handler。
- 请求处理：解析 HttpRequest，构造 FullHttpResponse，设置 Content-Type、Content-Length，根据 Keep-Alive 决定是否关闭连接。

```mermaid
flowchart TD
Start(["channelRead0"]) --> CheckReq{"是否HttpRequest?"}
CheckReq --> |是| BuildResp["构造FullHttpResponse<br/>设置Content-Type/Length"]
BuildResp --> KeepAlive{"Keep-Alive?"}
KeepAlive --> |是| SetKA["设置Connection: keep-alive"]
KeepAlive --> |否| SetClose["设置Connection: close"]
SetKA --> Write["write(response)"]
SetClose --> Write
Write --> MaybeClose{"需要关闭?"}
MaybeClose --> |是| Close["添加CLOSE监听器"]
MaybeClose --> |否| End(["结束"])
Close --> End
CheckReq --> |否| End
```

**图表来源**
- [HttpHelloWorldServerHandler.java:45-72](file://example/src/main/java/io/netty/example/http/helloworld/HttpHelloWorldServerHandler.java#L45-L72)

**章节来源**
- [HttpHelloWorldServer.java:34-63](file://example/src/main/java/io/netty/example/http/helloworld/HttpHelloWorldServer.java#L34-L63)
- [HttpHelloWorldServerInitializer.java:27-46](file://example/src/main/java/io/netty/example/http/helloworld/HttpHelloWorldServerInitializer.java#L27-L46)
- [HttpHelloWorldServerHandler.java:37-79](file://example/src/main/java/io/netty/example/http/helloworld/HttpHelloWorldServerHandler.java#L37-L79)

### 静态文件服务
- 安全与校验：URI 解码与安全检查、隐藏文件过滤、目录与文件区分、If-Modified-Since 缓存校验。
- 响应策略：返回 304 Not Modified 或 200 OK；设置 Date/Expires/Cache-Control/Last-Modified；非 SSL 使用 DefaultFileRegion 零拷贝，SSL 走 ChunkedWrite。
- 目录浏览：生成 HTML 目录列表，过滤不安全文件名。

```mermaid
flowchart TD
S(["channelRead0(FullHttpRequest)"]) --> DecodeOK{"解码成功?"}
DecodeOK --> |否| Err400["发送400错误"]
DecodeOK --> |是| MethodCheck{"方法=GET?"}
MethodCheck --> |否| Err405["发送405错误"]
MethodCheck --> |是| Sanitize["sanitizeUri()"]
Sanitize --> PathValid{"路径有效?"}
PathValid --> |否| Err403["发送403错误"]
PathValid --> |是| FileCheck{"存在且可读?"}
FileCheck --> |否| Err404["发送404错误"]
FileCheck --> |是| DirOrFile{"目录还是文件?"}
DirOrFile --> |目录| ListOrRedirect["目录列表或重定向"]
DirOrFile --> |文件| CacheCheck{"If-Modified-Since命中?"}
CacheCheck --> |是| Send304["发送304"]
CacheCheck --> |否| Send200["设置响应头并发送文件内容"]
Send200 --> ZeroCopy{"是否SSL?"}
ZeroCopy --> |否| UseFileRegion["DefaultFileRegion零拷贝"]
ZeroCopy --> |是| UseChunked["ChunkedWrite流式发送"]
UseFileRegion --> Done(["完成"])
UseChunked --> Done
ListOrRedirect --> Done
Send304 --> Done
Err400 --> Done
Err405 --> Done
Err403 --> Done
Err404 --> Done
```

**图表来源**
- [HttpStaticFileServerHandler.java:116-232](file://example/src/main/java/io/netty/example/http/file/HttpStaticFileServerHandler.java#L116-L232)
- [HttpStaticFileServerHandler.java:244-270](file://example/src/main/java/io/netty/example/http/file/HttpStaticFileServerHandler.java#L244-L270)
- [HttpStaticFileServerHandler.java:274-318](file://example/src/main/java/io/netty/example/http/file/HttpStaticFileServerHandler.java#L274-L318)

**章节来源**
- [HttpStaticFileServer.java:29-56](file://example/src/main/java/io/netty/example/http/file/HttpStaticFileServer.java#L29-L56)
- [HttpStaticFileServerInitializer.java:26-45](file://example/src/main/java/io/netty/example/http/file/HttpStaticFileServerInitializer.java#L26-L45)
- [HttpStaticFileServerHandler.java:107-232](file://example/src/main/java/io/netty/example/http/file/HttpStaticFileServerHandler.java#L107-L232)
- [HttpStaticFileServerHandler.java:244-270](file://example/src/main/java/io/netty/example/http/file/HttpStaticFileServerHandler.java#L244-L270)
- [HttpStaticFileServerHandler.java:274-318](file://example/src/main/java/io/netty/example/http/file/HttpStaticFileServerHandler.java#L274-L318)

### 表单与文件上传
- 解析流程：接收 HttpRequest，初始化 HttpPostRequestDecoder，逐块读取 HttpContent，支持分块与 multipart。
- 数据访问：遍历 InterfaceHttpData，区分 Attribute 与 FileUpload，流式读取避免内存膨胀。
- 资源管理：连接断开时清理临时文件，结束时销毁 decoder。

```mermaid
flowchart TD
UStart(["channelRead0(HttpObject)"]) --> IsReq{"是否HttpRequest?"}
IsReq --> |是| InitDec{"是否POST/multipart?"}
InitDec --> |否| Menu["返回菜单HTML"]
InitDec --> |是| Offer["decoder.offer(chunk)"]
Offer --> Next{"hasNext()"}
Next --> |是| Data["InterfaceHttpData.next()"]
Data --> Type{"Attribute/FileUpload?"}
Type --> |Attribute| ReadAttr["读取属性值"]
Type --> |FileUpload| ReadFile["读取文件内容/进度"]
ReadAttr --> More{"还有数据?"}
ReadFile --> More
More --> |是| Next
More --> |否| Last{"LastHttpContent?"}
Last --> |是| Resp["构建响应并写回"]
Last --> |否| UEnd(["继续接收"])
Resp --> UEnd
Menu --> UEnd
```

**图表来源**
- [HttpUploadServerHandler.java:99-199](file://example/src/main/java/io/netty/example/http/upload/HttpUploadServerHandler.java#L99-L199)
- [HttpUploadServerHandler.java:212-254](file://example/src/main/java/io/netty/example/http/upload/HttpUploadServerHandler.java#L212-L254)
- [HttpUploadServerHandler.java:307-350](file://example/src/main/java/io/netty/example/http/upload/HttpUploadServerHandler.java#L307-L350)

**章节来源**
- [HttpUploadServer.java:32-59](file://example/src/main/java/io/netty/example/http/upload/HttpUploadServer.java#L32-L59)
- [HttpUploadServerInitializer.java:27-51](file://example/src/main/java/io/netty/example/http/upload/HttpUploadServerInitializer.java#L27-L51)
- [HttpUploadServerHandler.java:66-199](file://example/src/main/java/io/netty/example/http/upload/HttpUploadServerHandler.java#L66-L199)
- [HttpUploadServerHandler.java:212-254](file://example/src/main/java/io/netty/example/http/upload/HttpUploadServerHandler.java#L212-L254)
- [HttpUploadServerHandler.java:307-350](file://example/src/main/java/io/netty/example/http/upload/HttpUploadServerHandler.java#L307-L350)

### WebSocket 升级与帧处理
- 升级流程：Pipeline 中包含 HttpServerCodec、HttpObjectAggregator、WebSocketServerCompressionHandler、WebSocketServerProtocolHandler。
- 握手完成：收到 HandshakeComplete 事件后移除索引页处理器，进入 WebSocketFrameHandler。
- 帧处理：仅处理 TextWebSocketFrame，其他类型抛出异常。

```mermaid
sequenceDiagram
participant Client as "浏览器"
participant Server as "WebSocketServer"
participant Init as "WebSocketServerInitializer"
participant Proto as "WebSocketServerProtocolHandler"
participant Frame as "WebSocketFrameHandler"
Client->>Server : GET /websocket (HTTP/1.1)
Server->>Init : 进入Pipeline
Init->>Proto : 触发握手
Proto-->>Init : HandshakeComplete事件
Init->>Frame : 移除索引页处理器，切换到帧处理
Frame-->>Client : 文本帧回显(大写)
```

**图表来源**
- [WebSocketServerInitializer.java:41-53](file://example/src/main/java/io/netty/example/http/websocketx/server/WebSocketServerInitializer.java#L41-L53)
- [WebSocketFrameHandler.java:31-53](file://example/src/main/java/io/netty/example/http/websocketx/server/WebSocketFrameHandler.java#L31-L53)

**章节来源**
- [WebSocketServer.java:48-75](file://example/src/main/java/io/netty/example/http/websocketx/server/WebSocketServer.java#L48-L75)
- [WebSocketServerInitializer.java:29-54](file://example/src/main/java/io/netty/example/http/websocketx/server/WebSocketServerInitializer.java#L29-L54)
- [WebSocketFrameHandler.java:29-54](file://example/src/main/java/io/netty/example/http/websocketx/server/WebSocketFrameHandler.java#L29-L54)

### HTTP/1.1 与 HTTP/2 支持
- HTTP/1.1：所有示例均基于 HttpServerCodec，默认支持 HTTP/1.1 的 Keep-Alive、分块传输、压缩等特性。
- HTTP/2：通过独立的 HTTP/2 示例与服务端初始化类（见 testsuite-http2 与 codec-http2），可在同一端口上结合 ALPN 进行协议协商。

**章节来源**
- [HttpServerCodec.java:34-64](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpServerCodec.java#L34-L64)

### RESTful API、文件上传下载、代理服务器
- RESTful API：在 HttpHelloWorldServerHandler 基础上扩展路由分发，按 URI 与方法映射到不同业务逻辑。
- 文件上传下载：参考 upload 与 file 示例，分别实现表单/分块上传与静态文件下载（含缓存与零拷贝）。
- 代理服务器：可复用 HttpServerCodec 与 HttpClientCodec，结合 handler-proxy 中的 ProxyHandler 实现 HTTP/SOCKS 代理。

[本节为概念性说明，不直接分析具体文件]

## 依赖关系分析
- 启动层：ServerBootstrap 绑定 NioServerSocketChannel，EventLoopGroup 负责 I/O 事件循环。
- 编解码层：HttpServerCodec 组合 HttpRequestDecoder 与 HttpResponseEncoder，提供 HTTP 对象模型。
- 业务层：各 Handler 实现具体的请求处理逻辑，如 Hello World、静态文件、上传、WebSocket。

```mermaid
classDiagram
class HttpHelloWorldServer {
+main(args)
}
class HttpHelloWorldServerInitializer {
-sslCtx
+initChannel(ch)
}
class HttpHelloWorldServerHandler {
+channelRead0(ctx,msg)
}
class HttpServerCodec {
<<combined>>
}
HttpHelloWorldServer --> HttpHelloWorldServerInitializer : "配置Pipeline"
HttpHelloWorldServerInitializer --> HttpServerCodec : "加入编解码"
HttpHelloWorldServerInitializer --> HttpHelloWorldServerHandler : "加入业务处理"
```

**图表来源**
- [HttpHelloWorldServer.java:34-63](file://example/src/main/java/io/netty/example/http/helloworld/HttpHelloWorldServer.java#L34-L63)
- [HttpHelloWorldServerInitializer.java:27-46](file://example/src/main/java/io/netty/example/http/helloworld/HttpHelloWorldServerInitializer.java#L27-L46)
- [HttpHelloWorldServerHandler.java:37-79](file://example/src/main/java/io/netty/example/http/helloworld/HttpHelloWorldServerHandler.java#L37-L79)
- [HttpServerCodec.java:34-64](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpServerCodec.java#L34-L64)

**章节来源**
- [HttpHelloWorldServer.java:34-63](file://example/src/main/java/io/netty/example/http/helloworld/HttpHelloWorldServer.java#L34-L63)
- [HttpHelloWorldServerInitializer.java:27-46](file://example/src/main/java/io/netty/example/http/helloworld/HttpHelloWorldServerInitializer.java#L27-L46)
- [HttpHelloWorldServerHandler.java:37-79](file://example/src/main/java/io/netty/example/http/helloworld/HttpHelloWorldServerHandler.java#L37-L79)
- [HttpServerCodec.java:34-64](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpServerCodec.java#L34-L64)

## 性能考虑
- 零拷贝与流式输出：静态文件在非 SSL 场景使用 DefaultFileRegion 零拷贝，SSL 场景使用 ChunkedWrite 流式发送，降低内存占用与拷贝开销。
- 压缩与聚合：按需启用 HttpContentCompressor 与 HttpObjectAggregator，控制最大聚合大小以避免内存峰值。
- Keep-Alive 与连接复用：合理设置 Connection 头，减少握手与三次握手开销。
- 背压与限流：利用 ChannelOption 与自定义限流处理器（如令牌桶）保护后端服务，防止突发流量导致 OOM。
- 监控与指标：接入 Micrometer/Prometheus 统计 QPS、延迟、错误率，结合日志与 JFR 定位瓶颈。
- 连接池：对下游服务使用连接池（如 HTTP 客户端连接池），复用连接提升吞吐。

[本节为通用指导，不直接分析具体文件]

## 故障排查指南
- 解码失败：检查 HttpObjectAggregator 的最大聚合大小与请求体大小是否匹配。
- 路径安全问题：确保 sanitizeUri 的安全检查生效，拒绝包含敏感字符或越权路径。
- 上传资源泄漏：确保 channelInactive 中清理 decoder 临时文件，并在结束时调用 destroy。
- WebSocket 升级失败：确认 WebSocketServerProtocolHandler 的路径与握手参数正确，HandshakeComplete 事件后移除索引页处理器。
- 连接未关闭：检查 Keep-Alive 与 Connection 头的设置，必要时添加 CLOSE 监听器。

**章节来源**
- [HttpStaticFileServerHandler.java:116-139](file://example/src/main/java/io/netty/example/http/file/HttpStaticFileServerHandler.java#L116-L139)
- [HttpStaticFileServerHandler.java:244-270](file://example/src/main/java/io/netty/example/http/file/HttpStaticFileServerHandler.java#L244-L270)
- [HttpUploadServerHandler.java:91-96](file://example/src/main/java/io/netty/example/http/upload/HttpUploadServerHandler.java#L91-L96)
- [HttpUploadServerHandler.java:201-207](file://example/src/main/java/io/netty/example/http/upload/HttpUploadServerHandler.java#L201-L207)
- [WebSocketFrameHandler.java:46-53](file://example/src/main/java/io/netty/example/http/websocketx/server/WebSocketFrameHandler.java#L46-L53)

## 结论
本示例文档基于 Netty 官方示例，系统梳理了 HTTP 服务器的启动、Pipeline 装配、请求处理与响应生成，覆盖了静态文件服务、表单与文件上传、WebSocket 升级等常见场景，并结合 HTTP/1.1 与 HTTP/2 的支持路径，给出了生产环境的连接池、限流与监控实践建议。通过合理的 Pipeline 设计与资源管理，可以在保证性能与安全的同时，快速构建高可用的 HTTP 服务。