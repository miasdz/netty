# STOMP协议示例

<cite>
**本文档引用的文件**   
- [StompFrame.java](file://codec-stomp/src/main/java/io/netty/handler/codec/stomp/StompFrame.java)
- [StompCommand.java](file://codec-stomp/src/main/java/io/netty/handler/codec/stomp/StompCommand.java)
- [StompSubframeDecoder.java](file://codec-stomp/src/main/java/io/netty/handler/codec/stomp/StompSubframeDecoder.java)
- [StompSubframeEncoder.java](file://codec-stomp/src/main/java/io/netty/handler/codec/stomp/StompSubframeEncoder.java)
- [StompSubframeAggregator.java](file://codec-stomp/src/main/java/io/netty/handler/codec/stomp/StompSubframeAggregator.java)
- [StompClient.java](file://example/src/main/java/io/netty/example/stomp/StompClient.java)
- [StompClientHandler.java](file://example/src/main/java/io/netty/example/stomp/StompClientHandler.java)
- [StompWebSocketChatServer.java](file://example/src/main/java/io/netty/example/stomp/websocket/StompWebSocketChatServer.java)
- [StompWebSocketProtocolCodec.java](file://example/src/main/java/io/netty/example/stomp/websocket/StompWebSocketProtocolCodec.java)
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
本示例文档围绕 Netty 的 STOMP 编解码与示例客户端，系统性说明 STOMP 帧格式、头部信息、消息体处理，以及基于 TCP 和 WebSocket 的连接建立、会话管理、错误处理与重连机制。内容覆盖：
- STOMP 帧编解码（命令、头部、内容）
- 连接建立与握手流程
- 消息传输与订阅/发布模型
- 队列与实时通信场景
- WebSocket 桥接方案
- 会话管理与错误处理
- 重连策略建议

## 项目结构
STOMP 相关代码主要分布在 codec-stomp 模块与 example 模块中：
- codec-stomp：提供 STOMP 帧抽象、编解码器、子帧聚合器等核心能力
- example：提供基于 TCP 的 STOMP 客户端示例，以及基于 WebSocket 的 STOMP 聊天服务器示例

```mermaid
graph TB
subgraph "编解码层"
D["StompSubframeDecoder<br/>解码为子帧"]
E["StompSubframeEncoder<br/>编码为字节流"]
A["StompSubframeAggregator<br/>聚合为完整帧"]
end
subgraph "示例客户端(TCP)"
C["StompClient<br/>启动与管道配置"]
H["StompClientHandler<br/>连接/订阅/发送/断开"]
end
subgraph "WebSocket桥接"
WS["StompWebSocketChatServer<br/>HTTP升级+WS握手"]
PC["StompWebSocketProtocolCodec<br/>WS<->STOMP转换"]
end
C --> D
C --> E
C --> A
C --> H
WS --> PC
PC --> D
PC --> A
```

**图表来源** 
- [StompSubframeDecoder.java:56-107](file://codec-stomp/src/main/java/io/netty/handler/codec/stomp/StompSubframeDecoder.java#L56-L107)
- [StompSubframeEncoder.java:54-123](file://codec-stomp/src/main/java/io/netty/handler/codec/stomp/StompSubframeEncoder.java#L54-L123)
- [StompSubframeAggregator.java:30-92](file://codec-stomp/src/main/java/io/netty/handler/codec/stomp/StompSubframeAggregator.java#L30-L92)
- [StompClient.java:44-64](file://example/src/main/java/io/netty/example/stomp/StompClient.java#L44-L64)
- [StompClientHandler.java:40-99](file://example/src/main/java/io/netty/example/stomp/StompClientHandler.java#L40-L99)
- [StompWebSocketChatServer.java:30-51](file://example/src/main/java/io/netty/example/stomp/websocket/StompWebSocketChatServer.java#L30-L51)
- [StompWebSocketProtocolCodec.java:33-68](file://example/src/main/java/io/netty/example/stomp/websocket/StompWebSocketProtocolCodec.java#L33-L68)

**章节来源**
- [StompSubframeDecoder.java:56-107](file://codec-stomp/src/main/java/io/netty/handler/codec/stomp/StompSubframeDecoder.java#L56-L107)
- [StompSubframeEncoder.java:54-123](file://codec-stomp/src/main/java/io/netty/handler/codec/stomp/StompSubframeEncoder.java#L54-L123)
- [StompSubframeAggregator.java:30-92](file://codec-stomp/src/main/java/io/netty/handler/codec/stomp/StompSubframeAggregator.java#L30-L92)
- [StompClient.java:44-64](file://example/src/main/java/io/netty/example/stomp/StompClient.java#L44-L64)
- [StompClientHandler.java:40-99](file://example/src/main/java/io/netty/example/stomp/StompClientHandler.java#L40-L99)
- [StompWebSocketChatServer.java:30-51](file://example/src/main/java/io/netty/example/stomp/websocket/StompWebSocketChatServer.java#L30-L51)
- [StompWebSocketProtocolCodec.java:33-68](file://example/src/main/java/io/netty/example/stomp/websocket/StompWebSocketProtocolCodec.java#L33-L68)

## 核心组件
- StompCommand：定义 STOMP 命令枚举（如 CONNECT、CONNECTED、SEND、SUBSCRIBE、MESSAGE、DISCONNECT 等）
- StompFrame：表示完整的 STOMP 帧，组合了头部子帧与最后的内容子帧
- StompSubframeDecoder：将 ByteBuf 解析为 STOMP 头部子帧与内容子帧，支持分块内容与长度限制
- StompSubframeEncoder：将 STOMP 子帧或完整帧编码为 ByteBuf，处理头部转义与 NUL 终止
- StompSubframeAggregator：将头部子帧与其后的内容子帧聚合成完整帧，简化上层处理
- StompClient / StompClientHandler：TCP 客户端示例，演示连接、认证、订阅、发送与断开流程
- StompWebSocketChatServer / StompWebSocketProtocolCodec：WebSocket 桥接示例，将 HTTP 升级后的 WebSocket 帧转换为 STOMP 子帧并聚合

**章节来源**
- [StompCommand.java:21-38](file://codec-stomp/src/main/java/io/netty/handler/codec/stomp/StompCommand.java#L21-L38)
- [StompFrame.java:20-48](file://codec-stomp/src/main/java/io/netty/handler/codec/stomp/StompFrame.java#L20-L48)
- [StompSubframeDecoder.java:56-107](file://codec-stomp/src/main/java/io/netty/handler/codec/stomp/StompSubframeDecoder.java#L56-L107)
- [StompSubframeEncoder.java:54-123](file://codec-stomp/src/main/java/io/netty/handler/codec/stomp/StompSubframeEncoder.java#L54-L123)
- [StompSubframeAggregator.java:30-92](file://codec-stomp/src/main/java/io/netty/handler/codec/stomp/StompSubframeAggregator.java#L30-L92)
- [StompClient.java:44-64](file://example/src/main/java/io/netty/example/stomp/StompClient.java#L44-L64)
- [StompClientHandler.java:40-99](file://example/src/main/java/io/netty/example/stomp/StompClientHandler.java#L40-L99)
- [StompWebSocketChatServer.java:30-51](file://example/src/main/java/io/netty/example/stomp/websocket/StompWebSocketChatServer.java#L30-L51)
- [StompWebSocketProtocolCodec.java:33-68](file://example/src/main/java/io/netty/example/stomp/websocket/StompWebSocketProtocolCodec.java#L33-L68)

## 架构总览
下图展示了从网络字节到业务处理的端到端数据流，包括 TCP 与 WebSocket 两种接入方式。

```mermaid
sequenceDiagram
participant Client as "客户端应用"
participant TCP as "TCP通道"
participant WS as "WebSocket通道"
participant Dec as "StompSubframeDecoder"
participant Agg as "StompSubframeAggregator"
participant App as "业务处理器(示例)"
Note over Client,App : TCP路径
Client->>TCP : 发起连接
TCP-->>Dec : 读取ByteBuf
Dec-->>Agg : 输出头部子帧/内容子帧
Agg-->>App : 输出完整StompFrame
Note over Client,App : WebSocket路径
Client->>WS : HTTP升级后发送Text/Binary帧
WS-->>Dec : 透传内容ByteBuf
Dec-->>Agg : 输出头部子帧/内容子帧
Agg-->>App : 输出完整StompFrame
```

**图表来源** 
- [StompSubframeDecoder.java:110-199](file://codec-stomp/src/main/java/io/netty/handler/codec/stomp/StompSubframeDecoder.java#L110-L199)
- [StompSubframeAggregator.java:45-92](file://codec-stomp/src/main/java/io/netty/handler/codec/stomp/StompSubframeAggregator.java#L45-L92)
- [StompWebSocketProtocolCodec.java:40-68](file://example/src/main/java/io/netty/example/stomp/websocket/StompWebSocketProtocolCodec.java#L40-L68)

## 详细组件分析

### STOMP 帧格式与头部处理
- 帧结构：命令行 + 若干“键:值”头部行 + 空行 + 可选内容 + NUL 终止符
- 头部转义：除 CONNECT/CONNECTED 外，其他命令的头部名/值需进行转义（如冒号、换行、回车、反斜杠），CONNECT/CONNECTED 则拒绝非法字符
- 内容边界：若未设置 Content-Length，则以首个 NUL 作为内容结束；否则按 Content-Length 分块读取
- 最大限制：可配置最大行长度、最大头部数量、最大内容长度，超限抛出 TooLongFrameException

```mermaid
flowchart TD
Start(["开始解析"]) --> SkipCtrl["跳过控制字符(CR/LF)"]
SkipCtrl --> ReadCmd["读取命令行"]
ReadCmd --> ParseHeaders["逐行解析头部(含转义/校验)"]
ParseHeaders --> HasContentLen{"是否包含Content-Length?"}
HasContentLen --> |是| ReadByLen["按长度读取内容(可能分块)"]
HasContentLen --> |否| FindNul["查找首个NUL作为内容结束"]
ReadByLen --> Finalize["写入NUL并结束帧"]
FindNul --> Finalize
Finalize --> End(["完成"])
```

**图表来源** 
- [StompSubframeDecoder.java:110-199](file://codec-stomp/src/main/java/io/netty/handler/codec/stomp/StompSubframeDecoder.java#L110-L199)
- [StompSubframeEncoder.java:192-227](file://codec-stomp/src/main/java/io/netty/handler/codec/stomp/StompSubframeEncoder.java#L192-L227)

**章节来源**
- [StompSubframeDecoder.java:110-199](file://codec-stomp/src/main/java/io/netty/handler/codec/stomp/StompSubframeDecoder.java#L110-L199)
- [StompSubframeEncoder.java:192-227](file://codec-stomp/src/main/java/io/netty/handler/codec/stomp/StompSubframeEncoder.java#L192-L227)

### 连接建立与会话管理（TCP 示例）
- 连接阶段：客户端在 channelActive 时发送 CONNECT 帧，携带 ACCEPT_VERSION、HOST、LOGIN、PASSCODE 等头部
- 认证成功：收到 CONNECTED 后进入已认证状态，发送 SUBSCRIBE 请求订阅目标目的地，并设置 RECEIPT 以确认订阅
- 订阅确认：收到 RECEIPT 且 receipt_id 匹配后，进入已订阅状态，发送 SEND 消息
- 消息接收：收到 MESSAGE 后执行业务逻辑，随后发送 DISCONNECT（带 RECEIPT）以优雅断开
- 状态机：内部使用枚举维护 AUTHENTICATING、AUTHENTICATED、SUBSCRIBED、DISCONNECTING 状态，避免非法状态迁移

```mermaid
stateDiagram-v2
[*] --> AUTHENTICATING : "channelActive()"
AUTHENTICATING --> AUTHENTICATED : "收到CONNECTED"
AUTHENTICATED --> SUBSCRIBED : "收到RECEIPT(订阅确认)"
SUBSCRIBED --> DISCONNECTING : "收到MESSAGE后发送DISCONNECT"
DISCONNECTING --> [*] : "收到RECEIPT(断开确认)"
```

**图表来源** 
- [StompClientHandler.java:40-99](file://example/src/main/java/io/netty/example/stomp/StompClientHandler.java#L40-L99)

**章节来源**
- [StompClient.java:44-64](file://example/src/main/java/io/netty/example/stomp/StompClient.java#L44-L64)
- [StompClientHandler.java:40-99](file://example/src/main/java/io/netty/example/stomp/StompClientHandler.java#L40-L99)

### 消息传输与队列/主题
- 目的地：通过 DESTINATION 头部指定队列或主题（示例中使用 topic）
- 订阅：SUBSCRIBE 帧携带 DESTINATION、ID、RECEIPT 等头部，用于标识订阅与回执
- 发送：SEND 帧携带 DESTINATION 与消息体，由代理/服务端路由至对应队列或主题
- 回执：RECEIPT 帧用于确认订阅与断开等操作，确保可靠的状态迁移

**章节来源**
- [StompClientHandler.java:51-92](file://example/src/main/java/io/netty/example/stomp/StompClientHandler.java#L51-L92)

### WebSocket 桥接（实时通信）
- 握手：HTTP 升级后触发 HandshakeComplete，根据 selectedSubprotocol 确定 STOMP 版本
- 协议转换：将 Text/Binary WebSocket 帧内容透传给 STOMP 解码器，再经聚合器输出完整帧
- 管道装配：在握手完成后动态添加 WebSocketFrameAggregator、StompSubframeDecoder、StompSubframeAggregator 与业务处理器
- 适用场景：浏览器与后端实时通信，结合 STOMP 实现聊天室、通知推送等

```mermaid
sequenceDiagram
participant Browser as "浏览器"
participant WS as "WebSocket通道"
participant Codec as "StompWebSocketProtocolCodec"
participant Dec as "StompSubframeDecoder"
participant Agg as "StompSubframeAggregator"
participant Chat as "StompChatHandler"
Browser->>WS : HTTP升级请求
WS-->>Codec : HandshakeComplete事件
Codec->>Codec : 选择STOMP版本并装配管道
Browser->>WS : 发送Text/Binary帧(STOMP帧)
WS->>Dec : 透传内容ByteBuf
Dec-->>Agg : 输出头部/内容子帧
Agg-->>Chat : 输出完整StompFrame
```

**图表来源** 
- [StompWebSocketProtocolCodec.java:40-68](file://example/src/main/java/io/netty/example/stomp/websocket/StompWebSocketProtocolCodec.java#L40-L68)
- [StompWebSocketChatServer.java:30-51](file://example/src/main/java/io/netty/example/stomp/websocket/StompWebSocketChatServer.java#L30-L51)

**章节来源**
- [StompWebSocketProtocolCodec.java:40-68](file://example/src/main/java/io/netty/example/stomp/websocket/StompWebSocketProtocolCodec.java#L40-L68)
- [StompWebSocketChatServer.java:30-51](file://example/src/main/java/io/netty/example/stomp/websocket/StompWebSocketChatServer.java#L30-L51)

### 类图（核心对象关系）
```mermaid
classDiagram
class StompCommand {
<<enum>>
+STOMP
+CONNECT
+CONNECTED
+SEND
+SUBSCRIBE
+UNSUBSCRIBE
+ACK
+NACK
+BEGIN
+ABORT
+COMMIT
+DISCONNECT
+MESSAGE
+RECEIPT
+ERROR
+UNKNOWN
}
class StompFrame {
+copy()
+duplicate()
+retainedDuplicate()
+replace(content)
+retain()
+touch()
}
class StompSubframeDecoder {
+decode(ctx,in,out)
}
class StompSubframeEncoder {
+encode(ctx,msg,out)
}
class StompSubframeAggregator {
+isStartMessage(msg)
+isContentMessage(msg)
+isLastContentMessage(msg)
+beginAggregation(start,content)
}
StompSubframeDecoder --> StompCommand : "解析命令"
StompSubframeEncoder --> StompCommand : "编码命令"
StompSubframeAggregator --> StompFrame : "聚合为完整帧"
```

**图表来源** 
- [StompCommand.java:21-38](file://codec-stomp/src/main/java/io/netty/handler/codec/stomp/StompCommand.java#L21-L38)
- [StompFrame.java:20-48](file://codec-stomp/src/main/java/io/netty/handler/codec/stomp/StompFrame.java#L20-L48)
- [StompSubframeDecoder.java:56-107](file://codec-stomp/src/main/java/io/netty/handler/codec/stomp/StompSubframeDecoder.java#L56-L107)
- [StompSubframeEncoder.java:54-123](file://codec-stomp/src/main/java/io/netty/handler/codec/stomp/StompSubframeEncoder.java#L54-L123)
- [StompSubframeAggregator.java:30-92](file://codec-stomp/src/main/java/io/netty/handler/codec/stomp/StompSubframeAggregator.java#L30-L92)

## 依赖关系分析
- 编解码依赖：StompSubframeDecoder 依赖 StompCommand 与常量；StompSubframeEncoder 依赖 StompCommand 与常用头部常量
- 聚合依赖：StompSubframeAggregator 依赖 StompFrame 与 DefaultStompFrame 构造
- 示例依赖：StompClient 依赖解码器、编码器与聚合器；StompClientHandler 依赖 STOMP 帧与头部
- WebSocket 桥接：StompWebSocketProtocolCodec 依赖 WebSocket 帧类型与 STOMP 编解码器

```mermaid
graph LR
Cmd["StompCommand"] --> Dec["StompSubframeDecoder"]
Cmd --> Enc["StompSubframeEncoder"]
Frame["StompFrame"] --> Agg["StompSubframeAggregator"]
Dec --> Agg
Enc --> Client["StompClient"]
Agg --> Handler["StompClientHandler"]
WS["StompWebSocketProtocolCodec"] --> Dec
WS --> Agg
```

**图表来源** 
- [StompCommand.java:21-38](file://codec-stomp/src/main/java/io/netty/handler/codec/stomp/StompCommand.java#L21-L38)
- [StompSubframeDecoder.java:56-107](file://codec-stomp/src/main/java/io/netty/handler/codec/stomp/StompSubframeDecoder.java#L56-L107)
- [StompSubframeEncoder.java:54-123](file://codec-stomp/src/main/java/io/netty/handler/codec/stomp/StompSubframeEncoder.java#L54-L123)
- [StompSubframeAggregator.java:30-92](file://codec-stomp/src/main/java/io/netty/handler/codec/stomp/StompSubframeAggregator.java#L30-L92)
- [StompClient.java:44-64](file://example/src/main/java/io/netty/example/stomp/StompClient.java#L44-L64)
- [StompClientHandler.java:40-99](file://example/src/main/java/io/netty/example/stomp/StompClientHandler.java#L40-L99)
- [StompWebSocketProtocolCodec.java:40-68](file://example/src/main/java/io/netty/example/stomp/websocket/StompWebSocketProtocolCodec.java#L40-L68)

**章节来源**
- [StompCommand.java:21-38](file://codec-stomp/src/main/java/io/netty/handler/codec/stomp/StompCommand.java#L21-L38)
- [StompSubframeDecoder.java:56-107](file://codec-stomp/src/main/java/io/netty/handler/codec/stomp/StompSubframeDecoder.java#L56-L107)
- [StompSubframeEncoder.java:54-123](file://codec-stomp/src/main/java/io/netty/handler/codec/stomp/StompSubframeEncoder.java#L54-L123)
- [StompSubframeAggregator.java:30-92](file://codec-stomp/src/main/java/io/netty/handler/codec/stomp/StompSubframeAggregator.java#L30-L92)
- [StompClient.java:44-64](file://example/src/main/java/io/netty/example/stomp/StompClient.java#L44-L64)
- [StompClientHandler.java:40-99](file://example/src/main/java/io/netty/example/stomp/StompClientHandler.java#L40-L99)
- [StompWebSocketProtocolCodec.java:40-68](file://example/src/main/java/io/netty/example/stomp/websocket/StompWebSocketProtocolCodec.java#L40-L68)

## 性能考量
- 内存保护：解码器支持 maxLineLength、maxChunkSize、maxNumHeaders 限制，防止超大帧导致 OOM
- 分块内容：当内容超过 maxChunkSize 时，解码器输出多个内容子帧，避免一次性加载大对象
- 头部缓存：编码器对常见头部键进行本地缓存，减少重复转义开销
- 聚合阈值：聚合器可配置最大内容长度，超限抛出 TooLongFrameException，保护下游处理器

优化建议：
- 合理设置 maxChunkSize 与聚合阈值，平衡内存占用与处理延迟
- 对高频头部键启用转义缓存，降低 CPU 开销
- 在大消息场景下优先使用 Content-Length 以避免 NUL 搜索带来的额外扫描

[本节为通用指导，不直接分析具体文件]

## 故障排查指南
常见问题与定位要点：
- 头部非法字符：CONNECT/CONNECTED 的头部名/值禁止包含换行、回车、冒号、NUL；其他命令需正确转义
- 内容边界错误：未设置 Content-Length 且内容包含 NUL 会导致提前截断；应在发送前检查内容或显式设置 Content-Length
- 头部数量超限：超过 maxNumHeaders 会抛出 TooLongFrameException，需调整配置或精简头部
- 状态迁移异常：客户端状态机要求严格顺序（认证→订阅→发送→断开），违反顺序将抛出 IllegalStateException
- 连接异常：exceptionCaught 中应记录日志并关闭通道，避免资源泄漏

参考位置：
- 头部校验与转义：[StompSubframeEncoder.java:192-227](file://codec-stomp/src/main/java/io/netty/handler/codec/stomp/StompSubframeEncoder.java#L192-L227)
- 内容边界与 NUL 处理：[StompSubframeDecoder.java:140-199](file://codec-stomp/src/main/java/io/netty/handler/codec/stomp/StompSubframeDecoder.java#L140-L199)
- 头部数量限制：[StompSubframeDecoder.java:389-412](file://codec-stomp/src/main/java/io/netty/handler/codec/stomp/StompSubframeDecoder.java#L389-L412)
- 客户端状态机与异常：[StompClientHandler.java:51-99](file://example/src/main/java/io/netty/example/stomp/StompClientHandler.java#L51-L99)

**章节来源**
- [StompSubframeEncoder.java:192-227](file://codec-stomp/src/main/java/io/netty/handler/codec/stomp/StompSubframeEncoder.java#L192-L227)
- [StompSubframeDecoder.java:140-199](file://codec-stomp/src/main/java/io/netty/handler/codec/stomp/StompSubframeDecoder.java#L140-L199)
- [StompSubframeDecoder.java:389-412](file://codec-stomp/src/main/java/io/netty/handler/codec/stomp/StompSubframeDecoder.java#L389-L412)
- [StompClientHandler.java:51-99](file://example/src/main/java/io/netty/example/stomp/StompClientHandler.java#L51-L99)

## 结论
本示例基于 Netty 的 STOMP 编解码能力，提供了从 TCP 到 WebSocket 的完整接入路径，涵盖帧格式、头部处理、内容分块、会话状态机与错误处理。通过合理配置解码器与聚合器的阈值，可在保证安全性的同时获得良好的性能表现。对于生产环境，建议结合心跳、重试与退避策略完善重连机制，并结合代理/中间件实现可靠的队列与主题路由。