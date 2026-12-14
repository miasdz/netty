# IP过滤处理器

<cite>
**本文档引用的文件**
- [IpSubnetFilterRule.java](file://handler/src/main/java/io/netty/handler/ipfilter/IpSubnetFilterRule.java)
- [IpSubnetFilter.java](file://handler/src/main/java/io/netty/handler/ipfilter/IpSubnetFilter.java)
- [RuleBasedIpFilter.java](file://handler/src/main/java/io/netty/handler/ipfilter/RuleBasedIpFilter.java)
- [AbstractRemoteAddressFilter.java](file://handler/src/main/java/io/netty/handler/ipfilter/AbstractRemoteAddressFilter.java)
- [IpFilterRule.java](file://handler/src/main/java/io/netty/handler/ipfilter/IpFilterRule.java)
- [IpFilterRuleType.java](file://handler/src/main/java/io/netty/handler/ipfilter/IpFilterRuleType.java)
- [IpSubnetFilterExample.java](file://example/src/main/java/io/netty/example/ipfilter/IpSubnetFilterExample.java)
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
本文件面向Netty的IP过滤处理机制，重点介绍基于子网的IP过滤能力与通用规则匹配能力。内容涵盖：
- IpSubnetFilterRule的配置方法（IPv4/IPv6、CIDR表示法）
- 白名单、黑名单与子网过滤规则的语义与组合方式
- IP地址解析、规则匹配与二进制搜索优化
- 完整配置示例与动态规则更新建议
- 安全防护、地域限制与访问审计的应用场景
- 大规模规则集的性能考量与优化策略

## 项目结构
IP过滤相关代码位于handler模块的ipfilter包中，示例位于example模块的ipfilter包中。关键文件如下：
- 抽象基类：AbstractRemoteAddressFilter
- 通用规则过滤器：RuleBasedIpFilter
- 高性能子网过滤器：IpSubnetFilter
- 子网规则定义：IpSubnetFilterRule（含IPv4/IPv6内部实现）
- 规则接口与类型：IpFilterRule、IpFilterRuleType
- 示例程序：IpSubnetFilterExample

```mermaid
graph TB
A["AbstractRemoteAddressFilter<br/>连接接入时判定"] --> B["RuleBasedIpFilter<br/>顺序遍历规则"]
A --> C["IpSubnetFilter<br/>按协议族二分查找"]
C --> D["IpSubnetFilterRule.Ip4SubnetFilterRule<br/>IPv4子网匹配"]
C --> E["IpSubnetFilterRule.Ip6SubnetFilterRule<br/>IPv6子网匹配"]
F["IpFilterRule<br/>规则接口"] --> B
G["IpFilterRuleType<br/>ACCEPT/REJECT"] --> B
H["IpSubnetFilterExample<br/>示例用法"] --> C
```

**图表来源**
- [AbstractRemoteAddressFilter.java:39-122](file://handler/src/main/java/io/netty/handler/ipfilter/AbstractRemoteAddressFilter.java#L39-L122)
- [RuleBasedIpFilter.java:43-95](file://handler/src/main/java/io/netty/handler/ipfilter/RuleBasedIpFilter.java#L43-L95)
- [IpSubnetFilter.java:56-253](file://handler/src/main/java/io/netty/handler/ipfilter/IpSubnetFilter.java#L56-L253)
- [IpSubnetFilterRule.java:33-277](file://handler/src/main/java/io/netty/handler/ipfilter/IpSubnetFilterRule.java#L33-L277)
- [IpFilterRule.java:20-37](file://handler/src/main/java/io/netty/handler/ipfilter/IpFilterRule.java#L20-L37)
- [IpFilterRuleType.java:18-25](file://handler/src/main/java/io/netty/handler/ipfilter/IpFilterRuleType.java#L18-L25)
- [IpSubnetFilterExample.java:46-89](file://example/src/main/java/io/netty/example/ipfilter/IpSubnetFilterExample.java#L46-L89)

**章节来源**
- [AbstractRemoteAddressFilter.java:39-122](file://handler/src/main/java/io/netty/handler/ipfilter/AbstractRemoteAddressFilter.java#L39-L122)
- [RuleBasedIpFilter.java:43-95](file://handler/src/main/java/io/netty/handler/ipfilter/RuleBasedIpFilter.java#L43-L95)
- [IpSubnetFilter.java:56-253](file://handler/src/main/java/io/netty/handler/ipfilter/IpSubnetFilter.java#L56-L253)
- [IpSubnetFilterRule.java:33-277](file://handler/src/main/java/io/netty/handler/ipfilter/IpSubnetFilterRule.java#L33-L277)
- [IpFilterRule.java:20-37](file://handler/src/main/java/io/netty/handler/ipfilter/IpFilterRule.java#L20-L37)
- [IpFilterRuleType.java:18-25](file://handler/src/main/java/io/netty/handler/ipfilter/IpFilterRuleType.java#L18-L25)
- [IpSubnetFilterExample.java:46-89](file://example/src/main/java/io/netty/example/ipfilter/IpSubnetFilterExample.java#L46-L89)

## 核心组件
- AbstractRemoteAddressFilter：在Channel注册或激活阶段获取远端地址并调用accept()进行准入决策；拒绝时提供channelRejected回调以执行关闭或响应。
- RuleBasedIpFilter：通用规则匹配器，按顺序遍历IpFilterRule列表，返回首个匹配的规则类型（ACCEPT/REJECT），未命中则依据acceptIfNotFound决定。
- IpSubnetFilter：高性能子网过滤器，将IPv4与IPv6规则分别排序、去重与合并，使用Arrays.binarySearch进行O(log n)匹配；支持“默认接受”策略。
- IpSubnetFilterRule：封装CIDR规则，内部根据协议族选择Ip4SubnetFilterRule或Ip6SubnetFilterRule，提供matches()与ruleType()。
- IpFilterRule：规则接口，定义matches()与ruleType()。
- IpFilterRuleType：枚举，ACCEPT或REJECT。

**章节来源**
- [AbstractRemoteAddressFilter.java:39-122](file://handler/src/main/java/io/netty/handler/ipfilter/AbstractRemoteAddressFilter.java#L39-L122)
- [RuleBasedIpFilter.java:43-95](file://handler/src/main/java/io/netty/handler/ipfilter/RuleBasedIpFilter.java#L43-L95)
- [IpSubnetFilter.java:56-253](file://handler/src/main/java/io/netty/handler/ipfilter/IpSubnetFilter.java#L56-L253)
- [IpSubnetFilterRule.java:33-277](file://handler/src/main/java/io/netty/handler/ipfilter/IpSubnetFilterRule.java#L33-L277)
- [IpFilterRule.java:20-37](file://handler/src/main/java/io/netty/handler/ipfilter/IpFilterRule.java#L20-L37)
- [IpFilterRuleType.java:18-25](file://handler/src/main/java/io/netty/handler/ipfilter/IpFilterRuleType.java#L18-L25)

## 架构总览
下图展示了从连接建立到IP过滤决策的关键流程，以及两种过滤器的差异。

```mermaid
sequenceDiagram
participant Client as "客户端"
participant Channel as "SocketChannel"
participant Base as "AbstractRemoteAddressFilter"
participant Filter as "IpSubnetFilter / RuleBasedIpFilter"
participant Rules as "IpSubnetFilterRule / IpFilterRule"
Client->>Channel : 发起TCP连接
Channel->>Base : channelRegistered()/channelActive()
Base->>Base : 获取remoteAddress
Base->>Filter : accept(ctx, remoteAddress)
alt 使用IpSubnetFilter
Filter->>Rules : 按协议族二分查找匹配
Rules-->>Filter : 返回匹配项(ruleType)
else 使用RuleBasedIpFilter
Filter->>Rules : 顺序遍历匹配
Rules-->>Filter : 返回首个匹配(ruleType)
end
alt 匹配且为ACCEPT
Filter-->>Base : true
Base->>Channel : 继续后续Pipeline
else 匹配且为REJECT或未命中(acceptIfNotFound=false)
Filter-->>Base : false
Base->>Channel : channelRejected() -> 关闭或响应
else 未命中(acceptIfNotFound=true)
Filter-->>Base : true
Base->>Channel : 继续后续Pipeline
end
```

**图表来源**
- [AbstractRemoteAddressFilter.java:41-92](file://handler/src/main/java/io/netty/handler/ipfilter/AbstractRemoteAddressFilter.java#L41-L92)
- [RuleBasedIpFilter.java:84-93](file://handler/src/main/java/io/netty/handler/ipfilter/RuleBasedIpFilter.java#L84-L93)
- [IpSubnetFilter.java:169-192](file://handler/src/main/java/io/netty/handler/ipfilter/IpSubnetFilter.java#L169-L192)
- [IpSubnetFilterRule.java:101-109](file://handler/src/main/java/io/netty/handler/ipfilter/IpSubnetFilterRule.java#L101-L109)

## 详细组件分析

### IpSubnetFilterRule：子网规则与CIDR解析
- 支持IPv4与IPv6，通过构造函数接收字符串形式的“IP/CIDR”或直接传入InetAddress与前缀长度。
- 内部根据协议族选择Ip4SubnetFilterRule或Ip6SubnetFilterRule，计算网络地址与子网掩码。
- IPv4掩码通过位移生成，注意处理前缀为0的情况；IPv6使用BigInteger进行位运算。
- matches()对InetSocketAddress中的InetAddress进行协议族判断后执行位与比较。

```mermaid
classDiagram
class IpSubnetFilterRule {
-String ipAddress
-IpFilterRule filterRule
+matches(remoteAddress) boolean
+ruleType() IpFilterRuleType
+compareTo(other) int
+contains(other) boolean
}
class Ip4SubnetFilterRule {
-int networkAddress
-int subnetMask
-IpFilterRuleType ruleType
+matches(remoteAddress) boolean
+ruleType() IpFilterRuleType
}
class Ip6SubnetFilterRule {
-BigInteger networkAddress
-BigInteger subnetMask
-IpFilterRuleType ruleType
+matches(remoteAddress) boolean
+ruleType() IpFilterRuleType
}
IpSubnetFilterRule --> Ip4SubnetFilterRule : "委托"
IpSubnetFilterRule --> Ip6SubnetFilterRule : "委托"
```

**图表来源**
- [IpSubnetFilterRule.java:33-183](file://handler/src/main/java/io/netty/handler/ipfilter/IpSubnetFilterRule.java#L33-L183)
- [IpSubnetFilterRule.java:184-229](file://handler/src/main/java/io/netty/handler/ipfilter/IpSubnetFilterRule.java#L184-L229)
- [IpSubnetFilterRule.java:231-275](file://handler/src/main/java/io/netty/handler/ipfilter/IpSubnetFilterRule.java#L231-L275)

**章节来源**
- [IpSubnetFilterRule.java:33-183](file://handler/src/main/java/io/netty/handler/ipfilter/IpSubnetFilterRule.java#L33-L183)
- [IpSubnetFilterRule.java:184-229](file://handler/src/main/java/io/netty/handler/ipfilter/IpSubnetFilterRule.java#L184-L229)
- [IpSubnetFilterRule.java:231-275](file://handler/src/main/java/io/netty/handler/ipfilter/IpSubnetFilterRule.java#L231-L275)

### IpSubnetFilter：高性能子网过滤与规则预处理
- 构造时将IPv4与IPv6规则分别收集、排序、去重与合并，避免重叠子网带来的歧义。
- 若全部为REJECT或全部为ACCEPT，可提前确定默认行为，减少分支判断。
- 匹配时使用Arrays.binarySearch配合自定义比较器，时间复杂度O(log n)。
- 不支持不同ruleType的重叠子网（最长前缀匹配语义无法用当前设计表达），会抛出异常提示改用RuleBasedIpFilter。

```mermaid
flowchart TD
Start(["构造IpSubnetFilter"]) --> Split["按协议族拆分规则"]
Split --> Sort["按网络地址排序"]
Sort --> Dedup["去除包含关系的子网"]
Dedup --> DetectAll["检测是否全ACCEPT或全REJECT"]
DetectAll --> Store["存储数组与默认类型"]
Store --> Match(["匹配请求"])
Match --> Search["按协议族二分查找"]
Search --> Found{"找到匹配?"}
Found --> |是| UseDefault{"是否有统一默认类型?"}
UseDefault --> |是| ReturnDefault["返回统一默认类型"]
UseDefault --> |否| ReturnRule["返回该条规则的ruleType"]
Found --> |否| Default["返回acceptIfNotFound"]
```

**图表来源**
- [IpSubnetFilter.java:103-167](file://handler/src/main/java/io/netty/handler/ipfilter/IpSubnetFilter.java#L103-L167)
- [IpSubnetFilter.java:169-192](file://handler/src/main/java/io/netty/handler/ipfilter/IpSubnetFilter.java#L169-L192)
- [IpSubnetFilter.java:201-251](file://handler/src/main/java/io/netty/handler/ipfilter/IpSubnetFilter.java#L201-L251)

**章节来源**
- [IpSubnetFilter.java:56-253](file://handler/src/main/java/io/netty/handler/ipfilter/IpSubnetFilter.java#L56-L253)

### RuleBasedIpFilter：通用规则匹配
- 顺序遍历IpFilterRule列表，返回首个匹配规则的ruleType。
- 未命中时依据acceptIfNotFound决定是否放行。
- 适用于任意自定义规则，但性能为O(n)，适合规则较少或需要复杂匹配逻辑的场景。

**章节来源**
- [RuleBasedIpFilter.java:43-95](file://handler/src/main/java/io/netty/handler/ipfilter/RuleBasedIpFilter.java#L43-L95)

### AbstractRemoteAddressFilter：连接接入与拒绝处理
- 在channelRegistered/channelActive阶段获取远端地址并调用accept()。
- 若accept()抛异常，先关闭Channel再抛出异常，确保不会绕过过滤。
- 决策完成后移除自身以避免重复处理；拒绝时可通过channelRejected()返回ChannelFuture以便异步关闭。

**章节来源**
- [AbstractRemoteAddressFilter.java:39-122](file://handler/src/main/java/io/netty/handler/ipfilter/AbstractRemoteAddressFilter.java#L39-L122)

### 配置与示例
- 示例演示了如何创建多个IpSubnetFilterRule（IPv4子网），加入IpSubnetFilter，并在ServerBootstrap的childHandler管道最前面添加该过滤器。
- 默认acceptIfNotFound为true，即未命中任何规则的连接将被接受；如需严格白名单，请显式设置acceptIfNotFound=false并提供覆盖所有合法来源的规则。

**章节来源**
- [IpSubnetFilterExample.java:46-89](file://example/src/main/java/io/netty/example/ipfilter/IpSubnetFilterExample.java#L46-L89)

## 依赖关系分析
- IpSubnetFilter依赖IpSubnetFilterRule及其内部IPv4/IPv6实现，并通过Arrays.binarySearch进行高效匹配。
- RuleBasedIpFilter依赖IpFilterRule接口，允许扩展自定义规则。
- 两者均继承AbstractRemoteAddressFilter，复用连接接入生命周期与拒绝处理逻辑。
- IpFilterRuleType作为规则行为的枚举，贯穿所有规则与过滤器。

```mermaid
graph LR
ARF["AbstractRemoteAddressFilter"] --> RIF["RuleBasedIpFilter"]
ARF --> ISF["IpSubnetFilter"]
ISF --> ISR["IpSubnetFilterRule"]
ISR --> I4["Ip4SubnetFilterRule"]
ISR --> I6["Ip6SubnetFilterRule"]
RIF --> IF["IpFilterRule"]
IF --> IT["IpFilterRuleType"]
```

**图表来源**
- [AbstractRemoteAddressFilter.java:39-122](file://handler/src/main/java/io/netty/handler/ipfilter/AbstractRemoteAddressFilter.java#L39-L122)
- [RuleBasedIpFilter.java:43-95](file://handler/src/main/java/io/netty/handler/ipfilter/RuleBasedIpFilter.java#L43-L95)
- [IpSubnetFilter.java:56-253](file://handler/src/main/java/io/netty/handler/ipfilter/IpSubnetFilter.java#L56-L253)
- [IpSubnetFilterRule.java:33-277](file://handler/src/main/java/io/netty/handler/ipfilter/IpSubnetFilterRule.java#L33-L277)
- [IpFilterRule.java:20-37](file://handler/src/main/java/io/netty/handler/ipfilter/IpFilterRule.java#L20-L37)
- [IpFilterRuleType.java:18-25](file://handler/src/main/java/io/netty/handler/ipfilter/IpFilterRuleType.java#L18-L25)

**章节来源**
- [AbstractRemoteAddressFilter.java:39-122](file://handler/src/main/java/io/netty/handler/ipfilter/AbstractRemoteAddressFilter.java#L39-L122)
- [RuleBasedIpFilter.java:43-95](file://handler/src/main/java/io/netty/handler/ipfilter/RuleBasedIpFilter.java#L43-L95)
- [IpSubnetFilter.java:56-253](file://handler/src/main/java/io/netty/handler/ipfilter/IpSubnetFilter.java#L56-L253)
- [IpSubnetFilterRule.java:33-277](file://handler/src/main/java/io/netty/handler/ipfilter/IpSubnetFilterRule.java#L33-L277)
- [IpFilterRule.java:20-37](file://handler/src/main/java/io/netty/handler/ipfilter/IpFilterRule.java#L20-L37)
- [IpFilterRuleType.java:18-25](file://handler/src/main/java/io/netty/handler/ipfilter/IpFilterRuleType.java#L18-L25)

## 性能考虑
- 匹配复杂度
  - IpSubnetFilter：按协议族二分查找，单次匹配O(log n)；构造阶段排序与去重O(n log n)。
  - RuleBasedIpFilter：顺序遍历，单次匹配O(n)。
- 规则预处理
  - IpSubnetFilter在构造时对IPv4/IPv6规则分别排序、去重，并检测是否全ACCEPT或全REJECT以简化运行时分支。
  - 重叠子网且ruleType不一致会被拒绝，避免无法表达的“最长前缀匹配”语义。
- 内存与对象
  - IPv4使用int掩码与网络地址，开销低；IPv6使用BigInteger，存在额外对象分配，但在匹配路径上仅做位运算。
- 适用场景
  - 大规模静态子网规则优先使用IpSubnetFilter。
  - 需要复杂条件或动态规则集合时可使用RuleBasedIpFilter，或通过外部系统维护IpSubnetFilter的规则集并在热更新时重建实例。

[本节为通用性能指导，不直接分析具体文件]

## 故障排查指南
- 非法CIDR范围
  - IPv4要求前缀在[0,32]，IPv6要求前缀在[0,128]，超出范围将抛出IllegalArgumentException。
- 重叠子网冲突
  - 当父规则与子规则ruleType不同时，IpSubnetFilter会抛出异常，建议使用RuleBasedIpFilter实现更灵活的排除/例外规则。
- 未命中规则的行为
  - 若acceptIfNotFound=false且未命中任何规则，连接将被拒绝；检查是否正确设置了默认策略或补充覆盖规则。
- 异常处理
  - accept()抛出的异常会导致Channel被关闭，确保规则实现无副作用且快速返回。

**章节来源**
- [IpSubnetFilterRule.java:190-199](file://handler/src/main/java/io/netty/handler/ipfilter/IpSubnetFilterRule.java#L190-L199)
- [IpSubnetFilterRule.java:239-248](file://handler/src/main/java/io/netty/handler/ipfilter/IpSubnetFilterRule.java#L239-L248)
- [IpSubnetFilter.java:222-243](file://handler/src/main/java/io/netty/handler/ipfilter/IpSubnetFilter.java#L222-L243)
- [AbstractRemoteAddressFilter.java:65-74](file://handler/src/main/java/io/netty/handler/ipfilter/AbstractRemoteAddressFilter.java#L65-L74)

## 结论
- IpSubnetFilterRule提供了简洁而强大的CIDR规则定义，支持IPv4/IPv6与通配符式的子网匹配。
- IpSubnetFilter通过协议族分离、排序去重与二分查找，实现了高吞吐的IP过滤；RuleBasedIpFilter则提供更通用的规则匹配能力。
- 在生产环境中，建议优先使用IpSubnetFilter承载大规模静态子网规则，结合acceptIfNotFound控制默认策略；对于需要复杂例外或动态更新的场景，可采用RuleBasedIpFilter或在应用层维护IpSubnetFilter的规则集并热更新。

[本节为总结性内容，不直接分析具体文件]

## 附录

### 配置要点与最佳实践
- 白名单模式
  - 设置acceptIfNotFound=false，并为所有合法来源提供明确的ACCEPT规则。
- 黑名单模式
  - 设置acceptIfNotFound=true，仅添加REJECT规则用于屏蔽恶意或受限网段。
- 混合模式
  - 若需“默认拒绝+特定例外”，请使用RuleBasedIpFilter或在外层维护IpSubnetFilter规则集，避免重叠子网且ruleType不一致导致的异常。
- 动态规则更新
  - 在业务层维护规则集合，变更时重建IpSubnetFilter实例并替换管道中的处理器；或使用RuleBasedIpFilter在运行时切换规则列表。

**章节来源**
- [IpSubnetFilter.java:56-253](file://handler/src/main/java/io/netty/handler/ipfilter/IpSubnetFilter.java#L56-L253)
- [RuleBasedIpFilter.java:43-95](file://handler/src/main/java/io/netty/handler/ipfilter/RuleBasedIpFilter.java#L43-L95)
- [IpSubnetFilterExample.java:46-89](file://example/src/main/java/io/netty/example/ipfilter/IpSubnetFilterExample.java#L46-L89)

### 应用场景
- 安全防护
  - 屏蔽已知攻击源网段，限制高频扫描IP所属子网。
- 地域限制
  - 基于运营商或地区分配的IP段进行访问控制。
- 访问审计
  - 记录被拒绝连接的来源与原因，结合日志处理器输出审计信息。

[本节为概念性说明，不直接分析具体文件]