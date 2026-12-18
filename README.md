<div align="center">
  <h1>BullModel — Unified AI API Gateway</h1>
  <p><b>One Key for 243+ Live Models &middot; OpenAI &amp; Anthropic Compatible &middot; Real-Time Market Pricing</b></p>
  <p>
    <a href="https://www.bullmodel.com/?utm_source=github&utm_medium=profile">Website</a> &bull;
    <a href="https://www.bullmodel.com/models/?utm_source=github&utm_medium=profile">Live Prices</a> &bull;
    <a href="https://www.bullmodel.com/docs/?utm_source=github&utm_medium=profile">Docs</a> &bull;
    <a href="https://www.bullmodel.com/console/sign-in?utm_source=github&utm_medium=profile">Console / Get Key</a> &bull;
    <a href="https://open-vsx.org/extension/BullModel/bullmodel-gateway">OpenVSX Extension</a> &bull;
    <a href="https://glama.ai/mcp/servers/BullModel/bullmodel-mcp">Glama MCP</a> &bull;
    <a href="https://discord.gg/7Ga5FXStjb">Discord ($1 Trial)</a> &bull;
    <a href="https://x.com/BullModel">X (@BullModel)</a>
  </p>
  <p>
    <a href="https://glama.ai/mcp/servers/BullModel/bullmodel-mcp">
      <img src="https://glama.ai/mcp/servers/BullModel/bullmodel-mcp/badges/score.svg" alt="BullModel/bullmodel-mcp MCP server" />
    </a>
  </p>
  <img src="https://www.bullmodel.com/share.jpg" alt="BullModel — 240+ Models, One API" width="100%" />
</div>

---

### Developer Ecosystem & Tools (Free &amp; Zero-Telemetry)

| Integration | Install / Link | Purpose |
| --- | --- | --- |
| **VS Code / Cursor / Windsurf Extension** | [OpenVSX Marketplace](https://open-vsx.org/extension/BullModel/bullmodel-gateway) · [Repo](https://github.com/BullModel/bullmodel-vscode) | Sidebar 1-click config generator (`Cline`, `Roo Code`, `Claude Code`, `Codex`) + `$1` budget simulator |
| **MCP Server (`stdio`)** | `npx -y github:BullModel/bullmodel-mcp` · [Glama (A TDQS)](https://glama.ai/mcp/servers/BullModel/bullmodel-mcp) | Read-only live pricing, throughput &amp; setup tools inside MCP clients |
| **Agent Skills (`SKILL.md`)** | `npx skills add BullModel/bullmodel-skills` · [Repo](https://github.com/BullModel/bullmodel-skills) | Reusable rate lookup &amp; endpoint routing skills for Claude Code / Codex / Cursor / Antigravity |
| **Orca Plugin** | [Orca Plugin Directory](https://orca.dev/plugins/bullmodel/bullmodel-gateway) | Live model hub &amp; setup companion for Orca |

---

### Live Highlight Rates (`https://api.bullmodel.com/v1`)

| Model | Input / 1M | Output / 1M | Cache Hit / 1M | Measured Speed |
| --- | ---: | ---: | ---: | ---: |
| [`deepseek-v4.1-flash-1017`](https://www.bullmodel.com/models/deepseek-v4.1-flash-1017/?utm_source=github&utm_medium=profile) | `$0.00909` | `$0.0424` | `$0.000181` | `180.3 tok/s` |
| [`glm-4.7-flash`](https://www.bullmodel.com/models/glm-4.7-flash/?utm_source=github&utm_medium=profile) | `$0.000522` | `$0.003202` | `$0.000078` | `180.3 tok/s` |
| [`qwen3-coder-next`](https://www.bullmodel.com/models/qwen3-coder-next/?utm_source=github&utm_medium=profile) | `$0.00216` | `$0.0144` | `$0.001261` | `443.7 tok/s` |
| [`claude-haiku-4.5`](https://www.bullmodel.com/models/claude-haiku-4.5/?utm_source=github&utm_medium=profile) | `$0.4756` | `$2.38` | `$0.0476` | `180.3 tok/s` |
| [`claude-sonnet-5.5`](https://www.bullmodel.com/models/claude-sonnet-5.5/?utm_source=github&utm_medium=profile) | `$0.9366` | `$4.68` | `$0.0468` | `180.3 tok/s` |
| [`gpt-5.2-codex`](https://www.bullmodel.com/models/gpt-5.2-codex/?utm_source=github&utm_medium=profile) | `$2.38` | `$19.04` | `$0.238` | `808.4 tok/s` |
| [`claude-opus-4.6`](https://www.bullmodel.com/models/claude-opus-4.6/?utm_source=github&utm_medium=profile) | `$1.11` | `$5.54` | `$0.1109` | `29.8 tok/s` |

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

- **Billing**: Prepaid USD per 1M tokens, zero monthly fees, no minimum spend, balance never expires (`Alipay`, `Visa/Mastercard`, `USDT` from `$1`).
- **Community Rewards**: Join [Discord](https://discord.gg/7Ga5FXStjb) for a **`$1` welcome trial code**, and enjoy **`+10%` first-deposit bonus** (`$10+`).
