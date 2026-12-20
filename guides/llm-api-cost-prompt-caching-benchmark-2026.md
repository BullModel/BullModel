# Quantifying Multi-Turn Coding Agent API Costs: Prefix Cache Hits, TTFT, and Multi-Model Economics (2026 Snapshot)

Single-turn chat pricing hides what multi-turn coding agents (`Claude Code`, `Codex CLI`, `Cline`, `Roo Code`) actually spend. Because every tool call (`read_file`, `grep`, test verification) re-sends the repository prefix and conversation history, a single medium refactoring session commonly consumes **`10M` input tokens and `1M` output tokens**.

This note compares real-time per-1M rates, prefix-cache reads (`cacheIn`), measured throughput (`tok/s`), and time-to-first-token (`TTFT`) across 10 actively used coding models, plus a reproducible 10-line verification snippet so you can inspect updated market rates yourself.

> **Methodology & Reproducibility**: All figures below are computed directly from the public CORS-enabled catalog [`https://www.bullmodel.com/assets/price-compare.json`](https://www.bullmodel.com/assets/price-compare.json) captured on **2026-12-20** (`276` catalog entries; `222` in-stock general models after excluding out-of-stock or specialized deployments). No synthetic multipliers or estimated latencies are used.

---

## 1. Per-1M USD Rates & Speed Benchmarks (2026-12-20)

| Model ID | Provider | Official In | Live In | Cache Read | Official Out | Live Out | Measured `tok/s` | `TTFT` | Discount |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `claude-opus-4.6` | Anthropic | `$5.00` | `$2.6570` | `$0.2657` | `$25.00` | `$13.2850` | `29.8` | `2.25s` | `46.86%` |
| `claude-sonnet-4.6` | Anthropic | `$3.00` | `$1.6902` | `$0.1690` | `$15.00` | `$8.4510` | `54.3` | `0.92s` | `43.66%` |
| `claude-sonnet-5.5` | Anthropic | `$2.00` | `$1.1796` | `$0.0590` | `$10.00` | `$5.8980` | `133.6` | `3.04s` | `41.02%` |
| `gpt-5.4` | OpenAI | `$2.50` | `$0.2642` | `$0.0264` | `$15.00` | `$1.5851` | `54.3` | `0.68s` | `89.43%` |
| `gpt-5.3-codex` | OpenAI | `$1.75` | `$1.0395` | `$0.1040` | `$14.00` | `$8.3160` | `133.6` | `0.50s` | `40.60%` |
| `deepseek-v4-pro-0813` | DeepSeek | `$1.32` | `$0.0715` | `$0.0024` | `$3.96` | `$0.2146` | `73.3` | `2.25s` | `94.58%` |
| `deepseek-v4.1-flash` | DeepSeek | `$0.21` | `$0.0118` | `$0.000234` | `$0.78` | `$0.0439` | `133.6` | `4.11s` | `94.37%` |
| `deepseek-v3.2` | DeepSeek | `$0.26` | `$0.0676` | `$0.0207` | `$0.38` | `$0.0988` | `40.2` | `1.24s` | `74.00%` |
| `qwen3-coder` | Alibaba | `$0.30` | `$0.0068` | `$0.00225` | `$1.00` | `$0.0225` | `598.8` | `0.50s` | `97.75%` |
| `gemini-3-flash-preview` | Google | `$0.50` | `$0.0062` | `$0.000626` | `$3.00` | `$0.0375` | `180.3` | `3.04s` | `98.75%` |

---

## 2. Real Workload Math: `10M Input + 1M Output` at 80% Prefix Cache Hit Rate

Model workload: **`2M` uncached input + `8M` prefix-cache read + `1M` output**.

- **Official Uncached Baseline**: `10 * offIn + 1 * offOut`
- **Live Uncached**: `10 * ourIn + 1 * ourOut`
- **Live 80% Cache Hit**: `2 * ourIn + 8 * cacheIn + 1 * ourOut`
- **`$1` Cached Token Runway** (standard 4:1 input/output blend with 80% input cache hit: `0.16 * ourIn + 0.64 * cacheIn + 0.20 * ourOut` per 1M tokens)

| Model ID | Official (Uncached) | Live (Uncached) | Live (80% Cached) | Net Savings | `$1` Cached Runway |
| --- | ---: | ---: | ---: | ---: | ---: |
| `claude-opus-4.6` | `$75.00` | `$39.86` | **`$20.72`** | `-72.4%` | `0.31M tokens` |
| `claude-sonnet-4.6` | `$45.00` | `$25.35` | **`$13.18`** | `-70.7%` | `0.48M tokens` |
| `claude-sonnet-5.5` | `$30.00` | `$17.69` | **`$8.73`** | `-70.9%` | `0.71M tokens` |
| `gpt-5.3-codex` | `$31.50` | `$18.71` | **`$11.23`** | `-64.4%` | `0.53M tokens` |
| `gpt-5.4` | `$40.00` | `$4.23` | **`$2.32`** | `-94.2%` | `2.66M tokens` |
| `deepseek-v3.2` | `$2.98` | `$0.77` | **`$0.40`** | `-86.6%` | `22.83M tokens` |
| `deepseek-v4-pro-0813` | `$17.16` | `$0.93` | **`$0.38`** | `-97.8%` | `17.89M tokens` |
| `deepseek-v4.1-flash` | `$2.88` | `$0.16` | **`$0.07`** | `-97.6%` | `92.46M tokens` |
| `gemini-3-flash-preview` | `$8.00` | `$0.10` | **`$0.055`** | `-99.3%` | `112.44M tokens` |
| `qwen3-coder` | `$4.00` | `$0.09` | **`$0.054`** | `-98.7%` | `142.45M tokens` |

### Key Takeaways for Agent Builders

1. **Tiered model routing beats sticking to one model**: Reserving `claude-opus-4.6` or `claude-sonnet-4.6` for architecture reviews and routing everyday code edits to `gpt-5.4` (`0.68s` TTFT, `$2.32` per 11M-token cached session) or `deepseek-v4-pro-0813` (`$0.38` per session) cuts recurring spend by **80%–98%** without sacrificing interactive responsiveness.
2. **Keep system prefixes byte-identical**: Injecting timestamps or changing tool order at the top of the prompt invalidates prefix caching and roughly **doubles** session cost even on discounted endpoints.
3. **Sub-agents and file scanners belong on high-throughput models**: At `598.8 tok/s` (`0.50s` TTFT) for `qwen3-coder` and `180.3 tok/s` for `gemini-3-flash-preview`, map-reduce tasks finish in seconds at pennies per ten million tokens.

---

## 3. Reproduce Locally (No API Key Needed)

Inspect live numbers directly from the terminal:

```bash
curl -s https://www.bullmodel.com/assets/price-compare.json | \
  python3 -c "import sys,json; ms=json.load(sys.stdin)['models']; print([(m['id'],m['ourIn'],m['ourOut'],m['cacheIn'],m['tps'],m['ttft']) for m in ms if m['id'] in {'claude-sonnet-4.6','gpt-5.4','deepseek-v4.1-flash','qwen3-coder'}])"
```

Or connect the zero-key read-only MCP server (`MIT`, zero runtime dependencies) to query rates and simulate budgets inside Claude Code / Cursor / Cline:

```bash
claude mcp add bullmodel -- npx -y bullmodel-mcp
```

And if you decide to switch coding agents to a unified OpenAI or Anthropic gateway:

- **Claude Code CLI (Anthropic Messages — omit `/v1`)**:
  ```bash
  export ANTHROPIC_BASE_URL="https://api.bullmodel.com"
  export ANTHROPIC_API_KEY="sk-your-key"
  ```
- **Codex CLI / OpenCode / TypeScript AI SDK (`@ai-sdk/openai-compatible`)**:
  ```ts
  import { createOpenAICompatible } from '@ai-sdk/openai-compatible';

  const bullmodel = createOpenAICompatible({
    name: 'bullmodel',
    baseURL: 'https://api.bullmodel.com/v1',
    apiKey: process.env.BULLMODEL_API_KEY,
  });
  ```

---

## Resources

- Live Comparison & Latency Benchmarks: [bullmodel.com/compare](https://www.bullmodel.com/compare/) · [bullmodel.com/benchmarks](https://www.bullmodel.com/benchmarks/)
- Interactive Hugging Face Calculator: [huggingface.co/spaces/bullmodel/ai-model-pricing](https://huggingface.co/spaces/bullmodel/ai-model-pricing)
- Tabular Dataset (229 rows + Parquet): [huggingface.co/datasets/bullmodel/llm-pricing-and-speed](https://huggingface.co/datasets/bullmodel/llm-pricing-and-speed)
- MCP Server Source (`npx -y bullmodel-mcp`): [github.com/BullModel/bullmodel-mcp](https://github.com/BullModel/bullmodel-mcp)
