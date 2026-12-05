---
tags: [API中转, MicuAPI, CC-Switch, 工具配置, 技术手册]
---

# 米醋 API 中转站与 CC Switch 实战手册

> 归总自 12 月 5 日《米醋 API 中转站技术文档》：涵盖入口域名与 `/v1` 避坑矩阵、令牌分组规范、CC Switch 预设与本地代理接管（`127.0.0.1:15721`）、主流 CLI/客户端直连模板与排错表。
> **时效提醒**：具体可用 Model ID、分组倍率与渠道策略会动态调整，使用前以 [米醋控制台](https://www.micuapi.ai/)「模型广场 / 令牌分组速查」与 [米醋 WIKI](https://www.micu.wiki/) 为准。

---

## 一、入口域名与 `Base URL` 是否加 `/v1`（最常见 404 坑点）

| 入口类型 | 地址 | 适用场景 |
| :--- | :--- | :--- |
| **主站控制台 / 默认 API** | `https://www.micuapi.ai` | 注册充值、令牌与分组管理、在线文档 |
| **SLB 优选负载均衡线路** | `https://api-slb.micuapi.ai` | 国内网络优化线路（部分地区免全局代理），主站超时/波动时优先切换 |
| **历史备用域名** | `https://www.openclaudecode.cn` | 早期 Claude Code 备用域名，当前预设已统一迁移至 `micuapi.ai` |
| **官方知识库** | `https://www.micu.wiki` | 环境配置教程、分组速查与排错 |

### `Base URL` 路径拼接对照

| 协议 / 工具类型 | `Base URL` 填法 | 实际请求路径 |
| :--- | :--- | :--- |
| **OpenAI 兼容 SDK / cURL / Codex CLI / 多数桌面端** | `https://www.micuapi.ai/v1`（或 `api-slb` 线路） | `/v1/chat/completions`、`/v1/responses`、`/v1/images/generations` |
| **Anthropic 协议 / Claude Code** | `https://www.micuapi.ai`（**严禁**加 `/v1` 或末尾 `/`） | 客户端自动拼接 `/v1/messages` |
| **Gemini CLI** | `https://www.micuapi.ai` | 通过 `GOOGLE_GEMINI_BASE_URL` 自动拼接转发路径 |
| **Cherry Studio / Chatbox 等** | 视客户端是否自动补 `/v1` 而定 | 若界面提示自动补 `/v1` 则填根域名，否则补 `/v1` |

---

## 二、令牌（API Key）与分组（Group）强匹配规则

在控制台「令牌管理 → 添加令牌」生成 `sk-...` 密钥时，**必须按目标客户端与模型渠道选对分组**（QQ 邮箱验证码偶有延迟，可优先常用邮箱或 GitHub 登录）：

| 分组名称 / 前缀 | 适用渠道与工具 | Model ID 填写注意点 |
| :--- | :--- | :--- |
| `vip_1_*` | Anthropic Claude 常规调用 | 填标准 Claude 模型名（部分场景可留空默认） |
| `free_2*` | 免费 / 轻量测试分组 | 有额度或特定模型指向，适合低频连通性验证 |
| `vip_2*`（如 `vip_2_cheap`） | OpenAI / Codex 类分组 | 严格按后台「模型广场」精确代号填写（如 `gpt-5.4` 等） |
| `vip_2_cc` | Claude Code / CC Switch 特定中转映射分组 | **易错点**：须按「令牌分组速查」填写映射模型 ID（如特定场景下需改填 `gpt-5.4`），切勿盲照搬 Claude 原生模型名 |
| `vip_3` / `grok` / `vip_4*` | Gemini、Grok 或国产大模型 | 严格对照「模型广场」精确 Model ID |

### 安全与稳定性底线
- 密钥严禁硬编码进前端代码或公开 Git 仓库，统一放环境变量、本地配置或 CC Switch；
- 高并发批处理必须加超时与指数退避重试防 `429`；
- 第三方中转会经过网关转发，**避免发送核心商业源码或高敏隐私**，建议按需小额分批充值。

---

## 三、使用 CC Switch（`farion1231/cc-switch`）统一接管

CC Switch（Tauri + Rust + React）通过本地 SQLite（`~/.cc-switch/cc-switch.db`）托管多套 CLI/Agent 配置，免去手改分散文件：
- **切换覆盖模式（Switch Mode）**：Claude Code、Codex、Gemini CLI（启用即覆写配置，托盘热切换，通常需新开终端会话生效）。
- **共存模式（Coexist Mode）**：[[Hermes Agent]]、OpenClaw（可并存多份卡片，点「启用」切换激活项）。

### 1. 两种添加方式
- **方式 A（内置 `micu` 预设）**：在对应工具面板点 `+` → 搜索选中 `micu`（米醋）→ 填入 `sk-...`；若走 Codex 或 `vip_2_cc` 等映射分组，按需勾选「需要本地路由映射」并核对模型 ID。（注：仓库记录曾提及合作优惠码 `ccswitch`，具体政策以官网结算页为准。）
- **方式 B（自定义 `api-slb` 线路）**：选自定义供应商，Claude Code 填 `https://api-slb.micuapi.ai`（无 `/v1`），Codex/OpenAI 兼容填 `https://api-slb.micuapi.ai/v1`（带 `/v1`）。

### 2. 进阶：本地代理接管（`127.0.0.1:15721`）
在 **设置 → General** 开启 **本地代理接管（Plugin Takeover）** 后，CC Switch 在本地监听 `http://127.0.0.1:15721`（OpenAI 兼容填 `http://127.0.0.1:15721/v1`）：
1. **协议转换**：自动拦截并转译新版 Codex 强制走的 `/v1/responses`（`wire_api = "responses"`）等协议差异；
2. **统一分流与高可用**：Cherry Studio、Chatbox、Cursor、OpenCode 等可统一指向本地端口，集中做测速、流健康检查、自动故障转移（Failover）与熔断；
3. **公共配置保护**：开启 **公共配置片段（Common Config Snippet）** 防切换供应商时误删 MCP/Hooks 自定义字段；`~/.cc-switch` 目录可网盘同步多机共享。

---

## 四、主流工具直连配置速查（无桌面客户端 / Linux 服务器）

### 1. Claude Code CLI（`~/.claude/settings.json`）
```json
{
  "env": {
    "ANTHROPIC_BASE_URL": "https://api-slb.micuapi.ai",
    "ANTHROPIC_AUTH_TOKEN": "sk-你的米醋Claude分组令牌"
  }
}
```
> 优先使用 `ANTHROPIC_AUTH_TOKEN`（Bearer Header）减少交互式登录确认；**URL 末尾不要加 `/v1`**。

### 2. Codex CLI（`~/.codex/config.toml` + `auth.json`）
```toml
# ~/.codex/config.toml
model = "gpt-5.4" # 以米醋后台 Codex 分组支持的实际 ID 为准
model_provider = "micu"

[model_providers.micu]
name = "micu"
base_url = "https://api-slb.micuapi.ai/v1"
wire_api = "responses"
env_key = "OPENAI_API_KEY"
```
```json
// ~/.codex/auth.json
{
  "OPENAI_API_KEY": "sk-你的米醋Codex分组令牌"
}
```

### 3. Gemini CLI
```bash
export GOOGLE_GEMINI_BASE_URL="https://www.micuapi.ai"
export GEMINI_API_KEY="sk-你的米醋Gemini分组令牌"
gemini # 首次认证选择 "Use Gemini API Key"
```

### 4. Hermes Agent（`hermes model` 向导或手动写入）
- 交互向导：`hermes model` → **Custom endpoint** → 填 `https://api-slb.micuapi.ai/v1`、Key 与模型 ID。
- 手动写入 `~/.hermes/.env`（`MICU_API_KEY="sk-..."`）与 `~/.hermes/config.yaml`：
```yaml
model:
  provider: "micu"
  default: "gpt-4o"

providers:
  micu:
    base_url: "https://api-slb.micuapi.ai/v1"
    key_env: "MICU_API_KEY"
    api_mode: "chat"
```

### 5. cURL / Python / Node.js 快速调用
- OpenAI 兼容接口地址：`https://api-slb.micuapi.ai/v1/chat/completions`（Python `OpenAI(api_key=..., base_url="https://api-slb.micuapi.ai/v1")`）
- Anthropic 原生接口地址：`https://www.micuapi.ai/v1/messages`（Header 带 `Authorization: Bearer $MICU_API_KEY` 与 `anthropic-version: 2023-06-01`）

---

## 五、米醋生态实用扩展与高频排错

### 扩展工具
- **`zuoliangyu/MICUCODELINE`**：Rust 编写的 Claude Code 三行 Powerline 状态栏，自动读取 `~/.claude/settings.json` 展示上下文/花费、路径/分支、已用额度/实时余额/吞吐量（`t/s`），支持 `micucodeline --config` TUI 定制。
- **`Subaru486desuwa/micu-image-mcp`**：封装米醋图像接口（如 `gpt-image-2` / `gpt-image-2-pro` 代理）的 MCP Server，支持文生图（`image_generate`）与基于 `session_id` / `parent_revision` 的多轮连续改图（`image_edit`）。

### 高频报错速查表

| 现象 / 状态码 | 常见原因 | 解决动作 |
| :--- | :--- | :--- |
| **`401 Unauthorized`** | 密钥复制有空格/残缺、被禁用，或 Claude 鉴权环境变量冲突 | 核对 `sk-` 令牌；Claude Code 确认使用 `ANTHROPIC_AUTH_TOKEN` 并清理冲突旧变量 |
| **`403 Forbidden` / 计费异常** | 令牌所在**分组**与调用模型渠道不匹配，或余额不足 | 核对余额与分组，避免用 Claude 分组去调 Codex 模型 |
| **`404 Not Found`** | `Base URL` 多写了或漏写了 `/v1`；或 Codex 直连不支持 `/v1/responses` 的通道 | OpenAI/Codex 补 `/v1`，Claude Code 去掉 `/v1`；Codex 启用 CC Switch 本地路由映射 |
| **`400` / `Model not found`** | 模型 ID 不在当前令牌分组支持范围内 | 对照后台「令牌分组速查」和「模型广场」精确修改（留意 `vip_2_cc` 等映射组） |
| **`429` 限流 / 超时** | 高并发限流或主站域名网络波动 | 代码加指数退避重试；主站切到 `api-slb.micuapi.ai` |
| **CC Switch 切换后不生效** | 旧终端进程环境变量残留 | 执行 `env \| grep -E "ANTHROPIC\|OPENAI\|GEMINI"` 清理残留导出并重开终端 |

---

## 相关笔记
- [[2026-12-05]]
- [[Hermes Agent]]
- 完整原始技术文档：`/Users/zpp/Downloads/飞哥算卦/12.5task/03_米醋API中转站技术文档.md`
