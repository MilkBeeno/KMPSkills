# Compose Multiplatform UI

## 屏幕结构：Route + Screen 分离

```kotlin
@Composable
fun OrderListRoute(
    onOrderClick: (OrderId) -> Unit,
    viewModel: OrderListViewModel = koinViewModel(),
) {
    val uiState by viewModel.uiState.collectAsStateWithLifecycle()
    OrderListScreen(
        uiState = uiState,
        onEvent = viewModel::onEvent,
        onOrderClick = onOrderClick,
    )
}

@Composable
internal fun OrderListScreen(
    uiState: OrderListUiState,
    onEvent: (OrderListEvent) -> Unit,
    onOrderClick: (OrderId) -> Unit,
    modifier: Modifier = Modifier,
) { ... }
```

- `Route` 负责取 ViewModel、收集状态、导航回调；`Screen` 无状态、可预览、可测试。
- 状态收集用 `collectAsStateWithLifecycle()`（lifecycle-runtime-compose 多平台版）。
- 不把 ViewModel 传入子 Composable。

## Composable 参数规范

顺序：必需参数 → `modifier: Modifier = Modifier` → 可选参数 → 尾随 `content` lambda。

- 每个发出 UI 的公开 Composable **必须**有 `modifier` 参数，且只应用到根布局一次。
- 回调命名 `onXxx`，用 `() -> Unit` / `(T) -> Unit`。
- 参数使用稳定类型：集合用 `kotlinx.collections.immutable` 的 `ImmutableList`，或给 UiState 标注 `@Immutable`/`@Stable`。
- 不在 Composable 中做 IO、不直接启动未受控协程；副作用用 `LaunchedEffect` / `rememberCoroutineScope`（仅响应事件）。
- 计算派生值用 `remember(key) {}` / `derivedStateOf`。

## UiState

```kotlin
@Immutable
data class OrderListUiState(
    val isLoading: Boolean = false,
    val orders: ImmutableList<OrderUiModel> = persistentListOf(),
    val error: UiText? = null,
)

sealed interface OrderListEvent {
    data object Refresh : OrderListEvent
    data class Delete(val id: OrderId) : OrderListEvent
}
```

- 互斥状态用 `sealed interface`（Loading / Success / Error）；可并存字段用 data class。
- UiState 中不放 `Throwable`、DTO、平台类型。

## ViewModel

- 使用 `androidx.lifecycle:lifecycle-viewmodel` 多平台版本，放 `commonMain`。
- 只暴露 `uiState: StateFlow` 和 `onEvent(event)`（或少量明确命名的方法）。
- 不持有 Context、Composable、导航控制器引用。

## 资源与主题

- 字符串、图片、字体放 `commonMain/composeResources`，通过 `Res.string.xxx` 访问；禁止硬编码用户可见文案。
- 资源命名 snake_case：`order_title`、`ic_arrow_back`。
- 颜色、字号、间距只从 `designsystem` 的主题 token 取（`AppTheme.colors.primary`、`Spacing.md`），不写 `Color(0xFF...)`、`16.dp` 魔法值。

## 预览

- 每个 Screen 级与可复用组件提供 `@Preview`，命名 `XxxPreview`，`private`，使用假数据。
