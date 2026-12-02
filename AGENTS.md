# AGENTS.md — 个人 AI 上下文配置中心（SSOT）

## 背景与目的
本仓库是用户跨多个 AI 编程工具（Antigravity、Cursor、Codex 等）的 **唯一配置原件库（Single Source of Truth）**。
目标是“一处维护、多端同步”，避免在各个软件的隐藏目录中重复配置或出现规则漂移。

- 给人类看的说明手册：`README.md`
- 给 AI 看的操作规范：本文件（`AGENTS.md`）

## 目录结构
- `rules/`：全局常驻通用规则（纯 Markdown）。
- `skills/`：跨工具通用技能，每个技能一个子目录，内含 `SKILL.md`。
- `templates/`：新建项目时复用的模板（如精简 `AGENTS.md`、`pyproject.toml`）。
- `sync.ps1`：将 `rules/` 和 `skills/` 映射或同步到各工具目录的脚本。

## 修改规范
1. **保持工具无关**：`rules/` 中的文件必须是纯 Markdown，严禁混入特定工具的 frontmatter（如 Cursor `.mdc` 头部）或专属斜杠命令。
2. **精简且具体**：常驻规则尽量简短；用明确约束 + 少量代码范例（Few-shot）消除不同模型的理解偏差，不写空洞形容词。
3. **软硬分离**：能交给 Linter（如 Ruff）检查的细节不重复写进文字规则。
4. **Skill 标准**：在 `skills/<name>/SKILL.md` 中必须包含 YAML frontmatter（至少含 `name` 与准确的 `description`）。

## 修改后的收尾
- 不要直接去修改各软件隐藏目录（`.gemini`、`.cursor`、`.codex`）里的副本。
- 修改原件后，检查软链接是否有效，或提示/执行 `sync.ps1` 完成多端同步。
