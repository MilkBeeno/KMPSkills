# 数据层：网络、数据库、DI、错误处理

## 网络（Ktor）

- `HttpClient` 全局单例，由 `core/network` 统一创建；Engine 由平台提供（OkHttp / Darwin），common 中用 `HttpClient(engine)` 或 `HttpClient { }` 自动选择。
- 统一安装：`ContentNegotiation(json)`、`HttpTimeout`、`Logging`（仅 debug，过滤 Authorization 头）、`defaultRequest { url(baseUrl) }`、鉴权 `Auth { bearer { refreshTokens {...} } }`。
- 每个领域一个 Api 类，方法 `suspend`，返回 DTO；不在 Api 层做业务映射。
- `expectSuccess = true` 或统一响应校验，把 HTTP 错误转换为领域错误。
- 不在日志中打印 token、密码、个人信息。

## 数据库

- SQLDelight：`.sq` 文件按表划分，查询命名动词开头 `selectAll`、`insertOrReplace`；Driver 由平台注入。
- Room KMP：DAO 返回 `Flow` 或 suspend；Entity 与 domain model 分离。
- 迁移脚本必须随 schema 变更一起提交并有测试。

## Repository

- 接口在 domain，实现在 data，`internal class`。
- 负责：选择数据源、缓存策略（Offline-first：读本地 Flow，刷新写本地）、DTO/Entity → Domain 映射、异常转换。
- 返回 `Flow<T>`（观察）或 `suspend fun ...: Result<T>`（一次性操作）。

## 错误处理

```kotlin
sealed interface AppError {
    data object Network : AppError
    data object Unauthorized : AppError
    data class Server(val code: Int, val message: String?) : AppError
    data class Unknown(val cause: Throwable) : AppError
}
```

- 底层异常在 data 层转换为 `AppError`；presentation 层把 `AppError` 映射为 `UiText`。
- 选一种结果类型全项目统一：Kotlin `Result<T>` 或自定义 `Either`/`Outcome<T, AppError>`，不要混用。
- 禁止空 `catch {}`；至少记录日志并转换。

## 依赖注入（Koin 为例）

- 每个模块提供一个 `val xxxModule = module { ... }`，放在 `di/` 包。
- 平台差异用 `expect val platformModule: Module`，或在各 App 启动时传入平台模块。
- 优先构造函数注入；用 `singleOf(::KtorOrderApi) bind OrderApi::class`、`viewModelOf(::OrderListViewModel)`。
- 业务类中**不调用** `get()` / `inject()`（Service Locator），只在入口层（Route、Application）获取。
- 使用 kotlin-inject / Metro 等编译期 DI 时，遵循同样的"构造注入 + 接口绑定"原则。

## 配置与密钥

- 环境配置（baseUrl、开关）通过 BuildKonfig 或构建期生成注入，不硬编码。
- 密钥不进仓库；本地放 `local.properties`，CI 走环境变量。
