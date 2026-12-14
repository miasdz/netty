# DNS协议示例

<cite>
**本文档引用的文件**
- [DnsClient.java](file://example/src/main/java/io/netty/example/dns/udp/DnsClient.java)
- [TcpDnsClient.java](file://example/src/main/java/io/netty/example/dns/tcp/TcpDnsClient.java)
- [TcpDnsServer.java](file://example/src/main/java/io/netty/example/dns/tcp/TcpDnsServer.java)
- [DoTClient.java](file://example/src/main/java/io/netty/example/dns/dot/DoTClient.java)
- [DnsMessage.java](file://codec-dns/src/main/java/io/netty/handler/codec/dns/DnsMessage.java)
- [DefaultDnsQuery.java](file://codec-dns/src/main/java/io/netty/handler/codec/dns/DefaultDnsQuery.java)
- [DefaultDnsResponse.java](file://codec-dns/src/main/java/io/netty/handler/codec/dns/DefaultDnsResponse.java)
- [DnsRecordType.java](file://codec-dns/src/main/java/io/netty/handler/codec/dns/DnsRecordType.java)
- [DnsNameResolver.java](file://resolver-dns/src/main/java/io/netty/resolver/dns/DnsNameResolver.java)
- [DefaultDnsCache.java](file://resolver-dns/src/main/java/io/netty/resolver/dns/DefaultDnsCache.java)
- [DefaultAuthoritativeDnsServerCache.java](file://resolver-dns/src/main/java/io/netty/resolver/dns/DefaultAuthoritativeDnsServerCache.java)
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
本示例文档基于 Netty 仓库中的 DNS 相关代码，系统性讲解 DNS 服务器与客户端的实现，覆盖 UDP 与 TCP 两种传输方式、DNS 报文编解码、查询类型与记录类型处理，以及域名解析、DNS over TLS（DoT）加密、缓存策略等应用场景。同时给出递归查询、权威服务器缓存、负载均衡等高级特性的实践思路与参考实现位置。

## 项目结构
Netty 的 DNS 能力分布在三个主要模块：
- codec-dns：DNS 协议编解码与消息模型（如 DnsMessage、DefaultDnsQuery、DefaultDnsResponse、DnsRecordType）。
- resolver-dns：DNS 名称解析器与缓存（如 DnsNameResolver、DefaultDnsCache、DefaultAuthoritativeDnsServerCache）。
- example：可运行的示例程序，包括 UDP 客户端、TCP 客户端/服务器、以及 DoT 客户端。

```mermaid
graph TB
subgraph "示例程序"
UDP["UDP 客户端<br/>DnsClient.java"]
TCP_C["TCP 客户端<br/>TcpDnsClient.java"]
TCP_S["TCP 服务器<br/>TcpDnsServer.java"]
DOT["DoT 客户端<br/>DoTClient.java"]
end
subgraph "编解码层 (codec-dns)"
MSG["DnsMessage 接口"]
QRY["DefaultDnsQuery"]
RSP["DefaultDnsResponse"]
TYPE["DnsRecordType"]
end
subgraph "解析与缓存 (resolver-dns)"
RES["DnsNameResolver"]
CACHE["DefaultDnsCache"]
AUTH["DefaultAuthoritativeDnsServerCache"]
end
UDP --> MSG
TCP_C --> MSG
TCP_S --> MSG
DOT --> MSG
MSG --> QRY
MSG --> RSP
QRY --> TYPE
RSP --> TYPE
RES --> CACHE
RES --> AUTH
```

**图表来源**
- [DnsClient.java:1-109](file://example/src/main/java/io/netty/example/dns/udp/DnsClient.java#L1-L109)
- [TcpDnsClient.java:1-113](file://example/src/main/java/io/netty/example/dns/tcp/TcpDnsClient.java#L1-L113)
- [TcpDnsServer.java:1-169](file://example/src/main/java/io/netty/example/dns/tcp/TcpDnsServer.java#L1-L169)
- [DoTClient.java:1-119](file://example/src/main/java/io/netty/example/dns/dot/DoTClient.java#L1-L119)
- [DnsMessage.java:1-157](file://codec-dns/src/main/java/io/netty/handler/codec/dns/DnsMessage.java#L1-L157)
- [DefaultDnsQuery.java:1-112](file://codec-dns/src/main/java/io/netty/handler/codec/dns/DefaultDnsQuery.java#L1-L112)
- [DefaultDnsResponse.java:1-176](file://codec-dns/src/main/java/io/netty/handler/codec/dns/DefaultDnsResponse.java#L1-L176)
- [DnsRecordType.java:1-460](file://codec-dns/src/main/java/io/netty/handler/codec/dns/DnsRecordType.java#L1-L460)
- [DnsNameResolver.java:1-800](file://resolver-dns/src/main/java/io/netty/resolver/dns/DnsNameResolver.java#L1-L800)
- [DefaultDnsCache.java:1-330](file://resolver-dns/src/main/java/io/netty/resolver/dns/DefaultDnsCache.java#L1-L330)
- [DefaultAuthoritativeDnsServerCache.java:1-135](file://resolver-dns/src/main/java/io/netty/resolver/dns/DefaultAuthoritativeDnsServerCache.java#L1-L135)

**章节来源**
- [DnsClient.java:1-109](file://example/src/main/java/io/netty/example/dns/udp/DnsClient.java#L1-L109)
- [TcpDnsClient.java:1-113](file://example/src/main/java/io/netty/example/dns/tcp/TcpDnsClient.java#L1-L113)
- [TcpDnsServer.java:1-169](file://example/src/main/java/io/netty/example/dns/tcp/TcpDnsServer.java#L1-L169)
- [DoTClient.java:1-119](file://example/src/main/java/io/netty/example/dns/dot/DoTClient.java#L1-L119)

## 核心组件
- DNS 消息模型与编解码
  - DnsMessage：定义 DNS 消息的核心字段与记录操作（ID、OpCode、RD 标志、Section 记录增删改查）。
  - DefaultDnsQuery / DefaultDnsResponse：查询与响应的默认实现，封装了常用构造与属性设置。
  - DnsRecordType：枚举所有标准记录类型（A、AAAA、CNAME、NS、SOA、MX、TXT、OPT 等），并提供按名称或数值查找。
- 示例客户端/服务器
  - UDP 客户端：使用 DatagramChannel + DatagramDnsQueryEncoder/DatagramDnsResponseDecoder 发送 A 记录查询并打印结果。
  - TCP 客户端/服务器：使用 SocketChannel + TcpDnsQueryEncoder/TcpDnsResponseDecoder 完成请求/响应；服务器端构造固定答案返回。
  - DoT 客户端：在 TCP 之上叠加 SSL/TLS，通过 SslContextBuilder 建立安全通道后复用 TCP DNS 编解码。
- 名称解析与缓存
  - DnsNameResolver：高层 DNS 解析器，支持 IPv4/IPv6 偏好、搜索域、ndots、EDNS0、查询保护（大小写随机化、Cookie）、超时重试、TCP 回退等。
  - DefaultDnsCache：基于 TTL 的解析结果缓存，支持最小/最大 TTL 与负结果缓存。
  - DefaultAuthoritativeDnsServerCache：权威服务器地址缓存，支持排序比较器与 TTL。

**章节来源**
- [DnsMessage.java:1-157](file://codec-dns/src/main/java/io/netty/handler/codec/dns/DnsMessage.java#L1-L157)
- [DefaultDnsQuery.java:1-112](file://codec-dns/src/main/java/io/netty/handler/codec/dns/DefaultDnsQuery.java#L1-L112)
- [DefaultDnsResponse.java:1-176](file://codec-dns/src/main/java/io/netty/handler/codec/dns/DefaultDnsResponse.java#L1-L176)
- [DnsRecordType.java:1-460](file://codec-dns/src/main/java/io/netty/handler/codec/dns/DnsRecordType.java#L1-L460)
- [DnsClient.java:1-109](file://example/src/main/java/io/netty/example/dns/udp/DnsClient.java#L1-L109)
- [TcpDnsClient.java:1-113](file://example/src/main/java/io/netty/example/dns/tcp/TcpDnsClient.java#L1-L113)
- [TcpDnsServer.java:1-169](file://example/src/main/java/io/netty/example/dns/tcp/TcpDnsServer.java#L1-L169)
- [DoTClient.java:1-119](file://example/src/main/java/io/netty/example/dns/dot/DoTClient.java#L1-L119)
- [DnsNameResolver.java:1-800](file://resolver-dns/src/main/java/io/netty/resolver/dns/DnsNameResolver.java#L1-L800)
- [DefaultDnsCache.java:1-330](file://resolver-dns/src/main/java/io/netty/resolver/dns/DefaultDnsCache.java#L1-L330)
- [DefaultAuthoritativeDnsServerCache.java:1-135](file://resolver-dns/src/main/java/io/netty/resolver/dns/DefaultAuthoritativeDnsServerCache.java#L1-L135)

## 架构总览
下图展示了从应用层到网络层的整体数据流：应用调用 DNS 客户端/解析器，经由编解码器将 DNS 对象序列化为字节流，再通过 UDP/TCP/DoT 传输至远端 DNS 服务器，收到响应后反序列化为对象并交由上层处理。

```mermaid
sequenceDiagram
participant App as "应用"
participant Client as "DNS 客户端/解析器"
participant Codec as "DNS 编解码器"
participant Transport as "UDP/TCP/DoT 传输"
participant Server as "DNS 服务器"
App->>Client : "发起域名解析"
Client->>Codec : "构建 DnsQuery"
Codec-->>Transport : "编码为字节流"
Transport->>Server : "发送查询(UDP/TCP/DoT)"
Server-->>Transport : "返回 DnsResponse"
Transport-->>Codec : "接收字节流"
Codec-->>Client : "解码为 DnsResponse"
Client-->>App : "返回解析结果(含缓存命中/未命中)"
```

**图表来源**
- [DnsClient.java:1-109](file://example/src/main/java/io/netty/example/dns/udp/DnsClient.java#L1-L109)
- [TcpDnsClient.java:1-113](file://example/src/main/java/io/netty/example/dns/tcp/TcpDnsClient.java#L1-L113)
- [DoTClient.java:1-119](file://example/src/main/java/io/netty/example/dns/dot/DoTClient.java#L1-L119)
- [DnsNameResolver.java:1-800](file://resolver-dns/src/main/java/io/netty/resolver/dns/DnsNameResolver.java#L1-L800)

## 详细组件分析

### UDP DNS 客户端
- 功能要点
  - 使用 NioDatagramChannel 与 DatagramDnsQueryEncoder/DatagramDnsResponseDecoder 完成 UDP 编解码。
  - 构造 DefaultDnsQuestion 指定域名与记录类型（A），发送查询并等待响应。
  - 解析 ANSWER Section 中的 A 记录，输出 IP 地址。
- 关键路径
  - 管道初始化：编码器 → 解码器 → 业务处理器。
  - 超时控制：关闭等待超时，避免阻塞。

```mermaid
flowchart TD
Start(["启动"]) --> Build["构建 Bootstrap 与 ChannelPipeline"]
Build --> AddHandlers["添加 UDP 编解码器与处理器"]
AddHandlers --> Send["发送 DnsQuery(A 记录)"]
Send --> WaitResp{"等待响应?"}
WaitResp --> |是| Parse["解析 ANSWER 中的 A 记录"]
Parse --> Print["输出 IP 地址"]
Print --> Close["关闭连接"]
WaitResp --> |否| Timeout["超时处理"]
Timeout --> Close
```

**图表来源**
- [DnsClient.java:1-109](file://example/src/main/java/io/netty/example/dns/udp/DnsClient.java#L1-L109)

**章节来源**
- [DnsClient.java:1-109](file://example/src/main/java/io/netty/example/dns/udp/DnsClient.java#L1-L109)

### TCP DNS 客户端与服务器
- 客户端
  - 使用 NioSocketChannel 与 TcpDnsQueryEncoder/TcpDnsResponseDecoder。
  - 生成随机 Query ID，构造 DnsQuery 并写入管道。
- 服务器
  - 监听端口，解码查询，构造包含 A 记录的 DefaultDnsResponse 返回。
  - 内置简单测试逻辑：定时触发一次客户端查询以验证链路。

```mermaid
sequenceDiagram
participant C as "TCP 客户端"
participant S as "TCP 服务器"
participant Enc as "TcpDnsQueryEncoder"
participant Dec as "TcpDnsResponseDecoder"
C->>Enc : "编码 DnsQuery"
Enc-->>S : "发送字节流"
S->>Dec : "解码为 DnsQuery"
Dec-->>S : "业务处理构造 DnsResponse"
S->>Enc : "编码 DnsResponse"
Enc-->>C : "返回字节流"
C->>Dec : "解码为 DnsResponse"
Dec-->>C : "业务处理输出结果"
```

**图表来源**
- [TcpDnsClient.java:1-113](file://example/src/main/java/io/netty/example/dns/tcp/TcpDnsClient.java#L1-L113)
- [TcpDnsServer.java:1-169](file://example/src/main/java/io/netty/example/dns/tcp/TcpDnsServer.java#L1-L169)

**章节来源**
- [TcpDnsClient.java:1-113](file://example/src/main/java/io/netty/example/dns/tcp/TcpDnsClient.java#L1-L113)
- [TcpDnsServer.java:1-169](file://example/src/main/java/io/netty/example/dns/tcp/TcpDnsServer.java#L1-L169)

### DNS over TLS（DoT）客户端
- 功能要点
  - 使用 SslContextBuilder 配置 TLS 版本（TLSv1.3/TLSv1.2），在 SocketChannel 上插入 SSL 处理器。
  - 在 TLS 之上复用 TCP DNS 编解码器，完成加密的 DNS 查询。
- 关键点
  - 握手成功后，后续读写均为加密流量。
  - 保持与 TCP 客户端相同的查询构造与响应处理逻辑。

```mermaid
sequenceDiagram
participant App as "应用"
participant DoT as "DoT 客户端"
participant SSL as "SSL/TLS 层"
participant DNS as "TCP DNS 编解码"
participant SRV as "DNS 服务器(853)"
App->>DoT : "发起解析"
DoT->>SSL : "建立 TLS 连接"
SSL-->>DoT : "握手完成"
DoT->>DNS : "编码 DnsQuery"
DNS-->>SRV : "加密发送"
SRV-->>DNS : "加密返回 DnsResponse"
DNS-->>DoT : "解码响应"
DoT-->>App : "返回结果"
```

**图表来源**
- [DoTClient.java:1-119](file://example/src/main/java/io/netty/example/dns/dot/DoTClient.java#L1-L119)

**章节来源**
- [DoTClient.java:1-119](file://example/src/main/java/io/netty/example/dns/dot/DoTClient.java#L1-L119)

### DNS 消息模型与记录类型
- DnsMessage 接口定义了 DNS 消息的核心字段与 Section 记录操作，包括 ID、OpCode、RD 标志、Section 计数与记录访问/修改方法。
- DefaultDnsQuery / DefaultDnsResponse 提供便捷构造与链式 API。
- DnsRecordType 集中管理所有标准记录类型（A、AAAA、CNAME、NS、SOA、MX、TXT、OPT 等），支持按名称或数值查找。

```mermaid
classDiagram
class DnsMessage {
+id() int
+opCode() DnsOpCode
+isRecursionDesired() boolean
+count(section) int
+recordAt(section, index) DnsRecord
+setRecord(section, record) DnsMessage
+addRecord(section, record) DnsMessage
}
class DefaultDnsQuery {
+setId(id) DnsQuery
+setOpCode(opCode) DnsQuery
+setRecursionDesired(flag) DnsQuery
+setRecord(section, record) DnsQuery
+addRecord(section, record) DnsQuery
}
class DefaultDnsResponse {
+isAuthoritativeAnswer() boolean
+isTruncated() boolean
+isRecursionAvailable() boolean
+code() DnsResponseCode
+setCode(code) DnsResponse
+setRecord(section, record) DnsResponse
+addRecord(section, record) DnsResponse
}
class DnsRecordType {
+name() String
+intValue() int
+valueOf(int) DnsRecordType
+valueOf(String) DnsRecordType
}
DnsMessage <|-- DefaultDnsQuery
DnsMessage <|-- DefaultDnsResponse
DefaultDnsQuery --> DnsRecordType : "使用"
DefaultDnsResponse --> DnsRecordType : "使用"
```

**图表来源**
- [DnsMessage.java:1-157](file://codec-dns/src/main/java/io/netty/handler/codec/dns/DnsMessage.java#L1-L157)
- [DefaultDnsQuery.java:1-112](file://codec-dns/src/main/java/io/netty/handler/codec/dns/DefaultDnsQuery.java#L1-L112)
- [DefaultDnsResponse.java:1-176](file://codec-dns/src/main/java/io/netty/handler/codec/dns/DefaultDnsResponse.java#L1-L176)
- [DnsRecordType.java:1-460](file://codec-dns/src/main/java/io/netty/handler/codec/dns/DnsRecordType.java#L1-L460)

**章节来源**
- [DnsMessage.java:1-157](file://codec-dns/src/main/java/io/netty/handler/codec/dns/DnsMessage.java#L1-L157)
- [DefaultDnsQuery.java:1-112](file://codec-dns/src/main/java/io/netty/handler/codec/dns/DefaultDnsQuery.java#L1-L112)
- [DefaultDnsResponse.java:1-176](file://codec-dns/src/main/java/io/netty/handler/codec/dns/DefaultDnsResponse.java#L1-L176)
- [DnsRecordType.java:1-460](file://codec-dns/src/main/java/io/netty/handler/codec/dns/DnsRecordType.java#L1-L460)

### 名称解析与缓存策略
- DnsNameResolver
  - 支持 IPv4/IPv6 偏好、搜索域、ndots、EDNS0、查询保护（大小写随机化、Cookie）、超时重试、TCP 回退。
  - 内部维护查询上下文管理器、响应处理器、以及多种缓存（解析结果、CNAME、权威服务器）。
- DefaultDnsCache
  - 基于 TTL 的解析结果缓存，支持最小/最大 TTL 与负结果缓存。
  - 对附加记录为空时进行缓存，否则跳过以避免误命中。
- DefaultAuthoritativeDnsServerCache
  - 权威服务器地址缓存，支持自定义比较器排序，便于负载均衡与就近选择。

```mermaid
flowchart TD
Enter(["解析入口"]) --> CheckHosts["检查 hosts 文件"]
CheckHosts --> CacheHit{"解析缓存命中?"}
CacheHit --> |是| ReturnCached["返回缓存结果"]
CacheHit --> |否| BuildQuery["构建 DnsQuery(A/AAAA)"]
BuildQuery --> SendQuery["发送查询(UDP优先)"]
SendQuery --> RespReceived{"收到响应?"}
RespReceived --> |是| ProcessResp["处理响应(CNAME/权威服务器)"]
ProcessResp --> UpdateCache["更新解析缓存/权威服务器缓存"]
UpdateCache --> ReturnResult["返回结果"]
RespReceived --> |否| Fallback["超时/错误回退(TCP/其他NS)"]
Fallback --> SendQuery
```

**图表来源**
- [DnsNameResolver.java:1-800](file://resolver-dns/src/main/java/io/netty/resolver/dns/DnsNameResolver.java#L1-L800)
- [DefaultDnsCache.java:1-330](file://resolver-dns/src/main/java/io/netty/resolver/dns/DefaultDnsCache.java#L1-L330)
- [DefaultAuthoritativeDnsServerCache.java:1-135](file://resolver-dns/src/main/java/io/netty/resolver/dns/DefaultAuthoritativeDnsServerCache.java#L1-L135)

**章节来源**
- [DnsNameResolver.java:1-800](file://resolver-dns/src/main/java/io/netty/resolver/dns/DnsNameResolver.java#L1-L800)
- [DefaultDnsCache.java:1-330](file://resolver-dns/src/main/java/io/netty/resolver/dns/DefaultDnsCache.java#L1-L330)
- [DefaultAuthoritativeDnsServerCache.java:1-135](file://resolver-dns/src/main/java/io/netty/resolver/dns/DefaultAuthoritativeDnsServerCache.java#L1-L135)

## 依赖关系分析
- 示例程序依赖编解码层与传输层：
  - UDP 客户端依赖 DatagramChannel 与 DatagramDns* 编解码器。
  - TCP 客户端/服务器依赖 SocketChannel 与 TcpDns* 编解码器。
  - DoT 客户端在 TCP 基础上叠加 SSL/TLS。
- 解析器依赖缓存与服务器地址流：
  - DnsNameResolver 组合 DefaultDnsCache 与 DefaultAuthoritativeDnsServerCache。
  - 通过 DnsServerAddressStreamProvider 与 NameServerComparator 实现负载均衡与就近选择。

```mermaid
graph LR
UDP["UDP 客户端"] --> ENCDEC["UDP 编解码器"]
TCP_C["TCP 客户端"] --> ENCDEC_T["TCP 编解码器"]
TCP_S["TCP 服务器"] --> ENCDEC_T
DOT["DoT 客户端"] --> SSL["SSL/TLS"]
SSL --> ENCDEC_T
ENCDEC --> MSG["DnsMessage"]
ENCDEC_T --> MSG
RES["DnsNameResolver"] --> CACHE["DefaultDnsCache"]
RES --> AUTH["DefaultAuthoritativeDnsServerCache"]
```

**图表来源**
- [DnsClient.java:1-109](file://example/src/main/java/io/netty/example/dns/udp/DnsClient.java#L1-L109)
- [TcpDnsClient.java:1-113](file://example/src/main/java/io/netty/example/dns/tcp/TcpDnsClient.java#L1-L113)
- [TcpDnsServer.java:1-169](file://example/src/main/java/io/netty/example/dns/tcp/TcpDnsServer.java#L1-L169)
- [DoTClient.java:1-119](file://example/src/main/java/io/netty/example/dns/dot/DoTClient.java#L1-L119)
- [DnsNameResolver.java:1-800](file://resolver-dns/src/main/java/io/netty/resolver/dns/DnsNameResolver.java#L1-L800)
- [DefaultDnsCache.java:1-330](file://resolver-dns/src/main/java/io/netty/resolver/dns/DefaultDnsCache.java#L1-L330)
- [DefaultAuthoritativeDnsServerCache.java:1-135](file://resolver-dns/src/main/java/io/netty/resolver/dns/DefaultAuthoritativeDnsServerCache.java#L1-L135)

**章节来源**
- [DnsClient.java:1-109](file://example/src/main/java/io/netty/example/dns/udp/DnsClient.java#L1-L109)
- [TcpDnsClient.java:1-113](file://example/src/main/java/io/netty/example/dns/tcp/TcpDnsClient.java#L1-L113)
- [TcpDnsServer.java:1-169](file://example/src/main/java/io/netty/example/dns/tcp/TcpDnsServer.java#L1-L169)
- [DoTClient.java:1-119](file://example/src/main/java/io/netty/example/dns/dot/DoTClient.java#L1-L119)
- [DnsNameResolver.java:1-800](file://resolver-dns/src/main/java/io/netty/resolver/dns/DnsNameResolver.java#L1-L800)

## 性能考虑
- UDP 优先与 TCP 回退：在 UDP 超时时自动回退到 TCP，提升可靠性。
- EDNS0 与最大负载大小：合理设置 maxPayloadSize，避免截断导致的额外往返。
- 查询保护：启用大小写随机化与 Cookie，增强抗攻击能力。
- 缓存策略：
  - 解析结果缓存遵循 TTL，减少重复查询。
  - 权威服务器缓存结合比较器排序，优化负载均衡与就近选择。
- 资源释放：确保响应对象的引用计数正确释放，避免内存泄漏。

[本节为通用指导，不直接分析具体文件]

## 故障排查指南
- 常见问题
  - UDP 截断：当响应过大导致截断时，需调整 maxPayloadSize 或回退 TCP。
  - 超时：检查 queryTimeoutMillis 与网络连通性，必要时启用 TCP 回退。
  - 证书问题（DoT）：确认 TLS 版本与证书信任链配置。
- 定位建议
  - 开启日志与跟踪：在管道中添加 LoggingHandler 观察编解码过程。
  - 检查缓存：查看 DefaultDnsCache 与 DefaultAuthoritativeDnsServerCache 的状态与命中率。
  - 校验记录类型：确认请求的记录类型（A/AAAA）与服务端返回一致。

**章节来源**
- [DnsNameResolver.java:1-800](file://resolver-dns/src/main/java/io/netty/resolver/dns/DnsNameResolver.java#L1-L800)
- [DefaultDnsCache.java:1-330](file://resolver-dns/src/main/java/io/netty/resolver/dns/DefaultDnsCache.java#L1-L330)
- [DefaultAuthoritativeDnsServerCache.java:1-135](file://resolver-dns/src/main/java/io/netty/resolver/dns/DefaultAuthoritativeDnsServerCache.java#L1-L135)

## 结论
本示例文档系统梳理了 Netty 中 DNS 的编解码、传输（UDP/TCP/DoT）、解析与缓存等核心能力，并通过示例程序展示了典型用法。实际工程中可根据需求启用递归查询、权威服务器缓存、负载均衡与查询保护等高级特性，以获得更稳定高效的域名解析体验。

[本节为总结，不直接分析具体文件]