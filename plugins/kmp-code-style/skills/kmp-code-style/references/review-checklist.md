# KMP 代码评审清单

评审时逐项检查，只报告实际发现的问题。

## 严重（必须修）

- [ ] `commonMain` 中导入了 `android.*` / `java.*` / `platform.*` 等平台 API
- [ ] 捕获 `Exception`/`Throwable` 后未重新抛出 `CancellationException`；用 `runCatching` 包裹 suspend 调用
- [ ] 使用 `GlobalScope`、生产代码中 `runBlocking`
- [ ] suspend 函数在主线程执行阻塞 IO（未切 Dispatcher）
- [ ] 对 Swift 暴露的 suspend 函数缺少 `@Throws`，异常会导致 iOS 崩溃
- [ ] 对外暴露 `MutableStateFlow` / `MutableList`
- [ ] `!!` 出现在生产代码
- [ ] `Context` / UIKit 对象被 common 层单例持有（内存泄漏）
- [ ] 日志打印 token、密码、个人信息；密钥硬编码
- [ ] 空 catch 块吞异常
- [ ] DTO / Entity 直接流入 UI 层；domain 依赖 data 实现或框架

## 建议

- [ ] 能用 interface + DI 的地方用了 `expect class`
- [ ] 可见性过宽（实现类未 `internal`）
- [ ] 硬编码 `Dispatchers.IO`，无法测试替换
- [ ] `_state.value = _state.value.copy()` 应改为 `update {}`
- [ ] 对密封类型的 `when` 写了 `else` 分支
- [ ] 公开 Composable 缺少 `modifier` 参数，或 modifier 应用多次
- [ ] Composable 参数使用不稳定集合（`List`）导致多余重组
- [ ] 硬编码文案、颜色、尺寸
- [ ] ViewModel 传入子 Composable；Screen 无法预览
- [ ] 版本号硬编码在 build.gradle.kts 而非 `libs.versions.toml`
- [ ] 通配符导入、超过 120 列、缺尾随逗号
- [ ] 新增业务逻辑缺少 commonTest 单测；测试使用 `delay` 等待
- [ ] 用裸 `String`/`Long` 表示 ID（建议 value class）
- [ ] `TODO` 未关联 issue
- [ ] feature 模块之间直接依赖

## 评审输出

```
### 严重（必须修）
- feature/order/src/commonMain/.../OrderRepositoryImpl.kt:58 — runCatching 包裹 suspend 调用会吞掉取消 → 改用 runSuspendCatching
### 建议
- ...
```
