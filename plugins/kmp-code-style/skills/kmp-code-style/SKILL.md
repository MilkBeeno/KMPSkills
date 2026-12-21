---
name: kmp-code-style
description: Kotlin Multiplatform (KMP / Compose Multiplatform) 项目代码规范。在 KMP 项目中编写、修改、重构或评审 Kotlin 代码时使用：包括 commonMain/androidMain/iosMain 源集划分、expect/actual、模块与分层结构、命名、协程与 Flow、Compose UI、Ktor/SQLDelight/Koin、测试、Swift 互操作，以及 "KMP 代码规范"、"kmp code style"、"检查 KMP 代码"、"review kotlin multiplatform"、"新建 KMP 模块" 等请求。
---

# KMP 代码规范

本 skill 定义 Kotlin Multiplatform 项目的统一编码规范。写代码时遵守，评审代码时据此给出问题清单。

## 使用方式

1. **先看项目现状**：读 `settings.gradle.kts`、`gradle/libs.versions.toml`、`build-logic/`（或 `buildSrc/`）、根目录 `.editorconfig` / `detekt.yml`。**项目已有约定优先于本规范**，冲突时遵从项目并在回复中指出差异。
2. **按任务加载对应参考文档**（只读需要的）：

| 任务涉及 | 读取 |
|---|---|
| 模块划分、源集、目录、Gradle | `references/project-structure.md` |
| 命名、格式、Kotlin 惯用法 | `references/kotlin-style.md` |
| expect/actual、平台代码、iOS/Swift 互操作 | `references/platform-code.md` |
| 协程、Flow、线程、状态管理 | `references/coroutines-flow.md` |
| Compose Multiplatform UI、ViewModel | `references/compose-ui.md` |
| 网络、数据库、DI、错误处理 | `references/data-layer.md` |
| 单元测试、测试替身 | `references/testing.md` |
| 代码评审 | `references/review-checklist.md` |

3. **落地工具配置**：项目缺少 lint 配置时，可从 `assets/` 拷贝 `.editorconfig`、`detekt.yml` 作为起点（先询问用户）。

## 核心原则（必须遵守）

1. **共享优先，平台例外**：业务逻辑、数据层、状态管理写在 `commonMain`；只有真正依赖平台 API 的代码才进 `androidMain`/`iosMain`。
2. **commonMain 零平台依赖**：不得出现 `android.*`、`java.*`（除非 jvm-only 源集）、`platform.*`、`NSObject` 等导入。时间用 `kotlinx-datetime`，IO 用 `kotlinx-io`/Okio，序列化用 `kotlinx.serialization`。
3. **优先接口 + DI，慎用 expect/actual**：expect/actual 只用于小而稳定的平台原语（如 `randomUUID()`、平台名、文件路径）；有状态或复杂能力用 `interface` 在 common 定义、平台实现通过 DI 注入。
4. **单向数据流**：UI → Intent/Event → ViewModel → `StateFlow<UiState>` → UI。UI 不直接调 Repository。
5. **主线程安全**：所有 `suspend` 函数必须 main-safe，内部用 `withContext(dispatchers.io)` 切换；Dispatcher 通过注入获得，禁止在业务代码里硬编码 `Dispatchers.IO`。
6. **不可变优先**：`val` > `var`，`data class` 字段只读，对外暴露 `List`/`StateFlow` 而非 `MutableList`/`MutableStateFlow`。
7. **显式错误模型**：跨层用 `Result`/密封类表达失败；禁止吞异常；不得 catch `CancellationException` 而不重新抛出。
8. **Swift 友好的公开 API**：iOS 会调用的 API 避免默认参数依赖、泛型嵌套过深、`sealed interface` 暴露原始 Flow；用 SKIE 或封装层处理（见 platform-code.md）。
9. **测试写在 commonTest**：业务逻辑测试默认放 `commonTest`，用 `kotlin.test` + `kotlinx-coroutines-test` + Turbine，用 Fake 而非 Mock。
10. **公开 API 显式**：库模块开启 `explicitApi()`，公开声明写明可见性和返回类型。

## 编写代码时

- 新增文件前确认放在哪个模块、哪个源集、哪一层（参照 project-structure.md 的决策表）。
- 遵循命名与格式规范，完成后若项目配置了 `ktlint`/`detekt`/`spotless`，运行对应 Gradle 任务（如 `./gradlew detekt ktlintCheck`）并修复。
- 改动 common 代码后，至少确保 `./gradlew :<module>:allTests` 或 `compileKotlinIosSimulatorArm64` + `testDebugUnitTest` 能通过。

## 评审代码时

按 `references/review-checklist.md` 逐项检查，输出格式：

```
### 严重（必须修）
- path/File.kt:42 — 问题描述 → 建议修改
### 建议
- ...
### 良好实践
- ...（可选，简短）
```

只报告真实问题，每条给出文件行号和可执行的修改建议。
