# OCSP验证

<cite>
**本文引用的文件**
- [OcspClient.java](file://handler-ssl-ocsp/src/main/java/io/netty/handler/ssl/ocsp/OcspClient.java)
- [OcspHttpHandler.java](file://handler-ssl-ocsp/src/main/java/io/netty/handler/ssl/ocsp/OcspHttpHandler.java)
- [OcspServerCertificateValidator.java](file://handler-ssl-ocsp/src/main/java/io/netty/handler/ssl/ocsp/OcspServerCertificateValidator.java)
- [OcspResponse.java](file://handler-ssl-ocsp/src/main/java/io/netty/handler/ssl/ocsp/OcspResponse.java)
- [IoTransport.java](file://handler-ssl-ocsp/src/main/java/io/netty/handler/ssl/ocsp/IoTransport.java)
- [NoOcspResponderException.java](file://handler-ssl-ocsp/src/main/java/io/netty/handler/ssl/ocsp/NoOcspResponderException.java)
- [OcspValidationEvent.java](file://handler-ssl-ocsp/src/main/java/io/netty/handler/ssl/ocsp/OcspValidationEvent.java)
- [OcspClientHandler.java](file://handler-ssl-ocsp/src/main/java/io/netty/handler/ssl/ocsp/OcspClientHandler.java)
- [pom.xml](file://handler-ssl-ocsp/pom.xml)
- [OcspClientExample.java](file://example/src/main/java/io/netty/example/ocsp/OcspClientExample.java)
- [OcspServerExample.java](file://example/src/main/java/io/netty/example/ocsp/OcspServerExample.java)
- [OcspRequestBuilder.java](file://example/src/main/java/io/netty/example/ocsp/OcspRequestBuilder.java)
- [OcspUtils.java](file://example/src/main/java/io/netty/example/ocsp/OcspUtils.java)
- [Digester.java](file://example/src/main/java/io/netty/example/ocsp/Digester.java)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与可靠性](#性能与可靠性)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录](#附录)

## 简介
本技术文档围绕 Netty 的 OCSP（在线证书状态协议）实现进行深入解析，涵盖 OCSP 请求构建、HTTP 传输、响应解析与签名校验、证书状态判定、超时处理、DNS 解析、以及与服务端 TLS 握手流程的集成。同时提供客户端/服务端示例、CRL 与 OCSP 对比选择建议、失败降级策略与安全注意事项，并给出性能优化与监控告警的实践要点。

## 项目结构
Netty 的 OCSP 能力位于独立模块 handler-ssl-ocsp，配合 example 中的示例代码展示端到端用法。核心类包括：
- OcspClient：OCSP 请求构建、HTTP 查询、响应校验
- OcspHttpHandler：HTTP 编解码、Content-Type 校验、超时控制
- OcspServerCertificateValidator：TLS 握手后触发 OCSP 校验，事件驱动
- IoTransport：封装 EventLoop、SocketChannel、DatagramChannel
- NoOcspResponderException、OcspResponse、OcspValidationEvent：异常与结果模型
- OcspClientHandler：OpenSSL 客户端侧 OCSP Stapling 回调基类
- 示例：OcspClientExample、OcspServerExample、OcspRequestBuilder、OcspUtils、Digester

```mermaid
graph TB
subgraph "OCSP 客户端"
A["OcspClient"] --> B["OcspHttpHandler"]
A --> C["IoTransport"]
A --> D["DnsNameResolver(外部)"]
end
subgraph "TLS 集成"
E["OcspServerCertificateValidator"] --> A
F["SslHandler/SslHandshakeCompletionEvent"] --> E
end
subgraph "示例"
G["OcspClientExample"] --> H["ReferenceCountedOpenSslContext"]
I["OcspServerExample"] --> J["setOcspResponse()"]
end
```

**图表来源**
- [OcspClient.java:111-254](file://handler-ssl-ocsp/src/main/java/io/netty/handler/ssl/ocsp/OcspClient.java#L111-L254)
- [OcspHttpHandler.java:39-124](file://handler-ssl-ocsp/src/main/java/io/netty/handler/ssl/ocsp/OcspHttpHandler.java#L39-L124)
- [OcspServerCertificateValidator.java:176-276](file://handler-ssl-ocsp/src/main/java/io/netty/handler/ssl/ocsp/OcspServerCertificateValidator.java#L176-L276)
- [IoTransport.java:33-89](file://handler-ssl-ocsp/src/main/java/io/netty/handler/ssl/ocsp/IoTransport.java#L33-L89)
- [OcspClientExample.java:66-118](file://example/src/main/java/io/netty/example/ocsp/OcspClientExample.java#L66-L118)
- [OcspServerExample.java:129-165](file://example/src/main/java/io/netty/example/ocsp/OcspServerExample.java#L129-L165)

**章节来源**
- [pom.xml:26-66](file://handler-ssl-ocsp/pom.xml#L26-L66)

## 核心组件
- OcspClient：负责从证书中解析 OCSP 地址、构造 CertificateID 和 Nonce、发起 HTTP POST 查询、解析 BasicOCSPResp、校验签名与非重复值、返回 Promise<BasicOCSPResp>。
- OcspHttpHandler：基于 Netty HTTP 编解码器，校验 Content-Type 与 HTTP 状态码，设置超时定时器，将响应体封装为 OCSPResp 并通过 Promise 回传。
- OcspServerCertificateValidator：在 TLS 握手成功后触发 OCSP 校验；根据响应时间窗口判断有效性；生成 OcspValidationEvent；支持关闭通道或抛出异常的策略。
- IoTransport：统一封装 EventLoop、SocketChannel、DatagramChannel，便于 DNS 与 OCSP 查询复用线程模型。
- NoOcspResponderException：当证书未包含 OCSP 响应器 URL 时抛出。
- OcspResponse：封装证书状态（VALID/REVOKED/UNKNOWN）及 thisUpdate/nextUpdate。
- OcspValidationEvent：携带 OcspResponse 的用户事件，供上层处理器消费。
- OcspClientHandler：OpenSSL 客户端侧 OCSP Stapling 回调抽象，用于获取 stapled 响应并进行自定义校验。

**章节来源**
- [OcspClient.java:89-468](file://handler-ssl-ocsp/src/main/java/io/netty/handler/ssl/ocsp/OcspClient.java#L89-L468)
- [OcspHttpHandler.java:39-124](file://handler-ssl-ocsp/src/main/java/io/netty/handler/ssl/ocsp/OcspHttpHandler.java#L39-L124)
- [OcspServerCertificateValidator.java:47-330](file://handler-ssl-ocsp/src/main/java/io/netty/handler/ssl/ocsp/OcspServerCertificateValidator.java#L47-L330)
- [IoTransport.java:29-89](file://handler-ssl-ocsp/src/main/java/io/netty/handler/ssl/ocsp/IoTransport.java#L29-L89)
- [NoOcspResponderException.java:18-32](file://handler-ssl-ocsp/src/main/java/io/netty/handler/ssl/ocsp/NoOcspResponderException.java#L18-L32)
- [OcspResponse.java:22-81](file://handler-ssl-ocsp/src/main/java/io/netty/handler/ssl/ocsp/OcspResponse.java#L22-L81)
- [OcspValidationEvent.java:18-37](file://handler-ssl-ocsp/src/main/java/io/netty/handler/ssl/ocsp/OcspValidationEvent.java#L18-L37)
- [OcspClientHandler.java:28-62](file://handler-ssl-ocsp/src/main/java/io/netty/handler/ssl/ocsp/OcspClientHandler.java#L28-L62)

## 架构总览
OCSP 验证在 TLS 握手完成后由 OcspServerCertificateValidator 触发，通过 OcspClient 发起 HTTP 查询，使用 OcspHttpHandler 完成 HTTP 层处理与超时控制，最终对 BasicOCSPResp 进行签名与非重复值校验，并将结果以 OcspValidationEvent 形式上抛给上层。

```mermaid
sequenceDiagram
participant App as "应用"
participant SSL as "SslHandler"
participant Validator as "OcspServerCertificateValidator"
participant Client as "OcspClient"
participant HTTP as "OcspHttpHandler"
participant Responder as "OCSP服务器"
App->>SSL : 建立TLS连接
SSL-->>Validator : SslHandshakeCompletionEvent(SUCCESS)
Validator->>Client : query(cert, issuer, nonce, transport, dns)
Client->>Responder : HTTP POST application/ocsp-request
Responder-->>HTTP : HTTP 200 + application/ocsp-response
HTTP-->>Client : Promise<OCSPResp>
Client->>Client : 校验签名/Nonce/CertID
Client-->>Validator : Promise<BasicOCSPResp>
Validator->>Validator : 检查thisUpdate/nextUpdate
Validator-->>App : OcspValidationEvent(OcspResponse)
```

**图表来源**
- [OcspServerCertificateValidator.java:176-276](file://handler-ssl-ocsp/src/main/java/io/netty/handler/ssl/ocsp/OcspServerCertificateValidator.java#L176-L276)
- [OcspClient.java:111-254](file://handler-ssl-ocsp/src/main/java/io/netty/handler/ssl/ocsp/OcspClient.java#L111-L254)
- [OcspHttpHandler.java:64-124](file://handler-ssl-ocsp/src/main/java/io/netty/handler/ssl/ocsp/OcspHttpHandler.java#L64-L124)

## 详细组件分析

### OcspClient：OCSP 请求构建与响应校验
- 请求构建：
  - 从证书 AuthorityInformationAccess 扩展解析 OCSP 地址。
  - 使用 SHA1 摘要算法构造 CertificateID（含 Issuer 与序列号）。
  - 生成 16 字节 Nonce 并加入请求扩展（遵循 RFC 8954 建议长度）。
- 网络查询：
  - 使用 Bootstrap 创建 SocketChannel，启用 TCP_NODELAY。
  - 通过 DnsNameResolver 解析主机名，连接后发送 HTTP POST（application/ocsp-request），设置 Host、User-Agent、Content-Length 等头。
- 响应校验：
  - 校验响应数量必须为 1。
  - 校验 CertID 匹配 Issuer 与序列号。
  - 可选校验 Nonce 是否一致。
  - 校验响应签名：若包含 responder 证书链，则需具备 id-kp-OCSPSigning 扩展，并使用 PKIX 路径构建验证至 Issuer；否则直接使用 Issuer 验证。
- 错误与边界：
  - 无 OCSP 地址时抛出 NoOcspResponderException。
  - 不支持的响应类型或签名无效时失败。

```mermaid
flowchart TD
Start(["进入query"]) --> BuildReq["构造CertificateID<br/>添加Nonce扩展"]
BuildReq --> ParseUrl["从证书解析OCSP URL"]
ParseUrl --> Resolve["DNS解析主机名"]
Resolve --> Connect["TCP连接OCSP服务器"]
Connect --> Send["发送HTTP POST(application/ocsp-request)"]
Send --> Receive["接收HTTP响应(application/ocsp-response)"]
Receive --> Validate["校验响应数量/CertID/Nonce/签名"]
Validate --> Success{"校验通过?"}
Success --> |是| Return["返回Promise<BasicOCSPResp>"]
Success --> |否| Fail["Promise失败(异常)"]
```

**图表来源**
- [OcspClient.java:111-254](file://handler-ssl-ocsp/src/main/java/io/netty/handler/ssl/ocsp/OcspClient.java#L111-L254)
- [OcspClient.java:256-412](file://handler-ssl-ocsp/src/main/java/io/netty/handler/ssl/ocsp/OcspClient.java#L256-L412)
- [OcspClient.java:422-443](file://handler-ssl-ocsp/src/main/java/io/netty/handler/ssl/ocsp/OcspClient.java#L422-L443)

**章节来源**
- [OcspClient.java:89-468](file://handler-ssl-ocsp/src/main/java/io/netty/handler/ssl/ocsp/OcspClient.java#L89-L468)

### OcspHttpHandler：HTTP 编解码与超时控制
- 职责：
  - 校验响应 Content-Type 必须为 application/ocsp-response。
  - 校验 HTTP 状态码必须为 200。
  - 将响应体封装为 OCSPResp 并通过 Promise 成功回调。
  - 在 write 阶段启动超时定时器，若超时未完成则失败并关闭通道。
  - channelInactive 时确保未完成 Promise 失败。
- 配置：
  - 最大响应大小由系统属性 io.netty.ocsp.responseSize 控制（默认 10KB）。

```mermaid
flowchart TD
W["write()"] --> T["启动超时定时器"]
R["channelRead()"] --> CT["校验Content-Type"]
CT --> OK{"Content-Type正确?"}
OK --> |否| Err["异常并关闭"]
OK --> |是| SC{"HTTP状态=200?"}
SC --> |否| Err
SC --> |是| P["Promise.success(OCSPResp)"]
T --> |超时| F["Promise.failure + close"]
```

**图表来源**
- [OcspHttpHandler.java:64-124](file://handler-ssl-ocsp/src/main/java/io/netty/handler/ssl/ocsp/OcspHttpHandler.java#L64-L124)

**章节来源**
- [OcspHttpHandler.java:39-124](file://handler-ssl-ocsp/src/main/java/io/netty/handler/ssl/ocsp/OcspHttpHandler.java#L39-L124)

### OcspServerCertificateValidator：TLS 握手后触发 OCSP 校验
- 触发时机：收到 SslHandshakeCompletionEvent.SUCCESS 后，从 SSLSession 取出端实体证书与 Issuer 证书，调用 OcspClient.query。
- 时间窗口校验：
  - 读取 thisUpdate 与 nextUpdate，结合时钟偏差容忍度（默认 15 分钟，可通过系统属性覆盖）判断响应是否过期。
- 状态映射：
  - certStatus 为 null → VALID
  - RevokedStatus → REVOKED
  - 其他 → UNKNOWN
- 行为策略：
  - 若 closeAndThrowIfNotValid=true 且状态非 VALID，则关闭通道并抛出异常。
  - 无论成功与否，最终移除自身并从管道继续传递事件。
- DNS 安全：
  - 默认 DNS 解析启用 caseRandomization 与 DNS Cookies，增强抗欺骗能力。

```mermaid
flowchart TD
EVT["SslHandshakeCompletionEvent"] --> Q["OcspClient.query(...)"]
Q --> Resp{"Promise成功?"}
Resp --> |是| Time["校验thisUpdate/nextUpdate"]
Time --> Map["映射状态(VALID/REVOKED/UNKNOWN)"]
Map --> Policy{"closeAndThrowIfNotValid?"}
Policy --> |是&非VALID| Close["关闭通道+异常"]
Policy --> |否| Event["fire OcspValidationEvent"]
Resp --> |否| Err["fire异常+可能关闭"]
```

**图表来源**
- [OcspServerCertificateValidator.java:176-276](file://handler-ssl-ocsp/src/main/java/io/netty/handler/ssl/ocsp/OcspServerCertificateValidator.java#L176-L276)
- [OcspServerCertificateValidator.java:60-74](file://handler-ssl-ocsp/src/main/java/io/netty/handler/ssl/ocsp/OcspServerCertificateValidator.java#L60-L74)

**章节来源**
- [OcspServerCertificateValidator.java:47-330](file://handler-ssl-ocsp/src/main/java/io/netty/handler/ssl/ocsp/OcspServerCertificateValidator.java#L47-L330)

### 数据模型与事件
- OcspResponse：封装证书状态与更新时间戳。
- OcspValidationEvent：承载 OcspResponse 的事件对象，供上层处理器消费。
- NoOcspResponderException：证书缺少 OCSP 地址时的专用异常。

**章节来源**
- [OcspResponse.java:22-81](file://handler-ssl-ocsp/src/main/java/io/netty/handler/ssl/ocsp/OcspResponse.java#L22-L81)
- [OcspValidationEvent.java:18-37](file://handler-ssl-ocsp/src/main/java/io/netty/handler/ssl/ocsp/OcspValidationEvent.java#L18-L37)
- [NoOcspResponderException.java:18-32](file://handler-ssl-ocsp/src/main/java/io/netty/handler/ssl/ocsp/NoOcspResponderException.java#L18-L32)

### OpenSSL 客户端侧 OCSP Stapling 回调
- OcspClientHandler 提供抽象 verify(ctx, engine)，在握手完成后从 ReferenceCountedOpenSslEngine 获取 stapled OCSP 响应，并允许用户自定义校验逻辑。
- 示例 OcspClientExample 展示了如何启用 OpenSsl OCSP、获取 stapled 响应、解析 BasicOCSPResp 并比对序列号与状态。

**章节来源**
- [OcspClientHandler.java:28-62](file://handler-ssl-ocsp/src/main/java/io/netty/handler/ssl/ocsp/OcspClientHandler.java#L28-L62)
- [OcspClientExample.java:66-118](file://example/src/main/java/io/netty/example/ocsp/OcspClientExample.java#L66-L118)
- [OcspClientExample.java:207-249](file://example/src/main/java/io/netty/example/ocsp/OcspClientExample.java#L207-L249)

### 示例：服务端 OCSP 预取与 Stapling
- OcspServerExample 演示了：
  - 从证书链提取 Issuer 与端实体证书。
  - 从证书 AIA 扩展解析 OCSP 地址。
  - 使用 OcspRequestBuilder 与 OcspUtils.request 向 CA 的 OCSP 服务器发起查询。
  - 校验响应状态、时间戳与序列号。
  - 将 OCSP 响应通过 setOcspResponse 注入到 ReferenceCountedOpenSslEngine，以便握手时下发 stapled 响应。

**章节来源**
- [OcspServerExample.java:62-165](file://example/src/main/java/io/netty/example/ocsp/OcspServerExample.java#L62-L165)
- [OcspRequestBuilder.java:43-105](file://example/src/main/java/io/netty/example/ocsp/OcspRequestBuilder.java#L43-L105)
- [OcspUtils.java:44-173](file://example/src/main/java/io/netty/example/ocsp/OcspUtils.java#L44-L173)
- [Digester.java:37-82](file://example/src/main/java/io/netty/example/ocsp/Digester.java#L37-L82)

## 依赖关系分析
- 模块依赖：
  - netty-handler-ssl-ocsp 依赖 netty-codec-http、netty-handler、netty-transport、netty-resolver-dns，测试依赖 netty-pkitesting 与 JUnit/AssertJ。
  - 运行时可选依赖 bcpkix-jdk18on（provided scope）。
- 内部依赖：
  - OcspClient 依赖 OcspHttpHandler、IoTransport、DnsNameResolver。
  - OcspServerCertificateValidator 依赖 OcspClient、OcspResponse、OcspValidationEvent。
  - 示例依赖 BouncyCastle 工具类与参考 CountedOpenSslContext。

```mermaid
graph LR
POM["pom.xml"] --> OC["OcspClient"]
POM --> OHH["OcspHttpHandler"]
POM --> OSCV["OcspServerCertificateValidator"]
OC --> OHH
OC --> IT["IoTransport"]
OSCV --> OC
OSCV --> OR["OcspResponse"]
OSCV --> OVE["OcspValidationEvent"]
EX1["OcspClientExample"] --> OC
EX2["OcspServerExample"] --> ORB["OcspRequestBuilder"]
EX2 --> OU["OcspUtils"]
EX2 --> DG["Digester"]
```

**图表来源**
- [pom.xml:35-66](file://handler-ssl-ocsp/pom.xml#L35-L66)
- [OcspClient.java:18-88](file://handler-ssl-ocsp/src/main/java/io/netty/handler/ssl/ocsp/OcspClient.java#L18-L88)
- [OcspServerCertificateValidator.java:18-44](file://handler-ssl-ocsp/src/main/java/io/netty/handler/ssl/ocsp/OcspServerCertificateValidator.java#L18-L44)

**章节来源**
- [pom.xml:17-117](file://handler-ssl-ocsp/pom.xml#L17-L117)

## 性能与可靠性
- 超时与重试：
  - OcspHttpHandler 在 write 阶段设置超时定时器，超时即失败并关闭通道。当前实现未内置自动重试，可在上层业务逻辑中根据失败原因决定是否重试（例如网络抖动、DNS 解析失败）。
- 响应大小限制：
  - 通过系统属性 io.netty.ocsp.responseSize 控制 HttpObjectAggregator 的最大聚合大小，避免大响应导致内存压力。
- 时钟偏差容忍：
  - OcspServerCertificateValidator 默认 15 分钟容忍度，可通过系统属性 io.netty.handler.ssl.ocsp.clockSkew 或 com.sun.security.ocsp.clockSkew 调整。
- DNS 安全：
  - 默认启用 caseRandomization 与 DNS Cookies，降低 DNS 欺骗风险。
- 资源释放：
  - OcspHttpHandler 在 response.release() 后关闭通道，避免资源泄漏。
- 并发与线程：
  - IoTransport 提供统一的 EventLoop，确保 OCSP 查询与 DNS 解析在同一线程模型下执行，减少上下文切换。

[本节为通用指导，不直接分析具体文件]

## 故障排查指南
- 常见异常与定位：
  - NoOcspResponderException：证书未包含 OCSP 地址，检查证书的 AuthorityInformationAccess 扩展。
  - OCSP 响应 Content-Type 不正确：确认服务端返回 application/ocsp-response。
  - HTTP 状态码非 200：检查 OCSP 服务器可用性、路由与鉴权。
  - 签名校验失败：检查 responder 证书链与 id-kp-OCSPSigning 扩展，确保证书链可构建至 Issuer。
  - Nonce 不匹配：确认请求 Nonce 与响应 Nonce 一致，或关闭 Nonce 校验（validateNonce=false）。
  - 响应过期：检查 thisUpdate/nextUpdate 与系统时间，必要时调整时钟偏差容忍度。
- 日志与监控：
  - 建议在 OcspHttpHandler 与 OcspServerCertificateValidator 的关键分支埋点，记录耗时、失败原因、状态码、Content-Type、响应大小。
  - 针对 DNS 解析失败、连接超时、握手失败等场景上报指标，便于快速定位。
- 降级策略：
  - 若 closeAndThrowIfNotValid=false，可将 OcspValidationEvent 交由上层决定放行或拒绝。
  - 在网络不可达或 OCSP 服务不可用时，可按策略回退到仅校验证书链（不强制 OCSP），但需评估安全风险。

**章节来源**
- [OcspHttpHandler.java:64-124](file://handler-ssl-ocsp/src/main/java/io/netty/handler/ssl/ocsp/OcspHttpHandler.java#L64-L124)
- [OcspServerCertificateValidator.java:176-276](file://handler-ssl-ocsp/src/main/java/io/netty/handler/ssl/ocsp/OcspServerCertificateValidator.java#L176-L276)
- [NoOcspResponderException.java:18-32](file://handler-ssl-ocsp/src/main/java/io/netty/handler/ssl/ocsp/NoOcspResponderException.java#L18-L32)

## 结论
Netty 的 OCSP 实现以 OcspClient 为核心，结合 OcspHttpHandler 的 HTTP 处理能力与 OcspServerCertificateValidator 的 TLS 集成，提供了完整的在线证书状态校验流程。通过 Nonce 与签名校验、时间窗口检查、DNS 安全选项与超时控制，确保了安全性与健壮性。示例代码展示了客户端与服务端的端到端用法，便于快速集成与扩展。在生产环境中，建议结合缓存、重试、监控告警与降级策略，平衡安全性与可用性。

[本节为总结性内容，不直接分析具体文件]

## 附录

### CRL 与 OCSP 对比与混合策略
- CRL（证书吊销列表）：
  - 优点：批量更新，适合大规模吊销场景；客户端可本地缓存整表。
  - 缺点：体积较大、更新频率低可能导致延迟；下载开销高。
- OCSP（在线证书状态协议）：
  - 优点：实时性强、按需查询、体积小。
  - 缺点：依赖在线服务，存在单点与隐私泄露风险；需要处理超时与失败。
- 混合策略：
  - 优先 OCSP，失败或超时回退到 CRL（若可用）。
  - 对关键链路严格 OCSP，对非关键链路放宽策略（如 closeAndThrowIfNotValid=false）。
  - 结合缓存：缓存 OCSP 响应至 nextUpdate，减少重复查询。

[本节为概念性内容，不直接分析具体文件]

### 客户端集成方案
- 使用 ReferenceCountedOpenSslContext 启用 OCSP（enableOcsp(true)）。
- 在 Pipeline 中添加 OcspClientHandler，重写 verify 方法获取 stapled 响应并校验。
- 如需主动查询 OCSP，可使用 OcspClient.query 并监听 Promise 结果。

**章节来源**
- [OcspClientExample.java:66-118](file://example/src/main/java/io/netty/example/ocsp/OcspClientExample.java#L66-L118)
- [OcspClientHandler.java:28-62](file://handler-ssl-ocsp/src/main/java/io/netty/handler/ssl/ocsp/OcspClientHandler.java#L28-L62)

### 服务端搭建与配置
- 从证书链提取 Issuer 与端实体证书。
- 解析 OCSP 地址并查询 CA 的 OCSP 服务器。
- 校验响应后将 OCSP 响应注入 ReferenceCountedOpenSslEngine（setOcspResponse）。
- 启动 ServerBootstrap 并添加 SslHandler。

**章节来源**
- [OcspServerExample.java:62-165](file://example/src/main/java/io/netty/example/ocsp/OcspServerExample.java#L62-L165)
- [OcspRequestBuilder.java:43-105](file://example/src/main/java/io/netty/example/ocsp/OcspRequestBuilder.java#L43-L105)
- [OcspUtils.java:44-173](file://example/src/main/java/io/netty/example/ocsp/OcspUtils.java#L44-L173)