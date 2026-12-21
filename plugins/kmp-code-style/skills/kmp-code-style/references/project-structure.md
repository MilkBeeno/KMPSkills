# 项目结构与模块划分

## 推荐目录

```
root/
├── androidApp/                 # Android 壳工程（Application、MainActivity）
├── iosApp/                     # Xcode 工程（SwiftUI 入口）
├── desktopApp/ webApp/         # 可选
├── shared/                     # 对 iOS 导出的 umbrella 模块（只聚合，不写业务）
├── core/
│   ├── common/                 # 通用工具、Result、DispatcherProvider
│   ├── network/                # Ktor HttpClient 配置
│   ├── database/               # SQLDelight / Room KMP
│   ├── datastore/              # 偏好存储
│   ├── designsystem/           # 主题、通用 Compose 组件
│   └── testing/                # 测试工具、Fake、Rule
├── feature/
│   └── <feature>/              # 单个业务：data / domain / presentation
├── build-logic/convention/     # Gradle convention plugins
└── gradle/libs.versions.toml   # 版本目录（唯一版本来源）
```

## 源集规则

```
src/
├── commonMain/kotlin/<package>/
├── commonTest/kotlin/
├── androidMain/kotlin/
├── iosMain/kotlin/             # 所有 iOS target 共享（使用默认层级模板）
├── jvmMain/ / wasmJsMain/      # 按需
└── commonMain/composeResources/  # Compose 资源
```

- 使用 Kotlin 默认层级模板（`applyDefaultHierarchyTemplate()`，新版本默认开启），**不要**手写 `iosX64Main.dependsOn(iosMain)`。
- 只在 `iosMain` 写 iOS 代码，不要分散到 `iosArm64Main` 等具体 target，除非确有差异。
- 中间源集（如 `nonWebMain`、`jvmCommonMain`）只在 ≥2 个平台共享同一实现时引入。

## 代码放哪里（决策表）

| 代码 | 位置 |
|---|---|
| 实体、UseCase、Repository 接口、ViewModel、UiState | `commonMain` |
| Repository 实现（基于 Ktor/SQLDelight） | `commonMain` |
| SQLDelight Driver、Ktor Engine、Context 相关 | 平台源集，通过 DI 提供 |
| 平台能力（定位、相机、生物识别） | common 定义 interface，平台实现 |
| 屏幕级 Compose UI | `commonMain`（CMP）；纯原生 UI 则在各 App |
| Activity / AppDelegate / SwiftUI 入口 | 各 App 工程 |

## 分层（每个 feature 内）

```
feature/order/src/commonMain/kotlin/com/acme/feature/order/
├── data/
│   ├── remote/   OrderApi.kt, dto/OrderDto.kt
│   ├── local/    OrderDao / .sq
│   ├── mapper/   OrderMapper.kt          # Dto ↔ Domain
│   └── OrderRepositoryImpl.kt            # internal
├── domain/
│   ├── model/    Order.kt
│   ├── OrderRepository.kt                # interface
│   └── GetOrdersUseCase.kt
├── presentation/
│   ├── OrderListViewModel.kt
│   ├── OrderListUiState.kt
│   └── OrderListScreen.kt
└── di/OrderModule.kt
```

- 依赖方向：`presentation → domain ← data`；domain 不依赖 data、Ktor、SQLDelight、Compose。
- DTO 不得穿透到 presentation；UI 只消费 domain model 或 UiModel。
- feature 模块之间**不互相依赖**；共享内容下沉到 `core`，跳转通过导航路由/接口。
- 实现类默认 `internal`，只暴露接口和 DI module。

## 包名

`<反向域名>.<app>.<layer|feature>.<子包>`，全小写，不含下划线：`com.acme.shop.feature.order.data.remote`。

## Gradle

- 所有版本放 `libs.versions.toml`，build 脚本中**禁止**硬编码版本号。
- 公共配置（Kotlin targets、Android compileSdk、jvmToolchain、compose、detekt）抽到 `build-logic` convention plugin，如 `acme.kmp.library`、`acme.kmp.feature`、`acme.compose`。
- 使用 type-safe project accessors：`implementation(projects.core.network)`。
- iOS framework 只由 `shared` 模块导出（`export(projects.core.common)` 按需），设置 `isStatic = true` 与固定 `baseName`。
- 开启 `explicitApi()`（库模块）与 `allWarningsAsErrors`（CI）。
