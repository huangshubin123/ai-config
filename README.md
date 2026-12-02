# AI 编程上下文工程（Context Engineering）实战速查手册与配置模板

> [!TIP]
> 这是一个 **Windows 免管理员权限、零第三方依赖、跨 Antigravity / Cursor / Codex 的个人 AI 上下文配置中心（SSOT）**，内含全套通用规则、按需技能（Skills）、中文适配 Ruff 项目模板与一键同步脚本。

## ⚡ 30 秒快速上手（给克隆本仓库的朋友）

```powershell
# 1. 克隆到你的用户主目录
git clone https://github.com/huangshubin123/ai-config.git "$env:USERPROFILE\ai-config"

# 2. 一键同步到 Antigravity、Cursor、Codex（无需管理员权限）
powershell -NoProfile -ExecutionPolicy Bypass -File "$env:USERPROFILE\ai-config\sync.ps1"
```

> 同步完成后，重启或新开对话即可在各软件里直接生效；按需删改 `rules/` 与 `skills/` 里的内容，打造成你自己的个人配置库！

---

## 零、日常怎么用？（3 个最高频场景，照着做就行）

配置打通后，平时几乎不用自己折腾命令：

1. **想新增或修改一条全局规则 / Skill**
   - 直接在**任意软件、任意新对话**里喊 `/manage-ai-config`（或说“帮我把这条习惯加进全局规则”）。
   - AI 会自动按标准修改 `%USERPROFILE%\ai-config\` 原件 → 跑 `sync.ps1` 同步三端 → 自测验证 → `git commit` 存档。
2. **新开一个 Python 代码项目时**
   - 打开新项目文件夹后，直接喊 `/init-python-project`（或说“帮我初始化这个新项目”）。
   - AI 会自动把 `templates\` 里的 `AGENTS.md` 和 `pyproject.toml`（Ruff 配置）落盘并配好编辑器格式化，最后自己跑 `python -m ruff check .` 验证通过。
3. **手滑误删或改乱了怎么办**
   - 本目录已经是 Git 仓库！直接对 AI 说“帮我把 `ai-config` 用 Git 恢复到上一版”，1 秒钟就能时光倒流。

---

## 一、核心心法（4 句话记住全部）

1. **上下文是稀缺预算**：常驻规则越短越好，只放 AI 每次必须知道的“铁律”。
2. **源头只维护一份（SSOT）**：所有通用规则和 Skill 只在一个地方修改，再同步/链接给 Antigravity、Cursor、Codex，绝不手动复制多份。
3. **规矩与流程分离**：日常习惯放 **Rules**（常驻），多步骤专项任务放 **Skill**（按需加载）。
4. **软引导 + 硬兜底**：自然语言规则负责引导方向，**Linter / 测试 / Hook** 负责确定性把关，不赌 AI 的记性。

---

## 二、全景架构图

```mermaid
flowchart TD
    subgraph S1["1. 唯一原件仓库（只改这里）"]
        Repo["个人配置仓库：ai-config"]
        GlobalRule["全局通用规则（如 Python docstring 规范）"]
        SkillsPool["通用 Skill 库（如 english-learning）"]
        Repo --> GlobalRule
        Repo --> SkillsPool
    end

    subgraph S2["2. 自动分发 / 软链接（一处修改，三端生效）"]
        AGY["Antigravity（.gemini 目录）"]
        Codex["Codex（.codex 目录）"]
        Cursor["Cursor（.cursor 目录）"]
    end

    GlobalRule -->|"同步或链接"| AGY
    GlobalRule -->|"同步或链接"| Codex
    GlobalRule -->|"同步或链接"| Cursor
    SkillsPool -->|"同步或链接"| AGY
    SkillsPool -->|"同步或链接"| Codex
    SkillsPool -->|"同步或链接"| Cursor

    subgraph S3["3. 进入项目干活时的三道关卡"]
        Always["第一关：常驻层（全局规则 + 项目 AGENTS.md）"]
        OnDemand["第二关：按需层（匹配任务时才加载 SKILL.md）"]
        Linter["第三关：兜底层（Ruff / Linter 自动检查报错）"]
        Always -->|"开始写代码"| OnDemand
        OnDemand -->|"代码写完后"| Linter
        Linter -->|"不合规打回让 AI 重改"| Always
    end

    AGY --> Always
    Codex --> Always
    Cursor --> Always
```

---

## 三、四层结构怎么分？（什么东西该放哪）

| 层级            | 文件 / 工具                                   | 加载时机         | 应该放什么                                         | 绝对不要放什么             |
| :------------ | :---------------------------------------- | :----------- | :-------------------------------------------- | :------------------ |
| **1. 全局规则层**  | 个人全局 `AGENTS.md` / 全局规则                   | 每次对话自动加载     | 你的个人编码习惯（如中文注释、Google Style docstring、解释规范原因） | 某个具体项目的命令、某门语言的冷门细节 |
| **2. 项目规则层**  | 项目根目录 `AGENTS.md`（或子目录 `AGENTS.md`）       | 在该项目中对话时自动加载 | 启动/测试命令、项目架构边界、目录约定、容易踩的坑（建议 **< 200 行**）     | 大段 API 文档、历史修改流水账   |
| **3. 按需技能层**  | `技能名/SKILL.md`                            | 仅在任务匹配时加载全文  | 多步骤固定工作流（如代码评审清单、数据库迁移、API 文档生成）              | 每天每次都要遵守的全局小规则      |
| **4. 确定性兜底层** | `pyproject.toml`（Ruff）/ pre-commit / Hook | 写完代码或提交时自动运行 | 格式检查、docstring 合规检查（`select = ["D"]`）、单元测试    | 需要主观判断的业务逻辑         |

> [!IMPORTANT]
> **判断口诀**：
> - “每次写代码都要注意吗？” → 是，放 **Rules**；否，放 **Skill**。
> - “能不能用工具报错直接拦住？” → 能，交给 **Linter / Hook**，并精简掉对应的文字废话。

---

## 四、跨工具统一管理（Antigravity + Cursor + Codex）

各工具通过 `sync.ps1` 全部打通至 `%USERPROFILE%\ai-config`（Git 仓库），具体连接方式如下：

- **唯一原件库（只改这里）**：`%USERPROFILE%\ai-config\`
  - 全局规则：[rules/](./rules/)（含 `python-docstrings.md`、`python-readability.md`、`collaboration.md`、`response-format.md`、`ai-config-ssot.md`）
  - 通用技能：[skills/](./skills/)（含 `english-learning`、`init-python-project`、`manage-ai-config`）
  - 项目模板：[templates/](./templates/)（`AGENTS.md`、`pyproject.toml`）
  - 同步脚本：[sync.ps1](./sync.ps1)
- **Antigravity**：
  - `%USERPROFILE%\.gemini\config\plugins\ai-config\rules\AGENTS.md` → 由 `sync.ps1` 自动合并生成（官方本地插件格式，自动加载全局规则）
  - Skills → 直接自动读取通用目录 `%USERPROFILE%\.agents\skills\`（单份加载，不重复）
- **Cursor**：
  - `%USERPROFILE%\.cursor\skills\` → **目录联接**直连 `ai-config\skills\`（实时生效）
  - `%USERPROFILE%\.cursor\rules\*.mdc` → 由 `sync.ps1` 自动加头部生成
- **Codex & 通用目录**：
  - `%USERPROFILE%\.codex\AGENTS.md` → 由 `sync.ps1` 自动合并生成
  - `%USERPROFILE%\.agents\skills\` → **目录联接**直连 `ai-config\skills\`（实时生效）

### 跨工具不乱的 3 个原则

1. **写“普通话”，不写“方言”**：共享的规则原件只用纯 Markdown 写通用规范，不要混入某个软件专属的 frontmatter 或斜杠命令。
2. **用“指向/链接”代替“复制”**：如果未来用到 Claude Code（认 `CLAUDE.md`），只需在 `CLAUDE.md` 里写一行引导去读 `AGENTS.md`，内容依然只保留一份。
3. **项目模板化**：把常用的 `AGENTS.md` 骨架 + `pyproject.toml`（Ruff 配置）存成一份模板，开新项目时直接复制，几秒钟完成初始化。

---

## 五、写好规则的 5 条黄金准则（防 AI 理解偏差）

1. **给具体约束，不写空洞形容词**：不说“写优雅的注释”，而是写“第一句动词开头、句号结束、不重复签名里的类型”。
2. **必配代码范例（Few-shot）**：一段 10 行左右的标准代码示例（如你现有的 `transfer()` 示例），比 500 字文字说明更能让不同大模型理解一致。
3. **明确“不写什么”**：比如“简单私有函数不写 docstring”“返回 `None` 且无特殊含义时不写 `Returns`”，防止 AI 过度发挥。
4. **长文档外置，规则里只留路标**：把设计文档放 `docs/`，在 `AGENTS.md` 里写“涉及架构修改请先阅读 `docs/architecture.md`”。
5. **定期做减法**：每隔一两个月检查一次规则文件，删掉已经被 Linter 接管或不再需要的条目。

---

## 六、日常使用速查 Checklist

- [ ] **新开项目时**：复制项目模板（含精简 `AGENTS.md` + Ruff 配置），写清楚测试/运行命令。
- [ ] **发现 AI 又犯同一个错时**：先问自己——这是**文字规则不够具体**，还是应该**加一条 Linter 规则**来硬性拦住？
- [ ] **总结出一套固定套路时**：不要塞进 `AGENTS.md`，而是封装成一个独立的 `SKILL.md`。
- [ ] **需要修改个人通用习惯时**：只改源头仓库 `ai-config`，然后同步到各软件目录。

---

## 七、AI Coding 7 大核心概念速查表

遇到各种新名词晕头转向时，对照这张“超级助理分工表”即可：

| 概念 | 通俗类比 | 核心作用 | 典型代表 |
| :--- | :--- | :--- | :--- |
| **Prompt（提示词）** | 临时口头交代 | 告诉 AI 此时此刻这一步要做什么（一次性） | 聊天框里打的话 |
| **Rules（规则）** | 员工守则 | 每次开工自动生效的常驻铁律与编码习惯 | `AGENTS.md`、`.mdc` |
| **Skill（技能）** | 专项作业手册 | 多步骤固定流程，仅在任务匹配时按需加载全文 | `SKILL.md` 文件夹 |
| **MCP** | 外接手脚 / 插线板 | 让 AI 能连接外部系统（数据库、浏览器、GitHub 等） | MCP Server 配置 |
| **Hooks（钩子）** | 自动质检员 | 在改完代码或提交前自动运行检查脚本 | pre-commit、Ruff 触发器 |
| **Subagents（子智能体）** | 专职外包帮手 | 主 AI 派出去单独干重活/搜索的助手，不污染主对话 | `research`、`browser` |
| **Plugins（插件）** | 打包套装大礼包 | 把 Rules + Skills + MCP + Hooks 打包一键安装 | `global-response-format` |

> [!TIP]
> **直接用大神插件时的 3 条提醒**：
> 1. 优先从官方市场或高星开源仓库安装，来历不明的插件（尤其带 MCP/Hooks 的）别乱授权。
> 2. 插件装太多会拖慢 AI 并占用上下文，只留真正用得上的。
> 3. 最好先“拆包”看一眼里面的 `SKILL.md` 和规则怎么写，吸收高手的思路再为我所用。
