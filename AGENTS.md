# AGENTS.md — 个人 AI 上下文配置中心（SSOT）

## 1. 背景与配合方式
- 本仓库（`C:\Users\shubin\ai-config`）是用户跨 Antigravity、Cursor、Codex 的 **唯一配置原件库（Single Source of Truth）**，由 Git 进行版本管理。
- 用户正在从非科班转码进阶，注重工程规范与可迁移性。协助修改配置时，**简明解释原因**，坚持“宁少勿多、定期做减法”，不堆砌冗长提示词。
- 给人类阅读的日常使用手册：`README.md`。

## 2. 目录分工与当前同步机制
- `rules/`：全局常驻通用规则（纯 Markdown）。
  - Antigravity：`sync.ps1` 自动打包到本地插件 `C:\Users\shubin\.gemini\config\plugins\ai-config\rules\AGENTS.md`（合并全部规则）。
  - Cursor：`sync.ps1` 自动加 `.mdc` 头部并生成到 `C:\Users\shubin\.cursor\rules\`。
  - Codex：`sync.ps1` 自动合并写入 `C:\Users\shubin\.codex\AGENTS.md`。
- `skills/`：跨工具通用技能（每个技能一个子目录，内含 `SKILL.md`）。
  - `.agents\skills`（Antigravity 与 Codex 自动读取）与 `.cursor\skills`（Cursor 读取）均已通过 **目录联接（Junction）** 直连本目录，改动实时生效。不要在 Antigravity 插件目录内重复联接 `skills`，以免界面显示两份。
- `templates/`：新建项目时复制复用的项目级模板（`AGENTS.md`、`pyproject.toml`）。
- `sync.ps1`：一键同步脚本（无需管理员权限，可重复执行）。

## 3. 修改红线与写作标准
1. **只改原件**：严禁直接修改 `.cursor`、`.gemini`、`.codex` 下的副本或联接目标。
2. **工具无关**：`rules/*.md` 必须是纯 Markdown，严禁写入 Cursor 专属 frontmatter（如 `alwaysApply: true`）或某软件专属命令。
3. **具体 + 范例**：用明确约束和简短代码示例（Few-shot）消除不同模型的理解偏差，不写空洞形容词。
4. **软硬分离**：能交给 Linter（如 Ruff）检查的格式细节，不重复写进文字规则。
5. **Skill 规范**：`skills/<name>/SKILL.md` 必须带 YAML frontmatter，至少包含 `name` 和清晰的 `description`。

## 4. 每次改完后的必做收尾（自动化闭环）
修改或新增 `rules/` 或 `skills/` 后，按顺序执行：
1. 若改动了 `rules/`（或同步逻辑），执行同步脚本：
   `powershell -NoProfile -ExecutionPolicy Bypass -File "C:\Users\shubin\ai-config\sync.ps1"`
2. 在 `C:\Users\shubin\ai-config` 内执行 `git status` 检查变更，并用清晰的信息提交 Git（`git add -A` + `git commit -m "..."`），防止误删丢失。
