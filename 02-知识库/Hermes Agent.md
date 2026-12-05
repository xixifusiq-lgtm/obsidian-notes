---
tags: [AI工具, Hermes, 系统架构, 已完成]
---

# Hermes Agent

驻留在 Mac 本地的开源自主 AI Agent 运行时（`NousResearch/hermes-agent`），可执行命令、调用 Skills、跨会话记忆与运行定时任务。

## 一、常用命令与本机配置
- `hermes --tui` / `hermes chat --tui`：启动终端交互界面
- `hermes chat -q "问题"`：单次提问
- `hermes dashboard`：打开本地网页控制台（端口 `9119`）
- `hermes skills list`：查看已安装技能（含 `obsidian`、`apple-notes`、`p5js`、`arxiv` 等）
- `hermes model`：交互式配置模型/自定义中转端点（写入 `~/.hermes/config.yaml` 与 `~/.hermes/.env`）

### 当前本机接入配置
- 原默认 Provider：DeepSeek（`deepseek-v4-pro`）
- 第三方中转兼容：支持通过 [[米醋 API 中转站与 CC Switch 实战手册]]（CC Switch 共存模式或手写 `config.yaml`）接入 `api-slb.micuapi.ai/v1`

---

## 二、技术手册核心架构（12月5日研读整理）

Hermes 把大模型当成一颗处理器，围绕它构建了「多端入口 → 核心编排 Loop → 能力/记忆/安全隔离层」：

1. **多端触发入口**
   - CLI / TUI、Messaging Gateway（Telegram / Discord / Slack / WhatsApp 等 20+ 平台）、Cron 定时器（支持零 LLM 消耗的 `no-agent` 脚本与 Webhook）。
2. **核心编排引擎（`run_agent.py` → `AIAgent`）**
   - `agent/conversation_loop.py` & `turn_*.py`：驱动轮次执行、工具并发、中断与备用模型 Fallback。
   - **Provider Router**：适配 `chat_completions`、`codex_responses`、`anthropic_messages` 多协议路由。
   - `tool_guardrails.py`：捕捉死循环与重复报错并熔断止损；`turn_finalizer.py`：落盘状态并写入 `SessionDB`。
3. **能力、记忆与隔离层**
   - **Tools & MCP**：内置丰富工具集并支持接入外部 MCP Server。
   - **Skills Engine（`agentskills.io`）**：按需渐进式披露，支持 `/learn` 与 `skill_manage` 自我演进。
   - **`delegate_task`（`tools/delegate_tool.py`）**：拉起独立干净的子 `AIAgent` 并发执行 `tasks[]`，试错过程留在子线程内部，主上下文只收结构化结论。
   - **8 重安全防线**：白名单/DM 配对、高危命令 `smart/manual` 审批、Docker/Modal/Daytona 沙箱隔离、路径穿越防护与注入检测。

---

## 三、`prompt_builder.py` 三层组装与有界记忆

为了最大化保住前缀 **Prompt Cache** 命中率，系统提示词按稳定性拆成三层：

| 层级 | 加载内容与路径 | 核心工程意图 |
| :--- | :--- | :--- |
| **1. Stable Tier（强缓存前缀）** | Slot #1 `load_soul_md()` 读取 `~/.hermes/SOUL.md`（缺失则回退 `hermes_cli/default_soul.py` 中的 `DEFAULT_AGENT_IDENTITY`） | 仅放「全局你是谁、怎么说话」（建议 30 行内），放在项目目录里的 `SOUL.md` 会被忽略 |
| **2. Context Tier（工作区绑定）** | 从 git 根目录向下发现合并 `AGENTS.md` / `.hermes.md` / `CLAUDE.md` / `.cursorrules` | 存放项目目录规范、命令、命名约定，走出仓库即失效 |
| **3. Volatile Tier（易变尾缀）** | Skills 索引 + 冻结记忆快照 + 时间戳/环境状态 | 变化放在末尾，不破坏前两层缓存前缀 |

### 有界记忆与零成本压缩
- **声明式记忆（`~/.hermes/memories/`）**：
  - `MEMORY.md` 硬上限 **2,200 字符**（约 800 tokens）：存环境事实、工程约定与教训；
  - `USER.md` 硬上限 **1,375 字符**（约 500 tokens）：存用户沟通偏好与长期画像；
  - **冻结快照 + 报错倒逼自律**：会话启动时静态注入，写超限时直接报错（Error）而非静默截断，倒逼 Agent 自己合并精简旧条目。
- **长程召回与插件**：原始对话归入 SQLite `SessionDB`（FTS5 全文检索）；可选装 Honcho 插件（`hermes plugins install honcho`）做深层用户建模。
- **零成本上下文裁剪（`context_compressor.py`）**：中段超过 200 字符的旧工具输出直接做字符串级替换为轻量占位符，不额外调用 LLM；接近上下文阈值时再由 `context_engine.py` 深层压缩。

---

## 四、`SOUL.md` 融合设计与本机 Skill 实装记录

### 1. 为什么不能把长篇写作流程塞进 `SOUL.md`？
- `SOUL.md` 处于 Slot #1，连问一句 `python 怎么看版本` 都会无条件加载；把 2000 字公众号流程放进去会导致日常编程腔调污染 + 常驻 Token 浪费。
- **正确拆层**：
  - 去 AI 味底线、反虚构占位符（`【待补充真实细节】`）、模糊需求先问 2–3 句 → **19 行纯净版 `SOUL.md`**；
  - 项目文件命名与本地命令 → **`AGENTS.md`**；
  - 账号定位与读者画像 → **`USER.md` / `MEMORY.md`**；
  - 多阶段写作 SOP 与脚本自检 → **按需加载的 `SKILL.md`**。

### 2. 本机技能实装与 60 字符索引踩坑适配
- **已安装技能**：`~/.hermes/skills/creator-content-studio/SKILL.md`（融合卡兹克 × 秋芝自媒体实战流）。
- **源码排坑**：检查 `~/.hermes/hermes-agent/agent/skill_utils.py` 发现系统提示词默认按 `SKILL_PROMPT_DESC_LIMIT = 60` 字符截断技能简介；因此将 `description` 首句收紧到 39 字，确保在 Hermes 索引中完整展示不被截断。
- **验收结果**：执行 `hermes skills list` 已识别并启用 `creator-content-studio`（Source: `local`，Status: `enabled`；共 `43 builtin, 1 local — 44 enabled`）。
- **全局 `SOUL.md` 备份启用参考**（当前 `~/.hermes/SOUL.md` 保持原样未覆盖，如需启用可执行）：
  ```bash
  [ -f ~/.hermes/SOUL.md ] && cp ~/.hermes/SOUL.md ~/.hermes/SOUL.md.bak
  cp "/Users/zpp/Downloads/飞哥算卦/12.5task/SOUL.md" ~/.hermes/SOUL.md
  ```

## 相关笔记与产物
- [[2026-12-03]] ｜ [[2026-12-05]]
- [[提示词工程与现代模型能力边界]]
- [[Agent Skill 工程化与迭代指南]]
- [[米醋 API 中转站与 CC Switch 实战手册]]
- [[自媒体爆款创作Prompt与Skill手册（卡兹克×秋芝）]]
- [[Obsidian 极简工作流]]
- 工作区演示汇报 HTML：`/Users/zpp/Downloads/飞哥算卦/12.5task/03_Hermes技术手册研读与Prompt_Skill汇报.html`（10 页交互幻灯片 + L1 实时检测沙盘）
