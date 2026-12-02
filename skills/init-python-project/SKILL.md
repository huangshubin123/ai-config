---
name: init-python-project
description: >-
  从个人配置中心 C:\Users\shubin\ai-config\templates\ 为新 Python 项目一键初始化 AGENTS.md、pyproject.toml（含中文适配 Ruff 规范）与 .vscode/settings.json，并自测验证 Ruff 可用。
  当用户说“初始化新项目”“给新项目配模板”“/init-python-project”或新建 Python 项目需要补齐规范时使用。
---

# 新 Python 项目一键初始化

按以下固定步骤为当前工作区初始化工程规范，严禁跳过自测环节：

## 执行步骤

1. **检查现状（留退路）**
   - 检查当前项目根目录是否已存在 `AGENTS.md`、`pyproject.toml`、`.vscode/settings.json`。
   - 若文件已存在，**禁止直接覆盖**；应以“增量合并”方式补齐缺失段落（如 `[tool.ruff]`），或在有冲突时先询问用户。

2. **落盘项目模板**
   - 参考 `C:\Users\shubin\ai-config\templates\AGENTS.md` 创建或补充项目根目录 `AGENTS.md`，将运行命令、测试命令与目录结构替换为当前项目真实信息。
   - 参考 `C:\Users\shubin\ai-config\templates\pyproject.toml` 创建或合入 `[project.optional-dependencies]`（`dev = ["ruff>=0.8.0"]`）及 `[tool.ruff]` 配置段（保留 `D400`、`D415` 忽略项以适配中文句号）。

3. **配置编辑器自动格式化**
   - 在 `.vscode/settings.json` 中补齐 `[python]` 的 Ruff 默认格式化与保存时自动整理导入配置，同时保留用户原有设置（如 `editor.fontSize`）。

4. **交付前自测验证（必须执行）**
   - 在终端运行 `python -m ruff --version` 确认 Ruff 可用（若未安装则告知用户并询问是否执行 `pip install ruff`）。
   - 在当前项目根目录运行 `python -m ruff check .`，如实汇报检查结果（通过或列出具体问题），不得未经验证直接宣布完成。
