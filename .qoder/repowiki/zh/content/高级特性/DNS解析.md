# DNS解析

<cite>
**本文档引用的文件**
- [DnsNameResolver.java](file://resolver-dns/src/main/java/io/netty/resolver/dns/DnsNameResolver.java)
- [DnsNameResolverBuilder.java](file://resolver-dns/src/main/java/io/netty/resolver/dns/DnsNameResolverBuilder.java)
- [DefaultDnsCache.java](file://resolver-dns/src/main/java/io/netty/resolver/dns/DefaultDnsCache.java)
- [DnsResolveContext.java](file://resolver-dns/src/main/java/io/netty/resolver/dns/DnsResolveContext.java)
- [DnsQueryContextManager.java](file://resolver-dns/src/main/java/io/netty/resolver/dns/DnsQueryContextManager.java)
- [DnsOptPseudoRecord.java](file://codec-dns/src/main/java/io/netty/handler/codec/dns/DnsOptPseudoRecord.java)
- [TcpDnsResponseDecoder.java](file://codec-dns/src/main/java/io/netty/handler/codec/dns/TcpDnsResponseDecoder.java)
- [TcpDnsQueryEncoder.java](file://codec-dns/src/main/java/io/netty/handler/codec/dns/TcpDnsQueryEncoder.java)
- [TcpDnsResponseEncoder.java](file://codec-dns/src/main/java/io/netty/handler/codec/dns/TcpDnsResponseEncoder.java)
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
本文件面向Netty的DNS解析器，系统性说明DNS查询流程、缓存机制、重试与回退策略、UDP/TCP双协议支持、EDNS扩展、IPv6支持、服务器配置、超时设置、错误处理、本地hosts解析、域名搜索与子域解析、DNS劫持防护与安全解析、隐私保护机制，以及性能优化与故障恢复策略。文档以代码级实现为依据，提供可视化图表与可操作的调优建议。

## 项目结构
DNS解析相关能力主要分布在以下模块：
- resolver-dns：DNS解析器核心（构建器、解析上下文、缓存、查询上下文管理等）
- codec-dns：DNS编解码（UDP/TCP编码器/解码器、OPT记录等）

```mermaid
graph TB
subgraph "resolver-dns"
A["DnsNameResolver<br/>解析入口/通道管理"]
B["DnsNameResolverBuilder<br/>配置构建器"]
C["DnsResolveContext<br/>解析流程控制"]
D["DefaultDnsCache<br/>结果缓存"]
E["DnsQueryContextManager<br/>查询ID与上下文管理"]
end
subgraph "codec-dns"
F["DnsOptPseudoRecord<br/>EDNS OPT记录"]
G["TcpDnsQueryEncoder<br/>TCP查询编码"]
H["TcpDnsResponseEncoder<br/>TCP响应编码"]
I["TcpDnsResponseDecoder<br/>TCP响应解码"]
end
B --> A
A --> C
A --> D
A --> E
A --> F
A --> G
A --> H
A --> I
```

**图示来源**
- [DnsNameResolver.java:100-606](file://resolver-dns/src/main/java/io/netty/resolver/dns/DnsNameResolver.java#L100-L606)
- [DnsNameResolverBuilder.java:45-828](file://resolver-dns/src/main/java/io/netty/resolver/dns/DnsNameResolverBuilder.java#L45-L828)
- [DnsResolveContext.java:69-1580](file://resolver-dns/src/main/java/io/netty/resolver/dns/DnsResolveContext.java#L69-L1580)
- [DefaultDnsCache.java:41-330](file://resolver-dns/src/main/java/io/netty/resolver/dns/DefaultDnsCache.java#L41-L330)
- [DnsQueryContextManager.java:31-191](file://resolver-dns/src/main/java/io/netty/resolver/dns/DnsQueryContextManager.java#L31-L191)
- [DnsOptPseudoRecord.java:18-34](file://codec-dns/src/main/java/io/netty/handler/codec/dns/DnsOptPseudoRecord.java#L18-L34)
- [TcpDnsQueryEncoder.java:23-41](file://codec-dns/src/main/java/io/netty/handler/codec/dns/TcpDnsQueryEncoder.java#L23-L41)
- [TcpDnsResponseEncoder.java:26-35](file://codec-dns/src/main/java/io/netty/handler/codec/dns/TcpDnsResponseEncoder.java#L26-L35)
- [TcpDnsResponseDecoder.java:24-33](file://codec-dns/src/main/java/io/netty/handler/codec/dns/TcpDnsResponseDecoder.java#L24-L33)

**章节来源**
- [DnsNameResolver.java:100-606](file://resolver-dns/src/main/java/io/netty/resolver/dns/DnsNameResolver.java#L100-L606)
- [DnsNameResolverBuilder.java:45-828](file://resolver-dns/src/main/java/io/netty/resolver/dns/DnsNameResolverBuilder.java#L45-L828)

## 核心组件
- DnsNameResolver：DNS解析主入口，负责通道创建、UDP/TCP选择、查询调度、缓存访问、本地hosts优先、搜索域与ndots、EDNS/OPT、安全特性（大小写随机化、DNS Cookie）、超时与重试、IPv4/IPv6策略。
- DnsNameResolverBuilder：链式配置器，统一暴露所有可调参数（TTL、负缓存TTL、最大负载、递归标志、并发合并、通道策略、安全选项等）。
- DefaultDnsCache：基于ConcurrentMap的结果缓存，支持最小/最大TTL与负缓存TTL，按主机名+附加记录维度缓存。
- DnsResolveContext：解析流程编排，包含搜索域展开、CNAME跟随、权威NS重定向、NXDOMAIN/SERVFAIL处理、重试与失败聚合。
- DnsQueryContextManager：按名称服务器地址维护查询ID空间与查询上下文映射，避免ID冲突并复用。

**章节来源**
- [DnsNameResolver.java:100-606](file://resolver-dns/src/main/java/io/netty/resolver/dns/DnsNameResolver.java#L100-L606)
- [DnsNameResolverBuilder.java:45-828](file://resolver-dns/src/main/java/io/netty/resolver/dns/DnsNameResolverBuilder.java#L45-L828)
- [DefaultDnsCache.java:41-330](file://resolver-dns/src/main/java/io/netty/resolver/dns/DefaultDnsCache.java#L41-L330)
- [DnsResolveContext.java:69-1580](file://resolver-dns/src/main/java/io/netty/resolver/dns/DnsResolveContext.java#L69-L1580)
- [DnsQueryContextManager.java:31-191](file://resolver-dns/src/main/java/io/netty/resolver/dns/DnsQueryContextManager.java#L31-L191)

## 架构总览
下图展示从应用调用到DNS网络交互的关键路径，包括UDP优先、TCP回退、EDNS、缓存命中、搜索域与CNAME处理。

```mermaid
sequenceDiagram
participant App as "应用"
participant Builder as "DnsNameResolverBuilder"
participant Resolver as "DnsNameResolver"
participant Cache as "DefaultDnsCache"
participant Ctx as "DnsResolveContext"
participant UDP as "DatagramChannel(UDP)"
participant TCP as "SocketChannel(TCP)"
participant Server as "DNS服务器"
App->>Builder : 配置(超时/TTL/EDNS/安全等)
Builder-->>App : 构建DnsNameResolver
App->>Resolver : resolve()/resolveAll()
Resolver->>Cache : 查询缓存
alt 缓存命中
Cache-->>Resolver : 返回结果
Resolver-->>App : 成功
else 未命中
Resolver->>Ctx : 启动解析流程
Ctx->>UDP : 发送UDP查询(含OPT/EDNS)
UDP-->>Server : DNS Query
Server-->>UDP : DNS Response
alt 响应截断或超时
Ctx->>TCP : 发起TCP查询(可选超时回退)
TCP-->>Server : DNS Query(TCP)
Server-->>TCP : DNS Response(TCP)
end
Ctx->>Cache : 写入正/负缓存
Ctx-->>Resolver : 结果列表
Resolver-->>App : 成功
end
```

**图示来源**
- [DnsNameResolver.java:898-954](file://resolver-dns/src/main/java/io/netty/resolver/dns/DnsNameResolver.java#L898-L954)
- [DnsNameResolver.java:1139-1172](file://resolver-dns/src/main/java/io/netty/resolver/dns/DnsNameResolver.java#L1139-L1172)
- [DnsResolveContext.java:235-313](file://resolver-dns/src/main/java/io/netty/resolver/dns/DnsResolveContext.java#L235-L313)
- [DnsResolveContext.java:440-534](file://resolver-dns/src/main/java/io/netty/resolver/dns/DnsResolveContext.java#L440-L534)
- [DnsResolveContext.java:624-694](file://resolver-dns/src/main/java/io/netty/resolver/dns/DnsResolveContext.java#L624-L694)
- [DnsResolveContext.java:840-976](file://resolver-dns/src/main/java/io/netty/resolver/dns/DnsResolveContext.java#L840-L976)

## 详细组件分析

### DNS解析流程与重试策略
- 解析入口：resolve()/resolveAll()先尝试本地IP直解、hosts文件优先、缓存命中；未命中则进入DnsResolveContext。
- 搜索域与ndots：根据ndots决定是否先进行绝对查询，再依次拼接搜索域尝试。
- 查询编排：对期望类型（A/AAAA/CNAME等）顺序查询，遇到NXDOMAIN/SERVFAIL按规则重试或终止。
- 重试与回退：UDP失败或响应被标记为截断时，可回退至TCP；支持在超时场景下触发TCP回退（由构建器开关控制）。
- 完成策略：completeOncePreferredResolved允许在首选地址族完成后提前返回，同时继续填充缓存。

```mermaid
flowchart TD
Start(["开始"]) --> Hosts["检查hosts文件"]
Hosts --> |命中| ReturnHosts["返回本地地址"]
Hosts --> |未命中| CacheCheck["查询缓存"]
CacheCheck --> |命中| ReturnCache["返回缓存结果"]
CacheCheck --> |未命中| SearchDomain["根据ndots与搜索域展开"]
SearchDomain --> QueryTypes["按期望类型(A/AAAA/CNAME)查询"]
QueryTypes --> Resp{"收到响应?"}
Resp --> |是| HandleResp["处理NOERROR/NXDOMAIN/SERVFAIL"]
Resp --> |否/截断| Fallback["必要时回退TCP"]
HandleResp --> CNAME{"是否需跟随CNAME?"}
CNAME --> |是| FollowCNAME["跟随CNAME并继续查询"]
CNAME --> |否| Finish["收集结果并缓存"]
Fallback --> QueryTypes
FollowCNAME --> QueryTypes
Finish --> End(["结束"])
```

**图示来源**
- [DnsResolveContext.java:235-313](file://resolver-dns/src/main/java/io/netty/resolver/dns/DnsResolveContext.java#L235-L313)
- [DnsResolveContext.java:624-694](file://resolver-dns/src/main/java/io/netty/resolver/dns/DnsResolveContext.java#L624-L694)
- [DnsResolveContext.java:840-976](file://resolver-dns/src/main/java/io/netty/resolver/dns/DnsResolveContext.java#L840-L976)

**章节来源**
- [DnsResolveContext.java:235-313](file://resolver-dns/src/main/java/io/netty/resolver/dns/DnsResolveContext.java#L235-L313)
- [DnsResolveContext.java:624-694](file://resolver-dns/src/main/java/io/netty/resolver/dns/DnsResolveContext.java#L624-L694)
- [DnsResolveContext.java:840-976](file://resolver-dns/src/main/java/io/netty/resolver/dns/DnsResolveContext.java#L840-L976)

### UDP与TCP DNS查询
- UDP优先：默认使用DatagramChannel发送UDP查询，支持EDNS（通过OPT记录），并在解码阶段检测截断。
- TCP回退：当UDP响应被标记为截断或启用超时回退时，使用SocketChannel走TCP；TCP编解码由TcpDnsQueryEncoder/TcpDnsResponseEncoder/TcpDnsResponseDecoder组成。
- 连接超时：TCP连接的CONNECT_TIMEOUT_MILLIS可与查询超时保持一致，避免长时间阻塞。

```mermaid
classDiagram
class DnsNameResolver {
+doQuery(...)
+maxPayloadSize()
+isOptResourceEnabled()
+retryWithTcpOnTimeout
}
class TcpDnsQueryEncoder
class TcpDnsResponseEncoder
class TcpDnsResponseDecoder
DnsNameResolver --> TcpDnsQueryEncoder : "使用"
DnsNameResolver --> TcpDnsResponseEncoder : "使用"
DnsNameResolver --> TcpDnsResponseDecoder : "使用"
```

**图示来源**
- [DnsNameResolver.java:537-551](file://resolver-dns/src/main/java/io/netty/resolver/dns/DnsNameResolver.java#L537-L551)
- [TcpDnsQueryEncoder.java:23-41](file://codec-dns/src/main/java/io/netty/handler/codec/dns/TcpDnsQueryEncoder.java#L23-L41)
- [TcpDnsResponseEncoder.java:26-35](file://codec-dns/src/main/java/io/netty/handler/codec/dns/TcpDnsResponseEncoder.java#L26-L35)
- [TcpDnsResponseDecoder.java:24-33](file://codec-dns/src/main/java/io/netty/handler/codec/dns/TcpDnsResponseDecoder.java#L24-L33)

**章节来源**
- [DnsNameResolver.java:537-551](file://resolver-dns/src/main/java/io/netty/resolver/dns/DnsNameResolver.java#L537-L551)
- [TcpDnsQueryEncoder.java:23-41](file://codec-dns/src/main/java/io/netty/handler/codec/dns/TcpDnsQueryEncoder.java#L23-L41)
- [TcpDnsResponseEncoder.java:26-35](file://codec-dns/src/main/java/io/netty/handler/codec/dns/TcpDnsResponseEncoder.java#L26-L35)
- [TcpDnsResponseDecoder.java:24-33](file://codec-dns/src/main/java/io/netty/handler/codec/dns/TcpDnsResponseDecoder.java#L24-L33)

### EDNS扩展与OPT记录
- EDNS通过OPT伪记录扩展DNS报文，携带最大负载、扩展RCODE、版本等信息。
- 解析器在启用optResourceEnabled时自动包含OPT记录，并在UDP解码阶段检测截断，必要时触发TCP回退。

```mermaid
classDiagram
class DnsOptPseudoRecord {
+extendedRcode()
+version()
}
class DnsNameResolver {
+isOptResourceEnabled()
+maxPayloadSize()
}
DnsNameResolver --> DnsOptPseudoRecord : "构造/使用"
```

**图示来源**
- [DnsOptPseudoRecord.java:18-34](file://codec-dns/src/main/java/io/netty/handler/codec/dns/DnsOptPseudoRecord.java#L18-L34)
- [DnsNameResolver.java:516-518](file://resolver-dns/src/main/java/io/netty/resolver/dns/DnsNameResolver.java#L516-L518)

**章节来源**
- [DnsOptPseudoRecord.java:18-34](file://codec-dns/src/main/java/io/netty/handler/codec/dns/DnsOptPseudoRecord.java#L18-L34)
- [DnsNameResolver.java:516-518](file://resolver-dns/src/main/java/io/netty/resolver/dns/DnsNameResolver.java#L516-L518)

### IPv6支持与地址族策略
- 支持IPv4/IPv6及混合策略（IPV4_ONLY/IPV4_PREFERRED/IPV6_ONLY/IPV6_PREFERRED），影响请求的记录类型与协议族。
- 默认策略依据系统属性与接口能力计算，preferredAddressType决定优先地址族。

```mermaid
flowchart TD
Init["初始化"] --> Detect["检测系统IPv6偏好与接口能力"]
Detect --> Strategy{"选择策略"}
Strategy --> |IPv4优先| A4["请求A记录, INET优先"]
Strategy --> |IPv6优先| A6["请求AAAA记录, INET6优先"]
Strategy --> |仅IPv4| OnlyA4["仅A记录"]
Strategy --> |仅IPv6| OnlyA6["仅AAAA记录"]
```

**图示来源**
- [DnsNameResolver.java:156-170](file://resolver-dns/src/main/java/io/netty/resolver/dns/DnsNameResolver.java#L156-L170)
- [DnsNameResolver.java:552-580](file://resolver-dns/src/main/java/io/netty/resolver/dns/DnsNameResolver.java#L552-L580)

**章节来源**
- [DnsNameResolver.java:156-170](file://resolver-dns/src/main/java/io/netty/resolver/dns/DnsNameResolver.java#L156-L170)
- [DnsNameResolver.java:552-580](file://resolver-dns/src/main/java/io/netty/resolver/dns/DnsNameResolver.java#L552-L580)

### 本地hosts文件解析、域名搜索与子域解析
- hosts优先：对于A/AAAA查询，先查hosts文件，命中则直接返回，不发起网络查询。
- 搜索域：根据ndots与searchDomains组合，先绝对查询或依次拼接搜索域尝试。
- 子域解析：在响应中匹配记录名与搜索域后缀，确保只接受有效别名。

```mermaid
flowchart TD
Start(["开始"]) --> Hosts["hosts文件查找"]
Hosts --> |命中| Return["返回地址"]
Hosts --> |未命中| Ndots{"ndots判断"}
Ndots --> |有足够点| Abs["绝对查询"]
Ndots --> |不足| Search["拼接搜索域依次查询"]
Abs --> Done["完成"]
Search --> Done
```

**图示来源**
- [DnsNameResolver.java:1011-1061](file://resolver-dns/src/main/java/io/netty/resolver/dns/DnsNameResolver.java#L1011-L1061)
- [DnsResolveContext.java:235-313](file://resolver-dns/src/main/java/io/netty/resolver/dns/DnsResolveContext.java#L235-L313)
- [DnsResolveContext.java:887-912](file://resolver-dns/src/main/java/io/netty/resolver/dns/DnsResolveContext.java#L887-L912)

**章节来源**
- [DnsNameResolver.java:1011-1061](file://resolver-dns/src/main/java/io/netty/resolver/dns/DnsNameResolver.java#L1011-L1061)
- [DnsResolveContext.java:235-313](file://resolver-dns/src/main/java/io/netty/resolver/dns/DnsResolveContext.java#L235-L313)
- [DnsResolveContext.java:887-912](file://resolver-dns/src/main/java/io/netty/resolver/dns/DnsResolveContext.java#L887-L912)

### DNS劫持防护、安全解析与隐私保护
- 大小写随机化（0x20）：对UDP查询问题名称的大小写进行随机化，要求响应严格回显，增加伪造难度。
- DNS Cookie（RFC 7873）：在UDP查询中包含客户端Cookie，并要求服务端回显，增强抗欺骗能力。
- 权威NS缓存校验：遵循Bailiwick规则，仅缓存与当前授权区域一致的NS记录，防止父区缓存污染。

```mermaid
classDiagram
class DnsNameResolver {
+isCaseRandomizationEnabled()
+isDnsCookiesEnabled()
}
class DnsResolveContext {
-handleRedirect(...)
-AuthoritativeNameServerList
}
DnsNameResolver --> DnsResolveContext : "安全特性传递"
```

**图示来源**
- [DnsNameResolver.java:765-777](file://resolver-dns/src/main/java/io/netty/resolver/dns/DnsNameResolver.java#L765-L777)
- [DnsResolveContext.java:1395-1498](file://resolver-dns/src/main/java/io/netty/resolver/dns/DnsResolveContext.java#L1395-L1498)

**章节来源**
- [DnsNameResolver.java:765-777](file://resolver-dns/src/main/java/io/netty/resolver/dns/DnsNameResolver.java#L765-L777)
- [DnsResolveContext.java:1395-1498](file://resolver-dns/src/main/java/io/netty/resolver/dns/DnsResolveContext.java#L1395-L1498)

### DNS服务器配置、超时设置与错误处理
- 服务器选择：通过DnsServerAddressStreamProvider获取名称服务器流，支持轮询/顺序/反馈等策略。
- 超时：queryTimeoutMillis控制单次查询超时；TCP连接超时与之对齐。
- 错误处理：区分传输/超时错误、NXDOMAIN、SERVFAIL；支持重试与最终失败聚合，附带详细信息。

```mermaid
flowchart TD
QStart["发起查询"] --> Timeout{"是否超时?"}
Timeout --> |是| RetryOrFail["重试或失败聚合"]
Timeout --> |否| Code{"响应码"}
Code --> |NOERROR| Success["成功"]
Code --> |NXDOMAIN| NX["标记失败并可能重试"]
Code --> |SERVFAIL| SF["标记失败并可能重试"]
RetryOrFail --> NextNS["切换下一个名称服务器"]
NextNS --> QStart
```

**图示来源**
- [DnsNameResolver.java:687-692](file://resolver-dns/src/main/java/io/netty/resolver/dns/DnsNameResolver.java#L687-L692)
- [DnsResolveContext.java:624-694](file://resolver-dns/src/main/java/io/netty/resolver/dns/DnsResolveContext.java#L624-L694)
- [DnsResolveContext.java:1051-1118](file://resolver-dns/src/main/java/io/netty/resolver/dns/DnsResolveContext.java#L1051-L1118)

**章节来源**
- [DnsNameResolver.java:687-692](file://resolver-dns/src/main/java/io/netty/resolver/dns/DnsNameResolver.java#L687-L692)
- [DnsResolveContext.java:624-694](file://resolver-dns/src/main/java/io/netty/resolver/dns/DnsResolveContext.java#L624-L694)
- [DnsResolveContext.java:1051-1118](file://resolver-dns/src/main/java/io/netty/resolver/dns/DnsResolveContext.java#L1051-L1118)

### 缓存机制与调优
- 结果缓存：DefaultDnsCache按主机名与附加记录维度缓存，支持minTtl/maxTtl与negativeTtl。
- CNAME缓存：独立缓存CNAME映射，避免循环检测与重复解析。
- 权威NS缓存：缓存授权NS及其TTL，减少后续重定向开销。
- 调优建议：合理设置minTtl/maxTtl与negativeTtl，平衡命中率与新鲜度；在高并发场景开启inflight合并以减少重复查询。

```mermaid
classDiagram
class DefaultDnsCache {
+minTtl()
+maxTtl()
+negativeTtl()
+get(hostname, additionals)
+cache(hostname, additionals, address, ttl, loop)
}
class DnsNameResolver {
+resolveCache()
+cnameCache()
+authoritativeDnsServerCache()
}
DnsNameResolver --> DefaultDnsCache : "使用"
```

**图示来源**
- [DefaultDnsCache.java:41-330](file://resolver-dns/src/main/java/io/netty/resolver/dns/DefaultDnsCache.java#L41-L330)
- [DnsNameResolver.java:668-684](file://resolver-dns/src/main/java/io/netty/resolver/dns/DnsNameResolver.java#L668-L684)

**章节来源**
- [DefaultDnsCache.java:41-330](file://resolver-dns/src/main/java/io/netty/resolver/dns/DefaultDnsCache.java#L41-L330)
- [DnsNameResolver.java:668-684](file://resolver-dns/src/main/java/io/netty/resolver/dns/DnsNameResolver.java#L668-L684)

### 查询上下文管理与ID分配
- DnsQueryContextManager按名称服务器地址维护查询ID空间与上下文映射，避免ID冲突。
- 支持IPv4/IPv6兼容地址映射，确保不同表示形式的同一服务器共享上下文。

```mermaid
classDiagram
class DnsQueryContextManager {
+add(nameServerAddr, qCtx)
+get(nameServerAddr, id)
+remove(nameServerAddr, id)
}
class DnsQueryIdSpace
class DnsQueryContextMap
DnsQueryContextManager --> DnsQueryContextMap : "按服务器分组"
DnsQueryContextMap --> DnsQueryIdSpace : "ID分配"
```

**图示来源**
- [DnsQueryContextManager.java:31-191](file://resolver-dns/src/main/java/io/netty/resolver/dns/DnsQueryContextManager.java#L31-L191)

**章节来源**
- [DnsQueryContextManager.java:31-191](file://resolver-dns/src/main/java/io/netty/resolver/dns/DnsQueryContextManager.java#L31-L191)

## 依赖关系分析
- resolver-dns依赖codec-dns进行DNS报文编解码，依赖transport与handler进行通道与事件处理。
- DnsNameResolver作为中心协调者，组合缓存、上下文、查询管理器与编解码器，形成完整解析链路。

```mermaid
graph TB
Resolver["DnsNameResolver"] --> CodecUDP["UDP编解码"]
Resolver --> CodecTCP["TCP编解码"]
Resolver --> Cache["DefaultDnsCache"]
Resolver --> CtxMgr["DnsQueryContextManager"]
Resolver --> ResolveCtx["DnsResolveContext"]
```

**图示来源**
- [DnsNameResolver.java:100-606](file://resolver-dns/src/main/java/io/netty/resolver/dns/DnsNameResolver.java#L100-L606)
- [DnsResolveContext.java:69-1580](file://resolver-dns/src/main/java/io/netty/resolver/dns/DnsResolveContext.java#L69-L1580)

**章节来源**
- [DnsNameResolver.java:100-606](file://resolver-dns/src/main/java/io/netty/resolver/dns/DnsNameResolver.java#L100-L606)
- [DnsResolveContext.java:69-1580](file://resolver-dns/src/main/java/io/netty/resolver/dns/DnsResolveContext.java#L69-L1580)

## 性能考量
- 查询合并：通过inflightLookups合并相同问题的并发查询，降低网络压力。
- 通道策略：datagramChannelStrategy支持“每解析器一个通道”或“每次解析一个通道”，权衡复用与隔离。
- 负载大小：maxPayloadSize与EDNS配合，减少UDP截断概率；必要时启用TCP回退。
- TTL调优：合理设置minTtl/maxTtl与negativeTtl，提升命中率并避免陈旧数据。
- 早期完成：completeOncePreferredResolved在首选地址族完成后提前返回，缩短延迟。

[本节为通用指导，无需具体文件引用]

## 故障排查指南
- 超时与传输错误：使用isTransportOrTimeoutError/isTimeoutError判断错误类型，定位超时或IO异常。
- NXDOMAIN/SERVFAIL：在onResponse中区分处理，非权威NXDOMAIN可继续重试，权威NXDOMAIN直接失败。
- 截断与TCP回退：UDP解码阶段检测截断，必要时切换到TCP；确认optResourceEnabled与maxPayloadSize配置。
- 搜索域失败：SearchDomainUnknownHostException包含原始查询类型与搜索域信息，便于定位。

**章节来源**
- [DnsNameResolver.java:1517-1532](file://resolver-dns/src/main/java/io/netty/resolver/dns/DnsNameResolver.java#L1517-L1532)
- [DnsResolveContext.java:624-694](file://resolver-dns/src/main/java/io/netty/resolver/dns/DnsResolveContext.java#L624-L694)
- [DnsResolveContext.java:287-305](file://resolver-dns/src/main/java/io/netty/resolver/dns/DnsResolveContext.java#L287-L305)

## 结论
Netty DNS解析器提供了完整的DNS解析能力，涵盖UDP/TCP双协议、EDNS扩展、IPv4/IPv6策略、缓存与重试、搜索域与CNAME处理、安全与隐私保护等。通过DnsNameResolverBuilder集中配置，结合DefaultDnsCache与DnsResolveContext的流程编排，可在高并发与复杂网络环境下获得稳定、高效且安全的解析体验。实际部署中应结合业务需求调整TTL、超时、通道策略与安全选项，以获得最佳性能与可靠性。

[本节为总结性内容，无需具体文件引用]

## 附录
- 关键API路径参考：
  - 解析入口与缓存访问：[DnsNameResolver.java:898-954](file://resolver-dns/src/main/java/io/netty/resolver/dns/DnsNameResolver.java#L898-L954)、[DnsNameResolver.java:1139-1172](file://resolver-dns/src/main/java/io/netty/resolver/dns/DnsNameResolver.java#L1139-L1172)
  - 搜索域与ndots：[DnsResolveContext.java:235-313](file://resolver-dns/src/main/java/io/netty/resolver/dns/DnsResolveContext.java#L235-L313)
  - 响应处理与重试：[DnsResolveContext.java:624-694](file://resolver-dns/src/main/java/io/netty/resolver/dns/DnsResolveContext.java#L624-L694)
  - CNAME处理：[DnsResolveContext.java:840-976](file://resolver-dns/src/main/java/io/netty/resolver/dns/DnsResolveContext.java#L840-L976)
  - 缓存实现：[DefaultDnsCache.java:41-330](file://resolver-dns/src/main/java/io/netty/resolver/dns/DefaultDnsCache.java#L41-L330)
  - 查询ID管理：[DnsQueryContextManager.java:31-191](file://resolver-dns/src/main/java/io/netty/resolver/dns/DnsQueryContextManager.java#L31-L191)
  - EDNS OPT记录：[DnsOptPseudoRecord.java:18-34](file://codec-dns/src/main/java/io/netty/handler/codec/dns/DnsOptPseudoRecord.java#L18-L34)
  - TCP编解码：[TcpDnsQueryEncoder.java:23-41](file://codec-dns/src/main/java/io/netty/handler/codec/dns/TcpDnsQueryEncoder.java#L23-L41)、[TcpDnsResponseEncoder.java:26-35](file://codec-dns/src/main/java/io/netty/handler/codec/dns/TcpDnsResponseEncoder.java#L26-L35)、[TcpDnsResponseDecoder.java:24-33](file://codec-dns/src/main/java/io/netty/handler/codec/dns/TcpDnsResponseDecoder.java#L24-L33)