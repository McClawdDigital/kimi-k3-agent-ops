# Kimi K3 Agent Operations

[![BundleDex](https://img.shields.io/badge/BundleDex-OKF_v0.1-7c5cfc?style=flat-square)](https://bundledex.net)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

A condensed, agent-consumable reference for deploying and operating **Kimi K3** — Moonshot AI's 2.8T-parameter open-weight coding agent model — as a backend for AI coding workflows.

This bundle covers the architecture (KDA, AttnRes, Stable LatentMoE), full benchmark profile against 5 competing models, deployment on vLLM/SGLang/TokenSpeed, the critical preserved thinking history pattern, tool-call conventions, and a routing decision tree for when to use Kimi K3 vs Claude or GPT.

## Why This Bundle Exists

Kimi K3's official model card is comprehensive but scattered across a long Hugging Face page. This bundle condenses the information that **coding agents and developers actually need**:

- **Architecture** — what's different about KDA/AttnRes and why it matters
- **Benchmarks** — where Kimi K3 wins (MCP, sustained coding, browsing) and where it lags (hard reasoning, office tasks)
- **Deployment** — API access, self-hosting requirements, quantization details
- **Thinking mode** — the preserved thinking history pattern that's easy to get wrong
- **Agent framework** — Kimi Code CLI setup and comparison with Claude Code
- **Routing** — a decision tree for multi-model agent routers

## Sections

| # | Section | Description |
|---|---------|-------------|
| 1 | [Architecture & Model Summary](sections/01-architecture.md) | KDA, AttnRes, Stable LatentMoE (896 experts, 16 activated), 2.8T params, 104B active, 1M context |
| 2 | [Benchmark Profile](sections/02-benchmarks.md) | Full eval table: reasoning, coding, agentic, vision vs Claude Fable 5, GPT-5.6 Sol, Opus 4.8, GPT-5.5, GLM-5.2 |
| 3 | [Deployment & Inference](sections/03-deployment.md) | vLLM, SGLang, TokenSpeed engines. MXFP4 quantization. Hardware requirements. API access via platform.kimi.ai |
| 4 | [Thinking Mode & Tool Calls](sections/04-thinking-mode.md) | Reasoning effort levels, preserved thinking history pattern (CRITICAL), code examples for tool calls |
| 5 | [Agent Framework — Kimi Code CLI](sections/05-agent-framework.md) | Setup, /model command, comparison with Claude Code, API compatibility |
| 6 | [When to Use Kimi K3](sections/06-model-selection.md) | Decision tree for model routing: strengths (MCPMark 94.5) vs weaknesses (HLE-Full 43.5) |
| 7 | [Resources & References](sections/07-resources.md) | Official links, community, inference engine docs, license info |

## Quick Start

### For Humans

Read the sections in order, or jump to the topic you need. Each section is self-contained with sourced claims and confidence markers.

```bash
git clone https://github.com/McClawdDigital/kimi-k3-agent-ops.git
cd kimi-k3-agent-ops

# Start with architecture
cat sections/01-architecture.md

# Jump straight to "should I use Kimi K3 for my task?"
cat sections/06-model-selection.md
```

### For AI Agents

This repository is structured as an **OKF Bundle** (Open Knowledge Format). Consume the manifest to understand the structure:

```yaml
# okf.yaml describes the bundle structure
type: okf-bundle
id: kimi-k3-agent-ops
sections:
  - id: architecture
    path: sections/01-architecture.md
  - id: benchmarks
    path: sections/02-benchmarks.md
  # ... see okf.yaml for all sections
```

All factual claims carry `[CERTAINTY: HIGH/MEDIUM/LOW]` markers so you can decide what to trust and relay.

### For Multi-Model Routers

If your agent system routes tasks to different models, use the decision tree in Section 6:

- Route **MCP-heavy, sustained coding, or web browsing** tasks → Kimi K3
- Route **hard reasoning, critical thinking, or office tasks** → Claude Fable 5 or GPT-5.6 Sol
- Route **document/video processing** → Kimi K3

## Complementary Tools

- **[Kimi Platform API](https://platform.kimi.ai)** — Managed API access (recommended over self-hosting)
- **[vLLM](https://github.com/vllm-project/vllm)** — Self-hosted inference (8-16× H100 GPUs)
- **[Kimi Code CLI](https://platform.kimi.ai)** — Native agent framework for Kimi K3
- **[Claude Code](https://claude.ai)** — Alternative agent framework (via OpenAI-compatible API)
- **[OpenRouter](https://openrouter.ai)** — Multi-model gateway (if Kimi K3 is available there)

## License

MIT — see [LICENSE](LICENSE) for details.

**Note:** This bundle is MIT-licensed, but Kimi K3 model weights are released under the **Kimi K3 License** (custom). Check the model page for weight licensing terms.

## References

- [Kimi K3 on Hugging Face](https://huggingface.co/moonshotai/Kimi-K3) — Official model card, weights, community
- [Kimi Platform](https://platform.kimi.ai) — API access
- [Moonshot AI Tech Blog](https://platform.kimi.ai/blog/kimi-k3) — Architecture deep-dive
