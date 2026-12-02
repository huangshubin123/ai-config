# AGENTS.md — 项目级 AI 协作规范

> 本文件仅放**当前项目特有**的命令、目录边界与避坑点；通用编码规范已由全局 `ai-config` 提供。

## 常用命令
- 运行项目：`python main.py`（按本项目实际入口修改）
- 代码与 docstring 检查：`python -m ruff check .`
- 自动格式化：`python -m ruff format .`
- 运行测试：`pytest`

## 目录与架构边界
- `src/`（或核心模块目录）：放核心业务逻辑。
- `tests/`：放单元测试。
- （按本项目实际情况补充关键模块说明与禁止修改的文件）

## 交付前自检
- 修改 Python 代码后，先运行 `python -m ruff check .` 确认无语法、导入和 docstring 规范报错。
- 若项目已有测试，先运行 `pytest` 确认全部通过再汇报完成。
