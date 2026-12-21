# kmp-tools

Claude Code 插件市场，包含 `kmp-code-style`：Kotlin Multiplatform 项目代码规范 skill。

## 安装

> 私有仓库：需要先被加为协作者，并且本机 git 能访问该仓库（`git ls-remote https://github.com/MilkBeeno/KMPSkills.git` 能成功）。

```bash
claude plugin marketplace add MilkBeeno/KMPSkills
claude plugin install kmp-code-style@kmp-tools
```

或在 Claude Code 会话中：

```
/plugin marketplace add MilkBeeno/KMPSkills
/plugin install kmp-code-style@kmp-tools
```

## 更新

```bash
claude plugin marketplace update kmp-tools
claude plugin update kmp-code-style@kmp-tools
```

发布新版本时同时修改 `plugins/kmp-code-style/.claude-plugin/plugin.json` 和 `.claude-plugin/marketplace.json` 中的 `version`。
