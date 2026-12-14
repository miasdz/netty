# OCSP验证示例

<cite>
**本文引用的文件**
- [OcspClientExample.java](file://example/src/main/java/io/netty/example/ocsp/OcspClientExample.java)
- [OcspServerExample.java](file://example/src/main/java/io/netty/example/ocsp/OcspServerExample.java)
- [OcspRequestBuilder.java](file://example/src/main/java/io/netty/example/ocsp/OcspRequestBuilder.java)
- [OcspUtils.java](file://example/src/main/java/io/netty/example/ocsp/OcspUtils.java)
- [OcspClient.java](file://handler-ssl-ocsp/src/main/java/io/netty/handler/ssl/ocsp/OcspClient.java)
- [OcspHttpHandler.java](file://handler-ssl-ocsp/src/main/java/io/netty/handler/ssl/ocsp/OcspHttpHandler.java)
- [OcspServerCertificateValidator.java](file://handler-ssl-ocsp/src/main/java/io/netty/handler/ssl/ocsp/OcspServerCertificateValidator.java)
- [OcspResponse.java](file://handler-ssl-ocsp/src/main/java/io/netty/handler/ssl/ocsp/OcspResponse.java)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与缓存策略](#性能与缓存策略)
8. [异常处理与故障排查](#异常处理与故障排查)
9. [结论](#结论)

## 简介
本示例文档围绕 Netty 的 OCSP（在线证书状态协议）能力，系统性说明：
- OCSP 请求的构建、发送与响应处理机制
- 服务端 OCSP Stapling 的配置与使用
- 客户端 OCSP 验证器（硬模式与软模式）的差异与选择
- CRL 分发点与缓存策略的建议
- 网络超时、服务器不可用等异常的处理方式

该文档以仓库中的示例代码和 handler-ssl-ocsp 模块为核心，帮助读者快速理解并落地 OCSP 在 TLS 握手中的应用。

## 项目结构
OCSP 相关代码主要分布在两个位置：
- example 模块：提供端到端的 OCSP 客户端与服务端示例，演示如何启用 OCSP Stapling、构造 OCSP 请求、解析响应以及将响应嵌入到 TLS 握手流程中。
- handler-ssl-ocsp 模块：提供通用的 OCSP 客户端实现、HTTP 编解码处理器、服务器证书校验器与结果封装，便于在业务中复用。

```mermaid
graph TB
subgraph "示例应用"
A["OcspClientExample<br/>HTTPS 客户端 + OCSP Stapling"]
B["OcspServerExample<br/>HTTPS 服务端 + OCSP Stapling"]
C["OcspRequestBuilder<br/>简化版 OCSP 请求构建"]
D["OcspUtils<br/>AIA 解析与简单 HTTP 调用"]
end
subgraph "通用库"
E["OcspClient<br/>OCSP 查询与签名/Nonce 校验"]
F["OcspHttpHandler<br/>HTTP 请求/响应处理与超时"]
G["OcspServerCertificateValidator<br/>TLS 后验证书状态"]
H["OcspResponse<br/>验证结果封装"]
end
A --> E
B --> E
C --> E
D --> B
E --> F
G --> E
G --> H
```

图表来源
- [OcspClientExample.java:67-118](file://example/src/main/java/io/netty/example/ocsp/OcspClientExample.java#L67-L118)
- [OcspServerExample.java:62-143](file://example/src/main/java/io/netty/example/ocsp/OcspServerExample.java#L62-L143)
- [OcspRequestBuilder.java:79-103](file://example/src/main/java/io/netty/example/ocsp/OcspRequestBuilder.java#L79-L103)
- [OcspUtils.java:63-88](file://example/src/main/java/io/netty/example/ocsp/OcspUtils.java#L63-L88)
- [OcspClient.java:111-193](file://handler-ssl-ocsp/src/main/java/io/netty/handler/ssl/ocsp/OcspClient.java#L111-L193)
- [OcspHttpHandler.java:64-123](file://handler-ssl-ocsp/src/main/java/io/netty/handler/ssl/ocsp/OcspHttpHandler.java#L64-L123)
- [OcspServerCertificateValidator.java:176-276](file://handler-ssl-ocsp/src/main/java/io/netty/handler/ssl/ocsp/OcspServerCertificateValidator.java#L176-L276)
- [OcspResponse.java:22-80](file://handler-ssl-ocsp/src/main/java/io/netty/handler/ssl/ocsp/OcspResponse.java#L22-L80)

章节来源
- [OcspClientExample.java:67-118](file://example/src/main/java/io/netty/example/ocsp/OcspClientExample.java#L67-L118)
- [OcspServerExample.java:62-143](file://example/src/main/java/io/netty/example/ocsp/OcspServerExample.java#L62-L143)
- [OcspClient.java:111-193](file://handler-ssl-ocsp/src/main/java/io/netty/handler/ssl/ocsp/OcspClient.java#L111-L193)
- [OcspHttpHandler.java:64-123](file://handler-ssl-ocsp/src/main/java/io/netty/handler/ssl/ocsp/OcspHttpHandler.java#L64-L123)
- [OcspServerCertificateValidator.java:176-276](file://handler-ssl-ocsp/src/main/java/io/netty/handler/ssl/ocsp/OcspServerCertificateValidator.java#L176-L276)
- [OcspResponse.java:22-80](file://handler-ssl-ocsp/src/main/java/io/netty/handler/ssl/ocsp/OcspResponse.java#L22-L80)

## 核心组件
- OcspClient：负责从证书 AIA 扩展中解析 OCSP 地址、构造 OCSP 请求（含 Nonce）、通过 HTTP POST 发起查询、对 BasicOCSPResp 进行签名与可选 Nonce 校验。
- OcspHttpHandler：负责 HTTP 层收发、Content-Type 校验、状态码校验、超时控制与关闭连接。
- OcspServerCertificateValidator：在 TLS 握手完成后触发 OCSP 验证；支持“硬模式”（无效则关闭通道并抛出异常）与“软模式”（仅上抛事件交由上层决定）。
- OcspResponse：封装 OCSP 验证结果（VALID/REVOKED/UNKNOWN）及更新时间。
- 示例组件：OcspClientExample、OcspServerExample、OcspRequestBuilder、OcspUtils 用于演示 OCSP Stapling 与手动 OCSP 查询。

章节来源
- [OcspClient.java:111-193](file://handler-ssl-ocsp/src/main/java/io/netty/handler/ssl/ocsp/OcspClient.java#L111-L193)
- [OcspHttpHandler.java:64-123](file://handler-ssl-ocsp/src/main/java/io/netty/handler/ssl/ocsp/OcspHttpHandler.java#L64-L123)
- [OcspServerCertificateValidator.java:176-276](file://handler-ssl-ocsp/src/main/java/io/netty/handler/ssl/ocsp/OcspServerCertificateValidator.java#L176-L276)
- [OcspResponse.java:22-80](file://handler-ssl-ocsp/src/main/java/io/netty/handler/ssl/ocsp/OcspResponse.java#L22-L80)
- [OcspClientExample.java:67-118](file://example/src/main/java/io/netty/example/ocsp/OcspClientExample.java#L67-L118)
- [OcspServerExample.java:62-143](file://example/src/main/java/io/netty/example/ocsp/OcspServerExample.java#L62-L143)
- [OcspRequestBuilder.java:79-103](file://example/src/main/java/io/netty/example/ocsp/OcspRequestBuilder.java#L79-L103)
- [OcspUtils.java:63-88](file://example/src/main/java/io/netty/example/ocsp/OcspUtils.java#L63-L88)

## 架构总览
下图展示了 OCSP 在 Netty 中的整体交互：客户端通过 SslHandler 建立 TLS，随后由 OcspServerCertificateValidator 在握手成功后发起 OCSP 查询；OcspClient 负责请求构建与响应校验；OcspHttpHandler 完成 HTTP 收发与超时控制。

```mermaid
sequenceDiagram
participant Client as "客户端应用"
participant SSL as "SslHandler"
participant Validator as "OcspServerCertificateValidator"
participant OCSPClient as "OcspClient"
participant HTTP as "OcspHttpHandler"
participant Responder as "OCSP 响应器"
Client->>SSL : 发起 TLS 握手
SSL-->>Validator : SslHandshakeCompletionEvent(SUCCESS)
Validator->>OCSPClient : query(证书, 颁发者, nonce校验, DNS, Promise)
OCSPClient->>HTTP : 构造 HTTP POST (application/ocsp-request)
HTTP->>Responder : 发送 OCSP 请求
Responder-->>HTTP : 返回 application/ocsp-response
HTTP-->>OCSPClient : 解析为 OCSPResp
OCSPClient->>OCSPClient : 校验签名/Nonce/CertID
OCSPClient-->>Validator : Promise(BasicOCSPResp)
Validator->>Validator : 判断有效期/状态
Validator-->>Client : 上抛 OcspValidationEvent 或关闭通道
```

图表来源
- [OcspServerCertificateValidator.java:176-276](file://handler-ssl-ocsp/src/main/java/io/netty/handler/ssl/ocsp/OcspServerCertificateValidator.java#L176-L276)
- [OcspClient.java:111-193](file://handler-ssl-ocsp/src/main/java/io/netty/handler/ssl/ocsp/OcspClient.java#L111-L193)
- [OcspHttpHandler.java:64-123](file://handler-ssl-ocsp/src/main/java/io/netty/handler/ssl/ocsp/OcspHttpHandler.java#L64-L123)

## 详细组件分析

### OCSP 请求构建与发送
- 请求构建
  - 从证书 AIA 扩展解析 OCSP 地址（HTTP URL），若不存在则抛出异常。
  - 使用 CertificateID 与 Issuer 证书生成请求体，并附加 Nonce 扩展（16 字节随机数）。
- 发送与接收
  - 通过 Bootstrap 创建 SocketChannel，设置 TCP_NODELAY，加入 HttpClientCodec、HttpObjectAggregator 与自定义 OcspHttpHandler。
  - 使用 HTTP/1.1 POST 发送 application/ocsp-request，接收 application/ocsp-response。
- 响应校验
  - 校验响应数量、CertID 匹配、可选 Nonce 一致性、签名有效性（支持包含 responder 证书链与 issuer 直签两种情况）。

```mermaid
flowchart TD
Start(["开始"]) --> ParseAIA["从证书 AIA 解析 OCSP URL"]
ParseAIA --> BuildReq["构建 OCSP 请求(CertificateID + Nonce)"]
BuildReq --> ResolveDNS["DNS 解析 OCSP 主机"]
ResolveDNS --> Connect["TCP 连接 OCSP 响应器"]
Connect --> SendReq["HTTP POST application/ocsp-request"]
SendReq --> RecvResp["HTTP 接收 application/ocsp-response"]
RecvResp --> Validate["校验响应: 数量/CertID/Nonce/签名"]
Validate --> Done(["结束"])
```

图表来源
- [OcspClient.java:111-193](file://handler-ssl-ocsp/src/main/java/io/netty/handler/ssl/ocsp/OcspClient.java#L111-L193)
- [OcspClient.java:256-358](file://handler-ssl-ocsp/src/main/java/io/netty/handler/ssl/ocsp/OcspClient.java#L256-L358)
- [OcspClient.java:422-443](file://handler-ssl-ocsp/src/main/java/io/netty/handler/ssl/ocsp/OcspClient.java#L422-L443)
- [OcspHttpHandler.java:64-123](file://handler-ssl-ocsp/src/main/java/io/netty/handler/ssl/ocsp/OcspHttpHandler.java#L64-L123)

章节来源
- [OcspClient.java:111-193](file://handler-ssl-ocsp/src/main/java/io/netty/handler/ssl/ocsp/OcspClient.java#L111-L193)
- [OcspClient.java:256-358](file://handler-ssl-ocsp/src/main/java/io/netty/handler/ssl/ocsp/OcspClient.java#L256-L358)
- [OcspClient.java:422-443](file://handler-ssl-ocsp/src/main/java/io/netty/handler/ssl/ocsp/OcspClient.java#L422-L443)
- [OcspHttpHandler.java:64-123](file://handler-ssl-ocsp/src/main/java/io/netty/handler/ssl/ocsp/OcspHttpHandler.java#L64-L123)

### 服务端 OCSP Stapling 配置与使用
- 服务端在 SslContextBuilder 中启用 enableOcsp(true)，并在 ReferenceCountedOpenSslEngine 上设置预获取的 OCSP 响应（setOcspResponse）。
- 示例中先向 CA 的 OCSP 响应器发起一次查询，缓存响应，再在握手时下发给客户端。
- 客户端侧通过 ReferenceCountedOpenSslEngine.getOcspResponse() 获取 stapled 响应并进行本地解析与校验。

```mermaid
sequenceDiagram
participant Server as "服务端"
participant CA as "CA OCSP 响应器"
participant Client as "客户端"
Server->>CA : 查询 OCSP 响应(一次性)
CA-->>Server : 返回 BasicOCSPResp
Server->>Server : 缓存响应并 setOcspResponse
Client->>Server : TLS 握手
Server-->>Client : 附带 OCSP Stapling
Client->>Client : 解析并校验 OCSP Stapling
```

图表来源
- [OcspServerExample.java:83-143](file://example/src/main/java/io/netty/example/ocsp/OcspServerExample.java#L83-L143)
- [OcspClientExample.java:207-247](file://example/src/main/java/io/netty/example/ocsp/OcspClientExample.java#L207-L247)

章节来源
- [OcspServerExample.java:83-143](file://example/src/main/java/io/netty/example/ocsp/OcspServerExample.java#L83-L143)
- [OcspClientExample.java:207-247](file://example/src/main/java/io/netty/example/ocsp/OcspClientExample.java#L207-L247)

### 客户端 OCSP 验证器：硬模式与软模式
- 硬模式（默认）：当证书状态非 VALID 或发生异常时，直接关闭通道并抛出异常，适合高安全场景。
- 软模式：不自动关闭通道，而是上抛 OcspValidationEvent，由上层业务决定是否继续或断开。
- 时间容差：内置时钟偏差容忍（默认 15 分钟，可通过系统属性调整），避免由于时钟差异导致的误判。

```mermaid
flowchart TD
Handshake["TLS 握手成功"] --> Query["发起 OCSP 查询"]
Query --> Result{"状态是否为 VALID?"}
Result --> |是| Pass["放行数据流"]
Result --> |否| Mode{"是否硬模式?"}
Mode --> |是| Close["关闭通道并抛异常"]
Mode --> |否| Event["上抛 OcspValidationEvent"]
```

图表来源
- [OcspServerCertificateValidator.java:176-276](file://handler-ssl-ocsp/src/main/java/io/netty/handler/ssl/ocsp/OcspServerCertificateValidator.java#L176-L276)
- [OcspResponse.java:22-80](file://handler-ssl-ocsp/src/main/java/io/netty/handler/ssl/ocsp/OcspResponse.java#L22-L80)

章节来源
- [OcspServerCertificateValidator.java:176-276](file://handler-ssl-ocsp/src/main/java/io/netty/handler/ssl/ocsp/OcspServerCertificateValidator.java#L176-L276)
- [OcspResponse.java:22-80](file://handler-ssl-ocsp/src/main/java/io/netty/handler/ssl/ocsp/OcspResponse.java#L22-L80)

### CRL 分发点与缓存策略
- CRL 分发点：当前 OCSP 客户端实现未直接处理 CRL 分发点，主要通过 OCSP 获取证书状态。CRL 通常作为补充手段，可在更高层自行集成。
- 缓存策略建议：
  - 服务端：缓存 OCSP 响应至 nextUpdate 之前，减少重复查询开销。
  - 客户端：可缓存 OCSP Stapling 结果，结合 thisUpdate/nextUpdate 与本地时钟容差进行更新。
  - 注意：示例中明确提示 OCSP 响应需按有效期缓存，具体语义由业务决定。

章节来源
- [OcspServerExample.java:114-116](file://example/src/main/java/io/netty/example/ocsp/OcspServerExample.java#L114-L116)
- [OcspResponse.java:22-80](file://handler-ssl-ocsp/src/main/java/io/netty/handler/ssl/ocsp/OcspResponse.java#L22-L80)

## 依赖关系分析
- 示例与应用层
  - OcspClientExample 依赖 OpenSsl 与 ReferenceCountedOpenSslEngine，启用 OCSP Stapling 并在握手后读取 staple 进行解析。
  - OcspServerExample 依赖 BouncyCastle 解析证书链、构建 OCSP 请求、查询响应并设置到引擎。
- 通用库层
  - OcspClient 依赖 BouncyCastle 进行 OCSP 请求/响应构建与校验，依赖 Netty HTTP 编解码与 DNS 解析。
  - OcspHttpHandler 依赖 Netty HTTP 处理器与 Promise/Future 模型，实现超时与错误传播。
  - OcspServerCertificateValidator 依赖 DNSNameResolver 与 IoTransport，管理管道生命周期与读暂停。

```mermaid
classDiagram
class OcspClient {
+query(...)
-validateSignature(...)
-validateNonce(...)
-parseOcspUrlFromCertificate(...)
}
class OcspHttpHandler {
+channelRead(...)
+exceptionCaught(...)
+write(...)
}
class OcspServerCertificateValidator {
+userEventTriggered(...)
-createDefaultResolver(...)
}
class OcspResponse {
+status()
+thisUpdate()
+nextUpdate()
}
class OcspClientExample
class OcspServerExample
class OcspRequestBuilder
class OcspUtils
OcspClientExample --> OcspClient : "使用"
OcspServerExample --> OcspClient : "使用"
OcspClient --> OcspHttpHandler : "HTTP 收发"
OcspServerCertificateValidator --> OcspClient : "触发查询"
OcspServerCertificateValidator --> OcspResponse : "封装结果"
OcspServerExample --> OcspRequestBuilder : "构建请求"
OcspServerExample --> OcspUtils : "解析AIA/HTTP调用"
```

图表来源
- [OcspClient.java:111-193](file://handler-ssl-ocsp/src/main/java/io/netty/handler/ssl/ocsp/OcspClient.java#L111-L193)
- [OcspHttpHandler.java:64-123](file://handler-ssl-ocsp/src/main/java/io/netty/handler/ssl/ocsp/OcspHttpHandler.java#L64-L123)
- [OcspServerCertificateValidator.java:176-276](file://handler-ssl-ocsp/src/main/java/io/netty/handler/ssl/ocsp/OcspServerCertificateValidator.java#L176-L276)
- [OcspResponse.java:22-80](file://handler-ssl-ocsp/src/main/java/io/netty/handler/ssl/ocsp/OcspResponse.java#L22-L80)
- [OcspClientExample.java:67-118](file://example/src/main/java/io/netty/example/ocsp/OcspClientExample.java#L67-L118)
- [OcspServerExample.java:62-143](file://example/src/main/java/io/netty/example/ocsp/OcspServerExample.java#L62-L143)
- [OcspRequestBuilder.java:79-103](file://example/src/main/java/io/netty/example/ocsp/OcspRequestBuilder.java#L79-L103)
- [OcspUtils.java:63-88](file://example/src/main/java/io/netty/example/ocsp/OcspUtils.java#L63-L88)

章节来源
- [OcspClient.java:111-193](file://handler-ssl-ocsp/src/main/java/io/netty/handler/ssl/ocsp/OcspClient.java#L111-L193)
- [OcspHttpHandler.java:64-123](file://handler-ssl-ocsp/src/main/java/io/netty/handler/ssl/ocsp/OcspHttpHandler.java#L64-L123)
- [OcspServerCertificateValidator.java:176-276](file://handler-ssl-ocsp/src/main/java/io/netty/handler/ssl/ocsp/OcspServerCertificateValidator.java#L176-L276)
- [OcspResponse.java:22-80](file://handler-ssl-ocsp/src/main/java/io/netty/handler/ssl/ocsp/OcspResponse.java#L22-L80)
- [OcspClientExample.java:67-118](file://example/src/main/java/io/netty/example/ocsp/OcspClientExample.java#L67-L118)
- [OcspServerExample.java:62-143](file://example/src/main/java/io/netty/example/ocsp/OcspServerExample.java#L62-L143)
- [OcspRequestBuilder.java:79-103](file://example/src/main/java/io/netty/example/ocsp/OcspRequestBuilder.java#L79-L103)
- [OcspUtils.java:63-88](file://example/src/main/java/io/netty/example/ocsp/OcspUtils.java#L63-L88)

## 性能与缓存策略
- OCSP Stapling 提升握手性能
  - 服务端在握手阶段下发已签名的 OCSP 响应，避免客户端额外网络往返。
  - 客户端可直接解析 staple，减少延迟与外部依赖风险。
- 响应大小限制
  - 通过系统属性 io.netty.ocsp.responseSize 控制聚合响应最大字节数，防止超大响应导致内存压力。
- 时钟偏差容忍
  - 默认 15 分钟，可通过系统属性 io.netty.handler.ssl.ocsp.clockSkew 调整，避免误判。
- 缓存建议
  - 服务端：缓存 OCSP 响应至 nextUpdate 前，降低重复查询。
  - 客户端：缓存 staple 结果并结合 thisUpdate/nextUpdate 与本地时钟容差进行更新。

章节来源
- [OcspClient.java:94-100](file://handler-ssl-ocsp/src/main/java/io/netty/handler/ssl/ocsp/OcspClient.java#L94-L100)
- [OcspServerCertificateValidator.java:60-74](file://handler-ssl-ocsp/src/main/java/io/netty/handler/ssl/ocsp/OcspServerCertificateValidator.java#L60-L74)
- [OcspServerExample.java:114-116](file://example/src/main/java/io/netty/example/ocsp/OcspServerExample.java#L114-L116)

## 异常处理与故障排查
- 网络超时
  - OcspHttpHandler 在 write 阶段启动定时器，若在 timeoutMillis 内未收到响应，则失败 Promise 并关闭连接。
- 服务器不可用
  - DNS 解析失败或连接失败会回传失败原因；HTTP 状态码非 200 或 Content-Type 不符也会失败。
- 证书状态异常
  - 硬模式下：关闭通道并抛出异常；软模式下：上抛 OcspValidationEvent，由上层决定后续动作。
- 常见错误定位
  - 检查 OCSP URL 是否存在于证书 AIA 扩展中。
  - 确认 HTTP Content-Type 为 application/ocsp-response。
  - 校验 Nonce 与签名是否符合预期。
  - 关注响应有效期（thisUpdate/nextUpdate）与时钟偏差容忍。

```mermaid
flowchart TD
Timeout["写入请求后等待响应"] --> Timer{"是否在超时时间内收到响应?"}
Timer --> |否| FailTimeout["Promise 失败并关闭连接"]
Timer --> |是| CheckType["校验 Content-Type 与状态码"]
CheckType --> Valid{"是否有效?"}
Valid --> |否| FailProtocol["协议错误并关闭连接"]
Valid --> |是| Success["返回 OCSPResp"]
```

图表来源
- [OcspHttpHandler.java:104-123](file://handler-ssl-ocsp/src/main/java/io/netty/handler/ssl/ocsp/OcspHttpHandler.java#L104-L123)
- [OcspClient.java:256-358](file://handler-ssl-ocsp/src/main/java/io/netty/handler/ssl/ocsp/OcspClient.java#L256-L358)
- [OcspServerCertificateValidator.java:176-276](file://handler-ssl-ocsp/src/main/java/io/netty/handler/ssl/ocsp/OcspServerCertificateValidator.java#L176-L276)

章节来源
- [OcspHttpHandler.java:104-123](file://handler-ssl-ocsp/src/main/java/io/netty/handler/ssl/ocsp/OcspHttpHandler.java#L104-L123)
- [OcspClient.java:256-358](file://handler-ssl-ocsp/src/main/java/io/netty/handler/ssl/ocsp/OcspClient.java#L256-L358)
- [OcspServerCertificateValidator.java:176-276](file://handler-ssl-ocsp/src/main/java/io/netty/handler/ssl/ocsp/OcspServerCertificateValidator.java#L176-L276)

## 结论
- Netty 的 OCSP 能力通过 OcspClient、OcspHttpHandler 与 OcspServerCertificateValidator 形成完整的查询、校验与集成链路。
- OCSP Stapling 能显著提升握手性能，建议在服务端启用并将响应缓存至 nextUpdate 前。
- 根据业务安全需求选择硬模式或软模式：硬模式强约束，软模式灵活可控。
- 针对网络超时、服务器不可用等异常，应结合超时控制、协议校验与状态机处理，确保健壮性。
- CRL 分发点可作为补充机制，但当前实现聚焦 OCSP；如需 CRL，可在上层自行集成。