# HTTP/2高级示例

<cite>
**本文档引用的文件**
- [Http2Server.java](file://example/src/main/java/io/netty/example/http2/helloworld/server/Http2Server.java)
- [Http2ServerInitializer.java](file://example/src/main/java/io/netty/example/http2/helloworld/server/Http2ServerInitializer.java)
- [HelloWorldHttp2Handler.java](file://example/src/main/java/io/netty/example/http2/helloworld/server/HelloWorldHttp2Handler.java)
- [Http2Server.java（多路复用）](file://example/src/main/java/io/netty/example/http2/helloworld/multiplex/server/Http2Server.java)
- [Http2ServerInitializer.java（多路复用）](file://example/src/main/java/io/netty/example/http2/helloworld/multiplex/server/Http2ServerInitializer.java)
- [HelloWorldHttp2Handler.java（多路复用）](file://example/src/main/java/io/netty/example/http2/helloworld/multiplex/server/HelloWorldHttp2Handler.java)
- [Http2StaticFileServer.java](file://example/src/main/java/io/netty/example/http2/file/Http2StaticFileServer.java)
- [Http2StaticFileServerInitializer.java](file://example/src/main/java/io/netty/example/http2/file/Http2StaticFileServerInitializer.java)
- [Http2StaticFileServerHandler.java](file://example/src/main/java/io/netty/example/http2/file/Http2StaticFileServerHandler.java)
- [Http2Server.java（tiles）](file://example/src/main/java/io/netty/example/http2/tiles/Http2Server.java)
- [Http2OrHttpHandler.java](file://example/src/main/java/io/netty/example/http2/tiles/Http2OrHttpHandler.java)
- [Http2RequestHandler.java](file://example/src/main/java/io/netty/example/http2/tiles/Http2RequestHandler.java)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能考量与调优](#性能考量与调优)
8. [故障诊断与排错](#故障诊断与排错)
9. [结论](#结论)

## 简介
本文件面向HTTP/2的高级应用示例，围绕Netty的HTTP/2实现，系统讲解以下特性与实践：
- 多路复用与流优先级：通过HTTP/2帧级处理与Multiplex Handler演示并发流、优先级控制。
- 服务器推送：在HTTP/2中利用Push Promise能力进行资源预推（示例代码展示了相关回调接口）。
- 静态资源服务：基于随机访问文件与分块写入的高效静态文件服务。
- 动态内容生成：根据请求参数动态生成响应体，并模拟延迟以观察HTTP/2并发优势。
- WebSocket升级：结合HTTP/1.1与HTTP/2的协议协商与升级流程，为WebSocket提供基础。
- 连接池管理、流控制、背压处理与错误恢复：从Pipeline配置、写缓冲、进度监听与异常处理角度给出实践建议。
- 性能调优参数、监控指标收集与故障诊断方法：结合示例中的日志、用户事件与进度监听，给出可落地的观测手段。

## 项目结构
示例位于example模块的http2包下，按功能划分为多个子示例：
- helloworld：最简HTTP/2服务端与客户端，支持明文升级与TLS ALPN两种接入方式。
- multiplex：使用Http2MultiplexHandler在同一连接上并发处理多个流，体现多路复用。
- file：静态文件服务，展示大文件分块发送与缓存头处理。
- tiles：模拟图片网格页面，演示动态内容与并发加载，以及HTTP/1.1与HTTP/2的双协议支持。

```mermaid
graph TB
subgraph "HTTP/2 示例"
A["helloworld/server<br/>Http2Server + Http2ServerInitializer"]
B["helloworld/multiplex/server<br/>Http2Server + Http2ServerInitializer"]
C["file<br/>Http2StaticFileServer + Initializer + Handler"]
D["tiles<br/>Http2Server + Http2OrHttpHandler + Http2RequestHandler"]
end
A --> |"ALPN/Upgrade"| E["SslContext / Http2FrameCodec"]
B --> |"ALPN/Upgrade"| E
C --> |"ALPN"| E
D --> |"ALPN"| E
E --> F["业务处理器<br/>HelloWorld / StaticFile / Tiles"]
```

**图表来源**
- [Http2Server.java:52-97](file://example/src/main/java/io/netty/example/http2/helloworld/server/Http2Server.java#L52-L97)
- [Http2ServerInitializer.java:70-110](file://example/src/main/java/io/netty/example/http2/helloworld/server/Http2ServerInitializer.java#L70-L110)
- [Http2StaticFileServer.java:40-75](file://example/src/main/java/io/netty/example/http2/file/Http2StaticFileServer.java#L40-L75)
- [Http2Server.java（tiles）:54-86](file://example/src/main/java/io/netty/example/http2/tiles/Http2Server.java#L54-L86)

**章节来源**
- [Http2Server.java:52-97](file://example/src/main/java/io/netty/example/http2/helloworld/server/Http2Server.java#L52-L97)
- [Http2ServerInitializer.java:70-110](file://example/src/main/java/io/netty/example/http2/helloworld/server/Http2ServerInitializer.java#L70-L110)
- [Http2StaticFileServer.java:40-75](file://example/src/main/java/io/netty/example/http2/file/Http2StaticFileServer.java#L40-L75)
- [Http2Server.java（tiles）:54-86](file://example/src/main/java/io/netty/example/http2/tiles/Http2Server.java#L54-L86)

## 核心组件
- 启动与SSL/ALPN配置：各示例均通过SslContextBuilder构建TLS上下文，并在ApplicationProtocolConfig中声明HTTP/2与HTTP/1.1，以便ALPN协商。
- Pipeline装配：
  - TLS握手后，根据协议选择HTTP/2或HTTP/1.1分支。
  - HTTP/2分支添加Http2FrameCodec，随后是业务处理器；可选加入ChunkedWriteHandler用于分块输出。
  - 明文升级分支使用HttpServerUpgradeHandler与CleartextHttp2ServerUpgradeHandler完成HTTP到HTTP/2的升级。
- 业务处理器：
  - HelloWorld：直接构造HTTP/2响应头与数据帧。
  - Multiplex：基于ChannelDuplexHandler接收Http2HeadersFrame/Http2DataFrame，体现多路复用下的流级处理。
  - StaticFile：解析URI、校验安全、设置缓存头、分块发送文件内容。
  - Tiles：将HTTP/2帧转换为HTTP/1.1对象进行处理，再回写响应，便于复用现有HTTP逻辑。

**章节来源**
- [Http2ServerInitializer.java:70-110](file://example/src/main/java/io/netty/example/http2/helloworld/server/Http2ServerInitializer.java#L70-L110)
- [Http2ServerInitializer.java（多路复用）:92-111](file://example/src/main/java/io/netty/example/http2/helloworld/multiplex/server/Http2ServerInitializer.java#L92-L111)
- [Http2StaticFileServerInitializer.java:34-40](file://example/src/main/java/io/netty/example/http2/file/Http2StaticFileServerInitializer.java#L34-L40)
- [Http2OrHttpHandler.java:41-74](file://example/src/main/java/io/netty/example/http2/tiles/Http2OrHttpHandler.java#L41-L74)

## 架构总览
下图展示典型HTTP/2请求从TCP连接到业务处理的端到端流程，包括ALPN协商、HTTP/2帧编解码、流级处理与响应写出。

```mermaid
sequenceDiagram
participant Client as "客户端"
participant Server as "Netty服务器"
participant SSL as "SslContext/ALPN"
participant Codec as "Http2FrameCodec"
participant Biz as "业务处理器"
Client->>Server : TCP连接
Server->>SSL : TLS握手+ALPN协商(HTTP/2或HTTP/1.1)
alt ALPN=HTTP/2
SSL-->>Codec : 建立HTTP/2连接
Client->>Codec : HEADERS/DATA帧(多路复用)
Codec->>Biz : 分发到对应流处理器
Biz-->>Codec : 返回HEADERS/DATA帧
Codec-->>Client : 编码并发送帧
else ALPN=HTTP/1.1
SSL-->>Server : 走HTTP/1.1分支
end
```

**图表来源**
- [Http2Server.java:52-97](file://example/src/main/java/io/netty/example/http2/helloworld/server/Http2Server.java#L52-L97)
- [Http2ServerInitializer.java:70-110](file://example/src/main/java/io/netty/example/http2/helloworld/server/Http2ServerInitializer.java#L70-L110)
- [Http2StaticFileServerInitializer.java:34-40](file://example/src/main/java/io/netty/example/http2/file/Http2StaticFileServerInitializer.java#L34-L40)

## 详细组件分析

### 组件A：HelloWorld HTTP/2服务器（明文升级与ALPN）
- 启动流程：创建EventLoopGroup、ServerBootstrap，绑定端口，注册LoggingHandler与Http2ServerInitializer。
- 协议协商：
  - TLS模式：SslContextBuilder配置ciphers与applicationProtocolConfig，声明HTTP_2与HTTP_1_1。
  - 明文模式：使用CleartextHttp2ServerUpgradeHandler与HttpServerUpgradeHandler完成HTTP到HTTP/2的升级。
- 业务处理：HelloWorldHttp2Handler实现Http2FrameListener，处理onHeadersRead/onDataRead，构造HTTP/2响应头与DATA帧。

```mermaid
classDiagram
class Http2Server {
+main(args)
+configureSsl()
}
class Http2ServerInitializer {
+initChannel(ch)
-configureSsl(ch)
-configureClearText(ch)
}
class HelloWorldHttp2Handler {
+userEventTriggered(ctx, evt)
+onHeadersRead(ctx, streamId, headers, ...)
+onDataRead(ctx, streamId, data, ...)
-sendResponse(ctx, streamId, payload)
}
Http2Server --> Http2ServerInitializer : "注册pipeline"
Http2ServerInitializer --> HelloWorldHttp2Handler : "升级/ALPN后使用"
```

**图表来源**
- [Http2Server.java:52-97](file://example/src/main/java/io/netty/example/http2/helloworld/server/Http2Server.java#L52-L97)
- [Http2ServerInitializer.java:70-110](file://example/src/main/java/io/netty/example/http2/helloworld/server/Http2ServerInitializer.java#L70-L110)
- [HelloWorldHttp2Handler.java:69-116](file://example/src/main/java/io/netty/example/http2/helloworld/server/HelloWorldHttp2Handler.java#L69-L116)

**章节来源**
- [Http2Server.java:52-97](file://example/src/main/java/io/netty/example/http2/helloworld/server/Http2Server.java#L52-L97)
- [Http2ServerInitializer.java:70-110](file://example/src/main/java/io/netty/example/http2/helloworld/server/Http2ServerInitializer.java#L70-L110)
- [HelloWorldHttp2Handler.java:69-116](file://example/src/main/java/io/netty/example/http2/helloworld/server/HelloWorldHttp2Handler.java#L69-L116)

### 组件B：多路复用与流优先级
- 多路复用：通过Http2MultiplexHandler将同一连接的多个流路由到统一的业务处理器，简化流级逻辑。
- 流优先级：HTTP/2允许在HEADERS/PRIORITY帧中指定streamDependency、weight、exclusive，示例处理器实现了onPriorityRead回调接口，可用于记录或调整调度策略。
- 帧级处理：HelloWorldHttp2Handler（multiplex）基于ChannelDuplexHandler接收Http2HeadersFrame/Http2DataFrame，按需释放缓冲区并构造响应。

```mermaid
flowchart TD
Start(["收到HTTP/2帧"]) --> CheckType{"消息类型?"}
CheckType --> |Http2HeadersFrame| Headers["解析请求头/优先级"]
CheckType --> |Http2DataFrame| Data["读取数据体/检查endStream"]
Headers --> Priority{"是否携带PRIORITY?"}
Priority --> |是| Record["记录streamDependency/weight/exclusive"]
Priority --> |否| Next["继续处理"]
Data --> EndStream{"isEndStream?"}
EndStream --> |是| Respond["构造响应头+DATA帧"]
EndStream --> |否| Release["释放缓冲区"]
Respond --> Flush["flush写出"]
Record --> Next
Next --> End(["结束"])
Release --> End
Flush --> End
```

**图表来源**
- [Http2ServerInitializer.java（多路复用）:92-111](file://example/src/main/java/io/netty/example/http2/helloworld/multiplex/server/Http2ServerInitializer.java#L92-L111)
- [HelloWorldHttp2Handler.java（多路复用）:51-99](file://example/src/main/java/io/netty/example/http2/helloworld/multiplex/server/HelloWorldHttp2Handler.java#L51-L99)
- [HelloWorldHttp2Handler.java:124-127](file://example/src/main/java/io/netty/example/http2/helloworld/server/HelloWorldHttp2Handler.java#L124-L127)

**章节来源**
- [Http2Server.java（多路复用）:52-97](file://example/src/main/java/io/netty/example/http2/helloworld/multiplex/server/Http2Server.java#L52-L97)
- [Http2ServerInitializer.java（多路复用）:92-111](file://example/src/main/java/io/netty/example/http2/helloworld/multiplex/server/Http2ServerInitializer.java#L92-L111)
- [HelloWorldHttp2Handler.java（多路复用）:51-99](file://example/src/main/java/io/netty/example/http2/helloworld/multiplex/server/HelloWorldHttp2Handler.java#L51-L99)

### 组件C：静态资源服务（分块发送与缓存头）
- 初始化：仅TLS+ALPN，Pipeline包含Ssl、Http2FrameCodec、ChunkedWriteHandler与业务处理器。
- 请求处理：
  - 校验方法与URI安全性，解析路径并判断目录/文件。
  - 若存在If-Modified-Since且与文件修改时间一致，返回304。
  - 设置Content-Type、Date、Expires、Cache-Control、Last-Modified等缓存头。
  - 使用Http2DataChunkedInput与ChunkedFile分块发送文件内容，并通过ProgressiveFuture监听传输进度。

```mermaid
flowchart TD
Req(["收到Http2HeadersFrame"]) --> Method{"方法是否为GET?"}
Method --> |否| Err405["返回405"]
Method --> |是| Sanitize["URL解码与安全校验"]
Sanitize --> Exists{"文件存在且可读?"}
Exists --> |否| Err404["返回404"]
Exists --> Dir{"是否目录?"}
Dir --> |是| Redirect["重定向或列出目录"]
Dir --> |否| CacheCheck{"If-Modified-Since匹配?"}
CacheCheck --> |是| NotModified["返回304"]
CacheCheck --> |否| OpenFile["打开RandomAccessFile"]
OpenFile --> SetHeaders["设置Content-Type/Date/Cache头"]
SetHeaders --> Chunked["Http2DataChunkedInput + ChunkedFile"]
Chunked --> Progress["监听传输进度"]
Progress --> Done(["完成"])
```

**图表来源**
- [Http2StaticFileServerInitializer.java:34-40](file://example/src/main/java/io/netty/example/http2/file/Http2StaticFileServerInitializer.java#L34-L40)
- [Http2StaticFileServerHandler.java:117-213](file://example/src/main/java/io/netty/example/http2/file/Http2StaticFileServerHandler.java#L117-L213)

**章节来源**
- [Http2StaticFileServer.java:40-75](file://example/src/main/java/io/netty/example/http2/file/Http2StaticFileServer.java#L40-L75)
- [Http2StaticFileServerInitializer.java:34-40](file://example/src/main/java/io/netty/example/http2/file/Http2StaticFileServerInitializer.java#L34-L40)
- [Http2StaticFileServerHandler.java:117-213](file://example/src/main/java/io/netty/example/http2/file/Http2StaticFileServerHandler.java#L117-L213)

### 组件D：Tiles示例（HTTP/1.1与HTTP/2双协议）
- 协议协商：Http2OrHttpHandler继承ApplicationProtocolNegotiationHandler，根据ALPN结果分别配置HTTP/2或HTTP/1.1 Pipeline。
- HTTP/2分支：使用InboundHttp2ToHttpAdapter将HTTP/2帧转为HTTP/1.1对象，便于复用现有HTTP逻辑；随后添加Http2RequestHandler处理页面与图片请求。
- 动态内容：根据查询参数计算延迟，模拟并发加载效果；图片来自ImageCache，HTML由Html类组装。

```mermaid
sequenceDiagram
participant Client as "客户端"
participant Negotiator as "Http2OrHttpHandler"
participant Adapter as "InboundHttp2ToHttpAdapter"
participant Handler as "Http2RequestHandler"
Client->>Negotiator : ALPN协商(HTTP/2)
Negotiator->>Adapter : 配置HTTP/2→HTTP/1.1适配
Client->>Adapter : HEADERS/DATA帧
Adapter->>Handler : FullHttpRequest
Handler->>Handler : 解析参数/生成响应
Handler-->>Adapter : FullHttpResponse
Adapter-->>Client : HTTP/2帧
```

**图表来源**
- [Http2OrHttpHandler.java:41-74](file://example/src/main/java/io/netty/example/http2/tiles/Http2OrHttpHandler.java#L41-L74)
- [Http2RequestHandler.java:54-115](file://example/src/main/java/io/netty/example/http2/tiles/Http2RequestHandler.java#L54-L115)

**章节来源**
- [Http2Server.java（tiles）:54-86](file://example/src/main/java/io/netty/example/http2/tiles/Http2Server.java#L54-L86)
- [Http2OrHttpHandler.java:41-74](file://example/src/main/java/io/netty/example/http2/tiles/Http2OrHttpHandler.java#L41-L74)
- [Http2RequestHandler.java:54-115](file://example/src/main/java/io/netty/example/http2/tiles/Http2RequestHandler.java#L54-L115)

## 依赖关系分析
- 外部依赖：
  - Netty Core：Channel、EventLoopGroup、ServerBootstrap等。
  - Netty Handler：SslContext、Http2FrameCodec、HttpServerUpgradeHandler、Http2MultiplexHandler、ChunkedWriteHandler等。
  - Netty PkiTesting：CertificateBuilder用于自签名证书。
- 内部依赖：
  - 各Server负责启动与SSL/ALPN配置。
  - Initializer负责Pipeline装配与协议分支。
  - Handler负责具体业务逻辑（HelloWorld/StaticFile/Tiles）。

```mermaid
graph LR
S["Http2Server"] --> I["Http2ServerInitializer"]
I --> H["HelloWorldHttp2Handler / StaticFileHandler / TilesHandler"]
I --> C["Http2FrameCodec / UpgradeHandlers"]
S --> SSL["SslContext(ALPN)"]
```

**图表来源**
- [Http2Server.java:52-97](file://example/src/main/java/io/netty/example/http2/helloworld/server/Http2Server.java#L52-L97)
- [Http2ServerInitializer.java:70-110](file://example/src/main/java/io/netty/example/http2/helloworld/server/Http2ServerInitializer.java#L70-L110)
- [Http2StaticFileServer.java:40-75](file://example/src/main/java/io/netty/example/http2/file/Http2StaticFileServer.java#L40-L75)

**章节来源**
- [Http2Server.java:52-97](file://example/src/main/java/io/netty/example/http2/helloworld/server/Http2Server.java#L52-L97)
- [Http2ServerInitializer.java:70-110](file://example/src/main/java/io/netty/example/http2/helloworld/server/Http2ServerInitializer.java#L70-L110)
- [Http2StaticFileServer.java:40-75](file://example/src/main/java/io/netty/example/http2/file/Http2StaticFileServer.java#L40-L75)

## 性能考量与调优
- 连接与线程模型：
  - 使用MultiThreadIoEventLoopGroup与NioIoHandler，合理设置SO_BACKLOG（示例为1024），避免连接积压。
- 流控制与背压：
  - HTTP/2窗口机制由框架自动管理；在业务侧应避免阻塞IO，尽量异步写出；对大数据量使用ChunkedWriteHandler与Http2DataChunkedInput，配合ProgressiveFuture监听进度，防止内存膨胀。
- 头部压缩与大小限制：
  - 示例中通过InboundHttp2ToHttpAdapter设置maxContentLength，防止超大请求体导致OOM；生产环境应结合HPACK最大头列表大小进行防护。
- 缓存与重复请求：
  - 静态文件服务设置Date/Expires/Cache-Control/Last-Modified，并利用If-Modified-Since返回304，减少带宽与CPU消耗。
- 监控与指标：
  - 使用LoggingHandler与UserEventLogger记录关键事件；对文件传输使用ProgressiveFuture监听进度，统计吞吐与耗时。
- 调优建议：
  - 根据CPU核数调整EventLoop线程数；对高并发场景启用零拷贝（如Epoll/Kqueue平台）；合理设置堆外内存与DirectBuffer大小；对大文件传输启用分块与限速策略。

[本节为通用指导，不直接分析具体文件]

## 故障诊断与排错
- 常见异常：
  - 协议协商失败：检查ALPN配置与Cipher套件是否符合HTTP/2规范。
  - 明文升级失败：确认CleartextHttp2ServerUpgradeHandler与HttpServerUpgradeHandler顺序正确。
  - 内存溢出：检查maxContentLength与缓冲区释放逻辑（例如未endStream的数据需release）。
- 定位方法：
  - 启用LoggingHandler查看Pipeline事件；在业务处理器中捕获exceptionCaught并打印堆栈。
  - 对文件传输使用ProgressiveFuture监听，观察progress与total，定位卡顿点。
- 恢复策略：
  - 对异常连接及时close；对部分失败的传输，依据状态码返回错误响应（如404/405/500）。

**章节来源**
- [HelloWorldHttp2Handler.java:80-84](file://example/src/main/java/io/netty/example/http2/helloworld/server/HelloWorldHttp2Handler.java#L80-L84)
- [HelloWorldHttp2Handler.java（多路复用）:43-48](file://example/src/main/java/io/netty/example/http2/helloworld/multiplex/server/HelloWorldHttp2Handler.java#L43-L48)
- [Http2StaticFileServerHandler.java:215-221](file://example/src/main/java/io/netty/example/http2/file/Http2StaticFileServerHandler.java#L215-L221)

## 结论
本系列示例展示了Netty在HTTP/2上的完整实践路径：从TLS/ALPN协商、明文升级到HTTP/2，再到多路复用、流优先级、静态资源分块发送与动态内容生成。通过合理的Pipeline装配、流控制与背压处理、缓存策略与监控手段，可以在高并发场景下获得稳定且高效的HTTP/2服务能力。生产环境中，建议结合HPACK头大小限制、窗口控制与平台优化（Epoll/Kqueue）进一步提升性能与稳定性。