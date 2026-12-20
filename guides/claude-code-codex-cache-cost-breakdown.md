# Claude Code / Codex 重度开发者的 API 账单拆解：Prompt Cache 命中率、TTFT 与 10M Token 多模型对比实测

> **数据口径说明**：本文所有零售参考价、接口单价、前缀缓存（Prefix Cache）读取价、首字延迟（`TTFT`）、生成吞吐（`tok/s`）与近期在线率（`uptime`），均采集自 `2026-12-20` 公开可复现目录快照 [`https://www.bullmodel.com/assets/price-compare.json`](https://www.bullmodel.com/assets/price-compare.json)（总计 `276` 条，剔除下架与非通用文本池后共 `222` 个在架主流模型；其中 `160` 个具备官方零售基准价的条目平均折扣为 `62.37%`）。文中成本测算均附可复现公式，读者可直接使用本地脚本或只读 MCP 工具 `npx -y bullmodel-mcp` 核对。

---

## 一、为什么写代码时 Agent 的实际账单比「标称单价」高出一个数量级？

很多开发者第一次用 Claude Code、Codex CLI 或 Cline 跑重构任务时都会困惑：单看 `$1~3 / 1M input` 似乎很便宜，为什么改完一个中等模块账单轻松突破 `$10~40`？

原因在于 **Agent 多轮工具调用的二次方上下文累加**，以及 **输入 / 缓存 / 输出三项费率的巨大剪刀差**：

1. **输入 Token 占比极高**：每执行一次 `read_file`、`grep`、运行测试并读取报错日志，历史对话与仓库上下文都会作为前缀重新喂入模型。一轮完整的中等需求迭代（约 `30~50` 步工具调用），累计消耗往往达到 **`10M` 输入 Token + `1M` 输出 Token**。
2. **输出单价是输入的 `5~8` 倍**：例如 `claude-sonnet-4.6` 官方标价输入 `$3.00 / 1M`、输出 `$15.00 / 1M`；`gpt-5.4` 官方标价输入 `$2.50 / 1M`、输出 `$15.00 / 1M`；`claude-opus-4.6` 官方输入 `$5.00 / 1M`、输出 `$25.00 / 1M`。
3. **是否命中前缀缓存（Prompt Cache）决定成本天花板**：一旦静态系统提示词、仓库树结构与前面轮次的代码块命中 `Cache Read`，缓存部分单价通常能跌到原始输入价的 **`10%`** 甚至更低（DeepSeek 系列缓存读更是低至常规输入的几十分之一）。

---

## 二、主流编码模型实时费率与性能实测数据（2026-12-20）

以下表内 12 款常用编程模型均取自同一时刻公开目录，完整覆盖 **单价（USD / 1M tokens）**、**Prefix Cache 读取价**、**实测吞吐（`tok/s`）** 与 **首字延迟（`TTFT`）**：

| 模型 ID | 厂商 | 官方输入 | 实时输入 | Prefix Cache 读 | 官方输出 | 实时输出 | 实测吞吐 (`tok/s`) | 首字延迟 (`TTFT`) | 综合折扣 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `claude-opus-4.6` | Anthropic | `$5.00` | `$2.6570` | `$0.2657` | `$25.00` | `$13.2850` | `29.8` | `2.25s` | `46.86%` |
| `claude-sonnet-4.6` | Anthropic | `$3.00` | `$1.6902` | `$0.1690` | `$15.00` | `$8.4510` | `54.3` | `0.92s` | `43.66%` |
| `claude-sonnet-5.5` | Anthropic | `$2.00` | `$1.1796` | `$0.0590` | `$10.00` | `$5.8980` | `133.6` | `3.04s` | `41.02%` |
| `gpt-5.4` | OpenAI | `$2.50` | `$0.2642` | `$0.0264` | `$15.00` | `$1.5851` | `54.3` | `0.68s` | `89.43%` |
| `gpt-5.3-codex` | OpenAI | `$1.75` | `$1.0395` | `$0.1040` | `$14.00` | `$8.3160` | `133.6` | `0.50s` | `40.60%` |
| `gpt-5-mini` | OpenAI | `$0.25` | `$0.0400` | `$0.0048` | `$2.00` | `$0.3200` | `133.6` | `1.67s` | `84.00%` |
| `deepseek-v4-pro-0813` | DeepSeek | `$1.32` | `$0.0715` | `$0.0024` | `$3.96` | `$0.2146` | `73.3` | `2.25s` | `94.58%` |
| `deepseek-v4.1-flash` | DeepSeek | `$0.21` | `$0.0118` | `$0.000234` | `$0.78` | `$0.0439` | `133.6` | `4.11s` | `94.37%` |
| `deepseek-v3.2` | DeepSeek | `$0.26` | `$0.0676` | `$0.0207` | `$0.38` | `$0.0988` | `40.2` | `1.24s` | `74.00%` |
| `qwen3-coder` | Alibaba | `$0.30` | `$0.0068` | `$0.00225` | `$1.00` | `$0.0225` | `598.8` | `0.50s` | `97.75%` |
| `gemini-3-flash-preview` | Google | `$0.50` | `$0.0062` | `$0.000626` | `$3.00` | `$0.0375` | `180.3` | `3.04s` | `98.75%` |
| `gemini-3.1-pro-preview` | Google | `$2.00` | `$1.5800` | `$0.1580` | `$12.00` | `$9.4800` | `73.3` | `5.55s` | `21.00%` |

从真实采样指标能直观看出几个容易被忽视的工程结论：

- **交互首字响应最快梯队**：`gpt-5.3-codex`（`0.50s`）、`qwen3-coder`（`0.50s`）和 `gpt-5.4`（`0.68s`）、`claude-sonnet-4.6`（`0.92s`）都压在 `1s` 以内；而部分高折扣推理/大并发通道（如 `gemini-3.1-pro-preview` `5.55s`、`deepseek-v4.1-flash` `4.11s`）则更适合后台脚本或非实时批处理。
- **高吞吐极限梯队**：`qwen3-coder` 在测速样本中达到 `598.8 tok/s`，`gemini-3-flash-preview` 为 `180.3 tok/s`，`claude-sonnet-5.5` 与 `gpt-5.3-codex` 均为 `133.6 tok/s`，长补丁吐字非常干脆。

---

## 三、贴近实战的工作负载核算：`10M 输入 + 1M 输出`（含 `80%` 缓存命中）

为了避免单看「每百万 Token 单价」产生误判，我们直接按一个典型中大型 Agent 重构回合模型核算：**累计输入 `10M`（假设工具循环前缀缓存命中率 `80%`，即 `2M` 未命中全价输入 + `8M` `Cache Read`）+ 累计输出 `1M`**。

核算公式（以实际价格计算，官方列对比未打折无缓存基线）：

- 官方无缓存成本 $= 10 \times P_{\text{off\_in}} + 1 \times P_{\text{off\_out}}$
- 通道无缓存成本 $= 10 \times P_{\text{in}} + 1 \times P_{\text{out}}$
- 通道 80% 缓存成本 $= 2 \times P_{\text{in}} + 8 \times P_{\text{cacheIn}} + 1 \times P_{\text{out}}$
- `$1` 启用 80% 前缀缓存可跑总量（按常规 `4:1` 输入输出比，即 `0.16 in + 0.64 cacheRead + 0.20 out` 每 `1M` 计算）

| 模型 ID | 官方无缓存成本 | 路由无缓存成本 | 路由 80% 缓存成本 | 综合节省幅度 | `$1` 标准续航 | `$1` 缓存续航 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| `claude-opus-4.6` | `$75.00` | `$39.86` | **`$20.72`** | `-72.4%` | `0.21M` | `0.31M` |
| `claude-sonnet-4.6` | `$45.00` | `$25.35` | **`$13.18`** | `-70.7%` | `0.33M` | `0.48M` |
| `claude-sonnet-5.5` | `$30.00` | `$17.69` | **`$8.73`** | `-70.9%` | `0.47M` | `0.71M` |
| `gpt-5.3-codex` | `$31.50` | `$18.71` | **`$11.23`** | `-64.4%` | `0.40M` | `0.53M` |
| `gpt-5.4` | `$40.00` | `$4.23` | **`$2.32`** | `-94.2%` | `1.89M` | `2.66M` |
| `deepseek-v3.2` | `$2.98` | `$0.77` | **`$0.40`** | `-86.6%` | `13.54M` | `22.83M` |
| `deepseek-v4-pro-0813` | `$17.16` | `$0.93` | **`$0.38`** | `-97.8%` | `9.98M` | `17.89M` |
| `deepseek-v4.1-flash` | `$2.88` | `$0.16` | **`$0.07`** | `-97.6%` | `54.87M` | `92.46M` |
| `gemini-3-flash-preview` | `$8.00` | `$0.10` | **`$0.055`** | `-99.3%` | `80.06M` | `112.44M` |
| `qwen3-coder` | `$4.00` | `$0.09` | **`$0.054`** | `-98.7%` | `101.01M` | `142.45M` |

**这组算账结果最关键的工程启发有三点**：

1. **不要全链路只锁死一个旗舰模型**：即便开了 80% 缓存，`claude-opus-4.6` 一轮重度会话依然需要 `$20.72`；但如果只把架构评审和疑难排错留给 `claude-opus-4.6` / `claude-sonnet-4.6`，日常主力改成 **`gpt-5.4`（单轮仅 `$2.32`，`0.68s TTFT`）**，同等工作量的成本直接打穿十分之一。
2. **检索 / 子 Agent / 测试摘要交给低价高吞吐池**：像文件内容扫描、日志总结、单测补全这类高 Token 低容错压力的子任务，切换到 `deepseek-v4-pro-0813`（`$0.38 / 11M`）或 `qwen3-coder`（`$0.054 / 11M`、`598.8 tok/s`），`$1` 就能撑 `17.89M ~ 142.45M` Token。
3. **前缀缓存对长对话的收益极高**：哪怕通道本身已有 40%~90% 的公开折扣，配合 80% Prompt Cache 命中率仍能把单轮成本再砍掉接近一半（如 `claude-sonnet-4.6` 从 `$25.35` 降到 `$13.18`）。因此写工程 Prompt 时务必把**不变的规范文档与项目背景放在消息前缀**，避免每轮在 System Prompt 最前面插入动态时间戳破坏前缀哈希。

---

## 四、统一接入与可复现验证方式

如果要把上述多种模型同时接进 Claude Code、Codex CLI、Cline 或自己的 TypeScript / Python 服务，不必每个厂商单独注册账号与记一套环境变量，只需要注意区分两种兼容协议端点即可：

### 1. Claude Code CLI（走 Anthropic Messages 兼容端点）

注意 Anthropic 原生协议端点**不带 `/v1`**：

```bash
export ANTHROPIC_BASE_URL="https://api.bullmodel.com"
export ANTHROPIC_API_KEY="sk-your-key"
```

### 2. Codex CLI / OpenCode / Cline / OpenAI SDK（走 OpenAI `/v1` 端点）

```bash
export OPENAI_BASE_URL="https://api.bullmodel.com/v1"
export OPENAI_API_KEY="sk-your-key"
```

### 3. 本地一行命令行实时核对最新单价（无需 Key）

你可以直接抓公开 JSON 自己验证，或者在 IDE 内接入只读零密钥 MCP Server [`bullmodel-mcp`](https://github.com/BullModel/bullmodel-mcp)：

```bash
# 查看实时报价 JSON（CORS 开放）
curl -s https://www.bullmodel.com/assets/price-compare.json | head -c 500

# 或在 Claude Code 中一键添加实时查价与预算测算 MCP
claude mcp add bullmodel -- npx -y bullmodel-mcp
```

---

## 五、相关公开资源（零追踪链接 / 可直接验证）

- 实时价格对比与基准测速面板：[https://www.bullmodel.com/compare/](https://www.bullmodel.com/compare/) · [https://www.bullmodel.com/benchmarks/](https://www.bullmodel.com/benchmarks/)
- 在线模型目录与接口文档：[https://www.bullmodel.com/models/directory/](https://www.bullmodel.com/models/directory/) · [https://www.bullmodel.com/docs/](https://www.bullmodel.com/docs/)
- 交互式 Hugging Face Space 预算估算器：[https://huggingface.co/spaces/bullmodel/ai-model-pricing](https://huggingface.co/spaces/bullmodel/ai-model-pricing)
- 开放数据表（Parquet / JSONL）：[https://huggingface.co/datasets/bullmodel/llm-pricing-and-speed](https://huggingface.co/datasets/bullmodel/llm-pricing-and-speed)
