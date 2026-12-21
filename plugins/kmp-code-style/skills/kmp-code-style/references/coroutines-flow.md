# 协程与 Flow

## Dispatcher

```kotlin
// core/common
interface DispatcherProvider {
    val main: CoroutineDispatcher
    val io: CoroutineDispatcher
    val default: CoroutineDispatcher
}
```

- 业务代码注入 `DispatcherProvider`，不直接写 `Dispatchers.IO`（`Dispatchers.IO` 在 common 可用于 Kotlin ≥1.9 / coroutines ≥1.7，但仍需可测试替换）。
- **suspend 函数必须 main-safe**：调用方不需要关心线程；切换在最底层（Repository/DataSource）完成。
- Flow 切线程用 `flowOn(dispatchers.io)`，不在 `collect` 内 `withContext`。

## Scope

- 禁止 `GlobalScope`、`runBlocking`（测试和 main 函数除外）。
- ViewModel 用 `viewModelScope`；应用级长任务注入一个 `@ApplicationScope CoroutineScope`（`SupervisorJob() + dispatchers.default`）。
- 不在 Repository 中自建 `CoroutineScope(...)` 而不管理其生命周期。

## 异常与取消

- `catch (e: Exception)` 时必须重新抛出 `CancellationException`：

```kotlin
suspend fun <T> runSuspendCatching(block: suspend () -> T): Result<T> =
    try {
        Result.success(block())
    } catch (e: CancellationException) {
        throw e
    } catch (e: Exception) {
        Result.failure(e)
    }
```

- 不使用标准库 `runCatching` 包裹 suspend 调用（会吞掉取消）。
- 长循环中调用 `ensureActive()` / `yield()`。

## Flow

- 对外暴露：`StateFlow`（状态）、`SharedFlow`/`Channel.receiveAsFlow()`（一次性事件）、冷 `Flow`（数据流）。
- 可变类型私有：

```kotlin
private val _uiState = MutableStateFlow(OrderUiState())
val uiState: StateFlow<OrderUiState> = _uiState.asStateFlow()
```

- 更新状态用 `_uiState.update { it.copy(...) }`，不用 `value = value.copy()`（非原子）。
- 冷流转热流：`stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), initial)`。
- 组合多源用 `combine`；搜索类用 `debounce` + `distinctUntilChanged` + `flatMapLatest`。
- Flow 链中的错误用 `catch {}` 转为状态，放在可能出错的操作符之后。
- Repository 返回 `Flow<T>` 时，不在内部 `collect`。
- 一次性事件（Toast、导航）优先建模为 UiState 中的字段并由 UI 消费后回调清除；确需事件流用 `Channel(Channel.BUFFERED)`。
