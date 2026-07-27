# 6. When to Use Kimi K3

## Decision Tree: Should you route this task to Kimi K3?

```
TASK: Agent needs to...

├─ Use MCP tools extensively?
│  └─ YES → Use Kimi K3 (MCPMark 94.5, best available)
│
├─ Sustain a long coding session (1+ hours)?
│  └─ YES → Use Kimi K3 (SWE-Marathon 42.0, best for sustained work)
│
├─ Browse the web and synthesize findings?
│  └─ YES → Use Kimi K3 (BrowseComp 91.2, DeepSearchQA 95.0)
│
├─ Solve a hard reasoning puzzle or logic problem?
│  └─ YES → Use Claude Fable 5 (HLE-Full 53.3 vs K3 43.5)
│
├─ Do office/desktop productivity tasks?
│  └─ YES → Use Claude Fable 5 (OfficeQA Pro 69.9 vs K3 63.3)
│
├─ Need open weights for self-hosting?
│  └─ YES → Use Kimi K3 (only open 3T-class model)
│     NOTE: Self-hosting requires 8-16× H100 GPUs
│
├─ Do critical thinking / adversarial evaluation?
│  └─ YES → Use GPT-5.6 Sol (CritPt 32.3 vs K3 23.4)
│
├─ Process documents or videos?
│  └─ YES → Use Kimi K3 (OmniDocBench 91.1, Video-MME 90.0)
│
└─ RUN A MIXED WORKLOAD?
   └─ Prefer Kimi K3 for the MCP/coding/browsing parts
      Prefer Claude Fable 5 for the reasoning/office parts
      Consider a multi-model router
```

## Strengths Summary

| Strength | Evidence | Best For |
|----------|----------|----------|
| MCP tool use | MCPMark 94.5 (leader) | Agent workflows with many MCP servers |
| Sustained coding | SWE-Marathon 42.0 (leader) | Long engineering sessions, refactors |
| Web browsing | BrowseComp 91.2 (leader) | Research synthesis, data extraction |
| Program synthesis | ProgramBench 77.8 (leader) | Code generation, algorithm design |
| Document understanding | OmniDocBench 91.1 (leader) | PDFs, forms, scanned documents |
| Open weights | Full weights released | Self-hosting, research, fine-tuning |
| Context window | 1M tokens | Massive repositories, long documents |

## Weaknesses Summary

| Weakness | Evidence | Use Alternative |
|----------|----------|-----------------|
| Hard reasoning | HLE-Full 43.5 (-9.8 vs Fable 5) | Claude Fable 5, GPT-5.6 |
| Critical thinking | CritPt 23.4 (-8.9 vs GPT-5.6) | GPT-5.6 Sol |
| OS interaction | OSWorld 2.0 58.3 (-7.8 vs Fable 5) | Claude Fable 5 |
| Office productivity | OfficeQA Pro 63.3 (-6.6 vs Fable 5) | Claude Fable 5 |
| Post-training | PostTrainBench 36.6 (-4.8 vs Fable 5) | Claude Fable 5 |
| Self-hosting cost | 8-16× H100 minimum | Use API (platform.kimi.ai) |

## Multi-Model Routing Pattern

For agent frameworks that support model routing, here's a recommended split:

```python
def route_task(task_type: str, requires_open_weights: bool = False) -> str:
    if requires_open_weights:
        return "kimi-k3"  # Only open 3T-class model

    routing = {
        "mcp_tool_use": "kimi-k3",          # MCPMark 94.5
        "sustained_coding": "kimi-k3",       # SWE-Marathon 42.0
        "web_browsing": "kimi-k3",           # BrowseComp 91.2
        "document_processing": "kimi-k3",    # OmniDocBench 91.1
        "code_generation": "kimi-k3",        # ProgramBench 77.8
        "hard_reasoning": "claude-fable-5",  # HLE-Full 53.3
        "critical_thinking": "gpt-5.6-sol",  # CritPt 32.3
        "office_tasks": "claude-fable-5",    # OfficeQA Pro 69.9
        "os_interaction": "claude-fable-5",  # OSWorld 2.0 66.1
    }
    return routing.get(task_type, "kimi-k3")  # Default to K3
```

[CERTAINTY: HIGH — routing based on benchmark data from Section 2]

## Sources

- All benchmark data from official model card: https://huggingface.co/moonshotai/Kimi-K3
