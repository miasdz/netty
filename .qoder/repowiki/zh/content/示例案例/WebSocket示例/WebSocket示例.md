# WebSocket示例

<cite>
**本文引用的文件**
- [WebSocketServer.java](file://example/src/main/java/io/netty/example/http/websocketx/server/WebSocketServer.java)
- [WebSocketServerInitializer.java](file://example/src/main/java/io/netty/example/http/websocketx/server/WebSocketServerInitializer.java)
- [WebSocketFrameHandler.java](file://example/src/main/java/io/netty/example/http/websocketx/server/WebSocketFrameHandler.java)
- [WebSocketClient.java](file://example/src/main/java/io/netty/example/http/websocketx/client/WebSocketClient.java)
- [WebSocketClientHandler.java](file://example/src/main/java/io/netty/example/http/websocketx/client/WebSocketClientHandler.java)
- [WebSocketServerHandshakerFactory.java](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketServerHandshakerFactory.java)
- [WebSocketClientProtocolConfig.java](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketClientProtocolConfig.java)
- [TextWebSocketFrame.java](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/TextWebSocketFrame.java)
- [WebSocketDecoderConfig.java](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketDecoderConfig.java)
- [WebSocket00FrameDecoder.java](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocket00FrameDecoder.java)
- [WebSocketFrameAggregator.java](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketFrameAggregator.java)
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
10. [附录](#附录)

## 简介
本示例文档基于 Netty 官方示例与 codec-http 模块中的 WebSocket 实现，系统性讲解如何使用 Netty 构建 WebSocket 服务器与客户端的双向通信。内容涵盖握手协议、帧处理、心跳检测（Ping/Pong）、消息广播、房间管理、用户会话管理等高级特性，并结合实际应用场景（实时聊天室、在线游戏、协作编辑）给出可落地的设计思路与企业级能力（连接池、负载均衡、故障恢复）的扩展建议。

## 项目结构
示例代码位于 example 模块的 http/websocketx 子包中，包含服务端与客户端的最小可用实现：
- 服务端入口与初始化器负责启动服务、装配 Pipeline、完成 HTTP->WebSocket 升级
- 业务处理器处理文本帧并回显
- 客户端通过 Handshaker 发起握手，发送文本帧、Ping 帧，接收响应

```mermaid
graph TB
subgraph "服务端"
WS_Server["WebSocketServer<br/>启动与绑定端口"]
WS_Init["WebSocketServerInitializer<br/>Pipeline 装配"]
WS_Index["WebSocketIndexPageHandler<br/>提供测试页面"]
WS_Protocol["WebSocketServerProtocolHandler<br/>HTTP->WS 升级"]
WS_Compress["WebSocketServerCompressionHandler<br/>压缩扩展"]
WS_Frame["WebSocketFrameHandler<br/>业务处理(回显)"]
end
subgraph "客户端"
WS_Client["WebSocketClient<br/>连接与主循环"]
WS_Client_H["WebSocketClientHandler<br/>握手与帧处理"]
WS_Compress_C["WebSocketClientCompressionHandler<br/>压缩扩展"]
end
WS_Server --> WS_Init
WS_Init --> WS_Index
WS_Init --> WS_Compress
WS_Init --> WS_Protocol
WS_Init --> WS_Frame
WS_Client --> WS_Client_H
WS_Client_H --> WS_Compress_C
```

**图表来源**
- [WebSocketServer.java:48-75](file://example/src/main/java/io/netty/example/http/websocketx/server/WebSocketServer.java#L48-L75)
- [WebSocketServerInitializer.java:29-54](file://example/src/main/java/io/netty/example/http/websocketx/server/WebSocketServerInitializer.java#L29-L54)
- [WebSocketFrameHandler.java:29-54](file://example/src/main/java/io/netty/example/http/websocketx/server/WebSocketFrameHandler.java#L29-L54)
- [WebSocketClient.java:59-147](file://example/src/main/java/io/netty/example/http/websocketx/client/WebSocketClient.java#L59-L147)
- [WebSocketClientHandler.java:54-124](file://example/src/main/java/io/netty/example/http/websocketx/client/WebSocketClientHandler.java#L54-L124)

**章节来源**
- [WebSocketServer.java:48-75](file://example/src/main/java/io/netty/example/http/websocketx/server/WebSocketServer.java#L48-L75)
- [WebSocketServerInitializer.java:29-54](file://example/src/main/java/io/netty/example/http/websocketx/server/WebSocketServerInitializer.java#L29-L54)
- [WebSocketFrameHandler.java:29-54](file://example/src/main/java/io/netty/example/http/websocketx/server/WebSocketFrameHandler.java#L29-L54)
- [WebSocketClient.java:59-147](file://example/src/main/java/io/netty/example/http/websocketx/client/WebSocketClient.java#L59-L147)
- [WebSocketClientHandler.java:54-124](file://example/src/main/java/io/netty/example/http/websocketx/client/WebSocketClientHandler.java#L54-L124)

## 核心组件
- 握手与协议协商
  - 服务端使用 WebSocketServerHandshakerFactory 根据请求头自动选择对应版本的握手器（V00/V07/V08/V13），并支持返回不支持版本时的响应。
  - 客户端通过 WebSocketClientProtocolConfig.Builder 配置 URI、子协议、最大帧长度、是否掩码、UTF-8 校验等参数。
- 帧编解码与聚合
  - TextWebSocketFrame 表示文本帧；WebSocket00FrameDecoder 等提供不同版本的帧解码；WebSocketFrameAggregator 用于聚合分片帧。
  - WebSocketDecoderConfig 控制最大帧载荷长度、掩码策略、扩展开关、UTF-8 校验等。
- 压缩扩展
  - 服务端与客户端分别提供 WebSocketServerCompressionHandler 与 WebSocketClientCompressionHandler，简化压缩扩展的接入。

**章节来源**
- [WebSocketServerHandshakerFactory.java:30-247](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketServerHandshakerFactory.java#L30-L247)
- [WebSocketClientProtocolConfig.java:32-440](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketClientProtocolConfig.java#L32-L440)
- [TextWebSocketFrame.java:22-42](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/TextWebSocketFrame.java#L22-L42)
- [WebSocket00FrameDecoder.java:28-36](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocket00FrameDecoder.java#L28-L36)
- [WebSocketFrameAggregator.java:25-32](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketFrameAggregator.java#L25-L32)
- [WebSocketDecoderConfig.java:20-33](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketDecoderConfig.java#L20-L33)

## 架构总览
下图展示了从 HTTP 升级到 WebSocket 的完整链路，以及客户端与服务端在握手、帧收发、心跳检测上的交互流程。

```mermaid
sequenceDiagram
participant Client as "客户端"
participant C_H as "WebSocketClientHandler"
participant S_Init as "WebSocketServerInitializer"
participant S_Protocol as "WebSocketServerProtocolHandler"
participant S_Frame as "WebSocketFrameHandler"
Client->>C_H : 建立TCP连接
C_H->>C_H : 构造Handshaker(V13)
C_H->>S_Init : HTTP GET /websocket
S_Init-->>C_H : HTTP 101 Switching Protocols
Note over C_H,S_Protocol : 握手完成，进入WebSocket阶段
Client->>S_Frame : 发送TextWebSocketFrame("hello")
S_Frame-->>Client : 回显大写文本
Client->>S_Frame : 发送PingWebSocketFrame
S_Frame-->>Client : PongWebSocketFrame(自动处理)
```

**图表来源**
- [WebSocketClient.java:95-147](file://example/src/main/java/io/netty/example/http/websocketx/client/WebSocketClient.java#L95-L147)
- [WebSocketClientHandler.java:67-124](file://example/src/main/java/io/netty/example/http/websocketx/client/WebSocketClientHandler.java#L67-L124)
- [WebSocketServerInitializer.java:41-54](file://example/src/main/java/io/netty/example/http/websocketx/server/WebSocketServerInitializer.java#L41-L54)
- [WebSocketFrameHandler.java:31-54](file://example/src/main/java/io/netty/example/http/websocketx/server/WebSocketFrameHandler.java#L31-L54)

## 详细组件分析

### 服务端组件分析
- 启动与绑定
  - WebSocketServer 创建 EventLoopGroup、ServerBootstrap，绑定端口并打印访问地址。
- Pipeline 装配
  - WebSocketServerInitializer 依次添加 SSL（可选）、HttpServerCodec、HttpObjectAggregator、索引页处理器、压缩扩展、WebSocketServerProtocolHandler、业务处理器。
- 业务处理
  - WebSocketFrameHandler 仅处理 TextWebSocketFrame，将文本转大写后回显；同时监听握手完成事件以移除索引页处理器。

```mermaid
classDiagram
class WebSocketServer {
+main(args)
+SSL : boolean
+PORT : int
}
class WebSocketServerInitializer {
-sslCtx : SslContext
+initChannel(ch)
}
class WebSocketFrameHandler {
+channelRead0(ctx, frame)
+userEventTriggered(ctx, evt)
}
WebSocketServer --> WebSocketServerInitializer : "设置childHandler"
WebSocketServerInitializer --> WebSocketFrameHandler : "pipeline.addLast"
```

**图表来源**
- [WebSocketServer.java:48-75](file://example/src/main/java/io/netty/example/http/websocketx/server/WebSocketServer.java#L48-L75)
- [WebSocketServerInitializer.java:29-54](file://example/src/main/java/io/netty/example/http/websocketx/server/WebSocketServerInitializer.java#L29-L54)
- [WebSocketFrameHandler.java:29-54](file://example/src/main/java/io/netty/example/http/websocketx/server/WebSocketFrameHandler.java#L29-L54)

**章节来源**
- [WebSocketServer.java:48-75](file://example/src/main/java/io/netty/example/http/websocketx/server/WebSocketServer.java#L48-L75)
- [WebSocketServerInitializer.java:29-54](file://example/src/main/java/io/netty/example/http/websocketx/server/WebSocketServerInitializer.java#L29-L54)
- [WebSocketFrameHandler.java:29-54](file://example/src/main/java/io/netty/example/http/websocketx/server/WebSocketFrameHandler.java#L29-L54)

### 客户端组件分析
- 连接与握手
  - WebSocketClient 解析 URL、选择 ws/wss、构建 SslContext（wss 时）、创建 Bootstrap 并装配 HttpClientCodec、HttpObjectAggregator、压缩扩展与业务处理器。
  - WebSocketClientHandler 在 channelActive 时触发握手，等待握手完成后再处理后续帧。
- 帧收发与心跳
  - 控制台输入“ping”发送 PingWebSocketFrame；其他文本作为 TextWebSocketFrame 发送；收到 Close 帧关闭连接。

```mermaid
sequenceDiagram
participant Main as "WebSocketClient.main"
participant Handler as "WebSocketClientHandler"
participant Server as "服务端"
Main->>Main : 解析URL/端口/Scheme
Main->>Handler : new WebSocketClientHandler(handshaker)
Main->>Server : connect(host,port)
Handler->>Server : handshake()
Server-->>Handler : 101 Switching Protocols
Handler-->>Main : handshakeFuture.setSuccess()
Main->>Handler : 输入文本或"ping"
Handler->>Server : TextWebSocketFrame / PingWebSocketFrame
Server-->>Handler : TextWebSocketFrame / PongWebSocketFrame
```

**图表来源**
- [WebSocketClient.java:64-147](file://example/src/main/java/io/netty/example/http/websocketx/client/WebSocketClient.java#L64-L147)
- [WebSocketClientHandler.java:67-124](file://example/src/main/java/io/netty/example/http/websocketx/client/WebSocketClientHandler.java#L67-L124)

**章节来源**
- [WebSocketClient.java:64-147](file://example/src/main/java/io/netty/example/http/websocketx/client/WebSocketClient.java#L64-L147)
- [WebSocketClientHandler.java:67-124](file://example/src/main/java/io/netty/example/http/websocketx/client/WebSocketClientHandler.java#L67-L124)

### 握手协议与帧处理
- 握手协议
  - 服务端通过 WebSocketServerHandshakerFactory 解析 SEC_WEBSOCKET_VERSION 头，选择对应版本的握手器（V00/V07/V08/V13）。若版本不受支持，返回 UPGRADE_REQUIRED 响应。
- 帧处理
  - 文本帧通过 TextWebSocketFrame 封装；服务端仅处理文本帧，其他类型抛出异常；客户端对收到的帧进行类型判断并输出日志。

```mermaid
flowchart TD
Start(["开始"]) --> ReadReq["读取HTTP请求头"]
ReadReq --> CheckVer{"SEC_WEBSOCKET_VERSION?"}
CheckVer --> |V13| UseV13["创建 V13 握手器"]
CheckVer --> |V08| UseV08["创建 V08 握手器"]
CheckVer --> |V07| UseV07["创建 V07 握手器"]
CheckVer --> |未指定| UseV00["创建 V00 握手器"]
CheckVer --> |不支持| SendErr["返回UPGRADE_REQUIRED"]
UseV13 --> Done(["完成"])
UseV08 --> Done
UseV07 --> Done
UseV00 --> Done
SendErr --> End(["结束"])
```

**图表来源**
- [WebSocketServerHandshakerFactory.java:165-219](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketServerHandshakerFactory.java#L165-L219)
- [WebSocketServerHandshakerFactory.java:232-246](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketServerHandshakerFactory.java#L232-L246)

**章节来源**
- [WebSocketServerHandshakerFactory.java:165-219](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketServerHandshakerFactory.java#L165-L219)
- [WebSocketServerHandshakerFactory.java:232-246](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketServerHandshakerFactory.java#L232-L246)
- [TextWebSocketFrame.java:22-42](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/TextWebSocketFrame.java#L22-L42)
- [WebSocketFrameHandler.java:31-54](file://example/src/main/java/io/netty/example/http/websocketx/server/WebSocketFrameHandler.java#L31-L54)

### 心跳检测（Ping/Pong）
- 客户端在控制台输入“ping”时发送 PingWebSocketFrame；服务端默认处理 Ping/Pong，无需业务层介入。
- 客户端收到 PongWebSocketFrame 时打印日志。

```mermaid
sequenceDiagram
participant Client as "客户端"
participant Server as "服务端"
Client->>Server : PingWebSocketFrame
Server-->>Client : PongWebSocketFrame
Note over Client,Server : 心跳保活，保持连接活跃
```

**图表来源**
- [WebSocketClient.java:135-138](file://example/src/main/java/io/netty/example/http/websocketx/client/WebSocketClient.java#L135-L138)
- [WebSocketClientHandler.java:108-110](file://example/src/main/java/io/netty/example/http/websocketx/client/WebSocketClientHandler.java#L108-L110)

**章节来源**
- [WebSocketClient.java:135-138](file://example/src/main/java/io/netty/example/http/websocketx/client/WebSocketClient.java#L135-L138)
- [WebSocketClientHandler.java:108-110](file://example/src/main/java/io/netty/example/http/websocketx/client/WebSocketClientHandler.java#L108-L110)

### 高级特性与实践场景
- 消息广播
  - 在服务端维护 ChannelGroup，收到消息后遍历所有连接进行广播。
- 房间管理
  - 基于用户标识或主题键维护 Map<RoomId, Set<Channel>>，加入/离开房间时更新集合。
- 用户会话管理
  - 在 Channel 属性中存储用户信息（如 userId、昵称），便于鉴权与路由。
- 实际应用场景
  - 实时聊天室：广播+房间+会话
  - 在线游戏：低延迟帧处理+心跳+断线重连
  - 协作编辑：增量同步+冲突解决（结合 Redis 或消息队列）

[本节为概念性说明，不直接分析具体文件]

### 企业级能力扩展
- 连接池管理
  - 客户端侧复用连接池，按目标地址分配连接，避免频繁握手开销。
- 负载均衡
  - 网关层（Nginx/HAProxy）按权重分发 WebSocket 连接；服务端无状态化以便水平扩展。
- 故障恢复
  - 客户端指数退避重连；服务端优雅关闭（Graceful Shutdown）与资源清理。

[本节为概念性说明，不直接分析具体文件]

## 依赖关系分析
- 握手与协议协商
  - WebSocketServerHandshakerFactory 依赖 WebSocketVersion 与多个握手器实现（V00/V07/V08/V13）。
- 客户端配置
  - WebSocketClientProtocolConfig 提供 Builder 模式，集中管理 URI、子协议、版本、掩码、UTF-8 校验等。
- 帧编解码
  - WebSocket00FrameDecoder 等解码器与 WebSocketFrameAggregator 配合，确保分片帧正确聚合。
  - WebSocketDecoderConfig 统一控制解码行为。

```mermaid
graph LR
Factory["WebSocketServerHandshakerFactory"] --> V13["V13握手器"]
Factory --> V08["V08握手器"]
Factory --> V07["V07握手器"]
Factory --> V00["V00握手器"]
Config["WebSocketClientProtocolConfig"] --> Builder["Builder"]
Decoder["WebSocket00FrameDecoder"] --> Agg["WebSocketFrameAggregator"]
DecoderCfg["WebSocketDecoderConfig"] --> Decoder
```

**图表来源**
- [WebSocketServerHandshakerFactory.java:165-219](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketServerHandshakerFactory.java#L165-L219)
- [WebSocketClientProtocolConfig.java:179-439](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketClientProtocolConfig.java#L179-L439)
- [WebSocket00FrameDecoder.java:28-36](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocket00FrameDecoder.java#L28-L36)
- [WebSocketFrameAggregator.java:25-32](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketFrameAggregator.java#L25-L32)
- [WebSocketDecoderConfig.java:20-33](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketDecoderConfig.java#L20-L33)

**章节来源**
- [WebSocketServerHandshakerFactory.java:165-219](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketServerHandshakerFactory.java#L165-L219)
- [WebSocketClientProtocolConfig.java:179-439](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketClientProtocolConfig.java#L179-L439)
- [WebSocket00FrameDecoder.java:28-36](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocket00FrameDecoder.java#L28-L36)
- [WebSocketFrameAggregator.java:25-32](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketFrameAggregator.java#L25-L32)
- [WebSocketDecoderConfig.java:20-33](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketDecoderConfig.java#L20-L33)

## 性能考虑
- 帧大小限制
  - 通过 WebSocketDecoderConfig.maxFramePayloadLength 与客户端/服务端压缩扩展的最大内容长度限制，防止恶意长帧攻击。
- 压缩扩展
  - 启用压缩可减少带宽占用，但会增加 CPU 开销，需根据业务权衡。
- 线程模型
  - 使用 MultiThreadIoEventLoopGroup 提升并发处理能力；合理划分 I/O 与业务线程。
- 背压与流控
  - 利用 Netty 的写缓冲与 ChannelPromise 控制写入速率，避免内存溢出。

[本节为通用指导，不直接分析具体文件]

## 故障排查指南
- 握手失败
  - 检查 SEC_WEBSOCKET_VERSION 是否受支持；确认 URL 与路径匹配；查看 UPGRADE_REQUIRED 响应。
- 帧类型异常
  - 服务端仅处理 TextWebSocketFrame，其他类型会抛出异常；客户端需区分 Text/Pong/Close 帧。
- 连接断开
  - 客户端收到 CloseWebSocketFrame 应主动关闭；服务端需在用户事件触发时移除临时处理器。

**章节来源**
- [WebSocketServerHandshakerFactory.java:232-246](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketServerHandshakerFactory.java#L232-L246)
- [WebSocketFrameHandler.java:31-54](file://example/src/main/java/io/netty/example/http/websocketx/server/WebSocketFrameHandler.java#L31-L54)
- [WebSocketClientHandler.java:104-124](file://example/src/main/java/io/netty/example/http/websocketx/client/WebSocketClientHandler.java#L104-L124)

## 结论
本示例基于 Netty 提供了完整的 WebSocket 双向通信实现，涵盖握手、帧处理、心跳检测等核心功能，并通过扩展点支持广播、房间与会话管理。结合企业级实践，可在生产环境中实现高可用、高性能的实时通信系统。

[本节为总结性内容，不直接分析具体文件]

## 附录
- 参考示例
  - 服务端：WebSocketServer、WebSocketServerInitializer、WebSocketFrameHandler
  - 客户端：WebSocketClient、WebSocketClientHandler
- 关键类
  - 握手：WebSocketServerHandshakerFactory
  - 配置：WebSocketClientProtocolConfig
  - 帧：TextWebSocketFrame、WebSocket00FrameDecoder、WebSocketFrameAggregator
  - 解码配置：WebSocketDecoderConfig

[本节为索引性内容，不直接分析具体文件]