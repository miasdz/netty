# HTTP示例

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
- [HttpSnoopServer.java](file://example/src/main/java/io/netty/example/http/snoop/HttpSnoopServer.java)
- [HttpSnoopServerInitializer.java](file://example/src/main/java/io/netty/example/http/snoop/HttpSnoopServerInitializer.java)
- [HttpSnoopServerHandler.java](file://example/src/main/java/io/netty/example/http/snoop/HttpSnoopServerHandler.java)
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
本示例文档基于 Netty 官方示例，系统讲解如何使用 Netty 构建 HTTP 服务器，覆盖以下典型场景：
- HTTP Hello World 服务器：最小可用示例，演示请求解码、响应编码与连接保持。
- 静态文件服务器：支持目录浏览、缓存头、大文件零拷贝传输与分块输出。
- 文件上传服务器：演示表单与 multipart/form-data 上传、流式解析与大文件处理。
- 请求嗅探器（Snoop）：打印请求头、参数、Cookie、内容体与尾随头，便于调试与协议理解。

同时，文档给出 RESTful API 设计模式、中间件架构、错误处理机制的实现思路，以及性能优化技巧、安全配置与监控统计等企业级特性建议。

## 项目结构
HTTP 示例位于 example 模块的 http 包下，按功能划分为 helloworld、file、upload、snoop 等子包。每个子包包含：
- Server：启动类，负责 EventLoopGroup、ServerBootstrap、端口绑定与优雅关闭。
- Initializer：ChannelInitializer，组装 ChannelPipeline（SSL、编解码、压缩、业务处理器）。
- Handler：业务处理器，实现具体请求处理逻辑。

```mermaid
graph TB
subgraph "HTTP 示例"
HWS["helloworld<br/>HelloWorld 服务器"]
FS["file<br/>静态文件服务器"]
UP["upload<br/>文件上传服务器"]
SN["snoop<br/>请求嗅探器"]
end
HWS --> HWSI["HttpHelloWorldServerInitializer"]
HWS --> HWSH["HttpHelloWorldServerHandler"]
FS --> FSI["HttpStaticFileServerInitializer"]
FS --> FSH["HttpStaticFileServerHandler"]
UP --> UPSI["HttpUploadServerInitializer"]
UP --> UPSH["HttpUploadServerHandler"]
SN --> SNI["HttpSnoopServerInitializer"]
SN --> SNH["HttpSnoopServerHandler"]
```

图表来源
- [HttpHelloWorldServerInitializer.java:35-46](file://example/src/main/java/io/netty/example/http/helloworld/HttpHelloWorldServerInitializer.java#L35-L46)
- [HttpStaticFileServerInitializer.java:34-45](file://example/src/main/java/io/netty/example/http/file/HttpStaticFileServerInitializer.java#L34-L45)
- [HttpUploadServerInitializer.java:35-51](file://example/src/main/java/io/netty/example/http/upload/HttpUploadServerInitializer.java#L35-L51)
- [HttpSnoopServerInitializer.java:33-47](file://example/src/main/java/io/netty/example/http/snoop/HttpSnoopServerInitializer.java#L33-L47)

章节来源
- [HttpHelloWorldServer.java:39-62](file://example/src/main/java/io/netty/example/http/helloworld/HttpHelloWorldServer.java#L39-L62)
- [HttpStaticFileServer.java:34-55](file://example/src/main/java/io/netty/example/http/file/HttpStaticFileServer.java#L34-L55)
- [HttpUploadServer.java:37-58](file://example/src/main/java/io/netty/example/http/upload/HttpUploadServer.java#L37-L58)
- [HttpSnoopServer.java:38-60](file://example/src/main/java/io/netty/example/http/snoop/HttpSnoopServer.java#L38-L60)

## 核心组件
- 启动类（Server）：统一创建 EventLoopGroup、ServerBootstrap，绑定端口，打印访问地址，等待关闭并优雅释放资源。
- 初始化器（Initializer）：根据是否启用 SSL 动态添加 TLS 处理器；加入 HttpServerCodec/HttpRequestDecoder+HttpResponseEncoder；可选 HttpContentCompressor；最后接入业务 Handler。
- 业务处理器（Handler）：
  - HelloWorld：构造 FullHttpResponse，设置 Content-Type、Content-Length、Connection，处理 keep-alive。
  - 静态文件：校验 URI、路径安全、方法限制、目录与文件分支、If-Modified-Since 缓存验证、分块/零拷贝发送、错误与重定向。
  - 上传：使用 HttpPostRequestDecoder 流式解析表单与 multipart，支持 chunked 与分片进度日志，清理临时文件。
  - 嗅探器：打印版本、Host、URI、Header、Query、Cookie、Content、Trailing Headers，支持 100 Continue。

章节来源
- [HttpHelloWorldServerHandler.java:40-79](file://example/src/main/java/io/netty/example/http/helloworld/HttpHelloWorldServerHandler.java#L40-L79)
- [HttpStaticFileServerHandler.java:115-232](file://example/src/main/java/io/netty/example/http/file/HttpStaticFileServerHandler.java#L115-L232)
- [HttpUploadServerHandler.java:91-199](file://example/src/main/java/io/netty/example/http/upload/HttpUploadServerHandler.java#L91-L199)
- [HttpSnoopServerHandler.java:54-190](file://example/src/main/java/io/netty/example/http/snoop/HttpSnoopServerHandler.java#L54-L190)

## 架构总览
下图展示一个典型 HTTP 请求从客户端到业务处理的调用链，涵盖 SSL、编解码、压缩、聚合与业务处理器。

```mermaid
sequenceDiagram
participant Client as "客户端"
participant Bootstrap as "ServerBootstrap"
participant Pipeline as "ChannelPipeline"
participant Codec as "HttpServerCodec/HttpRequestDecoder+HttpResponseEncoder"
participant Agg as "HttpObjectAggregator(可选)"
participant Biz as "业务处理器"
Client->>Bootstrap : TCP 连接
Bootstrap->>Pipeline : 新建 SocketChannel 并注入 Pipeline
Pipeline->>Codec : 解码 HTTP 帧
alt 启用聚合
Pipeline->>Agg : 聚合为 FullHttpRequest
Agg-->>Biz : FullHttpRequest
else 不聚合
Pipeline-->>Biz : HttpRequest + HttpContent 流
end
Biz-->>Pipeline : HttpResponse / LastHttpContent
Pipeline-->>Client : 编码后字节流
```

图表来源
- [HttpHelloWorldServerInitializer.java:35-46](file://example/src/main/java/io/netty/example/http/helloworld/HttpHelloWorldServerInitializer.java#L35-L46)
- [HttpStaticFileServerInitializer.java:34-45](file://example/src/main/java/io/netty/example/http/file/HttpStaticFileServerInitializer.java#L34-L45)
- [HttpUploadServerInitializer.java:35-51](file://example/src/main/java/io/netty/example/http/upload/HttpUploadServerInitializer.java#L35-L51)
- [HttpSnoopServerInitializer.java:33-47](file://example/src/main/java/io/netty/example/http/snoop/HttpSnoopServerInitializer.java#L33-L47)

## 详细组件分析

### HTTP Hello World 服务器
- 启动流程：创建 MultiThreadIoEventLoopGroup，绑定 NIO ServerSocketChannel，设置 SO_BACKLOG，注册 LoggingHandler 与业务 Initializer。
- Pipeline 组成：可选 SSL -> HttpServerCodec -> HttpContentCompressor -> HttpServerExpectContinueHandler -> 业务 Handler。
- 业务逻辑：接收 HttpRequest，构造 FullHttpResponse，设置 Content-Type、Content-Length、Connection，依据 keep-alive 决定是否关闭连接。

```mermaid
flowchart TD
Start(["收到请求"]) --> CheckReq{"是否为 HttpRequest?"}
CheckReq --> |是| BuildResp["构造 FullHttpResponse<br/>设置 Content-Type/Length/Connection"]
BuildResp --> KeepAlive{"keep-alive?"}
KeepAlive --> |否| CloseConn["写入响应后关闭连接"]
KeepAlive --> |是| Flush["flush 并保持连接"]
CheckReq --> |否| End(["结束"])
CloseConn --> End
Flush --> End
```

图表来源
- [HttpHelloWorldServerHandler.java:40-79](file://example/src/main/java/io/netty/example/http/helloworld/HttpHelloWorldServerHandler.java#L40-L79)

章节来源
- [HttpHelloWorldServer.java:39-62](file://example/src/main/java/io/netty/example/http/helloworld/HttpHelloWorldServer.java#L39-L62)
- [HttpHelloWorldServerInitializer.java:35-46](file://example/src/main/java/io/netty/example/http/helloworld/HttpHelloWorldServerInitializer.java#L35-L46)
- [HttpHelloWorldServerHandler.java:40-79](file://example/src/main/java/io/netty/example/http/helloworld/HttpHelloWorldServerHandler.java#L40-L79)

### 静态文件服务器
- 启动流程：与 Hello World 类似，但 Initializer 中增加 HttpObjectAggregator 与 ChunkedWriteHandler。
- Pipeline 组成：可选 SSL -> HttpServerCodec -> HttpObjectAggregator(65536) -> ChunkedWriteHandler -> 业务 Handler。
- 业务逻辑要点：
  - 仅允许 GET，非法请求返回 405。
  - URI 清洗与路径安全检查，防止目录穿越与不安全字符。
  - 目录请求：末尾带 "/" 则列出目录，否则 302 重定向。
  - 文件存在性检查，不存在返回 404。
  - If-Modified-Since 缓存验证，命中返回 304。
  - 非 SSL 使用 DefaultFileRegion 零拷贝发送；SSL 使用 ChunkedFile 分块发送。
  - 正确设置 Date、Expires、Cache-Control、Last-Modified、Content-Type。
  - 错误与重定向统一封装，正确处理 Connection 与 keep-alive。

```mermaid
flowchart TD
A["收到 FullHttpRequest"] --> B{"解码成功?"}
B --> |否| E400["返回 400"]
B --> |是| C{"方法为 GET?"}
C --> |否| E405["返回 405"]
C --> |是| D["sanitizeUri 校验路径"]
D --> DOK{"路径有效?"}
DOK --> |否| E403["返回 403"]
DOK --> |是| F{"是目录?"}
F --> |是| G["列出目录或 302 重定向"]
F --> |否| H{"文件存在?"}
H --> |否| E404["返回 404"]
H --> |是| I{"If-Modified-Since 命中?"}
I --> |是| E304["返回 304"]
I --> |否| J["设置响应头/类型/缓存"]
J --> K{"是否 SSL?"}
K --> |否| L["DefaultFileRegion 零拷贝发送"]
K --> |是| M["ChunkedFile 分块发送"]
L --> N{"keep-alive?"}
M --> N
N --> |否| O["完成后关闭连接"]
N --> |是| P["保持连接"]
```

图表来源
- [HttpStaticFileServerHandler.java:115-232](file://example/src/main/java/io/netty/example/http/file/HttpStaticFileServerHandler.java#L115-L232)
- [HttpStaticFileServerHandler.java:242-270](file://example/src/main/java/io/netty/example/http/file/HttpStaticFileServerHandler.java#L242-L270)
- [HttpStaticFileServerHandler.java:394-421](file://example/src/main/java/io/netty/example/http/file/HttpStaticFileServerHandler.java#L394-L421)

章节来源
- [HttpStaticFileServer.java:34-55](file://example/src/main/java/io/netty/example/http/file/HttpStaticFileServer.java#L34-L55)
- [HttpStaticFileServerInitializer.java:34-45](file://example/src/main/java/io/netty/example/http/file/HttpStaticFileServerInitializer.java#L34-L45)
- [HttpStaticFileServerHandler.java:115-232](file://example/src/main/java/io/netty/example/http/file/HttpStaticFileServerHandler.java#L115-L232)
- [HttpStaticFileServerHandler.java:242-270](file://example/src/main/java/io/netty/example/http/file/HttpStaticFileServerHandler.java#L242-L270)
- [HttpStaticFileServerHandler.java:394-421](file://example/src/main/java/io/netty/example/http/file/HttpStaticFileServerHandler.java#L394-L421)

### 文件上传服务器
- 启动流程：与 Hello World 类似，Initialier 使用 HttpRequestDecoder+HttpResponseEncoder 组合，并可选压缩。
- Pipeline 组成：可选 SSL -> HttpRequestDecoder -> HttpResponseEncoder -> HttpContentCompressor -> 业务 Handler。
- 业务逻辑要点：
  - 对非 /form 路径返回菜单 HTML。
  - 解析 Cookie、查询参数、请求头。
  - 使用 HttpPostRequestDecoder 流式解析表单与 multipart，支持 chunked 传输。
  - 分片读取时记录进度日志，避免一次性加载大文件。
  - 在 channelInactive 时清理临时文件，防止磁盘泄漏。
  - 响应中回显上传结果，必要时设置 Set-Cookie。

```mermaid
sequenceDiagram
participant Client as "客户端"
participant UpInit as "HttpUploadServerInitializer"
participant UpH as "HttpUploadServerHandler"
participant Decoder as "HttpPostRequestDecoder"
Client->>UpInit : 建立连接
UpInit-->>Client : Pipeline 就绪
Client->>UpH : HttpRequest
UpH->>Decoder : 构造 decoder(request)
loop 逐块接收
Client->>UpH : HttpContent(chunk)
UpH->>Decoder : offer(chunk)
Decoder-->>UpH : InterfaceHttpData(属性/文件)
UpH->>UpH : 记录进度/处理数据
end
UpH-->>Client : FullHttpResponse(含上传结果/Cookie)
```

图表来源
- [HttpUploadServerInitializer.java:35-51](file://example/src/main/java/io/netty/example/http/upload/HttpUploadServerInitializer.java#L35-L51)
- [HttpUploadServerHandler.java:91-199](file://example/src/main/java/io/netty/example/http/upload/HttpUploadServerHandler.java#L91-L199)
- [HttpUploadServerHandler.java:212-254](file://example/src/main/java/io/netty/example/http/upload/HttpUploadServerHandler.java#L212-L254)
- [HttpUploadServerHandler.java:307-350](file://example/src/main/java/io/netty/example/http/upload/HttpUploadServerHandler.java#L307-L350)

章节来源
- [HttpUploadServer.java:37-58](file://example/src/main/java/io/netty/example/http/upload/HttpUploadServer.java#L37-L58)
- [HttpUploadServerInitializer.java:35-51](file://example/src/main/java/io/netty/example/http/upload/HttpUploadServerInitializer.java#L35-L51)
- [HttpUploadServerHandler.java:91-199](file://example/src/main/java/io/netty/example/http/upload/HttpUploadServerHandler.java#L91-L199)
- [HttpUploadServerHandler.java:212-254](file://example/src/main/java/io/netty/example/http/upload/HttpUploadServerHandler.java#L212-L254)
- [HttpUploadServerHandler.java:307-350](file://example/src/main/java/io/netty/example/http/upload/HttpUploadServerHandler.java#L307-L350)

### 请求嗅探器（Snoop）
- 启动流程：与 Hello World 类似，Initialier 使用 HttpRequestDecoder+HttpResponseEncoder 组合。
- Pipeline 组成：可选 SSL -> HttpRequestDecoder -> HttpResponseEncoder -> 业务 Handler。
- 业务逻辑要点：
  - 打印版本、Host、URI、所有 Header、Query 参数。
  - 打印 Content 内容与 Trailing Headers。
  - 支持 100 Continue 响应。
  - 自动设置或回显 Cookie。
  - 正确处理 keep-alive 与连接关闭。

```mermaid
flowchart TD
S["收到 HttpRequest"] --> C1["打印版本/Host/URI/Header"]
C1 --> Q["解析 QueryString 参数"]
Q --> Body{"是否有 HttpContent?"}
Body --> |是| C2["拼接 Content 文本"]
C2 --> T{"是否 LastHttpContent?"}
T --> |是| R["写响应(含 Trailing Headers)"]
T --> |否| Body
Body --> |否| R
R --> KA{"keep-alive?"}
KA --> |否| CL["关闭连接"]
KA --> |是| OK["保持连接"]
```

图表来源
- [HttpSnoopServerInitializer.java:33-47](file://example/src/main/java/io/netty/example/http/snoop/HttpSnoopServerInitializer.java#L33-L47)
- [HttpSnoopServerHandler.java:54-190](file://example/src/main/java/io/netty/example/http/snoop/HttpSnoopServerHandler.java#L54-L190)

章节来源
- [HttpSnoopServer.java:38-60](file://example/src/main/java/io/netty/example/http/snoop/HttpSnoopServer.java#L38-L60)
- [HttpSnoopServerInitializer.java:33-47](file://example/src/main/java/io/netty/example/http/snoop/HttpSnoopServerInitializer.java#L33-L47)
- [HttpSnoopServerHandler.java:54-190](file://example/src/main/java/io/netty/example/http/snoop/HttpSnoopServerHandler.java#L54-L190)

## 依赖关系分析
- 启动层依赖：ServerBootstrap、NioServerSocketChannel、MultiThreadIoEventLoopGroup、LoggingHandler。
- 管道层依赖：SSLContext（可选）、HttpServerCodec 或 HttpRequestDecoder+HttpResponseEncoder、HttpContentCompressor（可选）、HttpObjectAggregator（可选）、ChunkedWriteHandler（可选）。
- 业务层依赖：FullHttpRequest/FullHttpResponse、HttpUtil、HttpHeaderNames/Values、QueryStringDecoder、Cookie 编解码、HttpPostRequestDecoder、MimetypesFileTypeMap、RandomAccessFile、DefaultFileRegion/ChunkedFile。

```mermaid
classDiagram
class HttpHelloWorldServer {
+main(args)
}
class HttpHelloWorldServerInitializer {
+initChannel(ch)
}
class HttpHelloWorldServerHandler {
+channelRead0(ctx,msg)
+exceptionCaught(ctx,cause)
}
HttpHelloWorldServer --> HttpHelloWorldServerInitializer : "childHandler"
HttpHelloWorldServerInitializer --> HttpHelloWorldServerHandler : "pipeline.addLast"
```

图表来源
- [HttpHelloWorldServer.java:39-62](file://example/src/main/java/io/netty/example/http/helloworld/HttpHelloWorldServer.java#L39-L62)
- [HttpHelloWorldServerInitializer.java:35-46](file://example/src/main/java/io/netty/example/http/helloworld/HttpHelloWorldServerInitializer.java#L35-L46)
- [HttpHelloWorldServerHandler.java:40-79](file://example/src/main/java/io/netty/example/http/helloworld/HttpHelloWorldServerHandler.java#L40-L79)

章节来源
- [HttpHelloWorldServer.java:39-62](file://example/src/main/java/io/netty/example/http/helloworld/HttpHelloWorldServer.java#L39-L62)
- [HttpHelloWorldServerInitializer.java:35-46](file://example/src/main/java/io/netty/example/http/helloworld/HttpHelloWorldServerInitializer.java#L35-L46)
- [HttpHelloWorldServerHandler.java:40-79](file://example/src/main/java/io/netty/example/http/helloworld/HttpHelloWorldServerHandler.java#L40-L79)

## 性能考虑
- 零拷贝与分块传输
  - 非 SSL 场景优先使用 DefaultFileRegion 进行零拷贝发送，减少内核态拷贝。
  - SSL 场景使用 ChunkedFile 配合 ChunkedWriteHandler 分块发送，避免内存峰值。
- 压缩策略
  - 通过 HttpContentCompressor 开启自动压缩，注意与业务负载权衡 CPU 与带宽收益。
- 聚合与内存控制
  - 使用 HttpObjectAggregator 聚合请求体时需合理设置阈值，避免大请求导致 OOM。
  - 上传场景使用 HttpPostRequestDecoder 流式解析，结合 DiskAttribute/DiskFileUpload 将大数据落盘。
- 连接复用
  - 正确设置 Connection 与 keep-alive，减少握手与三次握手开销。
- 缓存与条件请求
  - 利用 If-Modified-Since、Last-Modified、Cache-Control、Expires 提升浏览器缓存命中率。
- 线程模型
  - 使用 MultiThreadIoEventLoopGroup 提高并发处理能力，合理设置线程数与队列长度。

[本节为通用指导，无需代码引用]

## 故障排查指南
- 常见异常与处理
  - 解码失败：检查 HttpRequestDecoder/HttpServerCodec 是否正确加入管道，确认 Content-Length 与 Transfer-Encoding 一致性。
  - 路径安全问题：URI 清洗需拒绝包含“../”、点号边界与不安全字符的请求，避免目录穿越。
  - 上传资源泄漏：确保在 channelInactive 时调用 decoder.cleanFiles()，并在业务结束时销毁 decoder。
  - 大文件内存溢出：避免一次性聚合超大请求体，改用流式解析与分块输出。
- 调试手段
  - 使用 LoggingHandler 打印管道事件与消息。
  - 嗅探器（Snoop）可打印完整请求头、参数、Cookie、内容与尾随头，快速定位问题。
  - 上传处理器记录分片进度日志，辅助观察吞吐与瓶颈。

章节来源
- [HttpStaticFileServerHandler.java:242-270](file://example/src/main/java/io/netty/example/http/file/HttpStaticFileServerHandler.java#L242-L270)
- [HttpUploadServerHandler.java:91-199](file://example/src/main/java/io/netty/example/http/upload/HttpUploadServerHandler.java#L91-L199)
- [HttpUploadServerHandler.java:212-254](file://example/src/main/java/io/netty/example/http/upload/HttpUploadServerHandler.java#L212-L254)
- [HttpSnoopServerHandler.java:54-190](file://example/src/main/java/io/netty/example/http/snoop/HttpSnoopServerHandler.java#L54-L190)

## 结论
本示例展示了 Netty 在 HTTP 领域的多种实用能力：从最简 Hello World 到静态文件服务、表单与 multipart 上传、以及请求嗅探调试。通过合理的 Pipeline 编排（SSL、编解码、压缩、聚合、分块），可以在保证性能的同时提供企业级特性（缓存、连接复用、错误处理与安全校验）。在生产环境中，建议结合压测与监控指标持续优化线程模型、内存阈值、压缩策略与缓存策略，确保高可用与高性能。