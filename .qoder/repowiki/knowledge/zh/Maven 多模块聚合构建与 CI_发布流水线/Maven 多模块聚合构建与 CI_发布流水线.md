---
kind: build_system
name: Maven 多模块聚合构建与 CI/发布流水线
category: build_system
scope:
    - '**'
source_files:
    - pom.xml
    - bom/pom.xml
    - all/pom.xml
    - read-build.sh
    - run-example.sh
    - transport-native-unix-common/Makefile
    - docker/Dockerfile.centos7
    - .github/workflows/ci-build.yml
    - .github/workflows/ci-release-4.2.yml
    - .github/scripts/check_native_glibc_versions.sh
    - scripts/finish_release.sh
    - scripts/generate_docs.sh
    - scripts/list_staged_release.sh
    - dev-tools/src/main/resources/forbidden/signatures.txt
---

## 1. 构建系统总览

Netty 4.2 仓库是一个典型的 **Maven 聚合工程**，根 `pom.xml`（`netty-parent`）通过 `<parent>` 继承 `org.sonatype.oss:oss-parent:9`，统一管理全部子模块的版本、插件配置、依赖管理与发布元数据。所有 Java 源码以 `maven.compiler.source/target=1.8` 编译，并通过 `maven.compiler.release=8` 生成兼容字节码；JDK 9+ 的 profile 覆盖 `release` 属性并注入 `-Xadd-exports/--illegal-access=deny` 等 JVM 参数。

构建入口统一为 Maven Wrapper：`mvnw` / `mvnw.cmd` + `.mvn/wrapper/maven-wrapper.properties`，CI 与本地脚本均通过 `./mvnw` 调用。

## 2. 关键文件与位置

- 根 POM：`pom.xml`（`netty-parent`），定义 `<modules>`（约 60 个）、`<dependencyManagement>`、`<build><plugins>`、`<profiles>` 以及 `distributionManagement`。
- 版本与 BOM：`bom/pom.xml`（`netty-bom`，供下游使用）。
- 聚合包：`all/pom.xml`（`netty-all`，将所有运行时模块打包成一个 fat jar）。
- 开发辅助脚本：`read-build.sh`（仅编译纯 Java 模块，排除原生模块）、`run-example.sh`、`scripts/*.sh`（`finish_release.sh`、`generate_docs.sh`、`list_staged_release.sh`、`check_icla.sh`）。
- Docker 构建环境：`docker/Dockerfile.*`（CentOS 7/Alpine/Ubuntu/Cross-compile aarch64/riscv64）+ `docker/docker-compose*.yaml`。
- GitHub Actions：`.github/workflows/ci-build.yml`、`ci-pr.yml`、`ci-release-4.2.yml`、`ci-deploy.yml`、`ci-verify-load.yml`、`ci-verify-musl.yml`、`codeql-analysis.yml` 等。
- 原生库 Makefile：`transport-native-unix-common/Makefile`。
- 检查脚本：`.github/scripts/check_native_glibc_versions.sh`、`check_build_result.sh`、`local_staging_install_release.sh`、`local_staging_merge_release.sh`、`bundle_create.sh`、`bundle_upload.sh`、`release_rollback.sh`、`release_checkout_tag.sh`。

## 3. 架构与约定

### 3.1 模块化与 Profile 矩阵

根 POM 中按 JDK 版本声明了大量 `<profile id="javaXX">`（java9…java27），每个 profile 通过 `<activation><jdk>...</jdk></activation>` 自动激活，设置 `maven.compiler.release=8`、`argLine.java9`、`forbiddenapis.skip`、`skipOsgiTestsuite` 等属性。另有平台相关 profile：

- `graal`：检测 `${java.home}/bin/native-image` 存在时启用 GraalVM Native Image 测试套件。
- `windows`：强制使用 `netty-tcnative-boringssl-static` 且 `tcnative.classifier` 为空。
- `boringssl-linux-aarch64` / `boringssl-mac-aarch64`：aarch64 上只发布静态 tcnative。
- `riscv64`：将 `corretto.classifier` 置为 `linux-x86_64` 以便类加载成功但测试跳过。
- `fast`：默认关闭 checkstyle、revapi、xml、shade、tests、osgi、autobahn、http2、h3spec 等耗时步骤。
- `coverage`：启用 JaCoCo 覆盖率收集。
- `leak`：开启 `io.netty.leakDetectionLevel=paranoid`。
- `noPrintGC` / `noUnsafe` / `jdk23DenyUnsafe`：控制 JVM 参数。
- `aggregate`：执行 `maven-javadoc-plugin:aggregate` 与 `maven-jxr-plugin:aggregate`，输出到 `${project.build.directory}/api` 与 `site/xref`。
- `check-native-glibc-versions`：当环境变量 `NETTY_CHECK_NATIVE_GLIBC_VERSIONS=true` 时，在 `process-test-classes` 阶段调用 `.github/scripts/check_native_glibc_versions.sh` 校验原生库 glibc 版本。

### 3.2 插件体系

根 POM 的 `<build><plugins>` 集中注册以下核心插件（版本集中在 `<pluginManagement>` 或内联）：

- `maven-enforcer-plugin`：强制 JDK ≥ 1.8、Maven ≥ 3.1.1、`os.detected.arch` 必须匹配 `x86_64|aarch_64|riscv64|ppcle_64|s390_64|loongarch64`。
- `maven-compiler-plugin`：fork 编译、debug、optimize、showDeprecation/showWarnings，`source/target/release` 取自属性。
- `maven-checkstyle-plugin`：绑定 `validate` 阶段，使用 `netty-build-common` 中的 `io/netty/checkstyle.xml`，失败即报错；同时挂载 `nohttp-checkstyle` 检查非 Java 文件。
- `xml-maven-plugin`：校验所有 `pom.xml` 格式。
- `maven-surefire-plugin`：包含 `*Test*` 与 `*Benchmark*`，排除 `Abstract*` 与 `*TestUtil*`，`runOrder=random`，拼接 `${argLine.common} ${argLine.printGC} ${argLine.leak} ${argLine.coverage} ${argLine.noUnsafe} ${argLine.jni} ${argLine.java9} ${argLine.javaProperties}` 作为 JVM 参数。
- `maven-bundle-plugin`：始终生成 OSGi bundle，`Export-Package=${project.groupId}.*`，`Private-Package=!*`。
- `maven-source-plugin`：attach sources 与 test-jar。
- `maven-javadoc-plugin`：`failOnError=false`、`failOnWarnings=false`。
- `maven-release-plugin`：`tagNameFormat=netty-@{project.version}`，`autoVersionSubmodules=true`，arguments 固定为 `-P restricted-release,sonatype-oss-release,full`。
- `maven-antrun-plugin`：在 `initialize` 阶段通过 ant-contrib 读取 git log/status，生成 `${project.build.outputDirectory}/META-INF/${project.groupId}.versions.properties`（含 version/buildDate/commitDate/shortCommitHash/longCommitHash/repoStatus）。
- `central-publishing-maven-plugin`：默认 `skipPublishing=true`，排除 testsuite-* 模块。
- `nexus-staging-maven-plugin`：指向 Central Portal Snapshots。
- `forbiddenapis`：在 `compile` 与 `test-compile` 阶段分别执行，签名文件来自 `${netty.dev.tools.directory}/forbidden/signatures.txt`，支持 `**.SuppressForbidden` 注解抑制。
- `module-info`（io.github.dmlloyd.module-info）：在 `process-classes` 阶段生成 `META-INF/versions/11/module-info.class`。
- `hawtjni-maven-plugin`：用于 native 模块的 JNI 打包。
- `flatten-maven-plugin`：生成 flattened pom。

### 3.3 原生库与跨平台

- `transport-native-unix-common` 提供 `Makefile`，由 `hawtjni-maven-plugin` 驱动编译 C 代码。
- `codec-native-quic`、`transport-native-epoll`、`transport-native-kqueue`、`transport-native-io_uring`、`resolver-dns-native-macos` 等模块依赖平台工具链（gcc/autoconf/libtool/ninja/go/cmake/clang）。`read-build.sh` 显式排除这些模块，仅安装纯 Java 模块。
- `docker/Dockerfile.centos7` 预装 devtoolset-11 gcc、patchelf、OpenSSL 3.x 源码编译产物、SDKMAN!、Rustup/Rust 1.100.0，并设置 `ENV NETTY_CHECK_NATIVE_GLIBC_VERSIONS=true`。
- `docker/docker-compose*.yaml` 组合多个 Dockerfile 以支持 x86_64/aarch64/riscv64 交叉编译。

### 3.4 依赖管理策略

- 所有第三方依赖版本集中在根 POM 的 `<dependencyManagement>` 中，包括 JUnit 5、AssertJ、Mockito、Logback、SLF4J、Bouncy Castle（通过 `bc-jdk18on-bom`）、jctools、protobuf、brotli4j（按平台 classifier 声明 native 变体）、Conscrypt、AmazonCorrettoCryptoProvider 等。
- `tcnative.artifactId` 与 `tcnative.version` 通过 profile 切换（默认 `netty-tcnative`，`boringssl*` profile 改为 `netty-tcnative-boringssl-static`）。
- `multiReleaseJar=true`，JAR 的 `Multi-Release` manifest 条目由 `maven-jar-plugin` 写入。

## 4. CI 与发布流程

### 4.1 常规构建（`ci-build.yml`）

- 触发条件：push 到 `4.2` 分支、每周一 01:30 cron、手动 `workflow_dispatch`。
- 矩阵：`linux-x86_64-java11` 与 `linux-x86_64-java11-boringssl-snapshot`，均通过 `docker compose build` + `docker compose run build` 在容器内执行。
- 缓存：`~/.m2/repository` 按 `hashFiles('**/pom.xml')` 缓存；Docker Buildx 配合 `COMPOSE_BAKE=true` 将镜像缓存推送到 ghcr.io。
- 失败后上传 `target/surefire-reports/` 与 `hs_err*.log`。

### 4.2 发布流程（`ci-release-4.2.yml`）

- 仅 `workflow_dispatch` 触发，分阶段：
  1. `prepare-release`：在 `ubuntu-22.04` 上使用 Zulu JDK 11 执行 `./mvnw release:prepare -DpreparationGoals=clean -DskipTests=true -DskipH3Spec=true`，然后 `checkout tag` 并上传 workspace artifact。
  2. `stage-release-linux`：矩阵 `linux-x86_64-java11` / `linux-aarch64` / `linux-riscv64`，通过对应 `docker-compose*.yaml` 的 `stage-release` / `cross-compile-*-stage-release` 目标构建并 staging 到 `~/local-staging`。
  3. `stage-release-macos`：`macos-15-intel` 与 `macos-15`，通过 `brew bundle` 安装依赖后执行 `./mvnw clean javadoc:jar package gpg:sign org.sonatype.central:central-publishing-maven-plugin:publish -DskipPublishing=true ...`。
  4. `stage-release-windows`：`windows-2022`，安装 Rust 1.100.0、MSBuild、ninja、nasm，执行 `./mvnw.cmd ... gpg:sign central-publishing-maven-plugin:publish`。
  5. `deploy-staged-release`：下载所有 matrix 的 staging 目录，用 `local_staging_install_release.sh` 合并到本地 m2，再单独构建 `codec-http3` 与 `all`，最后 `local_staging_merge_release.sh` 合并、`bundle_create.sh` 打包、`bundle_upload.sh` 上传至 Maven Central。
- 任一阶段失败均执行 `release_rollback.sh` 回滚。

### 4.3 快照与部署

- `distributionManagement.snapshotRepository` 指向 `https://central.sonatype.com/repository/maven-snapshots/`。
- `boringssl-snapshot` profile 额外引入 `central-portal-snapshots` 仓库以拉取 `netty-tcnative-boringssl-static:2.0.87.Final-SNAPSHOT`。

## 5. 约定与约束（描述性）

- 源码编码：`UTF-8`（`project.build.sourceEncoding`）。
- 编译目标：Java 8 字节码（`maven.compiler.source/target=1.8` + `release=8`）。
- 测试命名：`*Test*.java` 与 `*Benchmark*.java` 被 Surefire 自动发现，`Abstract*` 与 `*TestUtil*` 被排除。
- 测试随机顺序：`runOrder=random`。
- 禁止 API 检查：`forbiddenapis` 在 `compile` 与 `test-compile` 阶段运行，签名文件位于 `dev-tools/src/main/resources/forbidden/signatures.txt`，可用 `**.SuppressForbidden` 抑制。
- Checkstyle 与 XML 格式校验绑定 `validate` 阶段，失败即中断构建。
- 原生库 glibc 版本检查：仅在 `env.NETTY_CHECK_NATIVE_GLIBC_VERSIONS=true` 时激活，由 `check-native-glibc-versions` profile 在 `process-test-classes` 阶段执行。
- 发布标签格式：`netty-@{project.version}`，由 `maven-release-plugin` 的 `tagNameFormat` 决定。
- 多平台构建：通过 `docker-compose*.yaml` 组合不同 Dockerfile 实现 x86_64/aarch64/riscv64 交叉编译；`os.detected.arch` 被 enforcer 限制为 `x86_64|aarch_64|riscv64|ppcle_64|s390_64|loongarch64`。
- 并发构建注意：`read-build.sh` 注释指出 `transport-classes-epoll` / `kqueue` 在并行构建（`-T`）下会与 module-info 插件发生打包竞态，因此该脚本串行构建。
- 文档聚合：`aggregate` profile 通过 `skippedModules` 列表排除 all/bom/testsuite/microbench/dev-tools/stub 等模块，仅对核心运行时生成聚合 Javadoc 与 Xref。

## 6. 关键路径速查

| 关注点 | 路径 |
|---|---|
| 根聚合 POM | `pom.xml` |
| BOM | `bom/pom.xml` |
| 聚合包 | `all/pom.xml` |
| 本地阅读构建脚本 | `read-build.sh` |
| 示例运行脚本 | `run-example.sh` |
| 原生库 Makefile | `transport-native-unix-common/Makefile` |
| CentOS 7 构建镜像 | `docker/Dockerfile.centos7` |
| 构建 CI | `.github/workflows/ci-build.yml` |
| 4.2 发布 CI | `.github/workflows/ci-release-4.2.yml` |
| glibc 检查脚本 | `.github/scripts/check_native_glibc_versions.sh` |
| 发布辅助脚本 | `scripts/finish_release.sh`, `scripts/generate_docs.sh`, `scripts/list_staged_release.sh` |
| forbidden API 签名 | `dev-tools/src/main/resources/forbidden/signatures.txt` |
