---
name: manage-ai-config
description: >-
  安全新增、修改或清理用户跨工具全局 AI 配置仓库（C:\Users\shubin\ai-config）中的 rules、skills、templates 与同步脚本，并自动完成多端同步、自测验证与 Git 存档。
  当用户说“帮我改全局规则”“加一个 Skill”“整理 ai-config”“/manage-ai-config”或需要修改任何跨软件 AI 配置时使用。
---

# 管理个人 AI 上下文配置中心（ai-config）

修改任何全局 Rules、Skills 或项目模板时，严格执行以下闭环流程：

## 执行步骤

1. **先读原件库规范**
   - 必须先阅读 `C:\Users\shubin\ai-config\AGENTS.md`，确认当前目录分工与同步机制。
   - **红线**：只修改 `C:\Users\shubin\ai-config\` 内的原件，严禁直接修改 `.cursor`、`.gemini`、`.codex` 下的生成副本。

2. **按标准编写内容**
   - **新增/修改 `rules/*.md`**：保持纯 Markdown、工具无关（严禁写 `.mdc` 头部或某软件专属命令）；内容精简具体，强格式类规则配简短代码示例（Few-shot）；能交给 Ruff 检查的机械格式不重复写入。
   - **新增/修改 `skills/<name>/SKILL.md`**：必须包含标准 YAML frontmatter（小写连字符 `name` 与清晰的触发条件 `description`），正文保持步骤化与克制。
   - 遵循定期做减法原则：若新规则与旧规则重叠，先建议合并或清理过时条目。

3. **多端同步**
   - 若改动了 `rules/` 或 `sync.ps1`，运行同步脚本：
     `powershell -NoProfile -ExecutionPolicy Bypass -File "C:\Users\shubin\ai-config\sync.ps1"`
   - 若仅改动 `skills/`，因 `.agents\skills`、`.cursor\skills`、`.gemini\config\plugins\ai-config\skills` 均已目录联接直连，改动实时生效。

4. **自测验证与 Git 存档（必须执行）**
   - 核查目标目录文件是否真实生成且联接有效（不靠猜）。
   - 在 `C:\Users\shubin\ai-config` 内执行 `git status -s`、`git add -A` 与 `git commit -m "<规范提交信息>"` 留档。
   - 如同步更新了 `README.md`，顺手同步覆盖桌面副本 `C:\Users\shubin\Desktop\AI编程上下文工程速查手册.md`。
