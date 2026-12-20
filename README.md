<div align="center">
  <h1>BullModel — Unified AI API Gateway</h1>
  <p><b>One Key for 246+ Live Models &middot; OpenAI &amp; Anthropic Compatible &middot; Real-Time Market Pricing</b></p>
  <p>
    <a href="https://www.bullmodel.com/">Website</a> &bull;
    <a href="https://www.bullmodel.com/compare/">Pricing Comparison</a> &bull;
    <a href="https://www.bullmodel.com/benchmarks/">Speed Benchmarks</a> &bull;
    <a href="https://www.bullmodel.com/docs/">Docs</a> &bull;
    <a href="https://www.bullmodel.com/console/sign-in">Console (GitHub / Google / Email)</a> &bull;
    <a href="https://marketplace.visualstudio.com/items?itemName=BullModel.bullmodel-gateway">VS Code Extension</a> &bull;
    <a href="https://open-vsx.org/extension/BullModel/bullmodel-gateway">OpenVSX</a> &bull;
    <a href="https://discord.gg/7Ga5FXStjb">Discord ($1 Trial)</a> &bull;
    <a href="https://x.com/BullModel">X (@BullModel)</a>
  </p>
  <p>
    <a href="https://www.bullmodel.com/compare/">
      <img src="https://www.bullmodel.com/badges/bullmodel-live.svg" alt="BullModel Live Pricing" />
    </a>
    <a href="https://www.bullmodel.com/guides/deepseek-api/">
      <img src="https://www.bullmodel.com/badges/deepseek-live.svg" alt="DeepSeek Live Rate" />
    </a>
    <a href="https://glama.ai/mcp/servers/BullModel/bullmodel-mcp">
      <img src="https://glama.ai/mcp/servers/BullModel/bullmodel-mcp/badges/score.svg" alt="BullModel/bullmodel-mcp MCP server" />
    </a>
  </p>
  <img src="https://www.bullmodel.com/share.jpg" alt="BullModel — 246+ Models, One API" width="100%" />
</div>

---

### Developer Ecosystem & Tools (Free &amp; Zero-Telemetry)

| Integration | Install / Link | Purpose |
| --- | --- | --- |
| **MCP Server (Node / `npx`)** | `npx -y bullmodel-mcp` · [npm](https://www.npmjs.com/package/bullmodel-mcp) · [Official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=bullmodel) | Read-only live pricing, `$1` budget simulator &amp; setup generator inside Claude Code / Cursor / Cline |
| **MCP Server (Python / `uvx`)** | `uvx bullmodel-mcp` · [Repo](https://github.com/BullModel/bullmodel-mcp-py) | Zero-dependency Python MCP server supporting OpenAI SDK, Anthropic SDK, LiteLLM &amp; LangChain |
| **n8n Community Node** | `n8n-nodes-bullmodel` · [npm](https://www.npmjs.com/package/n8n-nodes-bullmodel) · [Repo](https://github.com/BullModel/n8n-nodes-bullmodel) | Native n8n chat completion, model listing &amp; live pricing/speed lookup (`usableAsTool: true`) |
| **VS Code / Cursor / Windsurf Extension** | [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=BullModel.bullmodel-gateway) · [OpenVSX](https://open-vsx.org/extension/BullModel/bullmodel-gateway) · [Repo](https://github.com/BullModel/bullmodel-vscode) | Sidebar 1-click setup for Cline, Roo Code, Claude Code &amp; Codex CLI |
| **Agent Skills (`SKILL.md`)** | `npx skills add BullModel/bullmodel-skills` · [Repo](https://github.com/BullModel/bullmodel-skills) | Reusable rate lookup &amp; endpoint routing skills |
| **Hugging Face Pricing Space** | [ai-model-pricing](https://huggingface.co/spaces/bullmodel/ai-model-pricing) | Interactive 220+ model calculator &amp; live speed inspector |
| **Hugging Face Dataset** | [llm-pricing-and-speed](https://huggingface.co/datasets/bullmodel/llm-pricing-and-speed) | Open Parquet/JSONL dataset of live pricing, cache &amp; TPS telemetry |

---

### Guides &amp; Benchmarks

- **246+ Model Pricing Comparison**: [www.bullmodel.com/compare/](https://www.bullmodel.com/compare/)
- **Live Throughput &amp; TTFT Leaderboard**: [www.bullmodel.com/benchmarks/](https://www.bullmodel.com/benchmarks/)
- **Claude Code Setup (`ANTHROPIC_BASE_URL`)**: [www.bullmodel.com/guides/claude-code-api/](https://www.bullmodel.com/guides/claude-code-api/)
- **DeepSeek API Setup &amp; Rates**: [www.bullmodel.com/guides/deepseek-api/](https://www.bullmodel.com/guides/deepseek-api/)
- **Coding Agents &amp; MCP Guide**: [www.bullmodel.com/guides/coding-agents-mcp/](https://www.bullmodel.com/guides/coding-agents-mcp/)
- **Agent Bill Breakdown &amp; Prefix Cache Math (ZH)**: [guides/claude-code-codex-cache-cost-breakdown.md](guides/claude-code-codex-cache-cost-breakdown.md)
- **Zero-Key MCP &amp; Multi-Model Workflow Guide (ZH)**: [guides/mcp-multi-model-routing-workflow.md](guides/mcp-multi-model-routing-workflow.md)
- **2026 Coding Agent Cost &amp; Cache Benchmarks (EN)**: [guides/llm-api-cost-prompt-caching-benchmark-2026.md](guides/llm-api-cost-prompt-caching-benchmark-2026.md)

---

### Quick Start (Claude Code / Codex CLI / OpenAI SDK)

```bash
# Anthropic Messages / Claude Code CLI (no /v1 suffix)
export ANTHROPIC_BASE_URL="https://api.bullmodel.com"
export ANTHROPIC_AUTH_TOKEN="sk-your-key"

# OpenAI Compatible / Codex CLI / OpenCode / DeepSeek Harness
export OPENAI_BASE_URL="https://api.bullmodel.com/v1"
export OPENAI_API_KEY="sk-your-key"
```

- **Sign In / API Key**: Instant **GitHub**, **Google**, or **Email** login at [www.bullmodel.com/console/sign-in](https://www.bullmodel.com/console/sign-in)
- **Billing**: Prepaid USD per 1M tokens, zero monthly fees, no minimum spend, balance never expires (`Alipay`, `Visa/Mastercard`, `USDT` from `$1`).
- **Community Rewards**: Join [Discord](https://discord.gg/7Ga5FXStjb) for a **`$1` welcome trial code**, and enjoy **`+10%` first-deposit bonus** (`$10+`).
