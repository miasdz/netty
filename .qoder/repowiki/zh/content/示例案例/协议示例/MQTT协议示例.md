# MQTT协议示例

<cite>
**本文档引用的文件**
- [MqttDecoder.java](file://codec-mqtt/src/main/java/io/netty/handler/codec/mqtt/MqttDecoder.java)
- [MqttEncoder.java](file://codec-mqtt/src/main/java/io/netty/handler/codec/mqtt/MqttEncoder.java)
- [MqttMessage.java](file://codec-mqtt/src/main/java/io/netty/handler/codec/mqtt/MqttMessage.java)
- [MqttMessageType.java](file://codec-mqtt/src/main/java/io/netty/handler/codec/mqtt/MqttMessageType.java)
- [MqttQoS.java](file://codec-mqtt/src/main/java/io/netty/handler/codec/mqtt/MqttQoS.java)
- [MqttHeartBeatBroker.java](file://example/src/main/java/io/netty/example/mqtt/heartBeat/MqttHeartBeatBroker.java)
- [MqttHeartBeatClient.java](file://example/src/main/java/io/netty/example/mqtt/heartBeat/MqttHeartBeatClient.java)
- [MqttHeartBeatBrokerHandler.java](file://example/src/main/java/io/netty/example/mqtt/heartBeat/MqttHeartBeatBrokerHandler.java)
- [MqttHeartBeatClientHandler.java](file://example/src/main/java/io/netty/example/mqtt/heartBeat/MqttHeartBeatClientHandler.java)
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
本示例文档基于 Netty 的 MQTT 编解码与示例工程，系统性说明如何使用 MqttDecoder 与 MqttEncoder 构建 MQTT Broker 与客户端，涵盖心跳机制、连接管理、消息发布订阅模式、Topic 路由、QoS 服务质量保证、物联网设备接入、消息持久化与离线消息处理等实际场景，并提供连接池配置、性能调优与故障恢复的技术要点。

## 项目结构
本项目包含两部分关键内容：
- MQTT 编解码器：位于 codec-mqtt 模块，提供 MqttDecoder、MqttEncoder 及完整的消息模型（MqttMessage、MqttFixedHeader、MqttConnectVariableHeader、MqttPublishVariableHeader 等）。
- 心跳示例：位于 example 模块的 mqtt/heartBeat 包，演示 Broker 与 Client 的连接、心跳保活与基础消息处理流程。

```mermaid
graph TB
subgraph "MQTT 编解码"
D["MqttDecoder"]
E["MqttEncoder"]
M["MqttMessage<br/>MqttMessageType<br/>MqttQoS"]
end
subgraph "示例应用"
B["MqttHeartBeatBroker"]
BH["MqttHeartBeatBrokerHandler"]
C["MqttHeartBeatClient"]
CH["MqttHeartBeatClientHandler"]
end
C --> |TCP Connect| B
C --> |CONNECT/PINGREQ| D
B --> |CONNACK/PINGRESP| E
B --> |业务处理| BH
C --> |业务处理| CH
D --> M
E --> M
```

**图示来源**
- [MqttDecoder.java:81-233](file://codec-mqtt/src/main/java/io/netty/handler/codec/mqtt/MqttDecoder.java#L81-L233)
- [MqttEncoder.java:71-141](file://codec-mqtt/src/main/java/io/netty/handler/codec/mqtt/MqttEncoder.java#L71-L141)
- [MqttMessage.java:25-93](file://codec-mqtt/src/main/java/io/netty/handler/codec/mqtt/MqttMessage.java#L25-L93)
- [MqttMessageType.java:22-73](file://codec-mqtt/src/main/java/io/netty/handler/codec/mqtt/MqttMessageType.java#L22-L73)
- [MqttQoS.java:18-49](file://codec-mqtt/src/main/java/io/netty/handler/codec/mqtt/MqttQoS.java#L18-L49)
- [MqttHeartBeatBroker.java:33-65](file://example/src/main/java/io/netty/example/mqtt/heartBeat/MqttHeartBeatBroker.java#L33-L65)
- [MqttHeartBeatClient.java:32-67](file://example/src/main/java/io/netty/example/mqtt/heartBeat/MqttHeartBeatClient.java#L32-L67)
- [MqttHeartBeatBrokerHandler.java:32-83](file://example/src/main/java/io/netty/example/mqtt/heartBeat/MqttHeartBeatBrokerHandler.java#L32-L83)
- [MqttHeartBeatClientHandler.java:31-90](file://example/src/main/java/io/netty/example/mqtt/heartBeat/MqttHeartBeatClientHandler.java#L31-L90)

**章节来源**
- [MqttDecoder.java:81-233](file://codec-mqtt/src/main/java/io/netty/handler/codec/mqtt/MqttDecoder.java#L81-L233)
- [MqttEncoder.java:71-141](file://codec-mqtt/src/main/java/io/netty/handler/codec/mqtt/MqttEncoder.java#L71-L141)
- [MqttHeartBeatBroker.java:33-65](file://example/src/main/java/io/netty/example/mqtt/heartBeat/MqttHeartBeatBroker.java#L33-L65)
- [MqttHeartBeatClient.java:32-67](file://example/src/main/java/io/netty/example/mqtt/heartBeat/MqttHeartBeatClient.java#L32-L67)

## 核心组件
- MqttDecoder：按 MQTT v3.1/v5.0 规范解析固定头、可变头与载荷，支持严格 UTF-8 校验、最大消息长度限制、属性解析（MQTT 5.0），并输出 MqttMessage。
- MqttEncoder：将 MqttMessage 编码为字节流，支持 CONNECT、PUBLISH、SUBSCRIBE、UNSUBSCRIBE、SUBACK、UNSUBACK、PUBACK/PUBREC/PUBREL/PUBCOMP、DISCONNECT/AUTH、PINGREQ/PINGRESP 等消息类型，以及 MQTT 5.0 属性序列化。
- MqttMessage/MqttMessageType/MqttQoS：统一的 MQTT 消息抽象、消息类型枚举与 QoS 级别定义。
- 心跳示例：Broker 与 Client 通过 IdleStateHandler 实现读空闲检测与 PINGREQ/PINGRESP 心跳保活。

**章节来源**
- [MqttDecoder.java:81-233](file://codec-mqtt/src/main/java/io/netty/handler/codec/mqtt/MqttDecoder.java#L81-L233)
- [MqttEncoder.java:71-141](file://codec-mqtt/src/main/java/io/netty/handler/codec/mqtt/MqttEncoder.java#L71-L141)
- [MqttMessage.java:25-93](file://codec-mqtt/src/main/java/io/netty/handler/codec/mqtt/MqttMessage.java#L25-L93)
- [MqttMessageType.java:22-73](file://codec-mqtt/src/main/java/io/netty/handler/codec/mqtt/MqttMessageType.java#L22-L73)
- [MqttQoS.java:18-49](file://codec-mqtt/src/main/java/io/netty/handler/codec/mqtt/MqttQoS.java#L18-L49)

## 架构总览
下图展示了基于 Netty 的 MQTT Broker 与 Client 的典型管道结构与交互流程。

```mermaid
sequenceDiagram
participant Client as "MqttHeartBeatClient"
participant ClientH as "MqttHeartBeatClientHandler"
participant Broker as "MqttHeartBeatBroker"
participant BrokerH as "MqttHeartBeatBrokerHandler"
participant Decoder as "MqttDecoder"
participant Encoder as "MqttEncoder"
Client->>Broker : TCP 连接建立
Client->>ClientH : channelActive()
ClientH->>Encoder : 构造 CONNECT 消息
Encoder-->>Broker : 发送 CONNECT 字节流
Broker->>Decoder : 解析 CONNECT
Decoder-->>BrokerH : 输出 MqttMessage(CONNECT)
BrokerH->>Encoder : 构造 CONNACK 消息
Encoder-->>Client : 返回 CONNACK
Note over Client,ClientH : 连接成功
loop 心跳保活
ClientH->>Encoder : 定时发送 PINGREQ
Broker->>Decoder : 解析 PINGREQ
Decoder-->>BrokerH : 输出 MqttMessage(PINGREQ)
BrokerH->>Encoder : 构造 PINGRESP
Encoder-->>Client : 返回 PINGRESP
end
```

**图示来源**
- [MqttHeartBeatClient.java:42-67](file://example/src/main/java/io/netty/example/mqtt/heartBeat/MqttHeartBeatClient.java#L42-L67)
- [MqttHeartBeatClientHandler.java:46-90](file://example/src/main/java/io/netty/example/mqtt/heartBeat/MqttHeartBeatClientHandler.java#L46-L90)
- [MqttHeartBeatBroker.java:38-65](file://example/src/main/java/io/netty/example/mqtt/heartBeat/MqttHeartBeatBroker.java#L38-L65)
- [MqttHeartBeatBrokerHandler.java:40-83](file://example/src/main/java/io/netty/example/mqtt/heartBeat/MqttHeartBeatBrokerHandler.java#L40-L83)
- [MqttDecoder.java:159-233](file://codec-mqtt/src/main/java/io/netty/handler/codec/mqtt/MqttDecoder.java#L159-L233)
- [MqttEncoder.java:83-141](file://codec-mqtt/src/main/java/io/netty/handler/codec/mqtt/MqttEncoder.java#L83-L141)

## 详细组件分析

### MqttDecoder 解析流程与状态机
MqttDecoder 使用 ReplayingDecoder 的状态机驱动解析过程，依次读取固定头、可变头与载荷，并在不同消息类型下调用对应的解析方法。它内置了严格的 UTF-8 校验、剩余长度检查、最大消息长度保护，以及 MQTT 5.0 属性的解析。

```mermaid
flowchart TD
Start(["进入 decode"]) --> Fixed["读取固定头<br/>校验 DUP/QoS/Retain/RemainingLength"]
Fixed --> VarHead{"根据消息类型<br/>解析可变头"}
VarHead --> Payload{"根据消息类型<br/>解析载荷"}
Payload --> BuildMsg["组装 MqttMessage"]
BuildMsg --> End(["输出到下游"])
Fixed --> |异常| Invalid["标记 BAD_MESSAGE<br/>丢弃后续数据"]
VarHead --> |异常| Invalid
Payload --> |异常| Invalid
```

**图示来源**
- [MqttDecoder.java:159-233](file://codec-mqtt/src/main/java/io/netty/handler/codec/mqtt/MqttDecoder.java#L159-L233)
- [MqttDecoder.java:256-324](file://codec-mqtt/src/main/java/io/netty/handler/codec/mqtt/MqttDecoder.java#L256-L324)
- [MqttDecoder.java:354-390](file://codec-mqtt/src/main/java/io/netty/handler/codec/mqtt/MqttDecoder.java#L354-L390)
- [MqttDecoder.java:605-639](file://codec-mqtt/src/main/java/io/netty/handler/codec/mqtt/MqttDecoder.java#L605-L639)

**章节来源**
- [MqttDecoder.java:81-233](file://codec-mqtt/src/main/java/io/netty/handler/codec/mqtt/MqttDecoder.java#L81-L233)
- [MqttDecoder.java:256-324](file://codec-mqtt/src/main/java/io/netty/handler/codec/mqtt/MqttDecoder.java#L256-L324)
- [MqttDecoder.java:354-390](file://codec-mqtt/src/main/java/io/netty/handler/codec/mqtt/MqttDecoder.java#L354-L390)
- [MqttDecoder.java:605-639](file://codec-mqtt/src/main/java/io/netty/handler/codec/mqtt/MqttDecoder.java#L605-L639)

### MqttEncoder 编码流程与消息类型分发
MqttEncoder 根据 MqttMessage 的固定头消息类型进行分发，分别处理 CONNECT、CONNACK、PUBLISH、SUBSCRIBE、UNSUBSCRIBE、SUBACK、UNSUBACK、PUBACK/PUBREC/PUBREL/PUBCOMP、DISCONNECT/AUTH、PINGREQ/PINGRESP 等消息。对于 MQTT 5.0，编码器会按需写入属性块；对 PUBACK/PUBREL 等回复消息，会根据版本与 reason code 决定是否包含原因码与属性。

```mermaid
classDiagram
class MqttEncoder {
+encode(ctx, msg, out)
+doEncode(ctx, message) ByteBuf
-encodeConnectMessage(ctx, message)
-encodeConnAckMessage(ctx, message)
-encodePublishMessage(ctx, message)
-encodeSubscribeMessage(ctx, message)
-encodeUnsubscribeMessage(ctx, message)
-encodeSubAckMessage(ctx, message)
-encodeUnsubAckMessage(ctx, message)
-encodePubReplyMessage(ctx, message)
-encodeReasonCodePlusPropertiesMessage(ctx, message)
-encodeMessageWithOnlySingleByteFixedHeaderAndMessageId(...)
-encodeMessageWithOnlySingleByteFixedHeader(...)
-encodePropertiesIfNeeded(...)
-encodeProperties(...)
-getFixedHeaderByte1(header) int
-writeVariableLengthInt(buf, num)
-getVariableLengthInt(num) int
}
```

**图示来源**
- [MqttEncoder.java:71-141](file://codec-mqtt/src/main/java/io/netty/handler/codec/mqtt/MqttEncoder.java#L71-L141)
- [MqttEncoder.java:143-250](file://codec-mqtt/src/main/java/io/netty/handler/codec/mqtt/MqttEncoder.java#L143-L250)
- [MqttEncoder.java:273-294](file://codec-mqtt/src/main/java/io/netty/handler/codec/mqtt/MqttEncoder.java#L273-L294)
- [MqttEncoder.java:296-356](file://codec-mqtt/src/main/java/io/netty/handler/codec/mqtt/MqttEncoder.java#L296-L356)
- [MqttEncoder.java:358-400](file://codec-mqtt/src/main/java/io/netty/handler/codec/mqtt/MqttEncoder.java#L358-L400)
- [MqttEncoder.java:402-427](file://codec-mqtt/src/main/java/io/netty/handler/codec/mqtt/MqttEncoder.java#L402-L427)
- [MqttEncoder.java:429-467](file://codec-mqtt/src/main/java/io/netty/handler/codec/mqtt/MqttEncoder.java#L429-L467)
- [MqttEncoder.java:469-509](file://codec-mqtt/src/main/java/io/netty/handler/codec/mqtt/MqttEncoder.java#L469-L509)
- [MqttEncoder.java:511-553](file://codec-mqtt/src/main/java/io/netty/handler/codec/mqtt/MqttEncoder.java#L511-L553)
- [MqttEncoder.java:555-570](file://codec-mqtt/src/main/java/io/netty/handler/codec/mqtt/MqttEncoder.java#L555-L570)
- [MqttEncoder.java:572-613](file://codec-mqtt/src/main/java/io/netty/handler/codec/mqtt/MqttEncoder.java#L572-L613)
- [MqttEncoder.java:615-624](file://codec-mqtt/src/main/java/io/netty/handler/codec/mqtt/MqttEncoder.java#L615-L624)
- [MqttEncoder.java:626-721](file://codec-mqtt/src/main/java/io/netty/handler/codec/mqtt/MqttEncoder.java#L626-L721)
- [MqttEncoder.java:723-798](file://codec-mqtt/src/main/java/io/netty/handler/codec/mqtt/MqttEncoder.java#L723-L798)

**章节来源**
- [MqttEncoder.java:71-141](file://codec-mqtt/src/main/java/io/netty/handler/codec/mqtt/MqttEncoder.java#L71-L141)
- [MqttEncoder.java:143-250](file://codec-mqtt/src/main/java/io/netty/handler/codec/mqtt/MqttEncoder.java#L143-L250)
- [MqttEncoder.java:296-356](file://codec-mqtt/src/main/java/io/netty/handler/codec/mqtt/MqttEncoder.java#L296-L356)
- [MqttEncoder.java:469-509](file://codec-mqtt/src/main/java/io/netty/handler/codec/mqtt/MqttEncoder.java#L469-L509)
- [MqttEncoder.java:511-553](file://codec-mqtt/src/main/java/io/netty/handler/codec/mqtt/MqttEncoder.java#L511-L553)
- [MqttEncoder.java:572-613](file://codec-mqtt/src/main/java/io/netty/handler/codec/mqtt/MqttEncoder.java#L572-L613)
- [MqttEncoder.java:626-721](file://codec-mqtt/src/main/java/io/netty/handler/codec/mqtt/MqttEncoder.java#L626-L721)

### 心跳机制与连接管理
心跳保活通过 IdleStateHandler 触发读空闲事件，客户端在空闲时发送 PINGREQ，服务端收到后返回 PINGRESP。若长时间无心跳，服务端关闭连接。

```mermaid
sequenceDiagram
participant Client as "MqttHeartBeatClient"
participant ClientH as "MqttHeartBeatClientHandler"
participant Broker as "MqttHeartBeatBroker"
participant BrokerH as "MqttHeartBeatBrokerHandler"
Client->>ClientH : channelActive()
ClientH->>Broker : CONNECT
Broker->>BrokerH : 解析 CONNECT
BrokerH-->>Client : CONNACK
loop 每 N 秒空闲
ClientH->>Broker : PINGREQ
Broker->>BrokerH : 解析 PINGREQ
BrokerH-->>Client : PINGRESP
end
Note over BrokerH : 读空闲超时则关闭连接
```

**图示来源**
- [MqttHeartBeatClient.java:42-67](file://example/src/main/java/io/netty/example/mqtt/heartBeat/MqttHeartBeatClient.java#L42-L67)
- [MqttHeartBeatClientHandler.java:46-90](file://example/src/main/java/io/netty/example/mqtt/heartBeat/MqttHeartBeatClientHandler.java#L46-L90)
- [MqttHeartBeatBroker.java:38-65](file://example/src/main/java/io/netty/example/mqtt/heartBeat/MqttHeartBeatBroker.java#L38-L65)
- [MqttHeartBeatBrokerHandler.java:40-83](file://example/src/main/java/io/netty/example/mqtt/heartBeat/MqttHeartBeatBrokerHandler.java#L40-L83)

**章节来源**
- [MqttHeartBeatClient.java:42-67](file://example/src/main/java/io/netty/example/mqtt/heartBeat/MqttHeartBeatClient.java#L42-L67)
- [MqttHeartBeatClientHandler.java:46-90](file://example/src/main/java/io/netty/example/mqtt/heartBeat/MqttHeartBeatClientHandler.java#L46-L90)
- [MqttHeartBeatBroker.java:38-65](file://example/src/main/java/io/netty/example/mqtt/heartBeat/MqttHeartBeatBroker.java#L38-L65)
- [MqttHeartBeatBrokerHandler.java:40-83](file://example/src/main/java/io/netty/example/mqtt/heartBeat/MqttHeartBeatBrokerHandler.java#L40-L83)

### Topic 路由与订阅/发布模式
- 订阅：客户端发送 SUBSCRIBE，携带主题与选项（QoS、noLocal、retainAsPublished、retainHandling）；服务端返回 SUBACK，包含授予的 QoS。
- 发布：客户端发送 PUBLISH，携带 topic、可选 packetId（QoS>0）、属性与 payload；服务端根据订阅表进行路由分发。
- 取消订阅：客户端发送 UNSUBSCRIBE，服务端返回 UNSUBACK。

```mermaid
sequenceDiagram
participant Client as "客户端"
participant Broker as "Broker(路由)"
participant SubA as "订阅者A"
participant SubB as "订阅者B"
Client->>Broker : SUBSCRIBE(topic, options)
Broker-->>Client : SUBACK(grantedQoS)
Client->>Broker : PUBLISH(topic, payload)
Broker->>SubA : 投递匹配的消息
Broker->>SubB : 投递匹配的消息
Client->>Broker : UNSUBSCRIBE(topic)
Broker-->>Client : UNSUBACK
```

**图示来源**
- [MqttEncoder.java:296-356](file://codec-mqtt/src/main/java/io/netty/handler/codec/mqtt/MqttEncoder.java#L296-L356)
- [MqttEncoder.java:358-400](file://codec-mqtt/src/main/java/io/netty/handler/codec/mqtt/MqttEncoder.java#L358-L400)
- [MqttEncoder.java:402-427](file://codec-mqtt/src/main/java/io/netty/handler/codec/mqtt/MqttEncoder.java#L402-L427)
- [MqttEncoder.java:469-509](file://codec-mqtt/src/main/java/io/netty/handler/codec/mqtt/MqttEncoder.java#L469-L509)

**章节来源**
- [MqttEncoder.java:296-356](file://codec-mqtt/src/main/java/io/netty/handler/codec/mqtt/MqttEncoder.java#L296-L356)
- [MqttEncoder.java:358-400](file://codec-mqtt/src/main/java/io/netty/handler/codec/mqtt/MqttEncoder.java#L358-L400)
- [MqttEncoder.java:402-427](file://codec-mqtt/src/main/java/io/netty/handler/codec/mqtt/MqttEncoder.java#L402-L427)
- [MqttEncoder.java:469-509](file://codec-mqtt/src/main/java/io/netty/handler/codec/mqtt/MqttEncoder.java#L469-L509)

### QoS 服务质量保证
- QoS 0（AT_MOST_ONCE）：最多一次，不保证送达。
- QoS 1（AT_LEAST_ONCE）：至少一次，需 PUBACK 确认。
- QoS 2（EXACTLY_ONCE）：恰好一次，需 PUBREC/PUBREL/PUBCOMP 四步握手。
- 失败标志：FAILURE（0x80）用于表示订阅或取消订阅的失败原因。

```mermaid
flowchart TD
Start(["发送 PUBLISH"]) --> Q0{"QoS=0?"}
Q0 --> |是| Send0["直接发送，无需确认"]
Q0 --> |否| Q1{"QoS=1?"}
Q1 --> |是| Puback["等待 PUBACK"]
Q1 --> |否| Q2{"QoS=2?"}
Q2 --> |是| Pubrec["等待 PUBREC -> PUBREL -> PUBCOMP"]
Q2 --> |否| Err["非法 QoS"]
```

**图示来源**
- [MqttQoS.java:18-49](file://codec-mqtt/src/main/java/io/netty/handler/codec/mqtt/MqttQoS.java#L18-L49)
- [MqttEncoder.java:469-509](file://codec-mqtt/src/main/java/io/netty/handler/codec/mqtt/MqttEncoder.java#L469-L509)

**章节来源**
- [MqttQoS.java:18-49](file://codec-mqtt/src/main/java/io/netty/handler/codec/mqtt/MqttQoS.java#L18-L49)
- [MqttEncoder.java:469-509](file://codec-mqtt/src/main/java/io/netty/handler/codec/mqtt/MqttEncoder.java#L469-L509)

### 物联网设备接入、消息持久化与离线消息处理
- 设备接入：使用 CONNECT 携带 clientId、userName/password、keepAlive 等参数，服务端返回 CONNACK。
- 消息持久化：结合外部存储（如数据库或消息队列）持久化 PUBLISH 载荷，确保高可用与可追溯。
- 离线消息：Broker 维护会话（cleanSession=false）与离线队列，当设备重连后投递未消费消息。

```mermaid
flowchart TD
Dev["IoT 设备"] --> Conn["CONNECT"]
Conn --> Ack["CONNACK"]
Ack --> Sub["SUBSCRIBE(topic)"]
Sub --> Route["Broker 路由"]
Route --> Store["持久化存储"]
Route --> Deliver["投递给在线订阅者"]
Store --> Offline["离线队列"]
Offline --> Reconnect["设备重连后投递"]
```

[此图为概念性流程图，不直接映射具体源码文件]

## 依赖关系分析
- MqttDecoder 依赖 MqttFixedHeader、MqttMessageType、MqttQoS、MqttProperties 等模型类完成解析。
- MqttEncoder 依赖相同模型类进行编码，并根据 MqttVersion 决定属性写入策略。
- 示例应用依赖 IdleStateHandler 实现心跳，依赖 MqttEncoder/MqttDecoder 完成编解码。

```mermaid
graph LR
D["MqttDecoder"] --> FH["MqttFixedHeader"]
D --> MT["MqttMessageType"]
D --> Q["MqttQoS"]
D --> P["MqttProperties"]
E["MqttEncoder"] --> FH
E --> MT
E --> Q
E --> P
B["MqttHeartBeatBroker"] --> D
B --> E
C["MqttHeartBeatClient"] --> D
C --> E
```

**图示来源**
- [MqttDecoder.java:81-233](file://codec-mqtt/src/main/java/io/netty/handler/codec/mqtt/MqttDecoder.java#L81-L233)
- [MqttEncoder.java:71-141](file://codec-mqtt/src/main/java/io/netty/handler/codec/mqtt/MqttEncoder.java#L71-L141)
- [MqttHeartBeatBroker.java:38-65](file://example/src/main/java/io/netty/example/mqtt/heartBeat/MqttHeartBeatBroker.java#L38-L65)
- [MqttHeartBeatClient.java:42-67](file://example/src/main/java/io/netty/example/mqtt/heartBeat/MqttHeartBeatClient.java#L42-L67)

**章节来源**
- [MqttDecoder.java:81-233](file://codec-mqtt/src/main/java/io/netty/handler/codec/mqtt/MqttDecoder.java#L81-L233)
- [MqttEncoder.java:71-141](file://codec-mqtt/src/main/java/io/netty/handler/codec/mqtt/MqttEncoder.java#L71-L141)
- [MqttHeartBeatBroker.java:38-65](file://example/src/main/java/io/netty/example/mqtt/heartBeat/MqttHeartBeatBroker.java#L38-L65)
- [MqttHeartBeatClient.java:42-67](file://example/src/main/java/io/netty/example/mqtt/heartBeat/MqttHeartBeatClient.java#L42-L67)

## 性能考虑
- 最大消息长度限制：通过 MqttDecoder 的 maxBytesInMessage 控制单条消息大小，避免内存溢出。
- 严格 UTF-8 校验：开启 strictUtf8Validation 提升安全性，但可能带来额外 CPU 开销。
- 属性优化：MQTT 5.0 属性仅在必要时写入，减少冗余字节。
- 线程模型：使用 MultiThreadIoEventLoopGroup 提高并发处理能力。
- 连接池与资源复用：在高并发场景下，建议复用 ChannelPipeline 与 EventLoopGroup，合理设置 SO_BACKLOG 与缓冲区大小。

[本节为通用指导，不直接引用具体源码文件]

## 故障排查指南
- 解码异常：当固定头或可变头校验失败时，MqttDecoder 会抛出 DecoderException 并进入 BAD_MESSAGE 状态，丢弃后续数据直至断开。
- 超长帧：超过 maxBytesInMessage 的消息会触发 TooLongFrameException。
- 非法标识符：clientId、topicName、userName 等不符合规则时会抛出 MqttIdentifierRejectedException。
- 心跳丢失：IdleStateHandler 触发读空闲事件后，服务端关闭连接；客户端应实现重连逻辑。

**章节来源**
- [MqttDecoder.java:159-233](file://codec-mqtt/src/main/java/io/netty/handler/codec/mqtt/MqttDecoder.java#L159-L233)
- [MqttDecoder.java:240-244](file://codec-mqtt/src/main/java/io/netty/handler/codec/mqtt/MqttDecoder.java#L240-L244)
- [MqttHeartBeatBrokerHandler.java:70-83](file://example/src/main/java/io/netty/example/mqtt/heartBeat/MqttHeartBeatBrokerHandler.java#L70-L83)

## 结论
本示例基于 Netty 的 MQTT 编解码器与心跳示例，完整展示了 MQTT Broker 与客户端的实现方式，包括连接管理、心跳保活、发布订阅模式、Topic 路由与 QoS 保证。通过合理的配置与错误处理，可在物联网场景中实现高可靠的消息传输与设备接入。

[本节为总结性内容，不直接引用具体源码文件]

## 附录
- 连接池配置建议：
  - 使用共享 EventLoopGroup，避免频繁创建销毁。
  - 合理设置 SO_BACKLOG 与缓冲区大小，平衡吞吐与延迟。
- 性能调优要点：
  - 调整 maxBytesInMessage 与 strictUtf8Validation。
  - 利用 MQTT 5.0 属性减少重复字段。
- 故障恢复策略：
  - 客户端实现指数退避重连。
  - Broker 维护会话与离线队列，保障消息可达性。

[本节为通用指导，不直接引用具体源码文件]