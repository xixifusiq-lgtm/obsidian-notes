---
tags: [AgentSkill, 工作流, 工程化, 迭代方法论, 已整理]
---

# Agent Skill 工程化与迭代指南

> 归总自 12 月 5 日任务 2 实战：GitHub 标杆 Skill 拆解、Skill 四层结构设计、真实 `v1 → v2` 迭代排坑实录，以及 Skill 的能力边界。

---

## 一、GitHub 标杆项目寻宝对比

搭建工作流 Skill 前先查社区最佳实践，核心借鉴来自以下 4 类标杆来源：

| GitHub 仓库 / 标准 | 核心借鉴价值 | 直接落地到工作区 Skill 的设计 |
| :--- | :--- | :--- |
| **`KKKKhazix/khazix-skills`**<br>（`khazix-writer` / `hv-analysis` / `leader` / `neat-freak` / `storage-analyzer` / `aihot`） | 中文内容工作流与工程收尾标杆：首创 **L1–L4 四层自检**、严禁编造经历占位符、横纵分析法、`leader` 拆解任务书及 `neat-freak` 防文档脑腐 | 写入 `references/anti-ai-checklist.md` 与 `references/structure-templates.md` |
| **`anthropics/skills`**<br>（重点：`skills/skill-creator/SKILL.md`） | 官方元技能标准：**渐进式披露**（主文件 `< 500` 行）、资源拆分（`scripts/`、`references/`、`examples/`）、正反触发词调优、**Draft → Eval → Rewrite** 迭代闭环 | 精简 `SKILL.md`，加入 Negative Triggers，用样稿跑脚本回归对比 |
| **`NousResearch/hermes-agent`**<br>（`~/.hermes/skills/` 与 `SOUL.md`） | 严格区分全局人格（`SOUL.md`）、仓库约定（`AGENTS.md`）与按需技能（`SKILL.md`），兼容 `/skill-name` 斜杠触发 | 把通用去 AI 味人设剥离到 `SOUL.md`，工作流放入 `.agents/skills/` 与 `~/.hermes/skills/` |
| **社区聚合与人格蒸馏库**<br>（`agentskills/agentskills`、`VoltAgent/awesome-agent-skills`、`awesome-ai-persona-skills` 中的 `qiuzhi2046-skill`） | 统一的 YAML Frontmatter 规范（`name` 小写连字符、`description` 第三人称写清 What & When）；大 V 人格蒸馏 3 维度：**心智模型 / 启发式 / 表达 DNA** | 兼容 Claude Code / Cursor / Codex / Antigravity / Hermes 多端直接识别 |

---

## 二、为什么 Skill 不是「高级一点的 Prompt」？

以工作区搭建的 `.agents/skills/creator-content-workflow/` 为例，标准工程化 Skill 由 **4 个层级** 构成：

```text
creator-content-workflow/
├── SKILL.md                  # 1. 入口索引层（Frontmatter）+ 2. 执行状态机层（4 阶段门禁）
├── references/               # 3. 按需参考层（读哪个再加载哪个，不污染日常上下文）
│   ├── anti-ai-checklist.md  #    L1-L4 详细清单与替换对照表
│   └── structure-templates.md#    长文 / 短视频口播 / 短笔记模版
├── examples/                 # Eval 回归测试夹具（ai_slop vs human_quote vs sample_brief）
└── scripts/
    └── slop_check.py         # 4. 确定性脚本层（把数字符、正则扫描交给 Python 硬执行）
```

1. **入口索引层（Frontmatter）**：Agent 启动时只读 `name` 和 `description`，100 个技能常驻也几乎不膨胀基线 Token；匹配任务后才按需加载全文。
2. **执行状态机层**：把模糊任务拆成强制顺序步骤（素材对齐追问门禁 → 选题与模版 → 防虚构初稿 → 脚本检验与四层终审）。
3. **按需参考层**：大体积词库和模版外置到 `references/`，避免主文件膨胀超过 500 行。
4. **确定性脚本层**：字数统计、禁用词正则、段落长度检查交给 `scripts/slop_check.py`，不再靠大模型注意力「自觉遵守」。

---

## 三、真实迭代实录：`v1 → v2` 如何靠 Eval 暴露并修掉漏洞？

好用的 Skill 不是一次写出来的，而是 **跑真实测试样稿（Eval Fixtures）→ 暴露漏检/误杀/误触发 → 改规则与脚本 → 回归复测** 的软件工程闭环。

### 1. `v1` 初版跑测试样稿暴露的 3 个真实问题
- **问题 A（漏检 False Negative）**：在 `test_draft_ai_slop.md` 上 `v1` 只报出 `8` 个问题：
  - 第 5 行 `**首先**，我们需要...` 因为带了 Markdown 加粗符号 `**`，直接绕过前缀检查；
  - `毋庸置疑`、`归根结底`、`换句话说`、`不难发现`、`不可否认`、`赛道`、`破局` 被漏掉（文档清单一改、脚本 `BANNED_PHRASES` 没同步）。
- **问题 B（误报 False Positive）**：在 `test_draft_human_quote.md` 上 `v1` 报错退出（`exit 1`，2 个问题）：
  - 第 9 行作者是在引用第三方官网原话 `> “我们致力于用 AI 赋能每一位创作者，打造从灵感捕捉到分发的完整内容闭环。”`，脚本一刀切把引用块也判为违规，反而会诱使 Agent 篡改引文。
- **问题 C（触发过宽风险）**：`v1` 的 `description` 没有写负面触发边界，可能误介入学术论文或 API 文档编写。

### 2. `v2` 迭代改动与复测对比
- **改动点**：① 脚本跳过围栏代码块并默认跳过 `>` 引用块（保留 `--include-quotes` 开关），剥离行内代码与 `**`/`__` 后再检测；② 同步 21 个禁用词与 7 个机械开头词；③ 拆分 `[ERROR]`（`exit 1` 强制阻断）与 `[WARN]`（`> 180` 字提示拆段）；④ `SKILL.md` 补充 `Do NOT use for formal academic papers, legal contracts, API reference documentation, or pure software engineering tasks.`。

| 测试用例 | `v1` 实测结果 | `v2` 实测结果 | 迭代收益 |
| :--- | :--- | :--- | :--- |
| `test_draft_ai_slop.md` | `Issues found: 8`（`exit 1`，漏掉加粗`首先`与 7 个词） | `Errors: 15 \| Warnings: 1 \| Unfilled placeholders: 0`（`exit 1`，精准剥离 `**` 命中全部套话） | 消除漏检与文档/脚本脱节 |
| `test_draft_human_quote.md`（默认） | `Issues found: 2`（`exit 1`，误杀第 9 行引用语） | `Errors: 0 \| Warnings: 0 \| Unfilled placeholders: 1`（`exit 0` 通过，并提示未填占位符） | 消除误报，保护真实引用 |
| `test_draft_human_quote.md --include-quotes` | 不支持 | `Errors: 2 \| Warnings: 0 \| Unfilled placeholders: 1`（`exit 1`） | 兼顾默认容错与严格复查 |

### 3. 本机 Hermes 适配发现的额外实战经验
在将融合版 `SKILL.md`（`creator-content-studio`）安装到 `~/.hermes/skills/creator-content-studio/SKILL.md` 时，排查 `hermes-agent/agent/skill_utils.py` 发现：
- **索引截断上限**：Hermes 系统提示词默认按 `SKILL_PROMPT_DESC_LIMIT = 60` 字符（可在 `config.yaml` 中通过 `skills.index_desc_limit` 调整，范围 60..1024）并在词边界裁剪 `description`；
- **写法建议**：务必把最核心的「一句话用途 + 关键空格边界」压在 **前 40–50 字内**（本次实装精简至 39 字首句），后面再接详细触发词与负面边界。

---

## 四、现代 AI 工程栈四层分工与 Skill 的能力边界

| 层级 | 解决什么问题（能力圈） | 硬边界（搞不定什么） |
| :--- | :--- | :--- |
| **1. Prompt** | 临时任务背景注入、单轮对齐与即时追问 | 易被长上下文稀释、跨会话难复用、无法做精确正则/计数 |
| **2. `SOUL.md`** | 跨所有会话的一贯口吻、坦诚度、反虚构底线 | 不可放重型业务步骤和项目规则，否则污染日常任务并废掉缓存 |
| **3. Skill（核心桥梁）** | 按需渐进加载 + 多阶段门禁 + 绑定确定性脚本 + 跨平台复用 | ① **仍是引导模型的软协议**，超长对话下仍可能偷懒跳步（须靠脚本返回值与人工门禁卡死）；<br>② **不凭空产生联网/读写/数据库权限**（必须依赖 Tools / MCP）；<br>③ **能保底到 85 分，最后 15 分的观点锐度、审美与真实人生经历必须由人提供** |
| **4. 确定性代码 / Tools / MCP** | 文件读写、联网取证、正则/AST 精确校验、外部系统写入 | 缺乏语义理解、创造力与开放式审美判断 |

---

## 相关笔记
- [[2026-12-05]]
- [[提示词工程与现代模型能力边界]]
- [[Hermes Agent]]
- [[自媒体爆款创作Prompt与Skill手册（卡兹克×秋芝）]]
