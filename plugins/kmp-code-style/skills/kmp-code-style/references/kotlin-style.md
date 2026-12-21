# Kotlin 编码风格

基线：[Kotlin 官方编码约定](https://kotlinlang.org/docs/coding-conventions.html) + ktlint `ktlint_official`。以下为补充与强调。

## 格式

- 缩进 4 空格，行宽 **120**。
- 使用尾随逗号（参数、集合、when 分支多行时）。
- 禁止通配符导入（`import foo.*`），`kotlinx.coroutines.flow.*` 也不例外。
- 文件末尾留一个空行；连续空行最多 1 行。
- 一个文件一个顶层公开类，文件名与类名一致；只含扩展函数/顶层函数的文件用描述性名称，如 `StringExt.kt`、`FlowExt.kt`。
- 类成员顺序：属性 → init → 次构造 → 公开方法 → 内部/私有方法 → companion object。

## 命名

| 元素 | 规则 | 示例 |
|---|---|---|
| 类 / 接口 / object | PascalCase，名词 | `OrderRepository` |
| 接口实现 | `Default` / `Ktor` / `Sql` 等前缀描述实现方式，**不用** `Impl` 后缀（项目已统一用 Impl 则跟随） | `KtorOrderApi` |
| 函数 | camelCase，动词开头 | `loadOrders()` |
| 返回 Boolean | `is` / `has` / `can` / `should` | `isExpired` |
| 常量（`const val`、顶层/object 中不可变深度值） | UPPER_SNAKE_CASE | `MAX_RETRY` |
| 私有可变 backing 属性 | 下划线前缀 | `_uiState` |
| Composable（返回 Unit） | PascalCase 名词 | `OrderCard()` |
| Composable（返回值） | camelCase | `rememberOrderState()` |
| expect/actual 平台实现文件 | `<Name>.<platform>.kt` | `Platform.android.kt`、`Platform.ios.kt` |
| UseCase | 动词 + 名词 + `UseCase`，用 `operator fun invoke` | `GetOrdersUseCase` |
| ViewModel / UiState / Event | `<Screen>ViewModel` / `<Screen>UiState` / `<Screen>Event` | |
| DTO | `<Name>Dto`；数据库实体 `<Name>Entity` | |
| 测试 | 反引号描述行为 | `` `load orders emits error when network fails`() `` |

缩写按单词处理：`HttpUrl`、`userId`，不是 `HTTPURL`、`userID`。

## 惯用法

- **可见性最小化**：默认 `private`/`internal`，仅必要时 `public`。
- **不可变**：`val`、`List`、`Map`；构建集合用 `buildList {}`。
- **空安全**：禁止 `!!`（测试代码除外）；用 `?.`、`?:`、`requireNotNull(x) { "原因" }`、`checkNotNull`。
- **表达式体**：单表达式函数用 `=`；公开 API 显式写返回类型。
- **when**：对密封类/枚举使用穷尽 `when`，**不写** `else` 分支，让编译器检查新增分支。
- **作用域函数**：`let` 用于空检查/转换，`apply` 用于配置对象，`also` 用于副作用；不嵌套超过一层，不链式超过两个。
- **数据建模**：状态用 `sealed interface`；值对象用 `@JvmInline value class`（如 `OrderId`）；不要用裸 `String`/`Long` 表示 ID。
- **扩展函数**：只在语义贴合时使用；不给 `Any`、`String` 加业务含义的扩展。
- **字符串**：用模板 `"$a-$b"`，不用 `+` 拼接；多行用 `trimIndent()`。
- **魔法数字**：抽成命名常量或放入配置。
- **注释**：解释"为什么"，而不是"做什么"；公开 API 写 KDoc；`TODO` 必须带负责人或 issue：`// TODO(#123): ...`。
- **禁止**：`lateinit` 用于可以构造注入的依赖；`GlobalScope`；`object` 单例持有可变状态；`println` 日志（用 Kermit/Napier 等多平台日志库）。

## 序列化

- DTO 使用 `@Serializable`，字段名与后端不同时用 `@SerialName`，不改 Kotlin 命名风格。
- `Json` 实例全局唯一配置：`ignoreUnknownKeys = true`、`explicitNulls = false`、`coerceInputValues = true`（按需）。
- 可选字段给默认值；不要让 DTO 的可空性泄漏到 domain model，在 mapper 里处理。
