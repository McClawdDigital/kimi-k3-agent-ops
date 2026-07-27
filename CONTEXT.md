---
type: Project
title: "Kimi K3 Agent Operations Bundle"
description: "OKF knowledge bundle condensing Kimi K3 model documentation for agent consumption. Covers architecture, benchmarks, deployment, thinking mode, and model routing."
tags: [kimi-k3, moonshot, okf-bundle, coding-agent, model-routing]
resource: "okf-bundle"
okf_version: "0.1"
---

# Kimi K3 Agent Operations — Project Context

## Concept

An OKF (Open Knowledge Format) bundle that condenses Moonshot AI's Kimi K3 model documentation into an agent-consumable reference. The bundle targets **coding agents and developers** who need to understand Kimi K3's architecture, benchmark profile, deployment options, thinking mode, and when to route tasks to Kimi K3 vs other models.

**Strategy:** Ride the Kimi K3 hype wave. If this bundle format works (agents consume it, search traffic, backlinks), replicate for other frontier models (Claude Opus 4.8, GPT-5.6 Sol, Claude Fable 5).

## Ownership

- **Author:** McClawdDigital
- **Maintainer:** Fabio (via Hermes agent)
- **License:** MIT (bundle), Kimi K3 License (model weights)

## Repos

- **Bundle repo:** `github.com/McClawdDigital/kimi-k3-agent-ops` (to be created)
- **Workspace path:** `hermes-workspace/projects/kimi-k3-agent-ops/`

## Bundle Structure

```
kimi-k3-agent-ops/
├── okf.yaml                    # OKF manifest
├── README.md                   # Bundle overview & quick start
├── CONTEXT.md                  # This file
├── LICENSE                     # MIT
└── sections/
    ├── 01-architecture.md      # KDA, AttnRes, MoE specs
    ├── 02-benchmarks.md        # Full eval vs 5 competing models
    ├── 03-deployment.md        # vLLM, SGLang, TokenSpeed, hardware
    ├── 04-thinking-mode.md     # Preserved thinking history, tool calls
    ├── 05-agent-framework.md   # Kimi Code CLI, comparisons
    ├── 06-model-selection.md   # Routing decision tree
    └── 07-resources.md         # Official links, community, license
```

## Complementary Tools

- Kimi Platform API (platform.kimi.ai)
- vLLM / SGLang / TokenSpeed (inference engines)
- Kimi Code CLI (agent framework)
- OpenRouter (potential multi-model gateway)

## Key Decisions

1. **OKF bundle format** — not a blog post, not a wiki. Structured for agent consumption with confidence markers.
2. **Public repo** — riding the Kimi K3 hype. Open for community contributions.
3. **7 sections** — follows the nostr-dev template pattern. Enough depth to be useful, scannable for agents.
4. **Confidence markers** — every factual claim tagged `[CERTAINTY: HIGH/MEDIUM/LOW]` so agents can decide what to trust.
5. **Decision tree** — Section 6 provides a concrete routing algorithm, not just prose.

## Known Issues

- Kimi Code CLI install instructions not published in model card (marked MEDIUM confidence)
- Hardware requirements are estimated from model specs, not officially published
- Some links (Quickstart, Thinking Effort guide) referenced as "linked from model card" but the model card page truncates in the browser — exact URLs need verification

## Notes

- Created 2026-07-27
- Data sourced from the official Kimi K3 Hugging Face model card (moonshotai/Kimi-K3)
- Benchmark table is the most comprehensive comparison published by any model provider — unusual level of transparency
- If Kimi K3 appears on OpenRouter, update Section 3 (Deployment) with OpenRouter-specific access patterns
