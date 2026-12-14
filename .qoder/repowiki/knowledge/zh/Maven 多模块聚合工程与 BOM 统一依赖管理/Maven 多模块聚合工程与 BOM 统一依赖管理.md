---
kind: dependency_management
name: Maven 多模块聚合工程与 BOM 统一依赖管理
category: dependency_management
scope:
    - '**'
source_files:
    - pom.xml
    - bom/pom.xml
    - .mvn/wrapper/maven-wrapper.properties
    - common/dependency-reduced-pom.xml
---

## 1. 使用的系统/方法

Netty 4.2 分支是一个典型的 **Maven 多模块聚合工程**，使用 Maven 作为唯一的依赖管理与构建工具。仓库根目录 `pom.xml` 是 `netty-parent`（`packaging=pom`），通过 `<modules>` 声明全部子模块，并通过 `<dependencyManagement>` 集中声明所有第三方依赖的版本号。对外发布时还额外产出 `bom/pom.xml`（`netty-bom`）作为 Bill of Materials。

- 包管理器：Maven（通过 `.mvn/wrapper/maven-wrapper.jar` + `mvnw` 提供 Maven Wrapper）。
- 版本锁定方式：**无 lockfile**。没有 `maven-resolver` 生成的 `*.lock`、`BOM` 之外的锁定文件；依赖版本以 POM 中的 `<properties>` 和 `<dependencyManagement>` 为唯一真相源。
- 私有仓库：未配置自定义 `<repositories>` / `<pluginRepositories>` 或 `settings.xml` 覆盖；默认从 Maven Central 拉取。仅在 `boringssl-snapshot` profile 中显式添加 `central-portal-snapshots` 用于拉取 `netty-tcnative` 的 `-SNAPSHOT` 版本。
- 分发仓库：`distributionManagement.snapshotRepository` 指向 `https://central.sonatype.com/repository/maven-snapshots/`（id=`central-portal-snapshots`）。

## 2. 关键文件

- `pom.xml`（根）：`netty-parent`，定义 `<modules>`、`<properties>` 版本号、`<dependencyManagement>`、`<profiles>`、`<build><plugins>` 以及 `distributionManagement`。
- `bom/pom.xml`：`netty-bom`，`<dependencyManagement>` 列出全部 Netty 自身 artifact 及 `netty-tcnative*` 各平台 classifier 版本，供使用者 `import`。
- `.mvn/wrapper/maven-wrapper.properties` + `mvnw`：固定 Maven Wrapper 版本。
- `common/dependency-reduced-pom.xml`：由 `maven-shade-plugin` 生成，说明 `common` 模块对部分依赖做了 shading/relocation。
- `license/LICENSE.*.txt`：记录各第三方库许可证，反映实际引入的依赖集合。

## 3. 架构与约定

### 3.1 版本号集中在父 POM 的 `<properties>`

根 `pom.xml` 的 `<properties>` 段集中声明所有第三方依赖版本，例如：

- `netty.build.version=31`（`netty-build-common` 等内部构建依赖）
- `jboss.marshalling.version=2.3.0`
- `bouncycastle.version=1.84`
- `log4j2.version=2.25.4`
- `junit.version=5.14.3` / `junit.platform.version=1.14.0`
- `jazzer.version=0.30.0`
- `jctools.version=4.0.7`
- `graalvm.version=19.3.6`
- `brotli4j.version=1.24.0`
- `aalto.version=1.3.4`
- `rxtx.version=2.1.7`
- `osmaven.version=1.7.1`
- `tcnative.version=2.0.86.Final`（注释要求与 `bom/pom.xml` 保持同步）

### 3.2 依赖版本在 `<dependencyManagement>` 中统一管理

根 `pom.xml` 的 `<dependencyManagement>` 中声明了所有第三方依赖的 groupId/artifactId/version/scope/optional/exclusions，包括：

- `org.bouncycastle:bc-jdk18on-bom` 通过 `<scope>import</scope>` 导入 BOM 来统一管理 Bouncy Castle 系列依赖。
- `com.aayushatharva.brotli4j` 的多个 native-* classifier 依赖统一引用 `${brotli4j.version}`。
- `io.netty:netty-dev-tools`、`netty-build-common` 等内部构建依赖使用 `${project.version}` 或 `${netty.build.version}`。
- 测试依赖（JUnit Jupiter、AssertJ、Mockito、Logback、Caliper、BlockHound 等）统一在 `<dependencyManagement>` 中以 `<scope>test</scope>` 声明。

### 3.3 子模块仅声明 groupId/artifactId，不写 version

子模块 POM（如 `buffer/pom.xml`、`codec-http/pom.xml` 等）通过继承 `netty-parent` 获得版本，通常只写 `<groupId>${project.groupId}</groupId>` 与 `<artifactId>netty-xxx</artifactId>`，不重复指定版本。

### 3.4 可选依赖与 scope 约定

- 大量第三方库标记 `<optional>true</optional>`（如 `jboss-marshalling`、`netty-tcnative-classes`、`conscrypt-openjdk-uber`、`zstd-jni`、`log4j-1.2-api`），表示它们是可选运行时依赖。
- 测试依赖统一使用 `<scope>test</scope>`。
- `provided` scope 用于编译期注解/桩（如 `org.jetbrains:annotations`、`org.jboss:jdk-misc`、`org.graalvm.nativeimage:svm`）。

### 3.5 平台相关依赖通过 Profile + os-maven-plugin 选择

- `kr.motd.maven:os-maven-plugin` 作为 extension 暴露 `${os.detected.classifier}`、`${os.detected.name}-${os.detected.arch}` 等属性。
- `boringssl` / `boringssl-linux-aarch64` / `boringssl-mac-aarch64` / `windows` 等 profile 切换 `tcnative.artifactId` 与 `tcnative.classifier`。
- `riscv64` profile 将 `corretto.classifier` 设为无效值以跳过原生加载。
- `boringssl-snapshot` profile 启用 `central-portal-snapshots` 仓库并设置 `tcnative.version=2.0.87.Final-SNAPSHOT`。

### 3.6 BOM 作为对外发布的依赖清单

`bom/pom.xml` 的 `<dependencyManagement>` 列出全部 `io.netty:*` 子模块以及 `netty-tcnative*` 的各平台 classifier，版本统一引用 `${project.version}` 或 `${tcnative.version}`，供下游项目 `import` 以获得一致的 Netty 依赖版本。

### 3.7 API 兼容性检查

根 `pom.xml` 集成 `revapi-maven-plugin`（`versionFormat=.*\.Final`），在 `check` 阶段执行 `api-check`，配合 `revapi.differences` 白名单逐项记录允许的 API 变更（含 justification 说明），构成依赖升级时的 API 回归门禁。

## 4. 约定与约束

- **版本单一来源**：所有第三方依赖版本集中在根 `pom.xml` 的 `<properties>` 与 `<dependencyManagement>` 中，子模块不得硬编码版本。
- **BOM 与父 POM 同步**：`bom/pom.xml` 中 `tcnative.version` 有注释明确要求与 `../pom.xml` 保持同步。
- **可选依赖标记**：非核心运行时依赖（SSL、压缩、编解码后端等）需标记 `<optional>true</optional>`。
- **平台分类器**：原生库依赖通过 `${os.detected.classifier}` 或 `${os.detected.name}-${os.detected.arch}` 动态选择，避免在跨平台构建时引入错误二进制。
- **快照仓库显式启用**：仅在 `boringssl-snapshot` profile 中启用 `central-portal-snapshots`，且该仓库 `releases.enabled=false`。
- **无 lockfile**：仓库不包含任何 Maven 依赖锁定文件（无 `*.lock`、无 `BOM` 之外的锁定机制），依赖解析完全依赖远程仓库与 POM 版本。
- **Java/Maven 最低版本强制**：`maven-enforcer-plugin` 的 `requireJavaVersion=[1.8.0,)` 与 `requireMavenVersion=[3.1.1,)` 在构建时强制执行。
- **CI 环境**：`docker/` 下包含多个 Dockerfile 与 docker-compose 文件，用于在不同 JDK/CentOS/Ubuntu 环境下验证依赖与原生库兼容性。

## 5. 小结

Netty 4.2 分支采用 **Maven 多模块 + 父 POM 集中版本管理 + BOM 对外发布** 的经典模式，没有使用 Gradle、Node/npm、Go modules 等其他语言生态的依赖管理方案；也没有 vendoring 策略或私有仓库（除 snapshot profile 外）。依赖更新通过修改根 `pom.xml` 的 `<properties>` 与 `<dependencyManagement>` 完成，并由 `revapi` 与 `enforcer` 插件辅助保证兼容性与环境约束。