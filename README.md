# kmp-tools

Claude Code 插件市场，包含 `kmp-code-style`：Kotlin Multiplatform 项目代码规范 skill。

## 安装

```bash
claude plugin marketplace add <本仓库 git 地址>
claude plugin install kmp-code-style@kmp-tools
```

或在 Claude Code 会话中：

```
/plugin marketplace add <本仓库 git 地址>
/plugin install kmp-code-style@kmp-tools
```

## 更新

```bash
claude plugin marketplace update kmp-tools
claude plugin update kmp-code-style@kmp-tools
```

发布新版本时同时修改 `plugins/kmp-code-style/.claude-plugin/plugin.json` 和 `.claude-plugin/marketplace.json` 中的 `version`。
