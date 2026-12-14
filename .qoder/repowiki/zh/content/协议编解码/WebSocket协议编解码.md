# WebSocket协议编解码

<cite>
**本文档引用的文件**
- [WebSocketVersion.java](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketVersion.java)
- [WebSocket08FrameDecoder.java](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocket08FrameDecoder.java)
- [WebSocket08FrameEncoder.java](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocket08FrameEncoder.java)
- [WebSocket13FrameDecoder.java](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocket13FrameDecoder.java)
- [WebSocket13FrameEncoder.java](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocket13FrameEncoder.java)
- [WebSocketServerHandshaker13.java](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketServerHandshaker13.java)
- [WebSocketClientHandshaker13.java](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketClientHandshaker13.java)
- [WebSocketServerProtocolHandler.java](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketServerProtocolHandler.java)
- [WebSocketClientProtocolHandler.java](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketClientProtocolHandler.java)
- [WebSocketServerProtocolConfig.java](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketServerProtocolConfig.java)
- [WebSocketClientProtocolConfig.java](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketClientProtocolConfig.java)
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
本文件系统性梳理 Netty 中 WebSocket 协议的编解码实现，覆盖握手流程、帧格式定义、文本与二进制帧处理机制，以及 draft-ietf-hybi-thewebsocketprotocol-10（V08）与 RFC 6455（V13）的实现差异。文档同时给出握手处理器配置、子协议支持、扩展机制、安全连接设置要点，并提供服务器与客户端的完整示例代码路径、错误处理策略与性能调优建议。

## 项目结构
WebSocket 相关能力集中在 codec-http 模块的 websocketx 包中，主要包含：
- 版本枚举与握手器：WebSocketVersion、WebSocketServerHandshaker13、WebSocketClientHandshaker13
- 帧编解码：WebSocket08FrameDecoder/Encoder、WebSocket13FrameDecoder/Encoder
- 协议处理器与配置：WebSocketServerProtocolHandler/Config、WebSocketClientProtocolHandler/Config

```mermaid
graph TB
subgraph "HTTP层"
HTTP["HTTP请求/响应"]
end
subgraph "WebSocket协议层"
SH13["WebSocketServerHandshaker13"]
CH13["WebSocketClientHandshaker13"]
SPH["WebSocketServerProtocolHandler"]
CPH["WebSocketClientProtocolHandler"]
end
subgraph "帧编解码"
D08["WebSocket08FrameDecoder"]
E08["WebSocket08FrameEncoder"]
D13["WebSocket13FrameDecoder"]
E13["WebSocket13FrameEncoder"]
end
HTTP --> SH13
HTTP --> CH13
SH13 --> SPH
CH13 --> CPH
SPH --> D08
SPH --> E08
CPH --> D13
CPH --> E13
D13 -.继承/复用.-> D08
E13 -.继承/复用.-> E08
```

图表来源
- [WebSocketServerHandshaker13.java:145-209](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketServerHandshaker13.java#L145-L209)
- [WebSocketClientHandshaker13.java:239-341](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketClientHandshaker13.java#L239-L341)
- [WebSocketServerProtocolHandler.java:220-233](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketServerProtocolHandler.java#L220-L233)
- [WebSocketClientProtocolHandler.java:421-433](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketClientProtocolHandler.java#L421-L433)
- [WebSocket08FrameDecoder.java:75-158](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocket08FrameDecoder.java#L75-L158)
- [WebSocket08FrameEncoder.java:72-114](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocket08FrameEncoder.java#L72-L114)
- [WebSocket13FrameDecoder.java:59-110](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocket13FrameDecoder.java#L59-L110)
- [WebSocket13FrameEncoder.java:61-84](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocket13FrameEncoder.java#L61-L84)

章节来源
- [WebSocketVersion.java:30-77](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketVersion.java#L30-L77)

## 核心组件
- 版本枚举：WebSocketVersion 定义了 V00/V07/V08/V13 等规范版本，用于 Sec-WebSocket-Version 头值。
- 握手器：
  - 服务端：WebSocketServerHandshaker13 负责校验 Upgrade/Connection/Sec-WebSocket-Key，计算 Sec-WebSocket-Accept，并可选选择子协议。
  - 客户端：WebSocketClientHandshaker13 生成随机 Key，构造握手请求，校验服务端返回的 Accept。
- 帧编解码：
  - V08：WebSocket08FrameDecoder/Encoder 实现草案-10 的帧解析与编码。
  - V13：WebSocket13FrameDecoder/Encoder 基于 V08 实现，遵循 RFC 6455。
- 协议处理器：
  - 服务端：WebSocketServerProtocolHandler 自动注入握手处理器与 UTF-8 校验器，处理 Close/Ping/Pong 控制帧。
  - 客户端：WebSocketClientProtocolHandler 自动注入握手处理器与 UTF-8 校验器，管理握手事件与关闭行为。
- 配置对象：
  - WebSocketServerProtocolConfig：路径匹配、超时、是否丢弃 Pong、是否校验 Origin、解码器配置等。
  - WebSocketClientProtocolConfig：URL、版本、自定义头、掩码、UTF-8 校验、绝对 Upgrade URL 等。

章节来源
- [WebSocketVersion.java:30-77](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketVersion.java#L30-L77)
- [WebSocketServerHandshaker13.java:145-209](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketServerHandshaker13.java#L145-L209)
- [WebSocketClientHandshaker13.java:239-341](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketClientHandshaker13.java#L239-L341)
- [WebSocket08FrameDecoder.java:75-158](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocket08FrameDecoder.java#L75-L158)
- [WebSocket08FrameEncoder.java:72-114](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocket08FrameEncoder.java#L72-L114)
- [WebSocket13FrameDecoder.java:59-110](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocket13FrameDecoder.java#L59-L110)
- [WebSocket13FrameEncoder.java:61-84](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocket13FrameEncoder.java#L61-L84)
- [WebSocketServerProtocolHandler.java:220-233](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketServerProtocolHandler.java#L220-L233)
- [WebSocketClientProtocolHandler.java:421-433](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketClientProtocolHandler.java#L421-L433)
- [WebSocketServerProtocolConfig.java:32-150](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketServerProtocolConfig.java#L32-L150)
- [WebSocketClientProtocolConfig.java:29-92](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketClientProtocolConfig.java#L29-L92)

## 架构总览
下图展示从 HTTP 升级到 WebSocket 的握手序列，以及后续数据帧在编解码器中的流转。

```mermaid
sequenceDiagram
participant Client as "客户端"
participant Srv as "服务端"
participant SH as "WebSocketServerHandshaker13"
participant CH as "WebSocketClientHandshaker13"
participant D as "帧解码器(08/13)"
participant E as "帧编码器(08/13)"
Client->>Srv : "HTTP GET /path<br/>Upgrade : websocket, Connection : Upgrade,<br/>Sec-WebSocket-Key, Version"
Srv->>SH : "newHandshakeResponse(req, headers)"
SH-->>Srv : "101 Switching Protocols + Sec-WebSocket-Accept"
Srv-->>Client : "101 Switching Protocols"
Client->>CH : "verify(response)"
CH-->>Client : "握手成功"
Note over Client,Srv : "此后使用 WebSocket 帧进行双向通信"
Client->>D : "入站字节流"
D-->>Client : "Text/Binary/Control Frames"
Client->>E : "出站 Frame"
E-->>Srv : "字节流(含掩码)"
```

图表来源
- [WebSocketServerHandshaker13.java:145-209](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketServerHandshaker13.java#L145-L209)
- [WebSocketClientHandshaker13.java:239-341](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketClientHandshaker13.java#L239-L341)
- [WebSocket08FrameDecoder.java:160-390](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocket08FrameDecoder.java#L160-L390)
- [WebSocket08FrameEncoder.java:116-224](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocket08FrameEncoder.java#L116-L224)

## 详细组件分析

### 握手处理器与版本差异（draft-10 vs RFC 6455）
- 版本枚举：
  - V08 对应 draft-ietf-hybi-thewebsocketprotocol-10
  - V13 对应 RFC 6455（原 draft-17）
- 服务端握手（V13）：
  - 校验方法为 GET、Connection=Upgrade、Upgrade=websocket、存在 Sec-WebSocket-Key
  - 使用 SHA1(key + GUID) 并 Base64 得到 Sec-WebSocket-Accept
  - 可选根据请求头选择子协议并写入响应
- 客户端握手（V13）：
  - 生成随机 16 字节 nonce，Base64 作为 Sec-WebSocket-Key
  - 计算期望的 Accept 字符串并与服务端响应比对
  - 构造请求头：Host、Upgrade、Connection、Sec-WebSocket-Key、Sec-WebSocket-Version，可选 Origin 与子协议

```mermaid
flowchart TD
Start(["开始"]) --> CheckMethod["检查HTTP方法是否为GET"]
CheckMethod --> |否| ErrMethod["抛出握手异常"]
CheckMethod --> |是| CheckHeaders["校验Connection/Upgrade/Key"]
CheckHeaders --> |缺失| ErrHeader["抛出握手异常"]
CheckHeaders --> ComputeAccept["SHA1(Key+GUID) -> Base64"]
ComputeAccept --> BuildResp["构建101响应并写入Accept/Protocol"]
BuildResp --> End(["完成"])
```

图表来源
- [WebSocketServerHandshaker13.java:145-209](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketServerHandshaker13.java#L145-L209)
- [WebSocketClientHandshaker13.java:239-341](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketClientHandshaker13.java#L239-L341)

章节来源
- [WebSocketVersion.java:30-77](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketVersion.java#L30-L77)
- [WebSocketServerHandshaker13.java:145-209](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketServerHandshaker13.java#L145-L209)
- [WebSocketClientHandshaker13.java:239-341](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketClientHandshaker13.java#L239-L341)

### 帧格式与编解码（V08/V13）
- 帧头字段：FIN、RSV、OPCODE、MASK、PAYLOAD LEN、MASKING KEY、PAYLOAD
- 控制帧（Close/Ping/Pong）：
  - 不可分片、载荷长度≤125、必须校验保留位与操作码
- 数据帧（Text/Binary/Continuation）：
  - 支持分片消息，需维护分片状态机
- 掩码：
  - 客户端发送必须掩码；服务端接收必须掩码（可配置允许不匹配）
- 长度编码：
  - ≤125 直接写；126 表示2字节长度；127 表示8字节长度

```mermaid
classDiagram
class WebSocket08FrameDecoder {
+decode(ctx,in,out)
-unmask(frame)
-protocolViolation(...)
-checkCloseFrameBody(...)
}
class WebSocket08FrameEncoder {
+encode(ctx,msg,out)
-getOpCode(msg)
-addBuffers(buf,data,out)
}
class WebSocket13FrameDecoder
class WebSocket13FrameEncoder
WebSocket13FrameDecoder --|> WebSocket08FrameDecoder
WebSocket13FrameEncoder --|> WebSocket08FrameEncoder
```

图表来源
- [WebSocket08FrameDecoder.java:75-158](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocket08FrameDecoder.java#L75-L158)
- [WebSocket08FrameEncoder.java:72-114](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocket08FrameEncoder.java#L72-L114)
- [WebSocket13FrameDecoder.java:59-110](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocket13FrameDecoder.java#L59-L110)
- [WebSocket13FrameEncoder.java:61-84](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocket13FrameEncoder.java#L61-L84)

章节来源
- [WebSocket08FrameDecoder.java:160-390](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocket08FrameDecoder.java#L160-L390)
- [WebSocket08FrameEncoder.java:116-224](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocket08FrameEncoder.java#L116-L224)
- [WebSocket13FrameDecoder.java:59-110](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocket13FrameDecoder.java#L59-L110)
- [WebSocket13FrameEncoder.java:61-84](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocket13FrameEncoder.java#L61-L84)

### 文本帧与二进制帧处理
- 解码侧：
  - TextWebSocketFrame、BinaryWebSocketFrame、ContinuationWebSocketFrame 由解码器按 OPCODE 分发
  - 控制帧（Ping/Pong/Close）优先处理，Close 会触发关闭握手逻辑
- 编码侧：
  - 根据 Frame 类型映射到 OPCODE
  - 大消息采用 gather write 优化，避免不必要的拷贝

```mermaid
flowchart TD
In(["入站字节流"]) --> ParseHead["解析帧头(FIN/RSV/OPCODE/MASK/LEN)"]
ParseHead --> Validate{"校验控制帧/数据帧规则"}
Validate --> |通过| Unmask{"需要解掩码?"}
Unmask --> |是| DoUnmask["执行XOR解掩码"]
Unmask --> |否| Dispatch["分发到具体帧类型"]
DoUnmask --> Dispatch
Dispatch --> Out(["Text/Binary/Continuation/Control Frames"])
```

图表来源
- [WebSocket08FrameDecoder.java:160-390](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocket08FrameDecoder.java#L160-L390)
- [WebSocket08FrameEncoder.java:116-224](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocket08FrameEncoder.java#L116-L224)

章节来源
- [WebSocket08FrameDecoder.java:160-390](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocket08FrameDecoder.java#L160-L390)
- [WebSocket08FrameEncoder.java:116-224](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocket08FrameEncoder.java#L116-L224)

### 服务器端协议处理器与配置
- WebSocketServerProtocolHandler：
  - handlerAdded 时自动注入握手处理器与 UTF-8 校验器
  - decode 中处理 Close 帧，调用 Handshaker 完成关闭握手
- WebSocketServerProtocolConfig：
  - 支持设置 websocketPath、subprotocols、checkStartsWith、handshakeTimeoutMillis、forceCloseTimeoutMillis、dropPongFrames、decoderConfig、allowedOrigins 等
  - 安全提示：默认不校验 Origin，若依赖 Cookie 等凭据，必须配置 allowedOrigins 防止跨站劫持

章节来源
- [WebSocketServerProtocolHandler.java:220-233](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketServerProtocolHandler.java#L220-L233)
- [WebSocketServerProtocolHandler.java:235-287](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketServerProtocolHandler.java#L235-L287)
- [WebSocketServerProtocolConfig.java:32-150](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketServerProtocolConfig.java#L32-L150)
- [WebSocketServerProtocolConfig.java:276-346](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketServerProtocolConfig.java#L276-L346)

### 客户端协议处理器与配置
- WebSocketClientProtocolHandler：
  - handlerAdded 时自动注入握手处理器与 UTF-8 校验器
  - decode 中根据 handleCloseFrames 决定是否转发 Close 帧或关闭通道
- WebSocketClientProtocolConfig：
  - 支持 webSocketUri、version、subprotocol、allowExtensions、customHeaders、maxFramePayloadLength、performMasking、allowMaskMismatch、handleCloseFrames、sendCloseFrame、dropPongFrames、handshakeTimeoutMillis、forceCloseTimeoutMillis、absoluteUpgradeUrl、generateOriginHeader、withUTF8Validator

章节来源
- [WebSocketClientProtocolHandler.java:421-433](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketClientProtocolHandler.java#L421-L433)
- [WebSocketClientProtocolHandler.java:406-418](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketClientProtocolHandler.java#L406-L418)
- [WebSocketClientProtocolConfig.java:29-92](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketClientProtocolConfig.java#L29-L92)
- [WebSocketClientProtocolConfig.java:274-414](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketClientProtocolConfig.java#L274-L414)

### 子协议支持与扩展机制
- 子协议：
  - 服务端在 newHandshakeResponse 中根据请求头 Sec-WebSocket-Protocol 选择并回写
  - 客户端在 newHandshakeRequest 中携带期望的子协议
- 扩展：
  - allowExtensions 控制是否允许 RSV 位被扩展占用
  - decoderConfig.allowExtensions() 影响解码器对 RSV 位的校验
  - 扩展编解码可通过 extensions 包中的 PerMessageDeflate 等处理器接入（不在本文源码范围内）

章节来源
- [WebSocketServerHandshaker13.java:187-198](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketServerHandshaker13.java#L187-L198)
- [WebSocketClientHandshaker13.java:282-288](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketClientHandshaker13.java#L282-L288)
- [WebSocket08FrameDecoder.java:196-204](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocket08FrameDecoder.java#L196-L204)

### 安全连接设置
- 传输层安全：
  - 使用 SSL/TLS 加密通道（如 SSLEngine），将 WebSocket 建立在 TLS 之上
- 应用层安全：
  - 服务端务必配置 allowedOrigins，防止跨站 WebSocket 劫持
  - 合理设置 maxFramePayloadLength 与 closeOnProtocolViolation，抵御超大帧与畸形帧攻击

章节来源
- [WebSocketServerProtocolConfig.java:32-41](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketServerProtocolConfig.java#L32-L41)
- [WebSocketServerProtocolConfig.java:276-346](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketServerProtocolConfig.java#L276-L346)

## 依赖关系分析
- 版本与握手：
  - WebSocketVersion 提供 Sec-WebSocket-Version 值
  - Handshaker13 组合使用 WebSocketUtil（SHA1/Base64）、HTTP 头工具类
- 编解码：
  - V13 编解码器继承自 V08，复用核心逻辑
- 协议处理器：
  - Server/Client ProtocolHandler 分别注入对应的握手处理器与 UTF-8 校验器
  - 通过配置对象统一传递参数

```mermaid
graph LR
Ver["WebSocketVersion"] --> SH13["WebSocketServerHandshaker13"]
Ver --> CH13["WebSocketClientHandshaker13"]
SH13 --> SPH["WebSocketServerProtocolHandler"]
CH13 --> CPH["WebSocketClientProtocolHandler"]
D08["WebSocket08FrameDecoder"] --> D13["WebSocket13FrameDecoder"]
E08["WebSocket08FrameEncoder"] --> E13["WebSocket13FrameEncoder"]
SPH --> D08
SPH --> E08
CPH --> D13
CPH --> E13
```

图表来源
- [WebSocketVersion.java:30-77](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketVersion.java#L30-L77)
- [WebSocketServerHandshaker13.java:145-209](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketServerHandshaker13.java#L145-L209)
- [WebSocketClientHandshaker13.java:239-341](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketClientHandshaker13.java#L239-L341)
- [WebSocket08FrameDecoder.java:75-158](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocket08FrameDecoder.java#L75-L158)
- [WebSocket08FrameEncoder.java:72-114](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocket08FrameEncoder.java#L72-L114)
- [WebSocket13FrameDecoder.java:59-110](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocket13FrameDecoder.java#L59-L110)
- [WebSocket13FrameEncoder.java:61-84](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocket13FrameEncoder.java#L61-L84)
- [WebSocketServerProtocolHandler.java:220-233](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketServerProtocolHandler.java#L220-L233)
- [WebSocketClientProtocolHandler.java:421-433](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketClientProtocolHandler.java#L421-L433)

## 性能考虑
- 掩码开销：
  - 客户端默认 performMasking=true；若与不支持掩码的非标准服务端通信，可设为 false 以提升性能
- 聚合写入：
  - 编码器对小负载合并写入，大负载使用 gather write，减少系统调用次数
- 最大帧长度：
  - 合理设置 maxFramePayloadLength，避免超大帧导致内存压力
- 协议违规处理：
  - closeOnProtocolViolation=true 可在检测到畸形帧时快速关闭连接，降低资源占用

章节来源
- [WebSocketClientProtocolConfig.java:331-347](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketClientProtocolConfig.java#L331-L347)
- [WebSocket08FrameEncoder.java:83-90](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocket08FrameEncoder.java#L83-L90)
- [WebSocket08FrameEncoder.java:248-260](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocket08FrameEncoder.java#L248-L260)
- [WebSocket08FrameDecoder.java:287-291](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocket08FrameDecoder.java#L287-L291)
- [WebSocket08FrameDecoder.java:442-457](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocket08FrameDecoder.java#L442-L457)

## 故障排查指南
- 握手失败常见原因：
  - 缺少或错误的 Upgrade/Connection/Sec-WebSocket-Key
  - 服务端未正确计算 Sec-WebSocket-Accept
  - 客户端校验 Accept 失败
- 帧错误：
  - 控制帧分片或超长
  - 数据帧操作码非法或分片状态不一致
  - 掩码不匹配（可配置 allowMaskMismatch）
- 关闭流程：
  - Close 帧载荷必须为2字节状态码，后跟可选 UTF-8 消息
  - 服务端收到 Close 后应回复 Close 或关闭连接

章节来源
- [WebSocketServerHandshaker13.java:145-209](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketServerHandshaker13.java#L145-L209)
- [WebSocketClientHandshaker13.java:308-331](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocketClientHandshaker13.java#L308-L331)
- [WebSocket08FrameDecoder.java:206-254](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocket08FrameDecoder.java#L206-L254)
- [WebSocket08FrameDecoder.java:468-491](file://codec-http/src/main/java/io/netty/handler/codec/http/websocketx/WebSocket08FrameDecoder.java#L468-L491)

## 结论
Netty 的 WebSocket 实现以清晰的层次划分了握手、帧编解码与协议处理器，V08 与 V13 共享核心逻辑并通过继承复用。通过配置对象可灵活控制子协议、扩展、掩码、UTF-8 校验与安全策略。结合示例代码与最佳实践，可快速搭建高可靠、高性能的 WebSocket 服务与客户端。

## 附录
- 服务器端示例代码路径
  - [StompWebSocketChatServer.java](file://example/src/main/java/io/netty/example/stomp/websocket/StompWebSocketChatServer.java)
  - [StompWebSocketChatServerInitializer.java](file://example/src/main/java/io/netty/example/stomp/websocket/StompWebSocketChatServerInitializer.java)
- 客户端示例代码路径
  - [StompWebSocketClientPageHandler.java](file://example/src/main/java/io/netty/example/stomp/websocket/StompWebSocketClientPageHandler.java)
- 自定义编解码示例
  - [StompWebSocketProtocolCodec.java](file://example/src/main/java/io/netty/example/stomp/websocket/StompWebSocketProtocolCodec.java)
  - [StompWebSocketFrameEncoder.java](file://example/src/main/java/io/netty/example/stomp/websocket/StompWebSocketFrameEncoder.java)