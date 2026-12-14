# 基础WebSocket通信

<cite>
**本文引用的文件**   
- [WebSocketServerProtocolHandler.java](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketServerProtocolHandler.java)
- [WebSocketClientProtocolHandler.java](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketClientProtocolHandler.java)
- [WebSocketServerProtocolHandshakeHandler.java](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketServerProtocolHandshakeHandler.java)
- [WebSocketClientProtocolHandshakeHandler.java](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketClientProtocolHandshakeHandler.java)
- [WebSocketFrame.java](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketFrame.java)
- [WebSocket00FrameDecoder.java](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocket00FrameDecoder.java)
- [WebSocketClientCompressionHandler.java](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/extensions/compression/WebSocketClientCompressionHandler.java)
- [WebSocketServerCompressionHandler.java](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/extensions/compression/WebSocketServerCompressionHandler.java)
- [WebSocketExtension.java](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/extensions/WebSocketExtension.java)
- [WebSocketServerExtension.java](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/extensions/WebSocketServerExtension.java)
- [PerFrameDeflateDecoder.java](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/extensions/compression/PerFrameDeflateDecoder.java)
- [WebSocketServer.java](file://example/src/main/java/io/netty/example/http/websocketx/server/WebSocketServer.java)
- [WebSocketFrameHandler.java](file://example/src/main/java/io/netty/example/http/websocketx/server/WebSocketFrameHandler.java)
- [WebSocketClient.java](file://example/src/main/java/io/netty/example/http/websocketx/client/WebSocketClient.java)
- [WebSocketClientHandler.java](file://example/src/main/java/io/netty/example/http/websocketx/client/WebSocketClientHandler.java)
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
本文件面向使用 Netty 构建 WebSocket 的开发者，系统性讲解基于 Netty 的 WebSocket 服务端与客户端实现流程，包括握手协议处理、连接建立、消息收发、版本兼容（00/07/08/13）、帧类型使用、异常处理、连接状态管理与资源清理等最佳实践。文档同时提供代码级流程图与时序图，帮助读者快速理解并落地生产级实现。

## 项目结构
Netty 的 WebSocket 能力集中在 codec-http 模块中，示例位于 example 模块：
- 协议处理器与握手：WebSocketServerProtocolHandler、WebSocketClientProtocolHandler 及其握手处理器
- 帧编解码：WebSocketFrame 及不同版本的解码器（如 V00）
- 扩展与压缩：WebSocketExtension、WebSocketServerExtension、压缩编解码器
- 示例工程：WebSocketServer、WebSocketFrameHandler、WebSocketClient、WebSocketClientHandler

```mermaid
graph TB
subgraph "示例服务"
Srv["WebSocketServer<br/>启动与引导"]
SrvInit["WebSocketServerInitializer<br/>管道装配"]
SrvHdl["WebSocketFrameHandler<br/>业务处理"]
end
subgraph "协议栈(服务端)"
SHS["WebSocketServerProtocolHandshakeHandler<br/>HTTP升级握手"]
SPH["WebSocketServerProtocolHandler<br/>协议处理/Close/Ping/Pong"]
U8["Utf8FrameValidator<br/>UTF-8校验"]
end
subgraph "协议栈(客户端)"
CHS["WebSocketClientProtocolHandshakeHandler<br/>发起握手/完成握手"]
CPH["WebSocketClientProtocolHandler<br/>协议处理/Close/Ping/Pong"]
CCmp["WebSocketClientCompressionHandler<br/>压缩扩展"]
end
subgraph "帧与扩展"
WF["WebSocketFrame<br/>帧基类"]
Ext["WebSocketExtension / WebSocketServerExtension"]
Def["PerFrameDeflateDecoder<br/>逐帧解压"]
end
Srv --> SrvInit --> SHS --> SPH --> U8 --> SrvHdl
SrvInit -.->|可选| CCmp
CHS --> CPH
CPH --> CCmp
SPH --- WF
CPH --- WF
CCmp --- Ext
CCmp --- Def
```

图表来源
- [WebSocketServer.java:48-75](file://example/src/main/java/io/netty/example/http/websocketx/server/WebSocketServer.java#L48-L75)
- [WebSocketServerProtocolHandshakeHandler.java:46-124](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketServerProtocolHandshakeHandler.java#L46-L124)
- [WebSocketServerProtocolHandler.java:54-288](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketServerProtocolHandler.java#L54-L288)
- [WebSocketClientProtocolHandshakeHandler.java:30-135](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketClientProtocolHandshakeHandler.java#L30-L135)
- [WebSocketClientProtocolHandler.java:48-435](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketClientProtocolHandler.java#L48-L435)
- [WebSocketFrame.java:25-110](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketFrame.java#L25-L110)
- [WebSocketClientCompressionHandler.java:21-34](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/extensions/compression/WebSocketClientCompressionHandler.java#L21-L34)
- [WebSocketServerCompressionHandler.java:20-37](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/extensions/compression/WebSocketServerCompressionHandler.java#L20-L37)
- [WebSocketExtension.java:18-42](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/extensions/WebSocketExtension.java#L18-L42)
- [WebSocketServerExtension.java:18-32](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/extensions/WebSocketServerExtension.java#L18-L32)
- [PerFrameDeflateDecoder.java:59-79](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/extensions/compression/PerFrameDeflateDecoder.java#L59-L79)

章节来源
- [WebSocketServer.java:48-75](file://example/src/main/java/io/netty/example/http/websocketx/server/WebSocketServer.java#L48-L75)
- [WebSocketClient.java:59-148](file://example/src/main/java/io/netty/example/http/websocketx/client/WebSocketClient.java#L59-L148)

## 核心组件
- 服务端协议处理器
  - WebSocketServerProtocolHandler：负责握手后的协议处理（Close/Ping/Pong），将数据帧透传给下游；在 handlerAdded 时自动注入握手处理器和 UTF-8 校验器。
  - WebSocketServerProtocolHandshakeHandler：处理 HTTP Upgrade 请求，校验路径与 Origin，选择 Handshaker，执行握手并触发用户事件。
- 客户端协议处理器
  - WebSocketClientProtocolHandler：负责握手后的协议处理（Close/Ping/Pong），在 handlerAdded 时注入握手处理器和 UTF-8 校验器。
  - WebSocketClientProtocolHandshakeHandler：在 channelActive 时发起握手，接收 FullHttpResponse 并完成握手，触发用户事件。
- 帧与扩展
  - WebSocketFrame：所有 WebSocket 帧的抽象基类，包含 finalFragment、rsv 等字段。
  - WebSocketExtension / WebSocketServerExtension：扩展点接口，用于协商扩展（如压缩）。
  - 压缩扩展：WebSocketClientCompressionHandler / WebSocketServerCompressionHandler，配合 PerFrameDeflateDecoder 进行逐帧压缩/解压。
- 示例
  - WebSocketServer / WebSocketFrameHandler：服务端启动与文本回显处理。
  - WebSocketClient / WebSocketClientHandler：客户端连接、握手、发送/接收帧、关闭连接。

章节来源
- [WebSocketServerProtocolHandler.java:54-288](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketServerProtocolHandler.java#L54-L288)
- [WebSocketServerProtocolHandshakeHandler.java:46-195](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketServerProtocolHandshakeHandler.java#L46-L195)
- [WebSocketClientProtocolHandler.java:48-435](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketClientProtocolHandler.java#L48-L435)
- [WebSocketClientProtocolHandshakeHandler.java:30-135](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketClientProtocolHandshakeHandler.java#L30-L135)
- [WebSocketFrame.java:25-110](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketFrame.java#L25-L110)
- [WebSocketExtension.java:18-42](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/extensions/WebSocketExtension.java#L18-L42)
- [WebSocketServerExtension.java:18-32](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/extensions/WebSocketServerExtension.java#L18-L32)
- [WebSocketClientCompressionHandler.java:21-34](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/extensions/compression/WebSocketClientCompressionHandler.java#L21-L34)
- [WebSocketServerCompressionHandler.java:20-37](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/extensions/compression/WebSocketServerCompressionHandler.java#L20-L37)
- [PerFrameDeflateDecoder.java:59-79](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/extensions/compression/PerFrameDeflateDecoder.java#L59-L79)
- [WebSocketFrameHandler.java:29-55](file://example/src/main/java/io/netty/example/http/websocketx/server/WebSocketFrameHandler.java#L29-L55)
- [WebSocketClientHandler.java:54-125](file://example/src/main/java/io/netty/example/http/websocketx/client/WebSocketClientHandler.java#L54-L125)

## 架构总览
下图展示一次完整的 WebSocket 握手与后续消息收发的端到端流程，涵盖服务端与客户端的关键处理器交互。

```mermaid
sequenceDiagram
participant Client as "客户端应用"
participant CPH as "WebSocketClientProtocolHandler"
participant CHS as "WebSocketClientProtocolHandshakeHandler"
participant Server as "服务端应用"
participant SHS as "WebSocketServerProtocolHandshakeHandler"
participant SPH as "WebSocketServerProtocolHandler"
Client->>CPH : 写入TextWebSocketFrame
CPH->>CHS : (若未握手) 触发握手
CHS->>Server : HTTP Upgrade 请求
Server->>SHS : 解析HttpRequest
SHS->>SPH : 选择Handshaker并执行handshake()
SPH-->>SHS : 握手成功/失败
SHS-->>CHS : FullHttpResponse
CHS->>CPH : finishHandshake() 完成握手
CPH-->>Client : 触发HANDSHAKE_COMPLETE事件
Client->>CPH : 继续发送TextWebSocketFrame
CPH->>SPH : 透传数据帧
SPH-->>Server : 业务处理(如回显)
```

图表来源
- [WebSocketClientProtocolHandshakeHandler.java:53-99](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketClientProtocolHandshakeHandler.java#L53-L99)
- [WebSocketServerProtocolHandshakeHandler.java:64-124](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketServerProtocolHandshakeHandler.java#L64-L124)
- [WebSocketServerProtocolHandler.java:220-288](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketServerProtocolHandler.java#L220-L288)
- [WebSocketClientProtocolHandler.java:406-435](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketClientProtocolHandler.java#L406-L435)

## 详细组件分析

### 服务端握手与协议处理
- 握手阶段
  - WebSocketServerProtocolHandshakeHandler 接收 HttpRequest，校验是否为 WebSocket 路径与 Origin，选择 Handshaker，设置 Channel Attribute，移除自身后调用 handshaker.handshake()，并在完成后触发 HANDSHAKE_COMPLETE 与 HandshakeComplete 事件。
  - 支持握手超时控制，超时则触发 HANDSHAKE_TIMEOUT 并关闭连接。
- 协议处理阶段
  - WebSocketServerProtocolHandler 在 decode 中处理 CloseWebSocketFrame，按 RFC 6455 语义回复 Close 或关闭连接；其余帧透传给下游。
  - handlerAdded 时自动注入握手处理器与 UTF-8 校验器（可配置）。

```mermaid
flowchart TD
Start(["收到HttpRequest"]) --> CheckPath{"是否WebSocket路径?"}
CheckPath --> |否| FireNext["转发给下游处理"]
CheckPath --> |是| CheckOrigin{"Origin允许?"}
CheckOrigin --> |否| SendForbidden["返回403并关闭"]
CheckOrigin --> |是| ResolveHandshaker["解析Handshaker"]
ResolveHandshaker --> HasHandshaker{"是否存在?"}
HasHandshaker --> |否| SendUnsupported["返回不支持版本响应"]
HasHandshaker --> |是| SetAttr["设置Channel属性"]
SetAttr --> RemoveSelf["从Pipeline移除自身"]
RemoveSelf --> DoHandshake["执行handshake()"]
DoHandshake --> Success{"握手成功?"}
Success --> |是| TriggerEvents["触发HANDSHAKE_COMPLETE与HandshakeComplete"]
Success --> |否| FailEvent["触发异常/失败"]
TriggerEvents --> End(["进入协议处理阶段"])
FailEvent --> End
```

图表来源
- [WebSocketServerProtocolHandshakeHandler.java:64-124](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketServerProtocolHandshakeHandler.java#L64-L124)
- [WebSocketServerProtocolHandshakeHandler.java:172-193](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketServerProtocolHandshakeHandler.java#L172-L193)
- [WebSocketServerProtocolHandler.java:220-288](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketServerProtocolHandler.java#L220-L288)

章节来源
- [WebSocketServerProtocolHandshakeHandler.java:46-195](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketServerProtocolHandshakeHandler.java#L46-L195)
- [WebSocketServerProtocolHandler.java:54-288](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketServerProtocolHandler.java#L54-L288)

### 客户端握手与协议处理
- 握手阶段
  - WebSocketClientProtocolHandshakeHandler 在 channelActive 时发起握手，监听 Future；收到 FullHttpResponse 后调用 finishHandshake()，触发 HANDSHAKE_COMPLETE 并从 Pipeline 移除自身。
  - 支持握手超时控制，超时触发 HANDSHAKE_TIMEOUT 并关闭连接。
- 协议处理阶段
  - WebSocketClientProtocolHandler 在 decode 中处理 CloseWebSocketFrame（默认直接关闭连接），其余帧透传给下游。
  - handlerAdded 时自动注入握手处理器与 UTF-8 校验器（可配置）。

```mermaid
sequenceDiagram
participant App as "客户端应用"
participant CPH as "WebSocketClientProtocolHandler"
participant CHS as "WebSocketClientProtocolHandshakeHandler"
participant Srv as "服务端"
App->>CPH : 连接建立
CPH->>CHS : channelActive()
CHS->>Srv : 发送Upgrade请求
Srv-->>CHS : FullHttpResponse
CHS->>CPH : finishHandshake()
CPH-->>App : 触发HANDSHAKE_COMPLETE
App->>CPH : 发送TextWebSocketFrame
CPH->>Srv : 透传数据帧
```

图表来源
- [WebSocketClientProtocolHandshakeHandler.java:53-99](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketClientProtocolHandshakeHandler.java#L53-L99)
- [WebSocketClientProtocolHandler.java:406-435](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketClientProtocolHandler.java#L406-L435)

章节来源
- [WebSocketClientProtocolHandshakeHandler.java:30-135](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketClientProtocolHandshakeHandler.java#L30-L135)
- [WebSocketClientProtocolHandler.java:48-435](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketClientProtocolHandler.java#L48-L435)

### 帧类型与数据格式
- WebSocketFrame 是所有帧的抽象基类，包含 finalFragment 与 rsv 位，用于分片与扩展标记。
- 常见帧类型：
  - TextWebSocketFrame：文本帧，适合字符串消息。
  - BinaryWebSocketFrame：二进制帧，适合任意字节数据。
  - CloseWebSocketFrame：关闭帧，携带状态码与原因。
  - PingWebSocketFrame / PongWebSocketFrame：心跳保活。
  - ContinuationWebSocketFrame：延续帧，用于长消息分片。
- 旧版本（V00）解码器对文本帧有额外约束（例如不允许包含 0xFF 分隔符），超出最大长度会抛出 TooLongFrameException。

章节来源
- [WebSocketFrame.java:25-110](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketFrame.java#L25-L110)
- [WebSocket00FrameDecoder.java:109-148](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocket00FrameDecoder.java#L109-L148)

### 版本差异与兼容性处理（00/07/08/13）
- 版本选择
  - 客户端通过 WebSocketVersion 指定目标版本（如 V13 对应 RFC 6455），也可选择 V08/V00 以兼容旧浏览器。
  - 服务端通过 HandshakerFactory 根据请求头与配置选择合适的 Handshaker。
- 兼容性要点
  - V00 文本帧禁止包含 0xFF 分隔符，且解码逻辑与后续版本不同。
  - V07/V08 使用 Sec-WebSocket-Origin 替代 Origin，服务端需同时检查两个头部。
  - V13（RFC 6455）要求掩码（mask）与标准帧格式，客户端默认启用掩码。
- 扩展协商
  - 通过 WebSocketExtension / WebSocketServerExtension 接口协商扩展（如压缩），握手完成后创建编码器/解码器。

章节来源
- [WebSocketClient.java:97-104](file://example/src/main/java/io/netty/example/http/websocketx/client/WebSocketClient.java#L97-L104)
- [WebSocketServerProtocolHandshakeHandler.java:126-145](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketServerProtocolHandshakeHandler.java#L126-L145)
- [WebSocket00FrameDecoder.java:109-148](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocket00FrameDecoder.java#L109-L148)
- [WebSocketExtension.java:18-42](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/extensions/WebSocketExtension.java#L18-L42)
- [WebSocketServerExtension.java:18-32](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/extensions/WebSocketServerExtension.java#L18-L32)

### 压缩扩展（可选）
- 客户端与服务端均可加入压缩扩展处理器，握手协商成功后对 Text/Binary/Continuation 帧进行压缩/解压。
- 压缩扩展通过 RSV1 位标记，PerFrameDeflateDecoder 判断是否需要跳过或处理。

章节来源
- [WebSocketClientCompressionHandler.java:21-34](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/extensions/compression/WebSocketClientCompressionHandler.java#L21-L34)
- [WebSocketServerCompressionHandler.java:20-37](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/extensions/compression/WebSocketServerCompressionHandler.java#L20-L37)
- [PerFrameDeflateDecoder.java:59-79](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/extensions/compression/PerFrameDeflateDecoder.java#L59-L79)

### 示例：服务端与客户端完整流程
- 服务端
  - WebSocketServer 启动 NIO 服务器，绑定端口，装配 WebSocketServerInitializer。
  - WebSocketFrameHandler 接收 TextWebSocketFrame 并回显大写文本，同时在握手完成后移除索引页处理器。
- 客户端
  - WebSocketClient 解析 URL，选择 ws/wss，构建 SSLContext（如需），装配 HttpClientCodec、HttpObjectAggregator、压缩扩展处理器与业务处理器。
  - WebSocketClientHandler 在 channelActive 时发起握手，完成握手后发送/接收帧，支持 ping/bye 命令。

```mermaid
classDiagram
class WebSocketServer {
+main(args)
}
class WebSocketFrameHandler {
+channelRead0(ctx, frame)
+userEventTriggered(ctx, evt)
}
class WebSocketClient {
+main(args)
}
class WebSocketClientHandler {
+handlerAdded(ctx)
+channelActive(ctx)
+channelInactive(ctx)
+channelRead0(ctx, msg)
+exceptionCaught(ctx, cause)
}
WebSocketServer --> WebSocketFrameHandler : "装配到Pipeline"
WebSocketClient --> WebSocketClientHandler : "装配到Pipeline"
```

图表来源
- [WebSocketServer.java:48-75](file://example/src/main/java/io/netty/example/http/websocketx/server/WebSocketServer.java#L48-L75)
- [WebSocketFrameHandler.java:29-55](file://example/src/main/java/io/netty/example/http/websocketx/server/WebSocketFrameHandler.java#L29-L55)
- [WebSocketClient.java:59-148](file://example/src/main/java/io/netty/example/http/websocketx/client/WebSocketClient.java#L59-L148)
- [WebSocketClientHandler.java:54-125](file://example/src/main/java/io/netty/example/http/websocketx/client/WebSocketClientHandler.java#L54-L125)

章节来源
- [WebSocketServer.java:48-75](file://example/src/main/java/io/netty/example/http/websocketx/server/WebSocketServer.java#L48-L75)
- [WebSocketFrameHandler.java:29-55](file://example/src/main/java/io/netty/example/http/websocketx/server/WebSocketFrameHandler.java#L29-L55)
- [WebSocketClient.java:59-148](file://example/src/main/java/io/netty/example/http/websocketx/client/WebSocketClient.java#L59-L148)
- [WebSocketClientHandler.java:54-125](file://example/src/main/java/io/netty/example/http/websocketx/client/WebSocketClientHandler.java#L54-L125)

## 依赖关系分析
- 处理器耦合
  - WebSocketServerProtocolHandler 与 WebSocketServerProtocolHandshakeHandler 通过 Channel Attribute 共享 Handshaker 引用，避免重复创建。
  - WebSocketClientProtocolHandler 与 WebSocketClientProtocolHandshakeHandler 通过内部 Promise 协调握手生命周期。
- 外部依赖
  - HTTP 编解码（HttpClientCodec、HttpObjectAggregator）为握手阶段必需。
  - SSL/TLS（SslContext）用于 wss 场景。
  - 压缩扩展（WebSocketClientCompressionHandler / WebSocketServerCompressionHandler）可选，依赖扩展协商结果。

```mermaid
graph LR
A["WebSocketServerProtocolHandler"] --> B["WebSocketServerProtocolHandshakeHandler"]
C["WebSocketClientProtocolHandler"] --> D["WebSocketClientProtocolHandshakeHandler"]
E["WebSocketClientCompressionHandler"] --> F["PerFrameDeflateDecoder"]
G["WebSocketServerCompressionHandler"] --> F
H["WebSocketExtension"] --> I["WebSocketServerExtension"]
```

图表来源
- [WebSocketServerProtocolHandler.java:220-288](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketServerProtocolHandler.java#L220-L288)
- [WebSocketClientProtocolHandler.java:406-435](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketClientProtocolHandler.java#L406-L435)
- [WebSocketClientCompressionHandler.java:21-34](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/extensions/compression/WebSocketClientCompressionHandler.java#L21-L34)
- [WebSocketServerCompressionHandler.java:20-37](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/extensions/compression/WebSocketServerCompressionHandler.java#L20-L37)
- [WebSocketExtension.java:18-42](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/extensions/WebSocketExtension.java#L18-L42)
- [WebSocketServerExtension.java:18-32](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/extensions/WebSocketServerExtension.java#L18-L32)

章节来源
- [WebSocketServerProtocolHandler.java:54-288](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketServerProtocolHandler.java#L54-L288)
- [WebSocketClientProtocolHandler.java:48-435](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketClientProtocolHandler.java#L48-L435)
- [WebSocketClientCompressionHandler.java:21-34](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/extensions/compression/WebSocketClientCompressionHandler.java#L21-L34)
- [WebSocketServerCompressionHandler.java:20-37](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/extensions/compression/WebSocketServerCompressionHandler.java#L20-L37)
- [WebSocketExtension.java:18-42](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/extensions/WebSocketExtension.java#L18-L42)
- [WebSocketServerExtension.java:18-32](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/extensions/WebSocketServerExtension.java#L18-L32)

## 性能考量
- 帧大小限制：合理设置 maxFramePayloadLength，避免过大帧导致内存压力。
- 掩码策略：客户端默认启用掩码以保证标准兼容；与非标准服务端通信时可关闭以提升性能。
- 压缩扩展：对大文本/二进制数据开启压缩可降低带宽占用，但会增加 CPU 开销。
- UTF-8 校验：开启 Utf8FrameValidator 可在协议层提前发现非法字符，减少业务层错误分支。
- 握手超时：配置合理的 handshakeTimeoutMillis，避免长时间挂起占用资源。

[本节为通用指导，不直接分析具体文件]

## 故障排查指南
- 握手失败
  - 检查 WebSocket 路径与 Origin 配置是否正确。
  - 确认服务端返回的响应状态与支持的版本。
  - 查看握手超时事件（HANDSHAKE_TIMEOUT）与异常信息。
- 连接异常关闭
  - 服务端在握手异常时返回 BAD_REQUEST 并关闭连接。
  - 客户端在握手未完成时通道关闭会触发失败 Promise。
- 帧处理异常
  - 文本帧包含非法字符（UTF-8 校验失败）会被上游校验器拒绝。
  - 旧版本（V00）文本帧禁止包含 0xFF，否则抛出异常。
- 资源清理
  - 确保在异常或关闭时释放引用计数对象（如 ByteBuf）。
  - 握手完成后及时移除握手处理器，避免重复处理。

章节来源
- [WebSocketServerProtocolHandler.java:268-278](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketServerProtocolHandler.java#L268-L278)
- [WebSocketClientProtocolHandshakeHandler.java:68-99](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketClientProtocolHandshakeHandler.java#L68-L99)
- [WebSocket00FrameDecoder.java:109-148](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocket00FrameDecoder.java#L109-L148)

## 结论
通过 Netty 的 WebSocket 协议处理器与握手处理器，可以快速构建高可靠的服务端与客户端。结合版本兼容、扩展协商、帧类型与异常处理机制，能够覆盖从简单回显到复杂业务的全场景需求。建议在生产环境中合理配置帧大小、握手超时、UTF-8 校验与压缩扩展，并结合示例工程进行验证与调优。

[本节为总结性内容，不直接分析具体文件]

## 附录
- 关键 API 路径参考
  - 服务端协议处理器：[WebSocketServerProtocolHandler.java](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketServerProtocolHandler.java)
  - 客户端协议处理器：[WebSocketClientProtocolHandler.java](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketClientProtocolHandler.java)
  - 服务端握手处理器：[WebSocketServerProtocolHandshakeHandler.java](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketServerProtocolHandshakeHandler.java)
  - 客户端握手处理器：[WebSocketClientProtocolHandshakeHandler.java](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketClientProtocolHandshakeHandler.java)
  - 帧基类：[WebSocketFrame.java](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketFrame.java)
  - 示例服务端：[WebSocketServer.java](file://example/src/main/java/io/netty/example/http/websocketx/server/WebSocketServer.java)
  - 示例客户端：[WebSocketClient.java](file://example/src/main/java/io/netty/example/http/websocketx/client/WebSocketClient.java)

[本节为索引性内容，不直接分析具体文件]