# 别再切十几个网页查大模型定价了：开源只读 MCP（bullmodel-mcp）+ 多模型开发路由实战

做多模型开发久了，工程上最繁琐的往往不是调接口，而是下面三个高频琐事：

1. **选型查价效率低**：写代码前想看一眼 `gpt-5.4`、`claude-sonnet-4.6`、`deepseek-v4.1-flash`、`qwen3-coder` 当前每百万 Token 输入 / Prefix Cache / 输出差多少、哪家 `TTFT` 和 `tok/s` 最稳，经常要在 4、5 个文档和定价页来回切。
2. **多工具协议端点总配混**：Claude Code 走的是 Anthropic Messages 端点（基础 URL **不带 `/v1`**），而 Codex CLI、Cline、Roo Code、OpenCode 和 `@ai-sdk/openai-compatible` 走的又是 OpenAI Chat Completions 端点（必须带 **`/v1`**），每次换工具都得翻配置。
3. **不想为了查价先充值绑卡**：绝大多数比价工具或网关插件要求你先填 API Key 才肯跑。

为了把这一整套动作收进终端和 IDE，[`BullModel/bullmodel-mcp`](https://github.com/BullModel/bullmodel-mcp) 开源了一套 **零依赖、零遥测、不需要任何 API Key 的只读 MCP Server**（MIT 协议，同时发布在 npm、PyPI 与 Official MCP Registry `io.github.BullModel/bullmodel-mcp`）。

---

## 一、工作原理与安全边界

很多人对安装第三方 MCP 最担心的是安全性和是否会上报代码。先直接摊开它的架构底细：

- **0 外部 npm 依赖**：源码仅使用 Node.js 内置模块（`node:fs`、`node:path`、`node:readline`、`node:url`），Python 版（`uvx bullmodel-mcp`）同样 0 第三方运行时依赖。
- **全部工具严格只读（`readOnlyHint: true`）**：不读取工作区文件、不保存任何密钥、不产生本地写入，也不上报调用遥测。
- **在线拉取 + 离线容灾**：默认实时请求公开静态目录 [`https://www.bullmodel.com/assets/price-compare.json`](https://www.bullmodel.com/assets/price-compare.json)（内存缓存 TTL `120s`，请求超时 `6s`）；离线或限流时自动回退至包内自带快照 `src/snapshot.json`，保证永不报错卡死。
- **包含非 root 容器与安全规范**：内置 `node:20-alpine` 非特权运行 [`Dockerfile`](https://github.com/BullModel/bullmodel-mcp/blob/main/Dockerfile) 与完整 `SECURITY.md` 响应机制。

---

## 二、两分钟接入 Claude Code / Cursor / Cline / Codex CLI

### 1. Claude Code CLI 一键注册

```bash
claude mcp add bullmodel -- npx -y bullmodel-mcp
```

如果你本地只有 Python 习惯用 `uv`：

```bash
claude mcp add bullmodel -- uvx bullmodel-mcp
```

### 2. Cursor / Windsurf / Cline / Claude Desktop（`mcpServers` JSON）

```json
{
  "mcpServers": {
    "bullmodel": {
      "command": "npx",
      "args": ["-y", "bullmodel-mcp"]
    }
  }
}
```

### 3. Codex CLI（`~/.codex/config.toml`）

```toml
[mcp_servers.bullmodel]
command = "npx"
args = ["-y", "bullmodel-mcp"]
```

### 4. Cursor / VSCodium 用户（侧边栏独立插件）

如果你更习惯图形化界面直接搜索模型、估算 `$1` 预算和一键复制配置，也可以直接在 OpenVSX 安装侧边栏扩展：
- [OpenVSX: `BullModel/bullmodel-gateway`](https://open-vsx.org/extension/BullModel/bullmodel-gateway)（MIT 开源，Webview 启用随机 cryptographic nonce CSP 且零本地密钥落盘）

---

## 三、4 个实战只读工具能直接在对话里干什么？

接入后，你的编程 Agent 会自动拥有以下 4 个工具（无需注册，无需填 Key）：

| 工具名 | 参数示例 | 返回与用途 |
| --- | --- | --- |
| `search_models` | `query="deepseek", max_input_per_1m=0.1, sort_by="fastest"` | 在 `220+` 在架模型中按关键字、价格上限、最低吞吐排序过滤，直接看清输入/输出/Cache 单价与 `TTFT`、`tok/s` |
| `estimate_budget` | `model_id="claude-sonnet-4.6", budget_usd=5` | 计算指定美元预算在「无缓存常规对话」和「`4:1:1` 前缀缓存循环」下各自能跑多少 M Token |
| `list_highlights` | `{}` | 一键列出超低成本梯队、最高吞吐梯度、主力 Coding 旗舰与百万上下文（`1M+`）模型摘要 |
| `get_client_setup` | `client="codex", model_id="gpt-5.4"` | 为 `claude-code`、`codex`、`opencode`、`deepseek-harness`、`cline`、`roo-code`、`cursor`、`python-openai` 生成带准确基础 URL 的配置片段 |

例如在 `2026-12-20` 实时目录数据下，用该工具链可立刻筛出三类典型场景高性价比候选：

- **低首字旗舰编程（`TTFT <= 1s`）**：`gpt-5.3-codex`（TTFT `0.50s` / `133.6 tok/s` / 输入 `$1.0395/1M`）、`gpt-5.4`（TTFT `0.68s` / `54.3 tok/s` / 输入 `$0.2642/1M`）、`claude-sonnet-4.6`（TTFT `0.92s` / `54.3 tok/s` / 输入 `$1.6902/1M`）
- **超高吞吐批量重构（`>= 180 tok/s`）**：`qwen3-coder`（`598.8 tok/s` / TTFT `0.50s` / 输入 `$0.0068/1M`）、`gemini-3-flash-preview`（`180.3 tok/s` / 输入 `$0.0062/1M`）、`deepseek-v4.1-flash-1017`（`180.3 tok/s` / 输入 `$0.0270/1M`）
- **深度推理与长上下文（折扣 `> 94%`）**：`deepseek-v4-pro-0813`（输入 `$0.0715/1M`、Cache Read `$0.0024/1M`、输出 `$0.2146/1M`，对比官方折扣 `94.58%`）

---

## 四、用 Vercel AI SDK & Python SDK 一套代码调用所有模型

当比对好模型并决定切换接口时，只需保留统一标准客户端。例如在 TypeScript（Vercel AI SDK）中通过 `@ai-sdk/openai-compatible` 随时切模型：

```ts
import { createOpenAICompatible } from '@ai-sdk/openai-compatible';
import { generateText } from 'ai';

const gateway = createOpenAICompatible({
  name: 'bullmodel',
  baseURL: 'https://api.bullmodel.com/v1',
  apiKey: process.env.BULLMODEL_API_KEY,
});

const { text } = await generateText({
  model: gateway('gpt-5.4'), // 随时无缝替换为 'claude-sonnet-4.6' 或 'deepseek-v4.1-flash'
  prompt: 'Compare streaming SSE and WebSockets for LLM token output.',
});
```

Python 侧使用官方 `openai` SDK 也只需改一行 `base_url`：

```python
import os
from openai import OpenAI

client = OpenAI(
    base_url="https://api.bullmodel.com/v1",
    api_key=os.environ["BULLMODEL_API_KEY"],
)

resp = client.chat.completions.create(
    model="deepseek-v4-pro-0813",
    messages=[{"role": "user", "content": "Review this SQL query for index usage."}],
)
print(resp.choices[0].message.content)
```

---

## 五、开源仓库与在线参考索引

- **Node / `npx` MCP 源码与 Smoke Test**：[github.com/BullModel/bullmodel-mcp](https://github.com/BullModel/bullmodel-mcp)
- **Python / `uvx` MCP 源码**：[github.com/BullModel/bullmodel-mcp-py](https://github.com/BullModel/bullmodel-mcp-py)
- **浏览器免装在线比价计算器（Hugging Face Space）**：[huggingface.co/spaces/bullmodel/ai-model-pricing](https://huggingface.co/spaces/bullmodel/ai-model-pricing)
- **可编程开源表格数据集（229 行含 Parquet）**：[huggingface.co/datasets/bullmodel/llm-pricing-and-speed](https://huggingface.co/datasets/bullmodel/llm-pricing-and-speed)
- **主站模型目录与文档**：[bullmodel.com/models/directory](https://www.bullmodel.com/models/directory/) · [bullmodel.com/docs](https://www.bullmodel.com/docs/)
