# 5. Agent Framework — Kimi Code CLI

Kimi K3 is designed to be used with **Kimi Code CLI**, Moonshot AI's terminal-based coding agent framework. This is the recommended path for agentic coding workflows. [CERTAINTY: HIGH]

## What is Kimi Code CLI?

Kimi Code CLI is a terminal-based agent framework, comparable to Claude Code or Codex CLI. It provides:

- Terminal-based agentic coding sessions
- Full repository navigation and editing
- Tool orchestration (terminal, file, search)
- Model switching via `/model` command
- Native integration with Kimi K3's preserved thinking mode

[CERTAINTY: MEDIUM — framework mentioned in model card; exact feature set may vary]

## Setting Up Kimi Code CLI with Kimi K3

```bash
# Install Kimi Code CLI (check Moonshot AI docs for latest install method)
# Then select Kimi K3 as the model:
/model kimi-k3
```

[CERTAINTY: MEDIUM — install instructions not published in model card; verify with official docs]

## Why Kimi Code CLI over Generic Agent Frameworks

Kimi K3's **preserved thinking history** mechanism is deeply integrated into Kimi Code CLI. Using Kimi K3 with a generic agent framework (like standard LangChain or a custom loop) requires manually implementing the preserved thinking pattern from Section 4 — easy to get wrong. Kimi Code CLI handles this natively. [CERTAINTY: HIGH]

## OpenAI/Anthropic-Compatible API

If you prefer to use Kimi K3 with an existing agent framework (Claude Code, OpenCode, custom), use the API at `platform.kimi.ai` with the OpenAI/Anthropic-compatible endpoint:

```python
# Using Kimi K3 with any OpenAI-compatible agent framework
import openai

client = openai.OpenAI(
    base_url="https://api.kimi.ai/v1",
    api_key="your-api-key"
)

# Standard chat completions — works with any framework
# Just remember: always preserve reasoning_content in multi-turn
```

[CERTAINTY: HIGH]

## Agentic Strengths

Based on benchmark data (Section 2), Kimi K3's agent strengths are:

1. **MCP tool use** (MCPMark 94.5) — best available model for MCP-heavy workflows
2. **Sustained coding sessions** (SWE-Marathon 42.0) — excels at long engineering sessions
3. **Web browsing** (BrowseComp 91.2) — strong at navigating and extracting from web pages
4. **Deep search** (DeepSearchQA 95.0) — excellent at research synthesis
5. **Terminal operations** (Terminal-Bench 88.3) — competitive with the best

## Comparison: Kimi Code CLI vs Claude Code

| Aspect | Kimi Code CLI + K3 | Claude Code + Opus 4.8 |
|--------|-------------------|----------------------|
| MCP tool use | ★★★★★ (94.5) | ★★★★ (76.4) |
| Sustained sessions | ★★★★★ (42.0 SWE-Marathon) | ★★★★★ (40.0) |
| Office/desktop tasks | ★★★★ (63.3) | ★★★★ (63.9) |
| OS interaction | ★★★★ (58.3) | ★★★★ (55.7) |
| Reasoning depth | ★★★ (43.5 HLE) | ★★★★★ (49.8) |
| Cost (API) | TBD | TBD |
| Open weights | ✅ Yes | ❌ No |

## Sources

- Kimi K3 model card: https://huggingface.co/moonshotai/Kimi-K3
- Kimi Platform: https://platform.kimi.ai
- Kimi Code CLI: referenced in model card; check platform.kimi.ai for latest
