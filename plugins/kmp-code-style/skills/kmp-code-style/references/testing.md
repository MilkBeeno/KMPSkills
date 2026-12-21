# 测试规范

## 工具

- `kotlin.test`（断言与注解，多平台）
- `kotlinx-coroutines-test`（`runTest`、`StandardTestDispatcher`）
- [Turbine](https://github.com/cashapp/turbine)（Flow 测试）
- 可选：`assertk` / Kotest assertions、Ktor `MockEngine`、SQLDelight 内存 Driver
- Mock 框架：多平台下首选手写 **Fake**；必要时用 Mokkery。不要在 commonTest 引入 MockK（仅 JVM）。

## 放置

| 测试 | 位置 |
|---|---|
| UseCase、ViewModel、Repository、Mapper | `commonTest` |
| 平台 actual 实现 | `androidUnitTest` / `iosTest` |
| Compose UI | `commonTest`（`runComposeUiTest`）或 `androidInstrumentedTest` |
| Fake / 测试工具共享 | `core/testing` 模块 |

## 写法

```kotlin
class OrderListViewModelTest {
    private val repository = FakeOrderRepository()
    private val dispatcher = StandardTestDispatcher()

    @BeforeTest fun setUp() = Dispatchers.setMain(dispatcher)
    @AfterTest fun tearDown() = Dispatchers.resetMain()

    @Test
    fun `refresh emits orders when repository succeeds`() = runTest(dispatcher) {
        repository.orders = listOf(order(id = "1"))
        val viewModel = OrderListViewModel(repository)

        viewModel.uiState.test {
            assertEquals(OrderListUiState(), awaitItem())
            viewModel.onEvent(OrderListEvent.Refresh)
            assertTrue(awaitItem().isLoading)
            assertEquals(1, awaitItem().orders.size)
        }
    }
}
```

- 结构 Given / When / Then，每个测试只验证一个行为。
- 测试名用反引号自然语言（iOS/Native target 不支持含空格的函数名时，改用 `snake_case` 命名或仅在 JVM 源集用反引号——以项目当前 target 能编译为准）。
- 测试数据用工厂函数 `order(id = ..., ...)` 提供默认值，不在每个测试重复构造。
- 不使用 `delay` / `Thread.sleep` 等待；用 `advanceUntilIdle()`、Turbine。
- 网络层用 Ktor `MockEngine` 验证请求路径、参数与解析。

## 覆盖要求

- 新增 UseCase / ViewModel / Mapper 必须带单测。
- Bug 修复先写复现测试。
- CI 运行 `./gradlew allTests`（或按 target 的 `jvmTest`、`iosSimulatorArm64Test`）。
