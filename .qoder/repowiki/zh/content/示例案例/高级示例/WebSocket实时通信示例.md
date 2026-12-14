# WebSocket实时通信示例

<cite>
**本文档引用的文件**
- [WebSocketServerProtocolHandler.java](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketServerProtocolHandler.java)
- [WebSocketClientProtocolHandler.java](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketClientProtocolHandler.java)
- [WebSocketProtocolHandler.java](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketProtocolHandler.java)
- [WebSocket08FrameEncoder.java](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocket08FrameEncoder.java)
- [WebSocket08FrameDecoder.java](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocket08FrameDecoder.java)
- [WebSocketServerHandshaker.java](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketServerHandshaker.java)
- [WebSocketServerHandshaker07.java](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketServerHandshaker07.java)
- [WebSocketClientHandshakerFactory.java](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketClientHandshakerFactory.java)
- [WebSocketServerProtocolConfig.java](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketServerProtocolConfig.java)
- [WebSocketClientProtocolConfig.java](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketClientProtocolConfig.java)
- [WebSocketServer.java](file://example/src/main/java/io/netty/example/http/websocketx/server/WebSocketServer.java)
- [WebSocketFrameHandler.java](file://example/src/main/java/io/netty/example/http/websocketx/server/WebSocketFrameHandler.java)
- [WebSocketClient.java](file://example/src/main/java/io/netty/example/http/websocketx/client/WebSocketClient.java)
- [WebSocketProtocolHandlerTest.java](file://codec-http/src/test/java/io/netty/handler/codec/http/websocketx/WebSocketProtocolHandlerTest.java)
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
本示例文档围绕 Netty 的 WebSocket 实现，系统性讲解握手流程、帧编解码、心跳检测与连接管理，并结合聊天室、实时通知、文件传输等典型场景给出落地方案。同时覆盖会话状态管理、用户认证、权限控制、消息广播机制，以及性能优化策略、集群部署方案和监控告警配置建议。

## 项目结构
仓库中 WebSocket 相关代码主要分布在 codec-http 模块（协议处理与握手）和 example 模块（示例服务端与客户端）。

```mermaid
graph TB
subgraph "示例应用"
WS_Srv["WebSocketServer<br/>启动与引导"]
WS_Hdl["WebSocketFrameHandler<br/>业务处理"]
WS_Cli["WebSocketClient<br/>客户端示例"]
end
subgraph "协议层(WebSocket)"
SrvProto["WebSocketServerProtocolHandler"]
CliProto["WebSocketClientProtocolHandler"]
BaseProto["WebSocketProtocolHandler"]
Enc["WebSocket08FrameEncoder"]
Dec["WebSocket08FrameDecoder"]
SrvHs["WebSocketServerHandshaker*"]
CliHsF["WebSocketClientHandshakerFactory"]
SrvCfg["WebSocketServerProtocolConfig"]
CliCfg["WebSocketClientProtocolConfig"]
end
WS_Srv --> SrvProto
SrvProto --> BaseProto
SrvProto --> SrvHs
SrvProto --> SrvCfg
WS_Hdl --> SrvProto
WS_Cli --> CliProto
CliProto --> BaseProto
CliProto --> CliHsF
CliProto --> CliCfg
BaseProto --> Enc
BaseProto --> Dec
```

**图表来源**
- [WebSocketServer.java:48-75](file://example/src/main/java/io/netty/example/http/websocketx/server/WebSocketServer.java#L48-L75)
- [WebSocketFrameHandler.java:29-54](file://example/src/main/java/io/netty/example/http/websocketx/server/WebSocketFrameHandler.java#L29-L54)
- [WebSocketClient.java:59-147](file://example/src/main/java/io/netty/example/http/websocketx/client/WebSocketClient.java#L59-L147)
- [WebSocketServerProtocolHandler.java:54-287](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketServerProtocolHandler.java#L54-L287)
- [WebSocketClientProtocolHandler.java:48-434](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketClientProtocolHandler.java#L48-L434)
- [WebSocketProtocolHandler.java:33-222](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketProtocolHandler.java#L33-L222)
- [WebSocket08FrameEncoder.java:120-137](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocket08FrameEncoder.java#L120-L137)
- [WebSocket08FrameDecoder.java:293-355](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocket08FrameDecoder.java#L293-L355)
- [WebSocketServerHandshaker.java:53-99](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketServerHandshaker.java#L53-L99)
- [WebSocketServerHandshaker07.java:38-59](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketServerHandshaker07.java#L38-L59)
- [WebSocketClientHandshakerFactory.java:168-190](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketClientHandshakerFactory.java#L168-L190)
- [WebSocketServerProtocolConfig.java:32-56](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketServerProtocolConfig.java#L32-L56)
- [WebSocketClientProtocolConfig.java:29-92](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketClientProtocolConfig.java#L29-L92)

**章节来源**
- [WebSocketServer.java:48-75](file://example/src/main/java/io/netty/example/http/websocketx/server/WebSocketServer.java#L48-L75)
- [WebSocketFrameHandler.java:29-54](file://example/src/main/java/io/netty/example/http/websocketx/server/WebSocketFrameHandler.java#L29-L54)
- [WebSocketClient.java:59-147](file://example/src/main/java/io/netty/example/http/websocketx/client/WebSocketClient.java#L59-L147)

## 核心组件
- 服务器端协议处理器：负责握手升级、控制帧处理（Close/Ping/Pong）、UTF-8校验、关闭超时保护等。
- 客户端协议处理器：负责发起握手、自动 Ping/Pong 响应、关闭帧处理、UTF-8校验等。
- 基础协议处理器：统一 Ping/Pong 行为、关闭流程、强制关闭超时、写路径拦截等。
- 帧编码器/解码器：按 RFC 6455 规范对文本/二进制/控制帧进行编解码，支持掩码、分片、长度扩展等。
- 握手器与工厂：封装不同版本握手细节，提供统一的握手接口；客户端通过工厂创建握手器。
- 配置对象：集中管理握手超时、最大帧长、是否允许掩码不匹配、是否生成 Origin 头、是否启用 UTF-8 校验等。

**章节来源**
- [WebSocketServerProtocolHandler.java:54-287](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketServerProtocolHandler.java#L54-L287)
- [WebSocketClientProtocolHandler.java:48-434](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketClientProtocolHandler.java#L48-L434)
- [WebSocketProtocolHandler.java:33-222](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketProtocolHandler.java#L33-L222)
- [WebSocket08FrameEncoder.java:120-137](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocket08FrameEncoder.java#L120-L137)
- [WebSocket08FrameDecoder.java:293-355](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocket08FrameDecoder.java#L293-L355)
- [WebSocketServerHandshaker.java:53-99](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketServerHandshaker.java#L53-L99)
- [WebSocketServerHandshaker07.java:38-59](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketServerHandshaker07.java#L38-L59)
- [WebSocketClientHandshakerFactory.java:168-190](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketClientHandshakerFactory.java#L168-L190)
- [WebSocketServerProtocolConfig.java:32-56](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketServerProtocolConfig.java#L32-L56)
- [WebSocketClientProtocolConfig.java:29-92](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketClientProtocolConfig.java#L29-L92)

## 架构总览
下图展示从 HTTP 升级到 WebSocket 的完整握手流程，以及后续数据帧的处理路径。

```mermaid
sequenceDiagram
participant Client as "客户端"
participant Srv as "WebSocketServer"
participant SrvProto as "WebSocketServerProtocolHandler"
participant SrvHs as "WebSocketServerHandshaker*"
participant Hdl as "WebSocketFrameHandler"
Client->>Srv : HTTP GET /websocket (Upgrade : websocket)
Srv->>SrvProto : 入站请求
SrvProto->>SrvHs : 执行握手(验证路径/子协议/Origin等)
SrvHs-->>SrvProto : 握手成功
SrvProto-->>Client : 101 Switching Protocols
Note over SrvProto,Hdl : 管道切换为WebSocket帧处理
Client->>SrvProto : TextWebSocketFrame
SrvProto->>Hdl : 转发业务帧
Hdl-->>Client : 返回处理结果
```

**图表来源**
- [WebSocketServer.java:48-75](file://example/src/main/java/io/netty/example/http/websocketx/server/WebSocketServer.java#L48-L75)
- [WebSocketServerProtocolHandler.java:220-287](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketServerProtocolHandler.java#L220-L287)
- [WebSocketServerHandshaker.java:53-99](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketServerHandshaker.java#L53-L99)
- [WebSocketFrameHandler.java:29-54](file://example/src/main/java/io/netty/example/http/websocketx/server/WebSocketFrameHandler.java#L29-L54)

## 详细组件分析

### 握手与连接管理
- 服务器端握手由 WebSocketServerProtocolHandler 驱动，内部会注入握手处理器并维护握手器实例；握手完成后触发 HandshakeComplete 事件，便于上层移除HTTP页面处理器并进入业务逻辑。
- 客户端通过 WebSocketClientProtocolHandler 与 WebSocketClientHandshakerFactory 协作完成握手，支持自定义头部、子协议、最大帧长、掩码策略等。
- 握手失败或异常时，服务器端会返回 HTTP 错误响应并关闭通道；客户端抛出握手异常以便上层重试或告警。

```mermaid
flowchart TD
Start(["开始"]) --> BuildCfg["构建握手配置<br/>最大帧长/超时/子协议/Origin等"]
BuildCfg --> CreateHs["创建握手器(客户端工厂)<br/>或服务器握手器(版本适配)"]
CreateHs --> DoHandshake["发送握手请求/响应"]
DoHandshake --> Validate{"握手成功?"}
Validate --> |否| Err["抛出握手异常/返回HTTP错误"]
Validate --> |是| Upgrade["升级为WebSocket"]
Upgrade --> Ready["进入帧处理阶段"]
```

**图表来源**
- [WebSocketServerProtocolHandler.java:105-233](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketServerProtocolHandler.java#L105-L233)
- [WebSocketClientProtocolHandler.java:85-119](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketClientProtocolHandler.java#L85-L119)
- [WebSocketClientHandshakerFactory.java:168-190](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketClientHandshakerFactory.java#L168-L190)
- [WebSocketServerHandshaker.java:53-99](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketServerHandshaker.java#L53-L99)

**章节来源**
- [WebSocketServerProtocolHandler.java:220-287](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketServerProtocolHandler.java#L220-L287)
- [WebSocketClientProtocolHandler.java:85-119](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketClientProtocolHandler.java#L85-L119)
- [WebSocketClientHandshakerFactory.java:168-190](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketClientHandshakerFactory.java#L168-L190)
- [WebSocketServerHandshaker.java:53-99](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketServerHandshaker.java#L53-L99)

### 帧编解码与分片
- 编码器根据帧类型设置操作码、最终分片位、RSV位，并对 Ping 帧载荷长度进行限制。
- 解码器解析长度字段、掩码密钥、载荷，按需解掩码，识别控制帧（Ping/Pong/Close），并处理分片消息聚合。

```mermaid
flowchart TD
In(["入站字节流"]) --> ParseHdr["解析帧头(操作码/长度/掩码)"]
ParseHdr --> LenCheck{"载荷长度有效?"}
LenCheck --> |否| Drop["丢弃/报错"]
LenCheck --> |是| Unmask{"需要解掩码?"}
Unmask --> |是| DoUnmask["执行解掩码"]
Unmask --> |否| Next["继续"]
DoUnmask --> Next
Next --> Opcode{"操作码类型"}
Opcode --> |Ping| OutPing["输出Ping帧"]
Opcode --> |Pong| OutPong["输出Pong帧"]
Opcode --> |Close| OutClose["输出Close帧"]
Opcode --> |Text/Binary| Frag{"是否分片?"}
Frag --> |是| Agg["累积分片"]
Frag --> |否| OutData["输出数据帧"]
Agg --> Final{"收到最终分片?"}
Final --> |是| OutData
Final --> |否| Agg
```

**图表来源**
- [WebSocket08FrameEncoder.java:120-137](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocket08FrameEncoder.java#L120-L137)
- [WebSocket08FrameDecoder.java:293-355](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocket08FrameDecoder.java#L293-L355)

**章节来源**
- [WebSocket08FrameEncoder.java:120-137](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocket08FrameEncoder.java#L120-L137)
- [WebSocket08FrameDecoder.java:293-355](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocket08FrameDecoder.java#L293-L355)

### 心跳检测与连接保活
- 基础协议处理器在收到 Ping 帧时自动回复 Pong，并在自动读取关闭时主动触发 read()，保证流量控制正确。
- 关闭流程包含“发送 Close 帧 + 强制关闭超时”的保护机制，确保对端未响应时也能及时释放资源。

```mermaid
sequenceDiagram
participant Peer as "对端"
participant Base as "WebSocketProtocolHandler"
participant Ctx as "ChannelHandlerContext"
Peer->>Base : PingWebSocketFrame
Base->>Ctx : writeAndFlush(PongWebSocketFrame)
Base->>Ctx : readIfNeeded()
Note over Base,Ctx : 自动读取保障背压
Base->>Peer : CloseWebSocketFrame
Base->>Base : applyCloseSentTimeout()
Base->>Ctx : close() (超时或写入完成)
```

**图表来源**
- [WebSocketProtocolHandler.java:69-89](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketProtocolHandler.java#L69-L89)
- [WebSocketProtocolHandler.java:91-179](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketProtocolHandler.java#L91-L179)

**章节来源**
- [WebSocketProtocolHandler.java:69-89](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketProtocolHandler.java#L69-L89)
- [WebSocketProtocolHandler.java:91-179](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketProtocolHandler.java#L91-L179)

### 会话状态管理、用户认证与权限控制
- 握手完成后，服务器端可基于 HandshakeComplete 事件获取请求 URI、请求头和选定的子协议，用于鉴权与会话绑定。
- 建议在握手前增加 Origin 白名单校验（参考配置类安全提示），防止跨站劫持。
- 会话状态可在 Channel 属性或外部存储中维护，结合子协议区分不同业务域。

```mermaid
flowchart TD
HS["握手完成事件"] --> Extract["提取URI/Headers/子协议"]
Extract --> Auth{"鉴权通过?"}
Auth --> |否| Reject["拒绝/关闭连接"]
Auth --> |是| Bind["绑定会话/权限信息到Channel"]
Bind --> Route["路由到对应业务处理器"]
```

**图表来源**
- [WebSocketServerProtocolHandler.java:75-100](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketServerProtocolHandler.java#L75-L100)
- [WebSocketServerProtocolConfig.java:32-56](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketServerProtocolConfig.java#L32-L56)

**章节来源**
- [WebSocketServerProtocolHandler.java:75-100](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketServerProtocolHandler.java#L75-L100)
- [WebSocketServerProtocolConfig.java:32-56](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketServerProtocolConfig.java#L32-L56)

### 消息广播机制
- 业务处理器接收文本帧后，可将消息写入目标 Channel 集合，实现点对点或群组广播。
- 对于大文件或分片消息，建议在业务层实现序列号与重传机制，配合分片聚合逻辑保证完整性。

```mermaid
flowchart TD
Msg["收到消息"] --> Classify{"消息类型"}
Classify --> |私聊| SendOne["查找目标Channel并发送"]
Classify --> |群发| Broadcast["遍历组内Channel批量发送"]
Classify --> |文件分片| Reassemble["分片重组/校验"]
Reassemble --> Deliver["交付业务层"]
```

[本节为概念性说明，无需源码引用]

### 典型应用场景
- 聊天室：基于群组广播与在线用户表，实现多房间、@提及、离线消息等。
- 实时通知：将系统事件推送到订阅者，结合主题/标签过滤。
- 文件传输：采用分片+校验+进度回调，断点续传与并发控制。

[本节为概念性说明，无需源码引用]

## 依赖关系分析
- 服务器端处理器依赖握手器与配置对象，负责握手、UTF-8校验、关闭流程。
- 客户端处理器依赖握手工厂与配置对象，负责握手、掩码策略、超时控制。
- 基础处理器被两者复用，统一 Ping/Pong 与关闭超时。
- 帧编解码器独立于协议处理器，专注字节级编解码。

```mermaid
classDiagram
class WebSocketServerProtocolHandler {
+handlerAdded(ctx)
+decode(ctx, frame, out)
+exceptionCaught(ctx, cause)
}
class WebSocketClientProtocolHandler {
+handshaker()
+decode(ctx, frame, out)
+handlerAdded(ctx)
}
class WebSocketProtocolHandler {
-dropPongFrames
-closeStatus
-forceCloseTimeoutMillis
+decode(ctx, frame, out)
+write(ctx, msg, promise)
+flush(ctx)
+applyCloseSentTimeout(ctx)
}
class WebSocket08FrameEncoder
class WebSocket08FrameDecoder
class WebSocketServerHandshaker
class WebSocketClientHandshakerFactory
class WebSocketServerProtocolConfig
class WebSocketClientProtocolConfig
WebSocketServerProtocolHandler --> WebSocketProtocolHandler : "继承"
WebSocketClientProtocolHandler --> WebSocketProtocolHandler : "继承"
WebSocketProtocolHandler --> WebSocket08FrameEncoder : "使用"
WebSocketProtocolHandler --> WebSocket08FrameDecoder : "使用"
WebSocketServerProtocolHandler --> WebSocketServerHandshaker : "持有"
WebSocketServerProtocolHandler --> WebSocketServerProtocolConfig : "配置"
WebSocketClientProtocolHandler --> WebSocketClientHandshakerFactory : "创建握手器"
WebSocketClientProtocolHandler --> WebSocketClientProtocolConfig : "配置"
```

**图表来源**
- [WebSocketServerProtocolHandler.java:54-287](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketServerProtocolHandler.java#L54-L287)
- [WebSocketClientProtocolHandler.java:48-434](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketClientProtocolHandler.java#L48-L434)
- [WebSocketProtocolHandler.java:33-222](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketProtocolHandler.java#L33-L222)
- [WebSocket08FrameEncoder.java:120-137](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocket08FrameEncoder.java#L120-L137)
- [WebSocket08FrameDecoder.java:293-355](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocket08FrameDecoder.java#L293-L355)
- [WebSocketServerHandshaker.java:53-99](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketServerHandshaker.java#L53-L99)
- [WebSocketClientHandshakerFactory.java:168-190](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketClientHandshakerFactory.java#L168-L190)
- [WebSocketServerProtocolConfig.java:32-56](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketServerProtocolConfig.java#L32-L56)
- [WebSocketClientProtocolConfig.java:29-92](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketClientProtocolConfig.java#L29-L92)

**章节来源**
- [WebSocketServerProtocolHandler.java:54-287](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketServerProtocolHandler.java#L54-L287)
- [WebSocketClientProtocolHandler.java:48-434](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketClientProtocolHandler.java#L48-L434)
- [WebSocketProtocolHandler.java:33-222](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketProtocolHandler.java#L33-L222)

## 性能考量
- 帧大小限制：通过配置最大帧载荷长度降低长帧攻击风险，避免内存抖动。
- 掩码策略：客户端默认开启掩码以符合规范；与兼容非标准服务时可关闭以提升吞吐。
- 自动读取与背压：在关闭自动读取时，Ping/Pong 处理会主动触发 read()，避免阻塞。
- 关闭超时：强制关闭超时确保对端无响应时及时释放资源，避免僵尸连接。
- 压缩与聚合：示例客户端引入压缩处理器与 HTTP 对象聚合器，提升带宽利用率。

**章节来源**
- [WebSocketClientProtocolConfig.java:29-92](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketClientProtocolConfig.java#L29-L92)
- [WebSocketServerProtocolConfig.java:32-56](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketServerProtocolConfig.java#L32-L56)
- [WebSocketProtocolHandler.java:69-89](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketProtocolHandler.java#L69-L89)
- [WebSocketProtocolHandler.java:91-179](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketProtocolHandler.java#L91-L179)
- [WebSocketClient.java:105-124](file://example/src/main/java/io/netty/example/http/websocketx/client/WebSocketClient.java#L105-L124)

## 故障排查指南
- 握手异常：服务器端捕获握手异常并返回 HTTP 错误响应；客户端抛出握手异常，需检查 URL、子协议、头部与网络连通性。
- Ping/Pong 行为：若未收到 Pong，检查自动读取配置与链路延迟；测试用例覆盖了 Ping 自动回复与超时场景。
- 关闭流程：若对端未响应 Close，强制关闭超时将被触发，确保资源回收；可调整超时时间以适应网络环境。

**章节来源**
- [WebSocketServerProtocolHandler.java:268-278](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketServerProtocolHandler.java#L268-L278)
- [WebSocketProtocolHandlerTest.java:44-58](file://codec-http/src/test/java/io/netty/handler/codec/http/websocketx/WebSocketProtocolHandlerTest.java#L44-L58)
- [WebSocketProtocolHandlerTest.java:153-178](file://codec-http/src/test/java/io/netty/handler/codec/http/websocketx/WebSocketProtocolHandlerTest.java#L153-L178)

## 结论
Netty 的 WebSocket 实现提供了完善的握手、帧编解码、心跳与连接管理能力。通过合理配置与处理器编排，可以快速构建聊天室、实时通知与文件传输等场景。在生产环境中，应重视鉴权、限流、超时与监控，结合集群方案与指标采集，保障高可用与高性能。

## 附录
- 集群部署建议：使用共享会话存储（如 Redis）同步在线用户与房间状态；网关层做连接亲和或全局广播。
- 监控告警：采集连接数、消息吞吐、延迟、错误率、关闭原因分布；对握手失败、长时间无 Pong、关闭超时等设置阈值告警。
- 安全加固：校验 Origin、限制最大帧长、启用 TLS、防重放与速率限制。

[本节为概念性说明，无需源码引用]