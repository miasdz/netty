# 工具类API

<cite>
**本文档引用的文件**   
- [NetUtil.java](file://common/src/main/java/io/netty/util/NetUtil.java)
- [ByteBufUtil.java](file://buffer/src/main/java/io/netty/buffer/ByteBufUtil.java)
- [FastThreadLocal.java](file://common/src/main/java/io/netty/util/concurrent/FastThreadLocal.java)
- [Timer.java](file://common/src/main/java/io/netty/util/Timer.java)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能注意事项](#性能注意事项)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录](#附录)

## 简介
本文件为 Netty 常用工具类的 API 文档，聚焦以下四类工具：
- 网络地址处理：NetUtil
- 字节缓冲区操作：ByteBufUtil
- 线程本地存储：FastThreadLocal
- 定时器调度：Timer

内容涵盖方法签名、参数与返回值说明、使用场景、常见示例路径、并发安全与性能优化建议。所有技术细节均基于源码实现进行归纳，避免臆测。

## 项目结构
本仓库采用多模块 Maven 工程组织，相关工具类位于不同模块：
- common 模块：提供通用工具（如 NetUtil、FastThreadLocal、Timer）
- buffer 模块：提供高性能 ByteBuf 工具（ByteBufUtil）

```mermaid
graph TB
subgraph "common"
A["NetUtil<br/>网络地址工具"]
B["FastThreadLocal<br/>高性能线程本地变量"]
C["Timer<br/>定时器接口"]
end
subgraph "buffer"
D["ByteBufUtil<br/>ByteBuf 工具集"]
end
A --> D
B --> D
```

图表来源
- [NetUtil.java:1-1105](file://common/src/main/java/io/netty/util/NetUtil.java#L1-L1105)
- [ByteBufUtil.java:1-2026](file://buffer/src/main/java/io/netty/buffer/ByteBufUtil.java#L1-L2026)
- [FastThreadLocal.java:1-309](file://common/src/main/java/io/netty/util/concurrent/FastThreadLocal.java#L1-L309)
- [Timer.java:1-49](file://common/src/main/java/io/netty/util/Timer.java#L1-L49)

章节来源
- [NetUtil.java:1-1105](file://common/src/main/java/io/netty/util/NetUtil.java#L1-L1105)
- [ByteBufUtil.java:1-2026](file://buffer/src/main/java/io/netty/buffer/ByteBufUtil.java#L1-L2026)
- [FastThreadLocal.java:1-309](file://common/src/main/java/io/netty/util/concurrent/FastThreadLocal.java#L1-L309)
- [Timer.java:1-49](file://common/src/main/java/io/netty/util/Timer.java#L1-L49)

## 核心组件
- NetUtil：IP/IPv6 解析与格式化、InetSocketAddress 字符串化、SOMAXCONN 探测等
- ByteBufUtil：HexDump、查找与比较、大小端转换、UTF-8/ASCII 编码、字节拷贝、哈希计算等
- FastThreadLocal：高性能 ThreadLocal 替代，适用于 FastThreadLocalThread
- Timer：一次性定时任务调度接口

章节来源
- [NetUtil.java:1-1105](file://common/src/main/java/io/netty/util/NetUtil.java#L1-L1105)
- [ByteBufUtil.java:1-2026](file://buffer/src/main/java/io/netty/buffer/ByteBufUtil.java#L1-L2026)
- [FastThreadLocal.java:1-309](file://common/src/main/java/io/netty/util/concurrent/FastThreadLocal.java#L1-L309)
- [Timer.java:1-49](file://common/src/main/java/io/netty/util/Timer.java#L1-L49)

## 架构总览
这些工具类在 Netty 中承担“基础设施”角色：
- NetUtil 被广泛用于地址解析与展示，贯穿传输层与编解码层
- ByteBufUtil 为编解码、协议栈提供高效字节操作能力
- FastThreadLocal 为高频访问的线程本地数据提供低开销实现
- Timer 作为统一的任务调度抽象，供上层业务或框架内部使用

```mermaid
classDiagram
class NetUtil {
+createByteArrayFromIpAddressString(ip)
+createInetAddressFromIpAddressString(ip)
+ipv4AddressToInt(addr)
+intToIpAddress(i)
+bytesToIpAddress(bytes[, offset, length])
+isValidIpV4Address(ip)
+isValidIpV6Address(ip)
+getByName(ip[, ipv4Mapped])
+toSocketAddressString(addr|host,port)
+toAddressString(ip[, ipv4Mapped])
+getHostname(addr)
}
class ByteBufUtil {
+hexDump(buf|array[, fromIndex, length])
+decodeHexDump(hex[, fromIndex, length])
+ensureWritableSuccess(result)
+hashCode(buf)
+indexOf(needle, haystack)
+equals(a[, aStart], b[, bStart], length)
+compare(a, b)
+swapShort/Int/Long/Medium(value)
+writeShortBE/setShortBE(...)
+readUnsignedShortBE/readIntBE(...)
+readBytes(alloc, buf, len)
+writeUtf8/writeAscii(...)
+utf8MaxBytes/utf8Bytes(...)
+encodeString(alloc, src, charset[, extraCapacity])
+threadLocalDirectBuffer()
+getBytes(buf[, start, length][, copy])
+copy(src, dst[...])
+prettyHexDump/appendPrettyHexDump(...)
}
class FastThreadLocal~V~ {
+removeAll()
+size()
+destroy()
+get()
+getIfExists()
+get(map)
+set(value)
+set(map, value)
+getAndSet(value)
+getAndSet(map, value)
+isSet([map])
+remove([map])
#initialValue()
#onRemoval(value)
}
class Timer {
<<interface>>
+newTimeout(task, delay, unit) Timeout
+stop() Set~Timeout~
}
NetUtil --> ByteBufUtil : "编解码/日志输出"
FastThreadLocal --> ByteBufUtil : "线程本地数组复用"
```

图表来源
- [NetUtil.java:1-1105](file://common/src/main/java/io/netty/util/NetUtil.java#L1-L1105)
- [ByteBufUtil.java:1-2026](file://buffer/src/main/java/io/netty/buffer/ByteBufUtil.java#L1-L2026)
- [FastThreadLocal.java:1-309](file://common/src/main/java/io/netty/util/concurrent/FastThreadLocal.java#L1-L309)
- [Timer.java:1-49](file://common/src/main/java/io/netty/util/Timer.java#L1-L49)

## 详细组件分析

### NetUtil：网络地址工具
职责概述
- IPv4/IPv6 校验与解析
- InetAddress/InetSocketAddress 与字符串互转
- 系统 SOMAXCONN 探测
- 主机名获取

关键 API 与行为要点
- 创建字节数组/InetAddress
  - createByteArrayFromIpAddressString(String): 返回 IPv4/IPv6 的字节表示；IPv6 支持带 %scopeId 的输入，会剥离 scopeId
  - createInetAddressFromIpAddressString(String): 解析并返回 InetAddress；IPv6 支持 scopeId 解析
- IPv4 数值转换
  - ipv4AddressToInt(Inet4Address): 将 IPv4 转为 int
  - intToIpAddress(int): 将 int 转为点分十进制字符串
- 字节到 IP 字符串
  - bytesToIpAddress(byte[]), bytesToIpAddress(byte[], int, int): 支持 4 或 16 字节输入
- 合法性校验
  - isValidIpV4Address(CharSequence/String)
  - isValidIpV6Address(CharSequence/String)
- IPv6 解析
  - getByName(CharSequence), getByName(CharSequence, boolean ipv4Mapped): 支持 IPv4-Mapped 格式
- 地址字符串化
  - toSocketAddressString(InetSocketAddress), toSocketAddressString(String host, int port)
  - toAddressString(InetAddress), toAddressString(InetAddress, boolean ipv4Mapped)
  - getHostname(InetSocketAddress)

使用场景与示例路径
- 日志打印地址：参考 toSocketAddressString 与 toAddressString 的使用位置
- 配置解析：参考 createInetAddressFromIpAddressString 的调用处
- 系统参数探测：SOMAXCONN 静态初始化逻辑

并发与安全
- 该类主要包含静态方法与常量，无状态共享可变字段，线程安全
- 部分方法抛出 IllegalArgumentException/IllegalStateException 以指示非法输入或不可达状态

性能提示
- IPv4/IPv6 解析走快速路径，避免不必要的对象分配
- 字符串拼接使用 StringBuilder，减少 GC 压力

章节来源
- [NetUtil.java:1-1105](file://common/src/main/java/io/netty/util/NetUtil.java#L1-L1105)

#### NetUtil 常用流程（序列图）
```mermaid
sequenceDiagram
participant App as "应用代码"
participant Util as "NetUtil"
participant OS as "操作系统/内核"
App->>Util : createInetAddressFromIpAddressString(" : : 1%eth0")
Util->>Util : 校验IPv6格式/剥离scopeId
Util->>OS : 解析地址字节
OS-->>Util : 字节数组
Util-->>App : Inet6Address
App->>Util : toSocketAddressString(addr)
Util->>Util : 判断IPv4/IPv6/是否未解析
Util-->>App : "[host] : port" 或 "host : port"
```

图表来源
- [NetUtil.java:310-357](file://common/src/main/java/io/netty/util/NetUtil.java#L310-L357)
- [NetUtil.java:899-921](file://common/src/main/java/io/netty/util/NetUtil.java#L899-L921)

### ByteBufUtil：字节缓冲区工具
职责概述
- HexDump 生成与解码
- 缓冲区查找与比较
- 大小端转换与读写
- UTF-8/ASCII 编码写入
- 字符串编解码
- 线程本地直接缓冲与临时数组

关键 API 与行为要点
- HexDump
  - hexDump(ByteBuf), hexDump(ByteBuf, int, int), hexDump(byte[]), hexDump(byte[], int, int)
  - decodeHexDump(CharSequence), decodeHexDump(CharSequence, int, int)
- 可写性判定
  - ensureWritableSuccess(int): 判断 ensureWritable 返回值是否意味着可写成功
- 哈希与比较
  - hashCode(ByteBuf)
  - equals(ByteBuf, int, ByteBuf, int, int), equals(ByteBuf, ByteBuf)
  - compare(ByteBuf, ByteBuf)
- 查找
  - indexOf(ByteBuf needle, ByteBuf haystack)
  - indexOf(ByteBuf, int, int, byte)
- 大小端转换
  - swapShort/Int/Long/Medium
  - writeShortBE/setShortBE
  - readUnsignedShortBE/readIntBE
- 读取与复制
  - readBytes(ByteBufAllocator, ByteBuf, int)
  - getBytes(ByteBuf), getBytes(ByteBuf, int, int), getBytes(ByteBuf, int, int, boolean)
  - copy(AsciiString, ByteBuf), copy(AsciiString, int, ByteBuf, int, int), copy(AsciiString, int, ByteBuf, int)
- 编码
  - writeUtf8(ByteBufAllocator, CharSequence)
  - writeUtf8(ByteBuf, CharSequence), writeUtf8(ByteBuf, CharSequence, int, int)
  - reserveAndWriteUtf8(...), utf8MaxBytes(...), utf8Bytes(...)
  - writeAscii(...)
  - encodeString(ByteBufAllocator, CharBuffer, Charset[, int])
- 其他
  - threadLocalDirectBuffer(): 获取线程本地 direct 缓冲（若启用）
  - prettyHexDump/appendPrettyHexDump(...)

使用场景与示例路径
- 协议调试：使用 hexDump/prettyHexDump 输出报文
- 文本协议：使用 writeUtf8/writeAscii 高效写入
- 二进制协议：使用大小端转换与比较方法

并发与安全
- 多数方法无状态，线程安全
- 对索引越界、非法参数有明确异常抛出策略

性能提示
- 大量使用 SWAR 位运算、Unsafe 拷贝、内存地址直写等优化
- AsciiString 特化路径减少装箱与边界检查

章节来源
- [ByteBufUtil.java:1-2026](file://buffer/src/main/java/io/netty/buffer/ByteBufUtil.java#L1-L2026)

#### ByteBufUtil 编码流程（流程图）
```mermaid
flowchart TD
Start(["开始"]) --> CheckType{"目标缓冲类型?"}
CheckType --> |AbstractByteBuf| Ensure["ensureWritable0(reserveBytes)"]
CheckType --> |WrappedComposite| Unwrap["unwrap()"]
CheckType --> |Wrapped| UnwrapW["unwrap()"]
CheckType --> |其他| Fallback["toString().getBytes()"]
Ensure --> FastPath{"是否为AsciiString?"}
FastPath --> |是| CopyAscii["按平台选择Unsafe/Safe/System.arraycopy"]
FastPath --> |否| EncodeUTF8["逐字符UTF-8编码"]
EncodeUTF8 --> UpdateIdx["更新writerIndex"]
CopyAscii --> UpdateIdx
UpdateIdx --> End(["结束"])
Fallback --> End
```

图表来源
- [ByteBufUtil.java:830-903](file://buffer/src/main/java/io/netty/buffer/ByteBufUtil.java#L830-L903)
- [ByteBufUtil.java:905-1144](file://buffer/src/main/java/io/netty/buffer/ByteBufUtil.java#L905-L1144)

### FastThreadLocal：高性能线程本地变量
职责概述
- 在 FastThreadLocalThread 上提供比标准 ThreadLocal 更快的访问路径
- 通过固定索引数组访问，避免哈希表开销

关键 API 与行为要点
- 生命周期管理
  - removeAll(): 清理当前线程绑定的所有 FastThreadLocal
  - size(): 当前线程绑定数量
  - destroy(): 销毁非 FastThreadLocalThread 使用的数据结构
- 值存取
  - get()/getIfExists()/get(InternalThreadLocalMap)
  - set(value)/set(map, value)
  - getAndSet(value)/getAndSet(map, value)
  - isSet()/isSet(map)
  - remove()/remove(map)
- 扩展点
  - initialValue(): 初始值
  - onRemoval(value): 移除回调

使用场景与示例路径
- 高频线程本地缓存（如临时数组、解码器上下文）
- 自定义线程池需继承 FastThreadLocalThread 以获得最佳性能

并发与安全
- 非 FastThreadLocalThread 回退到普通 ThreadLocal 语义
- 注意 onRemoval 不保证在 Thread 结束时被调用，不要依赖其做资源释放

章节来源
- [FastThreadLocal.java:1-309](file://common/src/main/java/io/netty/util/concurrent/FastThreadLocal.java#L1-L309)

#### FastThreadLocal 访问时序（序列图）
```mermaid
sequenceDiagram
participant T as "FastThreadLocalThread"
participant FT as "FastThreadLocal"
participant Map as "InternalThreadLocalMap"
T->>FT : get()
FT->>Map : indexedVariable(index)
alt 已设置
Map-->>FT : 值
FT-->>T : 值
else 未设置
FT->>FT : initialValue()
FT->>Map : setIndexedVariable(index, value)
FT-->>T : 值
end
```

图表来源
- [FastThreadLocal.java:136-189](file://common/src/main/java/io/netty/util/concurrent/FastThreadLocal.java#L136-L189)

### Timer：定时器接口
职责概述
- 定义一次性定时任务的调度与停止接口

关键 API 与行为要点
- newTimeout(TimerTask task, long delay, TimeUnit unit): 调度任务，返回 Timeout 句柄
- stop(): 释放资源并取消未执行的任务，返回被取消的 Timeout 集合

使用场景与示例路径
- 心跳检测、超时重试、连接保活等

并发与安全
- 实现类需保证线程安全
- 任务过多时可能抛出 RejectedExecutionException

章节来源
- [Timer.java:1-49](file://common/src/main/java/io/netty/util/Timer.java#L1-L49)

#### Timer 调度时序（序列图）
```mermaid
sequenceDiagram
participant Client as "调用方"
participant Timer as "Timer"
participant Task as "TimerTask"
Client->>Timer : newTimeout(task, delay, unit)
Timer->>Timer : 校验状态/容量
Timer-->>Client : Timeout handle
Note over Timer : 到期后
Timer->>Task : run()
```

图表来源
- [Timer.java:26-48](file://common/src/main/java/io/netty/util/Timer.java#L26-L48)

## 依赖关系分析
- NetUtil 依赖平台与系统属性，用于探测 SOMAXCONN 与网络接口信息
- ByteBufUtil 依赖 PlatformDependent、SWARUtil、Recycler 等底层优化组件
- FastThreadLocal 依赖 InternalThreadLocalMap 实现索引式存储
- Timer 仅暴露接口，具体实现由上层提供

```mermaid
graph LR
NetUtil["NetUtil"] --> Sys["System/Platform"]
ByteBufUtil["ByteBufUtil"] --> PD["PlatformDependent"]
ByteBufUtil --> SWAR["SWARUtil"]
ByteBufUtil --> Recycler["Recycler"]
FastThreadLocal["FastThreadLocal"] --> ITLM["InternalThreadLocalMap"]
Timer["Timer"] --> Impl["具体实现(外部)"]
```

图表来源
- [NetUtil.java:1-1105](file://common/src/main/java/io/netty/util/NetUtil.java#L1-L1105)
- [ByteBufUtil.java:1-2026](file://buffer/src/main/java/io/netty/buffer/ByteBufUtil.java#L1-L2026)
- [FastThreadLocal.java:1-309](file://common/src/main/java/io/netty/util/concurrent/FastThreadLocal.java#L1-L309)
- [Timer.java:1-49](file://common/src/main/java/io/netty/util/Timer.java#L1-L49)

章节来源
- [NetUtil.java:1-1105](file://common/src/main/java/io/netty/util/NetUtil.java#L1-L1105)
- [ByteBufUtil.java:1-2026](file://buffer/src/main/java/io/netty/buffer/ByteBufUtil.java#L1-L2026)
- [FastThreadLocal.java:1-309](file://common/src/main/java/io/netty/util/concurrent/FastThreadLocal.java#L1-L309)
- [Timer.java:1-49](file://common/src/main/java/io/netty/util/Timer.java#L1-L49)

## 性能注意事项
- 字节编码
  - 优先使用 writeUtf8/writeAscii 的快速路径，避免中间对象分配
  - 对于 ASCII 数据，AsciiString 特化路径可显著降低开销
- 查找与比较
  - indexOf 使用 Two-Way 算法，空间复杂度 O(1)，适合大数据量匹配
  - equals/compare 按字长批量比较，减少分支与边界检查
- 大小端转换
  - 使用 swap* 系列方法统一处理字节序差异
- 线程本地
  - 在 FastThreadLocalThread 上使用 FastThreadLocal 可获得更低延迟
  - 合理使用 threadLocalTempArray 复用临时数组，避免频繁分配
- 定时器
  - 控制 pending 任务规模，避免触发 RejectedExecutionException

[本节为通用指导，无需源码引用]

## 故障排查指南
- 地址解析失败
  - 检查 IPv4/IPv6 格式合法性，必要时使用 isValidIpV4Address/isValidIpV6Address 预校验
  - IPv6 scopeId 解析失败时，确认传入格式与范围标识正确
- 缓冲区访问异常
  - 确保调用前使用 ensureAccessible 或自行校验 readerIndex/writerIndex
  - 索引越界会抛出 IndexOutOfBoundsException，请核对 start/length 参数
- 编码异常
  - UTF-8 编码过程中遇到无效代理对会替换为未知字符占位，检查输入字符序列
- 定时器拒绝
  - 当 pending 任务过多时，newTimeout 可能抛出 RejectedExecutionException，需评估任务队列上限与回收策略

章节来源
- [NetUtil.java:310-357](file://common/src/main/java/io/netty/util/NetUtil.java#L310-L357)
- [ByteBufUtil.java:125-138](file://buffer/src/main/java/io/netty/buffer/ByteBufUtil.java#L125-L138)
- [ByteBufUtil.java:1356-1381](file://buffer/src/main/java/io/netty/buffer/ByteBufUtil.java#L1356-L1381)
- [Timer.java:26-48](file://common/src/main/java/io/netty/util/Timer.java#L26-L48)

## 结论
NetUtil、ByteBufUtil、FastThreadLocal 与 Timer 构成了 Netty 的高性能基础工具集：
- NetUtil 提供稳定高效的地址解析与展示能力
- ByteBufUtil 覆盖字节操作的绝大多数高频场景，并提供多种优化路径
- FastThreadLocal 在特定线程模型下显著降低线程本地访问成本
- Timer 为上层提供统一的定时任务抽象

在实际工程中，建议结合上述性能与安全注意事项，选择合适的 API 组合，以获得更优的吞吐与稳定性。

[本节为总结，无需源码引用]

## 附录
- 常用示例路径（仅列出方法所在文件与行号，便于定位）
  - 地址字符串化：NetUtil.toSocketAddressString / toAddressString
  - UTF-8 写入：ByteBufUtil.writeUtf8 / reserveAndWriteUtf8 / utf8MaxBytes
  - ASCII 写入：ByteBufUtil.writeAscii
  - HexDump：ByteBufUtil.hexDump / prettyHexDump
  - 线程本地数组：ByteBufUtil.threadLocalTempArray
  - 定时器调度：Timer.newTimeout / stop

[本节为补充信息，无需源码引用]