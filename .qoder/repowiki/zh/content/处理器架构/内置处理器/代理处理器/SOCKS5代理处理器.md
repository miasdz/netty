# SOCKS5代理处理器

<cite>
**本文引用的文件**
- [Socks5ProxyHandler.java](file://handler-proxy/src/main/java/io/netty/handler/proxy/Socks5ProxyHandler.java)
- [Socks5AuthMethod.java](file://codec-socks/src/main/java/io/netty/handler/codec/socksx/v5/Socks5AuthMethod.java)
- [Socks5CommandType.java](file://codec-socks/src/main/java/io/netty/handler/codec/socksx/v5/Socks5CommandType.java)
- [Socks5AddressType.java](file://codec-socks/src/main/java/io/netty/handler/codec/socksx/v5/Socks5AddressType.java)
- [Socks5InitialRequest.java](file://codec-socks/src/main/java/io/netty/handler/codec/socksx/v5/Socks5InitialRequest.java)
- [Socks5InitialResponse.java](file://codec-socks/src/main/java/io/netty/handler/codec/socksx/v5/Socks5InitialResponse.java)
- [Socks5CommandRequest.java](file://codec-socks/src/main/java/io/netty/handler/codec/socksx/v5/Socks5CommandRequest.java)
- [Socks5CommandResponse.java](file://codec-socks/src/main/java/io/netty/handler/codec/socksx/v5/Socks5CommandResponse.java)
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
本文件聚焦于 Netty 中 SOCKS5 代理客户端处理器的实现，重点解析 Socks5ProxyHandler 的协议握手、认证协商、CONNECT 命令执行与地址类型处理。文档同时给出 UDP ASSOCIATE 的支持现状说明、错误处理与安全注意事项，以及面向生产环境的配置与优化建议。读者无需深入源码即可理解整体流程与关键决策点。

## 项目结构
SOCKS5 相关能力分布在两个模块：
- handler-proxy：提供高层代理处理器（如 Socks5ProxyHandler），负责握手、认证、命令编排与管道编解码器装配。
- codec-socks：提供 SOCKS5 v5 协议的编解码模型与消息类型（初始请求/响应、密码认证、命令请求/响应、认证方法、命令类型、地址类型等）。

```mermaid
graph TB
subgraph "代理层"
H["Socks5ProxyHandler<br/>握手/认证/命令编排"]
end
subgraph "编解码层"
M1["Socks5InitialRequest / Response"]
M2["Socks5PasswordAuth*"]
M3["Socks5CommandRequest / Response"]
T1["Socks5AuthMethod"]
T2["Socks5CommandType"]
T3["Socks5AddressType"]
end
H --> M1
H --> M2
H --> M3
H --> T1
H --> T2
H --> T3
```

**图示来源**
- [Socks5ProxyHandler.java:145-277](file://handler-proxy/src/main/java/io/netty/handler/proxy/Socks5ProxyHandler.java#L145-L277)
- [Socks5InitialRequest.java:20-29](file://codec-socks/src/main/java/io/netty/handler/codec/socksx/v5/Socks5InitialRequest.java#L20-L29)
- [Socks5InitialResponse.java:18-28](file://codec-socks/src/main/java/io/netty/handler/codec/socksx/v5/Socks5InitialResponse.java#L18-L28)
- [Socks5CommandRequest.java:18-43](file://codec-socks/src/main/java/io/netty/handler/codec/socksx/v5/Socks5CommandRequest.java#L18-L43)
- [Socks5CommandResponse.java:18-43](file://codec-socks/src/main/java/io/netty/handler/codec/socksx/v5/Socks5CommandResponse.java#L18-L43)
- [Socks5AuthMethod.java:21-112](file://codec-socks/src/main/java/io/netty/handler/codec/socksx/v5/Socks5AuthMethod.java#L21-L112)
- [Socks5CommandType.java:21-88](file://codec-socks/src/main/java/io/netty/handler/codec/socksx/v5/Socks5CommandType.java#L21-L88)
- [Socks5AddressType.java:21-88](file://codec-socks/src/main/java/io/netty/handler/codec/socksx/v5/Socks5AddressType.java#L21-L88)

**章节来源**
- [Socks5ProxyHandler.java:1-279](file://handler-proxy/src/main/java/io/netty/handler/proxy/Socks5ProxyHandler.java#L1-L279)

## 核心组件
- Socks5ProxyHandler：SOCKS5 代理客户端处理器，负责：
  - 根据构造参数选择认证方式（无认证、用户名/密码、私有方法）
  - 动态装配初始响应解码器与编码器
  - 处理服务器返回的初始响应并推进到下一步（密码认证或私有认证）
  - 发送 CONNECT 命令并处理最终响应
- 编解码模型：
  - Socks5InitialRequest/Response：认证方法协商
  - Socks5CommandRequest/Response：CONNECT/BIND/UDP_ASSOCIATE 命令及状态
  - Socks5AuthMethod：认证方法枚举（NO_AUTH、GSSAPI、PASSWORD、私有范围）
  - Socks5CommandType：命令类型（CONNECT、BIND、UDP_ASSOCIATE）
  - Socks5AddressType：目标地址类型（IPv4、DOMAIN、IPv6）

**章节来源**
- [Socks5ProxyHandler.java:53-279](file://handler-proxy/src/main/java/io/netty/handler/proxy/Socks5ProxyHandler.java#L53-L279)
- [Socks5AuthMethod.java:21-112](file://codec-socks/src/main/java/io/netty/handler/codec/socksx/v5/Socks5AuthMethod.java#L21-L112)
- [Socks5CommandType.java:21-88](file://codec-socks/src/main/java/io/netty/handler/codec/socksx/v5/Socks5CommandType.java#L21-L88)
- [Socks5AddressType.java:21-88](file://codec-socks/src/main/java/io/netty/handler/codec/socksx/v5/Socks5AddressType.java#L21-L88)

## 架构总览
下图展示从连接建立到隧道建立的端到端交互流程，包括认证协商、密码认证分支、私有认证分支与 CONNECT 命令的最终确认。

```mermaid
sequenceDiagram
participant C as "客户端应用"
participant H as "Socks5ProxyHandler"
participant P as "SOCKS5 代理服务器"
C->>H : 发起连接(目标地址)
H->>P : 初始请求(认证方法列表)
P-->>H : 初始响应(选定认证方法)
alt 无认证
H->>P : CONNECT 命令
P-->>H : CONNECT 响应(成功)
else 用户名/密码
H->>P : 密码认证请求
P-->>H : 密码认证响应
H->>P : CONNECT 命令
P-->>H : CONNECT 响应(成功)
else 私有认证
H->>P : 私有认证请求
P-->>H : 私有认证响应
H->>P : CONNECT 命令
P-->>H : CONNECT 响应(成功)
end
H-->>C : 隧道就绪
```

**图示来源**
- [Socks5ProxyHandler.java:172-277](file://handler-proxy/src/main/java/io/netty/handler/proxy/Socks5ProxyHandler.java#L172-L277)
- [Socks5InitialRequest.java:20-29](file://codec-socks/src/main/java/io/netty/handler/codec/socksx/v5/Socks5InitialRequest.java#L20-L29)
- [Socks5InitialResponse.java:18-28](file://codec-socks/src/main/java/io/netty/handler/codec/socksx/v5/Socks5InitialResponse.java#L18-L28)
- [Socks5CommandRequest.java:18-43](file://codec-socks/src/main/java/io/netty/handler/codec/socksx/v5/Socks5CommandRequest.java#L18-L43)
- [Socks5CommandResponse.java:18-43](file://codec-socks/src/main/java/io/netty/handler/codec/socksx/v5/Socks5CommandResponse.java#L18-L43)

## 详细组件分析

### Socks5ProxyHandler 握手与认证协商
- 认证方法选择策略：
  - 若提供了私有认证 token，则使用私有认证方法（0x80-0xFE 范围）
  - 否则若未提供用户名/密码，则使用无认证
  - 否则使用用户名/密码认证
- 管道装配：
  - 在连接阶段插入初始响应解码器与编码器
  - 收到初始响应后，根据服务器选择的认证方法替换为对应解码器（密码认证或私有认证）
- 错误处理：
  - 若服务器拒绝所有已提议的认证方法且不接受无认证，抛出连接异常
  - 密码/私有认证失败时抛出连接异常
  - CONNECT 响应非成功时抛出连接异常

```mermaid
flowchart TD
Start(["进入 addCodec"]) --> AddDec["添加初始响应解码器"]
AddDec --> AddEnc["添加编码器"]
AddEnc --> SendInit["发送初始请求(认证方法列表)"]
SendInit --> WaitResp{"收到初始响应?"}
WaitResp --> |否| Timeout["等待超时/错误"]
WaitResp --> |是| CheckAuth{"服务器选定的认证方法"}
CheckAuth --> |NO_AUTH| Connect["发送 CONNECT 命令"]
CheckAuth --> |PASSWORD| PassReq["发送密码认证请求"]
CheckAuth --> |PRIVATE| PrivReq["发送私有认证请求"]
PassReq --> PassResp{"认证成功?"}
PassResp --> |是| Connect
PassResp --> |否| Err["抛出连接异常"]
PrivReq --> PrivResp{"认证成功?"}
PrivResp --> |是| Connect
PrivResp --> |否| Err
Connect --> CmdResp{"CONNECT 响应成功?"}
CmdResp --> |是| Done(["隧道就绪"])
CmdResp --> |否| Err
```

**图示来源**
- [Socks5ProxyHandler.java:145-242](file://handler-proxy/src/main/java/io/netty/handler/proxy/Socks5ProxyHandler.java#L145-L242)

**章节来源**
- [Socks5ProxyHandler.java:119-242](file://handler-proxy/src/main/java/io/netty/handler/proxy/Socks5ProxyHandler.java#L119-L242)

### CONNECT 命令执行与地址类型处理
- 目标地址解析：
  - 若地址未解析（域名），使用 DOMAIN 类型
  - 若为 IPv4，使用 IPv4 类型
  - 若为 IPv6，使用 IPv6 类型
  - 其他情况抛出连接异常
- 命令发送：
  - 将解码器替换为命令响应解码器
  - 发送 CONNECT 命令（包含目标地址类型、地址与端口）
- 结果处理：
  - 仅当响应状态为成功时认为隧道建立完成

```mermaid
flowchart TD
A["获取目标地址"] --> B{"是否未解析?"}
B --> |是| D["设置地址类型为 DOMAIN"]
B --> |否| C{"是否为 IPv4/IPv6?"}
C --> |IPv4| E["设置地址类型为 IPv4"]
C --> |IPv6| F["设置地址类型为 IPv6"]
C --> |其他| X["抛出连接异常"]
D --> G["发送 CONNECT 命令"]
E --> G
F --> G
G --> H["等待 CONNECT 响应"]
H --> I{"状态为成功?"}
I --> |是| J(["隧道就绪"])
I --> |否| K["抛出连接异常"]
```

**图示来源**
- [Socks5ProxyHandler.java:256-277](file://handler-proxy/src/main/java/io/netty/handler/proxy/Socks5ProxyHandler.java#L256-L277)
- [Socks5AddressType.java:21-88](file://codec-socks/src/main/java/io/netty/handler/codec/socksx/v5/Socks5AddressType.java#L21-L88)

**章节来源**
- [Socks5ProxyHandler.java:256-277](file://handler-proxy/src/main/java/io/netty/handler/proxy/Socks5ProxyHandler.java#L256-L277)

### UDP ASSOCIATE 支持现状
- 协议层面：
  - 编解码层定义了 UDP_ASSOCIATE 命令类型（Socks5CommandType）
- 当前处理器行为：
  - Socks5ProxyHandler 仅发送 CONNECT 命令，未实现 UDP ASSOCIATE 的发起与数据报封装转发逻辑
- 结论：
  - 如需 UDP 代理能力，需扩展处理器以支持 UDP ASSOCIATE 命令与后续数据报封装/转发

**章节来源**
- [Socks5CommandType.java:21-88](file://codec-socks/src/main/java/io/netty/handler/codec/socksx/v5/Socks5CommandType.java#L21-L88)
- [Socks5ProxyHandler.java:256-277](file://handler-proxy/src/main/java/io/netty/handler/proxy/Socks5ProxyHandler.java#L256-L277)

### 类关系图（代码级）
```mermaid
classDiagram
class Socks5ProxyHandler {
+protocol() String
+authScheme() String
+username() String
+password() String
-addCodec(ctx) void
-removeEncoder(ctx) void
-removeDecoder(ctx) void
-newInitialMessage(ctx) Object
-handleResponse(ctx, response) boolean
-sendConnectCommand(ctx) void
}
class Socks5InitialRequest {
+authMethods() Socks5AuthMethod[]
}
class Socks5InitialResponse {
+authMethod() Socks5AuthMethod
}
class Socks5CommandRequest {
+type() Socks5CommandType
+dstAddrType() Socks5AddressType
+dstAddr() String
+dstPort() int
}
class Socks5CommandResponse {
+status() Socks5CommandStatus
+bndAddrType() Socks5AddressType
+bndAddr() String
+bndPort() int
}
class Socks5AuthMethod {
+byteValue() byte
+isPrivateMethod(b) boolean
}
class Socks5CommandType {
+CONNECT
+BIND
+UDP_ASSOCIATE
}
class Socks5AddressType {
+IPv4
+DOMAIN
+IPv6
}
Socks5ProxyHandler --> Socks5InitialRequest : "创建/发送"
Socks5ProxyHandler --> Socks5InitialResponse : "解析"
Socks5ProxyHandler --> Socks5CommandRequest : "创建/发送"
Socks5ProxyHandler --> Socks5CommandResponse : "解析"
Socks5ProxyHandler --> Socks5AuthMethod : "选择/校验"
Socks5CommandRequest --> Socks5CommandType : "使用"
Socks5CommandRequest --> Socks5AddressType : "使用"
```

**图示来源**
- [Socks5ProxyHandler.java:53-279](file://handler-proxy/src/main/java/io/netty/handler/proxy/Socks5ProxyHandler.java#L53-L279)
- [Socks5InitialRequest.java:20-29](file://codec-socks/src/main/java/io/netty/handler/codec/socksx/v5/Socks5InitialRequest.java#L20-L29)
- [Socks5InitialResponse.java:18-28](file://codec-socks/src/main/java/io/netty/handler/codec/socksx/v5/Socks5InitialResponse.java#L18-L28)
- [Socks5CommandRequest.java:18-43](file://codec-socks/src/main/java/io/netty/handler/codec/socksx/v5/Socks5CommandRequest.java#L18-L43)
- [Socks5CommandResponse.java:18-43](file://codec-socks/src/main/java/io/netty/handler/codec/socksx/v5/Socks5CommandResponse.java#L18-L43)
- [Socks5AuthMethod.java:21-112](file://codec-socks/src/main/java/io/netty/handler/codec/socksx/v5/Socks5AuthMethod.java#L21-L112)
- [Socks5CommandType.java:21-88](file://codec-socks/src/main/java/io/netty/handler/codec/socksx/v5/Socks5CommandType.java#L21-L88)
- [Socks5AddressType.java:21-88](file://codec-socks/src/main/java/io/netty/handler/codec/socksx/v5/Socks5AddressType.java#L21-L88)

## 依赖关系分析
- 内部依赖：
  - Socks5ProxyHandler 依赖编解码层的多个接口与常量类型，用于构建消息与判断协议字段
- 外部依赖：
  - 通过 NetUtil 进行 IPv4/IPv6 地址有效性校验
  - 通过 Default* 工厂类创建具体消息对象（如 DefaultSocks5InitialRequest、DefaultSocks5CommandRequest 等）

```mermaid
graph LR
H["Socks5ProxyHandler"] --> IR["Socks5InitialRequest"]
H --> OR["Socks5InitialResponse"]
H --> CR["Socks5CommandRequest"]
H --> CS["Socks5CommandResponse"]
H --> AM["Socks5AuthMethod"]
H --> CT["Socks5CommandType"]
H --> AT["Socks5AddressType"]
```

**图示来源**
- [Socks5ProxyHandler.java:172-277](file://handler-proxy/src/main/java/io/netty/handler/proxy/Socks5ProxyHandler.java#L172-L277)
- [Socks5AuthMethod.java:21-112](file://codec-socks/src/main/java/io/netty/handler/codec/socksx/v5/Socks5AuthMethod.java#L21-L112)
- [Socks5CommandType.java:21-88](file://codec-socks/src/main/java/io/netty/handler/codec/socksx/v5/Socks5CommandType.java#L21-L88)
- [Socks5AddressType.java:21-88](file://codec-socks/src/main/java/io/netty/handler/codec/socksx/v5/Socks5AddressType.java#L21-L88)

**章节来源**
- [Socks5ProxyHandler.java:1-279](file://handler-proxy/src/main/java/io/netty/handler/proxy/Socks5ProxyHandler.java#L1-L279)

## 性能考虑
- 管道操作：
  - 仅在握手阶段动态插入/替换解码器与编码器，避免每次消息处理的额外开销
- 内存与编码：
  - 复用默认编码器实例以减少对象创建
- 网络往返：
  - 认证与 CONNECT 命令分步往返，尽量减少无效重试；对失败路径尽早抛出异常，避免阻塞
- 可扩展性：
  - 如需 UDP 支持，应引入独立的 UDP 会话管理与数据报封装，避免在主通道上混用 TCP/UDP 逻辑

[本节为通用指导，不直接分析具体文件]

## 故障排查指南
- 常见错误与定位：
  - 认证方法不被接受：检查 authScheme 与实际服务器支持的认证方法是否匹配
  - 密码/私有认证失败：核对用户名/密码或私有 token 是否正确
  - CONNECT 响应失败：检查目标地址类型与端口是否正确，服务器是否允许该目标
- 日志与诊断：
  - 关注连接阶段的异常信息（如 unexpected authMethod、authStatus、privateAuthStatus、status）
  - 确认管道中解码器/编码器名称是否正确替换

**章节来源**
- [Socks5ProxyHandler.java:185-242](file://handler-proxy/src/main/java/io/netty/handler/proxy/Socks5ProxyHandler.java#L185-L242)

## 结论
Socks5ProxyHandler 实现了 SOCKS5 的核心握手与认证协商流程，支持无认证、用户名/密码与私有认证三种模式，并在 CONNECT 命令中正确处理 IPv4、IPv6 与域名的地址类型。当前版本未实现 UDP ASSOCIATE 的数据报封装与转发，需要扩展以满足 UDP 代理需求。在生产环境中，建议结合业务场景选择合适的认证方式，并做好错误处理与性能优化。

[本节为总结性内容，不直接分析具体文件]

## 附录

### 配置示例（基于现有 API）
- 无认证代理：
  - 使用仅传入代理地址的构造函数
- 用户名/密码认证：
  - 传入代理地址、用户名与密码
- 私有认证：
  - 传入代理地址、私有认证方法码（0x80-0xFE）、私有 token 与自定义编码器（可选）

以上用法均基于 Socks5ProxyHandler 的构造方法与属性访问器，详见：
- [Socks5ProxyHandler.java:77-117](file://handler-proxy/src/main/java/io/netty/handler/proxy/Socks5ProxyHandler.java#L77-L117)
- [Socks5ProxyHandler.java:136-142](file://handler-proxy/src/main/java/io/netty/handler/proxy/Socks5ProxyHandler.java#L136-L142)

**章节来源**
- [Socks5ProxyHandler.java:77-142](file://handler-proxy/src/main/java/io/netty/handler/proxy/Socks5ProxyHandler.java#L77-L142)