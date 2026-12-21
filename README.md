# KMPSkills

Kotlin Multiplatform 项目代码规范 skill：`kmp-code-style`。

内容涵盖项目结构与源集划分、命名与格式、expect/actual 与 Swift 互操作、协程与 Flow、Compose Multiplatform UI、数据层（Ktor / SQLDelight / Koin）、测试和代码评审清单，并附 `.editorconfig`、`detekt.yml` 模板。

skill 本体在 [`plugins/kmp-code-style/skills/kmp-code-style/`](plugins/kmp-code-style/skills/kmp-code-style/)，符合通用的 Agent Skills 格式（一个目录 + `SKILL.md`），因此除 Claude Code 外，也能用于其他支持 SKILL.md 的 AI 编码工具。

> **私有仓库**：安装前需要被加为仓库协作者，并确认本机 git 能访问：
>
> ```bash
> git ls-remote https://github.com/MilkBeeno/KMPSkills.git
> ```

---

## 1. Claude Code（推荐：插件方式，macOS / Linux / Windows 通用）

终端执行：

```bash
claude plugin marketplace add MilkBeeno/KMPSkills
claude plugin install kmp-code-style@kmp-tools
```

或在 Claude Code 会话中：

```
/plugin marketplace add MilkBeeno/KMPSkills
/plugin install kmp-code-style@kmp-tools
```

更新：

```bash
claude plugin marketplace update kmp-tools
claude plugin update kmp-code-style@kmp-tools
```

卸载：

```bash
claude plugin uninstall kmp-code-style@kmp-tools
claude plugin marketplace remove kmp-tools
```

> 市场名是 `kmp-tools`（与仓库名不同），所以安装命令写 `@kmp-tools`。
> 安装后重启 Claude Code 会话生效。

---

## 2. 手动复制 skill 目录（任意工具通用）

先把仓库拉到临时目录，再把 skill 目录复制到目标工具的 skills 目录。

**macOS / Linux**

```bash
git clone --depth 1 https://github.com/MilkBeeno/KMPSkills.git /tmp/KMPSkills
SKILL_SRC=/tmp/KMPSkills/plugins/kmp-code-style/skills/kmp-code-style

# 把 <目标目录> 换成下表中的路径
mkdir -p <目标目录>
cp -R "$SKILL_SRC" <目标目录>/
rm -rf /tmp/KMPSkills
```

**Windows（PowerShell）**

```powershell
git clone --depth 1 https://github.com/MilkBeeno/KMPSkills.git "$env:TEMP\KMPSkills"
$SkillSrc = "$env:TEMP\KMPSkills\plugins\kmp-code-style\skills\kmp-code-style"

# 把 <目标目录> 换成下表中的路径，~ 写作 $HOME
New-Item -ItemType Directory -Force -Path "<目标目录>" | Out-Null
Copy-Item -Recurse -Force $SkillSrc "<目标目录>\"
Remove-Item -Recurse -Force "$env:TEMP\KMPSkills"
```

### 各工具的 skills 目录

| 工具 | 个人级（所有项目可用） | 项目级（放进 KMP 仓库，团队共享） |
|---|---|---|
| Claude Code | `~/.claude/skills/` | `.claude/skills/` |
| OpenAI Codex | `~/.codex/skills/` | `.agents/skills/` |
| Cursor | `~/.cursor/skills/` | `.cursor/skills/` |
| GitHub Copilot | `~/.copilot/skills/` | `.github/skills/` |
| Gemini CLI | `~/.gemini/skills/` | `.gemini/skills/` |

- `~` 是用户主目录：macOS/Linux 为 `/Users/<你>` 或 `/home/<你>`，Windows 为 `C:\Users\<你>`。
- 项目级路径相对于 KMP 项目根目录；放进去后提交到 git，团队成员拉代码即可使用，无需各自安装。
- Codex、Cursor、Gemini CLI 等较新版本也会读取通用目录 `.agents/skills/`；不确定时放这里。
- 各工具的目录约定仍在演进，**以对应工具的官方文档为准**。

复制完成后，目标目录下应是：

```
<目标目录>/kmp-code-style/
├── SKILL.md
├── references/
└── assets/
```

**更新**：重新执行上面的复制命令覆盖即可。**卸载**：删除 `<目标目录>/kmp-code-style`。

---

## 3. 不支持 SKILL.md 的工具

把 `SKILL.md` 和需要的 `references/*.md` 内容合并，放进该工具的规则文件，例如：

- 通用：项目根目录 `AGENTS.md`
- Cursor 旧版：`.cursor/rules/kmp-code-style.mdc`
- Copilot：`.github/copilot-instructions.md`
- Windsurf：`.windsurf/rules/`

---

## 使用

在 KMP 项目中编写、重构或评审 Kotlin 代码时，工具会自动加载这个 skill。也可以直接说：

- "按 KMP 规范检查这个模块"
- "新建一个 order feature 模块，遵守 KMP 代码规范"
- "review 这次改动的 Kotlin 代码"

---

## 维护者：发布新版本

1. 修改 `plugins/kmp-code-style/skills/kmp-code-style/` 下的内容。
2. 同步修改 `plugins/kmp-code-style/.claude-plugin/plugin.json` 与 `.claude-plugin/marketplace.json` 中的 `version`。
3. 提交并推送，然后打标签：

```bash
git push
claude plugin tag plugins/kmp-code-style --push
```
