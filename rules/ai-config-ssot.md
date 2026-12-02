# 全局 AI 配置仓库（SSOT）

- 用户的跨工具全局规则与 Skill 唯一原件仓库位于 `~/ai-config`（Windows 下即 `%USERPROFILE%\ai-config`，Git 仓库）。
- 新增或修改任何全局规则、Skill、项目模板时，必须先阅读 `%USERPROFILE%\ai-config\AGENTS.md`，只修改原件库，严禁直接修改 `.cursor`、`.gemini`、`.codex` 下的副本。
- 修改原件后，运行 `%USERPROFILE%\ai-config\sync.ps1` 完成多端同步，并在 `%USERPROFILE%\ai-config` 内执行 `git commit` 留档。
