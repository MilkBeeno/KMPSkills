# 平台代码与 iOS 互操作

## 选择方式

| 场景 | 方式 |
|---|---|
| 无状态、签名稳定的小函数/常量 | `expect fun` / `expect val` |
| 需要平台对象（Context、UIViewController）、有状态、需要替换为 Fake | `interface` + DI 注入平台实现 |
| 只是第三方库差异 | 优先选用多平台库，不自己包装 |
| 平台类型别名（如 `Parcelable`） | `expect`/`actual typealias`，并加注释说明原因 |

```kotlin
// commonMain — 推荐：接口 + DI
interface ClipboardService {
    fun copy(text: String)
}

// androidMain
internal class AndroidClipboardService(private val context: Context) : ClipboardService { ... }

// iosMain
internal class IosClipboardService : ClipboardService {
    override fun copy(text: String) { UIPasteboard.generalPasteboard.string = text }
}
```

```kotlin
// commonMain — 可接受：小型 expect
expect fun randomUuid(): String

// Uuid.android.kt
actual fun randomUuid(): String = java.util.UUID.randomUUID().toString()

// Uuid.ios.kt
actual fun randomUuid(): String = NSUUID().UUIDString()
```

## expect/actual 规则

- `expect class` 仍为 Beta，尽量避免；必须用时加 `@Suppress("EXPECT_ACTUAL_CLASSES_ARE_IN_BETA")` 或编译参数 `-Xexpect-actual-classes`，并写明原因。
- actual 文件命名 `<Name>.<platform>.kt`，与 expect 同包。
- actual 实现保持薄：只做平台调用转换，不写业务逻辑。
- 不要在 common 中用 `expect` 声明一整个 Repository/Manager。

## iOS / Swift 互操作

- **对 Swift 公开的 API 放在 `shared` 模块**，用一层 Facade 包装，其余模块 `internal`。
- **Flow**：Swift 不能直接安全收集 Kotlin Flow。使用 [SKIE](https://skie.touchlab.co/)（推荐，自动转 AsyncSequence、sealed → enum、suspend → async）或 KMP-NativeCoroutines；不要手写 callback 封装每个 Flow。
- **suspend 函数**：Swift 端为 async/completionHandler，异常只有声明了 `@Throws(...)` 的才会传递，否则直接崩溃。对 Swift 暴露的 suspend 函数**必须**加 `@Throws(Exception::class)` 或内部捕获转换为结果类型。
- **默认参数**：Swift 看不到 Kotlin 默认参数（不用 SKIE 时），对 iOS 公开的函数提供完整重载或配置对象。
- **命名冲突**：使用 `@ObjCName("Name", swiftName = "Name")` 规范导出名；避免与 Foundation 冲突的类名（如 `Data`、`Error`、`Result`）。
- **泛型**：接口泛型在 ObjC 中被擦除；对外 API 用具体类型。
- **iOS 内存**：使用新内存模型（默认），无需 `freeze`；仍需注意 Kotlin 对象被 Swift 闭包持有导致循环引用，回调中用 `[weak self]`。
- **线程**：iOS 主线程 Dispatcher 为 `Dispatchers.Main`；Swift 回调 UI 前确认在主线程。

## Android 侧

- `Context` 只通过 DI 在 androidMain 注入，绝不放入 commonMain 的全局单例。
- Android 专有生命周期逻辑（权限、Activity Result）留在 Android 层或通过 interface 暴露。
