# OpenSSL集成

<cite>
**本文档引用的文件**
- [OpenSslContext.java](file://handler/src/main/java/io/netty/handler/ssl/OpenSslContext.java)
- [OpenSslEngine.java](file://handler/src/main/java/io/netty/handler/ssl/OpenSslEngine.java)
- [OpenSsl.java](file://handler/src/main/java/io/netty/handler/ssl/OpenSsl.java)
- [ReferenceCountedOpenSslContext.java](file://handler/src/main/java/io/netty/handler/ssl/ReferenceCountedOpenSslContext.java)
- [ReferenceCountedOpenSslEngine.java](file://handler/src/main/java/io/netty/handler/ssl/ReferenceCountedOpenSslEngine.java)
- [OpenSslServerContext.java](file://handler/src/main/java/io/netty/handler/ssl/OpenSslServerContext.java)
- [OpenSslClientContext.java](file://handler/src/main/java/io/netty/handler/ssl/OpenSslClientContext.java)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与优化](#性能与优化)
8. [错误处理与调试](#错误处理与调试)
9. [常见问题与排障](#常见问题与排障)
10. [结论](#结论)

## 简介
本文件面向需要在 Netty 中启用高性能 TLS 的工程师，系统性阐述 Netty 对 OpenSSL/BoringSSL/AWS-LC 的集成实现。重点包括：
- OpenSslContext 的高性能设计与原生资源管理
- BoringSSL 与 OpenSSL 的差异与适配策略
- OpenSSL 引擎（SSLEngine）的工作机制、内存模型、线程安全与优化
- ECDH 曲线选择、加密套件优化、硬件加速支持
- 与 JDK SSL 实现的对比与兼容性考量
- 错误处理机制、调试技巧与常见问题的解决方案

## 项目结构
Netty 的 OpenSSL 集成位于 handler 模块的 ssl 包中，核心类围绕上下文（Context）、引擎（Engine）和底层库探测/初始化展开。

```mermaid
graph TB
A["OpenSsl<br/>库探测/能力检测"] --> B["ReferenceCountedOpenSslContext<br/>SSL_CTX 封装/配置"]
B --> C["OpenSslContext<br/>抽象上下文"]
C --> D["OpenSslServerContext<br/>服务端上下文"]
C --> E["OpenSslClientContext<br/>客户端上下文"]
B --> F["ReferenceCountedOpenSslEngine<br/>SSL 会话/加解密"]
F --> G["OpenSslEngine<br/>JDK SSLEngine 适配"]
```

图表来源
- [OpenSsl.java:102-507](file://handler/src/main/java/io/netty/handler/ssl/OpenSsl.java#L102-L507)
- [ReferenceCountedOpenSslContext.java:232-512](file://handler/src/main/java/io/netty/handler/ssl/ReferenceCountedOpenSslContext.java#L232-L512)
- [OpenSslContext.java:32-72](file://handler/src/main/java/io/netty/handler/ssl/OpenSslContext.java#L32-L72)
- [OpenSslServerContext.java:362-391](file://handler/src/main/java/io/netty/handler/ssl/OpenSslServerContext.java#L362-L391)
- [OpenSslClientContext.java:202-229](file://handler/src/main/java/io/netty/handler/ssl/OpenSslClientContext.java#L202-L229)
- [ReferenceCountedOpenSslEngine.java:245-436](file://handler/src/main/java/io/netty/handler/ssl/ReferenceCountedOpenSslEngine.java#L245-L436)
- [OpenSslEngine.java:31-48](file://handler/src/main/java/io/netty/handler/ssl/OpenSslEngine.java#L31-L48)

章节来源
- [OpenSsl.java:102-507](file://handler/src/main/java/io/netty/handler/ssl/OpenSsl.java#L102-L507)
- [ReferenceCountedOpenSslContext.java:232-512](file://handler/src/main/java/io/netty/handler/ssl/ReferenceCountedOpenSslContext.java#L232-L512)
- [OpenSslContext.java:32-72](file://handler/src/main/java/io/netty/handler/ssl/OpenSslContext.java#L32-L72)
- [OpenSslServerContext.java:362-391](file://handler/src/main/java/io/netty/handler/ssl/OpenSslServerContext.java#L362-L391)
- [OpenSslClientContext.java:202-229](file://handler/src/main/java/io/netty/handler/ssl/OpenSslClientContext.java#L202-L229)
- [ReferenceCountedOpenSslEngine.java:245-436](file://handler/src/main/java/io/netty/handler/ssl/ReferenceCountedOpenSslEngine.java#L245-L436)
- [OpenSslEngine.java:31-48](file://handler/src/main/java/io/netty/handler/ssl/OpenSslEngine.java#L31-L48)

## 核心组件
- OpenSsl：负责 netty-tcnative 加载、OpenSSL/BoringSSL/AWS-LC 探测、默认协议/密码套件推导、OCSP/ALPN/NPN 能力检查等。
- ReferenceCountedOpenSslContext：持有 SSL_CTX 指针，完成协议版本、密码套件、ECDH 曲线、NPN/ALPN、证书压缩、临时 DH 长度、OCSP 等配置；提供引用计数与泄漏检测。
- OpenSslContext：抽象上下文，统一创建 SSLEngine 并接管 finalize 释放逻辑。
- OpenSslServerContext / OpenSslClientContext：服务端/客户端具体上下文，构造 SessionContext 与信任/密钥材料校验。
- ReferenceCountedOpenSslEngine：基于 OpenSSL BIO 的 SSLEngine 实现，负责握手状态机、wrap/unwrap、BIO 缓冲、会话复用、OCSP、SNI、最大开销计算等。
- OpenSslEngine：轻量包装，将 OpenSslContext 与 ReferenceCountedOpenSslEngine 关联，并提供 finalize 释放。

章节来源
- [OpenSsl.java:102-507](file://handler/src/main/java/io/netty/handler/ssl/OpenSsl.java#L102-L507)
- [ReferenceCountedOpenSslContext.java:232-512](file://handler/src/main/java/io/netty/handler/ssl/ReferenceCountedOpenSslContext.java#L232-L512)
- [OpenSslContext.java:32-72](file://handler/src/main/java/io/netty/handler/ssl/OpenSslContext.java#L32-L72)
- [OpenSslServerContext.java:362-391](file://handler/src/main/java/io/netty/handler/ssl/OpenSslServerContext.java#L362-L391)
- [OpenSslClientContext.java:202-229](file://handler/src/main/java/io/netty/handler/ssl/OpenSslClientContext.java#L202-L229)
- [ReferenceCountedOpenSslEngine.java:245-436](file://handler/src/main/java/io/netty/handler/ssl/ReferenceCountedOpenSslEngine.java#L245-L436)
- [OpenSslEngine.java:31-48](file://handler/src/main/java/io/netty/handler/ssl/OpenSslEngine.java#L31-L48)

## 架构总览
下图展示了从应用层到原生库的关键调用链与对象关系。

```mermaid
classDiagram
class OpenSsl {
+isAvailable()
+version()
+availableOpenSslCipherSuites()
+checkTls13Ciphers()
-loadTcNative()
-initializeTcNative()
}
class ReferenceCountedOpenSslContext {
-ctx : long
-unmodifiableCiphers : String[]
-apn : OpenSslApplicationProtocolNegotiator
-groups : String[]
-enableOcsp : boolean
+newEngine(...)
+sessionContext()
-destroy()
}
class OpenSslContext {
+newEngine0(...)
+finalize()
}
class OpenSslServerContext
class OpenSslClientContext
class ReferenceCountedOpenSslEngine {
-ssl : long
-networkBIO : long
-handshakeState : HandshakeState
+wrap(...)
+unwrap(...)
+shutdown()
}
class OpenSslEngine
OpenSslContext <|-- OpenSslServerContext
OpenSslContext <|-- OpenSslClientContext
ReferenceCountedOpenSslContext <|-- OpenSslContext
ReferenceCountedOpenSslEngine <|-- OpenSslEngine
OpenSslContext --> ReferenceCountedOpenSslEngine : "创建"
ReferenceCountedOpenSslContext --> OpenSsl : "能力探测/默认值"
```

图表来源
- [OpenSsl.java:102-507](file://handler/src/main/java/io/netty/handler/ssl/OpenSsl.java#L102-L507)
- [ReferenceCountedOpenSslContext.java:232-512](file://handler/src/main/java/io/netty/handler/ssl/ReferenceCountedOpenSslContext.java#L232-L512)
- [OpenSslContext.java:32-72](file://handler/src/main/java/io/netty/handler/ssl/OpenSslContext.java#L32-L72)
- [OpenSslServerContext.java:362-391](file://handler/src/main/java/io/netty/handler/ssl/OpenSslServerContext.java#L362-L391)
- [OpenSslClientContext.java:202-229](file://handler/src/main/java/io/netty/handler/ssl/OpenSslClientContext.java#L202-L229)
- [ReferenceCountedOpenSslEngine.java:245-436](file://handler/src/main/java/io/netty/handler/ssl/ReferenceCountedOpenSslEngine.java#L245-L436)
- [OpenSslEngine.java:31-48](file://handler/src/main/java/io/netty/handler/ssl/OpenSslEngine.java#L31-L48)

## 详细组件分析

### OpenSsl：原生库加载与能力探测
- 自动探测 netty-tcnative 是否可用，尝试加载平台相关 native 库，并通过 Library.initialize 初始化。
- 通过 SSL.versionString 识别后端为 OpenSSL、BoringSSL 或 AWS-LC，据此调整默认行为（如 TLSv1.3 密码套件、重协商支持）。
- 动态枚举可用密码套件，区分 Java 风格与 OpenSSL 风格名称，构建默认密码列表。
- 探测支持的协议版本、OCSP、KeyManagerFactory 支持情况，以及 Named Groups（ECDH 曲线）可用性。
- 提供 checkTls13Ciphers 以在 BoringSSL 下强制使用内置 TLSv1.3 套件集合。

章节来源
- [OpenSsl.java:102-507](file://handler/src/main/java/io/netty/handler/ssl/OpenSsl.java#L102-L507)
- [OpenSsl.java:509-546](file://handler/src/main/java/io/netty/handler/ssl/OpenSsl.java#L509-L546)
- [OpenSsl.java:548-595](file://handler/src/main/java/io/netty/handler/ssl/OpenSsl.java#L548-L595)
- [OpenSsl.java:602-672](file://handler/src/main/java/io/netty/handler/ssl/OpenSsl.java#L602-L672)
- [OpenSsl.java:674-744](file://handler/src/main/java/io/netty/handler/ssl/OpenSsl.java#L674-L744)
- [OpenSsl.java:746-779](file://handler/src/main/java/io/netty/handler/ssl/OpenSsl.java#L746-L779)

### ReferenceCountedOpenSslContext：SSL_CTX 生命周期与配置
- 构造时创建 SSL_CTX，设置协议版本、密码套件（含 TLSv1.3 与非 TLSv1.3 两套）、选项（禁用不安全协议、关闭压缩、服务器优先等）。
- 支持 NPN/ALPN 扩展配置、OCSP 开关、证书压缩算法注册、最大证书链大小限制。
- 支持临时 DH 密钥长度配置（系统属性或选项），以及 ECDH 曲线组（Named Groups）过滤与设置。
- 支持异步/同步私钥方法回调（BoringSSL/AWS-LC 场景），以及凭据（Credential）添加。
- 提供 ctxLock 读写锁保护 SSL_CTX 访问，确保多线程安全；release/finalize 时销毁 SSL_CTX 并释放凭据。

```mermaid
flowchart TD
Start(["构造 ReferenceCountedOpenSslContext"]) --> CheckOCSP["检查 OCSP 支持"]
CheckOCSP --> CreateCtx["创建 SSL_CTX"]
CreateCtx --> SetCiphers["设置非TLSv1.3密码套件"]
SetCiphers --> SetTLS13{"是否支持TLSv1.3?"}
SetTLS13 --> |是| SetTLS13Ciphers["设置TLSv1.3密码套件"]
SetTLS13 --> |否| DisableTLS13["显式禁用TLSv1.3"]
SetTLS13Ciphers --> Options["设置SSL选项(禁用旧协议/压缩/票据等)"]
DisableTLS13 --> Options
Options --> Curves["设置ECDH曲线组"]
Curves --> ALPN_NPN["配置ALPN/NPN"]
ALPN_NPN --> OCSP["可选启用OCSP"]
OCSP --> CertCompression["可选注册证书压缩算法"]
CertCompression --> DH["可选设置临时DH长度"]
DH --> Done(["完成"])
```

图表来源
- [ReferenceCountedOpenSslContext.java:232-512](file://handler/src/main/java/io/netty/handler/ssl/ReferenceCountedOpenSslContext.java#L232-L512)

章节来源
- [ReferenceCountedOpenSslContext.java:232-512](file://handler/src/main/java/io/netty/handler/ssl/ReferenceCountedOpenSslContext.java#L232-L512)
- [ReferenceCountedOpenSslContext.java:514-526](file://handler/src/main/java/io/netty/handler/ssl/ReferenceCountedOpenSslContext.java#L514-L526)
- [ReferenceCountedOpenSslContext.java:539-542](file://handler/src/main/java/io/netty/handler/ssl/ReferenceCountedOpenSslContext.java#L539-L542)
- [ReferenceCountedOpenSslContext.java:544-568](file://handler/src/main/java/io/netty/handler/ssl/ReferenceCountedOpenSslContext.java#L544-L568)
- [ReferenceCountedOpenSslContext.java:754-781](file://handler/src/main/java/io/netty/handler/ssl/ReferenceCountedOpenSslContext.java#L754-L781)

### OpenSslContext：抽象上下文与引擎创建
- 统一 newEngine0 创建 OpenSslEngine，并在 finalize 中调用 OpenSsl.releaseIfNeeded 释放原生资源。
- 将 endpointIdentificationAlgorithm 与 serverNames 传递给引擎，用于主机名校验与 SNI。

章节来源
- [OpenSslContext.java:32-72](file://handler/src/main/java/io/netty/handler/ssl/OpenSslContext.java#L32-L72)

### OpenSslServerContext / OpenSslClientContext：服务端/客户端上下文
- 服务端上下文：验证密钥材料，创建 OpenSslServerSessionContext，支持会话缓存/超时、信任管理器、证书链与私钥。
- 客户端上下文：验证密钥材料，创建 OpenSslClientSessionContext，支持端点标识算法、SNI 列表、OCSP 等。

章节来源
- [OpenSslServerContext.java:362-391](file://handler/src/main/java/io/netty/handler/ssl/OpenSslServerContext.java#L362-L391)
- [OpenSslClientContext.java:202-229](file://handler/src/main/java/io/netty/handler/ssl/OpenSslClientContext.java#L202-L229)

### ReferenceCountedOpenSslEngine：SSL 会话与加解密
- 持有 SSL* 与网络 BIO，维护握手状态（未开始/隐式启动/显式启动/完成）。
- wrap/unwrap 流程：直接操作 direct ByteBuffer 或通过 ByteBuf 中转，最小化拷贝；计算最大包装开销与缓冲区大小，避免频繁扩容。
- 支持 SNI、OCSP、会话复用、部分写入模式（非 JDK 兼容模式）、BoringSSL/AWS-LC 客户端单次重协商。
- 线程安全：关键字段使用 synchronized/volatile，SSL_CTX 访问受 ctxLock 保护；engineMap 弱引用反向查找。
- 资源管理：release/shutdown 释放 SSL*、BIO、清理错误、移除引擎映射，防止内存泄漏。

```mermaid
sequenceDiagram
participant App as "应用"
participant Engine as "ReferenceCountedOpenSslEngine"
participant SSL as "OpenSSL(BIO)"
participant Ctx as "ReferenceCountedOpenSslContext"
App->>Engine : wrap(ByteBuffer)
Engine->>SSL : writeToSSL(ssl, buf, len)
SSL-->>Engine : 已写字节数
Engine->>SSL : bioSetByteBuffer(networkBIO, ...)
SSL-->>Engine : 加密数据
Engine-->>App : 返回加密结果
App->>Engine : unwrap(ByteBuffer)
Engine->>SSL : readFromSSL(ssl, buf, len)
SSL-->>Engine : 明文数据
Engine-->>App : 返回明文结果
```

图表来源
- [ReferenceCountedOpenSslEngine.java:635-727](file://handler/src/main/java/io/netty/handler/ssl/ReferenceCountedOpenSslEngine.java#L635-L727)
- [ReferenceCountedOpenSslEngine.java:245-436](file://handler/src/main/java/io/netty/handler/ssl/ReferenceCountedOpenSslEngine.java#L245-L436)

章节来源
- [ReferenceCountedOpenSslEngine.java:245-436](file://handler/src/main/java/io/netty/handler/ssl/ReferenceCountedOpenSslEngine.java#L245-L436)
- [ReferenceCountedOpenSslEngine.java:635-727](file://handler/src/main/java/io/netty/handler/ssl/ReferenceCountedOpenSslEngine.java#L635-L727)
- [ReferenceCountedOpenSslEngine.java:785-800](file://handler/src/main/java/io/netty/handler/ssl/ReferenceCountedOpenSslEngine.java#L785-L800)

### OpenSslEngine：JDK SSLEngine 适配
- 作为 OpenSslContext 与 ReferenceCountedOpenSslEngine 的桥梁，简化构造参数并接管 finalize 释放。

章节来源
- [OpenSslEngine.java:31-48](file://handler/src/main/java/io/netty/handler/ssl/OpenSslEngine.java#L31-L48)

## 依赖关系分析
- OpenSsl 依赖 netty-tcnative 提供的 JNI 接口（SSL、SSLContext、Library 等），负责加载与初始化。
- ReferenceCountedOpenSslContext 依赖 OpenSsl 的能力探测结果（TLSv1.3、OCSP、BoringSSL/AWS-LC 特性）进行差异化配置。
- OpenSslContext 派生服务端/客户端上下文，分别创建对应的 SessionContext。
- ReferenceCountedOpenSslEngine 依赖 SSL_CTX 创建的 SSL* 实例，并通过 BIO 与 OpenSSL 交互。

```mermaid
graph LR
OpenSsl --> RefCtx["ReferenceCountedOpenSslContext"]
RefCtx --> OpenSslCtx["OpenSslContext"]
OpenSslCtx --> SrvCtx["OpenSslServerContext"]
OpenSslCtx --> CliCtx["OpenSslClientContext"]
RefCtx --> RefEng["ReferenceCountedOpenSslEngine"]
OpenSslCtx --> Eng["OpenSslEngine"]
```

图表来源
- [OpenSsl.java:102-507](file://handler/src/main/java/io/netty/handler/ssl/OpenSsl.java#L102-L507)
- [ReferenceCountedOpenSslContext.java:232-512](file://handler/src/main/java/io/netty/handler/ssl/ReferenceCountedOpenSslContext.java#L232-L512)
- [OpenSslContext.java:32-72](file://handler/src/main/java/io/netty/handler/ssl/OpenSslContext.java#L32-L72)
- [OpenSslServerContext.java:362-391](file://handler/src/main/java/io/netty/handler/ssl/OpenSslServerContext.java#L362-L391)
- [OpenSslClientContext.java:202-229](file://handler/src/main/java/io/netty/handler/ssl/OpenSslClientContext.java#L202-L229)
- [ReferenceCountedOpenSslEngine.java:245-436](file://handler/src/main/java/io/netty/handler/ssl/ReferenceCountedOpenSslEngine.java#L245-L436)
- [OpenSslEngine.java:31-48](file://handler/src/main/java/io/netty/handler/ssl/OpenSslEngine.java#L31-L48)

章节来源
- [OpenSsl.java:102-507](file://handler/src/main/java/io/netty/handler/ssl/OpenSsl.java#L102-L507)
- [ReferenceCountedOpenSslContext.java:232-512](file://handler/src/main/java/io/netty/handler/ssl/ReferenceCountedOpenSslContext.java#L232-L512)
- [OpenSslContext.java:32-72](file://handler/src/main/java/io/netty/handler/ssl/OpenSslContext.java#L32-L72)
- [OpenSslServerContext.java:362-391](file://handler/src/main/java/io/netty/handler/ssl/OpenSslServerContext.java#L362-L391)
- [OpenSslClientContext.java:202-229](file://handler/src/main/java/io/netty/handler/ssl/OpenSslClientContext.java#L202-L229)
- [ReferenceCountedOpenSslEngine.java:245-436](file://handler/src/main/java/io/netty/handler/ssl/ReferenceCountedOpenSslEngine.java#L245-L436)
- [OpenSslEngine.java:31-48](file://handler/src/main/java/io/netty/handler/ssl/OpenSslEngine.java#L31-L48)

## 性能与优化
- 零拷贝与直接缓冲：wrap/unwrap 优先使用 direct ByteBuffer，减少堆内存拷贝；必要时通过 ByteBuf 中转但立即释放。
- 批量打包：非 JDK 兼容模式下允许一次 wrap 多个组件，降低系统调用次数。
- 最大开销计算：根据 SSL.getMaxWrapOverhead 与 MAX_PLAINTEXT_LENGTH 预分配缓冲区，避免频繁扩容。
- 会话复用与票据：在 TLSv1.3 且启用票据的场景下清除 NO_TICKET 标志，提升握手性能。
- 曲线与套件优化：按后端（BoringSSL/AWS-LC）调整默认 Named Groups 与 TLSv1.3 套件集合，避免无效协商。
- BIO 缓冲：可配置非应用层 BIO 缓冲大小，平衡握手/重协商期间的吞吐与延迟。

章节来源
- [ReferenceCountedOpenSslEngine.java:635-727](file://handler/src/main/java/io/netty/handler/ssl/ReferenceCountedOpenSslEngine.java#L635-L727)
- [ReferenceCountedOpenSslEngine.java:785-800](file://handler/src/main/java/io/netty/handler/ssl/ReferenceCountedOpenSslEngine.java#L785-L800)
- [ReferenceCountedOpenSslContext.java:378-412](file://handler/src/main/java/io/netty/handler/ssl/ReferenceCountedOpenSslContext.java#L378-L412)
- [ReferenceCountedOpenSslContext.java:487-496](file://handler/src/main/java/io/netty/handler/ssl/ReferenceCountedOpenSslContext.java#L487-L496)
- [OpenSsl.java:177-207](file://handler/src/main/java/io/netty/handler/ssl/OpenSsl.java#L177-L207)
- [OpenSsl.java:358-397](file://handler/src/main/java/io/netty/handler/ssl/OpenSsl.java#L358-L397)

## 错误处理与调试
- 原生库不可用：OpenSsl.ensureAvailability 抛出 UnsatisfiedLinkError，并附带 unavailabilityCause 便于诊断。
- 密码套件/协议不匹配：checkTls13Ciphers 在 BoringSSL 下提示并回退到内置套件集合。
- 曲线/套件设置失败：ReferenceCountedOpenSslContext 捕获 SSL.getLastErrorNumber 并附加错误字符串。
- 资源泄漏：ResourceLeakDetector 跟踪 Context/Engine 生命周期，finalizer/release 路径保证释放。
- 调试建议：
  - 开启日志输出（InternalLogger）查看可用套件、默认曲线、后端版本。
  - 检查系统属性（如 jdk.tls.namedGroups、io.netty.handler.ssl.openssl.useTasks）是否正确生效。
  - 使用 isAvailable/versionString 确认后端类型与版本。

章节来源
- [OpenSsl.java:657-672](file://handler/src/main/java/io/netty/handler/ssl/OpenSsl.java#L657-L672)
- [OpenSsl.java:509-546](file://handler/src/main/java/io/netty/handler/ssl/OpenSsl.java#L509-L546)
- [ReferenceCountedOpenSslContext.java:487-496](file://handler/src/main/java/io/netty/handler/ssl/ReferenceCountedOpenSslContext.java#L487-L496)
- [ReferenceCountedOpenSslContext.java:112-113](file://handler/src/main/java/io/netty/handler/ssl/ReferenceCountedOpenSslContext.java#L112-L113)
- [ReferenceCountedOpenSslEngine.java:103-104](file://handler/src/main/java/io/netty/handler/ssl/ReferenceCountedOpenSslEngine.java#L103-L104)

## 常见问题与排障
- 无法加载 netty-tcnative：
  - 检查类路径是否包含 tcnative uber jar 或平台特定库。
  - 使用 OpenSsl.isAvailable/unavailabilityCause 定位原因。
- BoringSSL 下 TLSv1.3 套件被忽略：
  - 使用 OpenSsl.checkTls13Ciphers 获取实际生效的套件集合。
- 握手失败或协议不匹配：
  - 核对 enabledProtocols 与 hasTLSv13Cipher 配置，确保两端一致。
- 性能不佳：
  - 确认非 JDK 兼容模式开启，以减少 wrap 次数。
  - 调整 BIO 非应用缓冲大小，观察握手吞吐变化。
- 内存泄漏：
  - 确保 release() 成对调用，或使用 try-with-resources 风格管理生命周期。
  - 关注 ResourceLeakDetector 输出，定位未释放的 Context/Engine。

章节来源
- [OpenSsl.java:657-672](file://handler/src/main/java/io/netty/handler/ssl/OpenSsl.java#L657-L672)
- [OpenSsl.java:509-546](file://handler/src/main/java/io/netty/handler/ssl/OpenSsl.java#L509-L546)
- [ReferenceCountedOpenSslContext.java:378-412](file://handler/src/main/java/io/netty/handler/ssl/ReferenceCountedOpenSslContext.java#L378-L412)
- [ReferenceCountedOpenSslEngine.java:785-800](file://handler/src/main/java/io/netty/handler/ssl/ReferenceCountedOpenSslEngine.java#L785-L800)

## 结论
Netty 的 OpenSSL 集成通过 OpenSsl、ReferenceCountedOpenSslContext 与 ReferenceCountedOpenSslEngine 三层协作，实现了高性能、可扩展的 TLS 能力。其设计充分考虑了不同后端（OpenSSL/BoringSSL/AWS-LC）的特性差异，提供了灵活的密码套件、曲线、OCSP、证书压缩与异步私钥方法等高级特性。在生产环境中，建议结合性能调优与错误排查手段，确保稳定性与吞吐达到预期。