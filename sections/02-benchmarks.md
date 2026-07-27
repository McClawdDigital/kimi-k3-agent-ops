# 2. Benchmark Profile

Kimi K3's model card provides one of the most comprehensive benchmark comparisons published by any model provider. Below is the full evaluation table with five competing frontier models, organized by domain.

All data from the official model card. [CERTAINTY: HIGH — primary source]

## Reasoning & Knowledge

| Benchmark | Kimi K3 (max) | Claude Fable 5 (max) | GPT-5.6 Sol (max) | Claude Opus 4.8 (max) | GPT-5.5 (xhigh) | GLM-5.2 (max) |
|-----------|---------------|----------------------|--------------------|----------------------|------------------|---------------|
| GPQA Diamond | **93.5** | 92.6 | 94.1 | 91.0 | 93.5 | 91.2 |
| CritPt | 23.4 | 28.6 | **32.3** | 20.9 | 27.1 | 20.9 |
| AA-LCR | **74.7** | 70.0 | 73.7 | 67.7 | 74.3 | 71.3 |
| HLE-Full | 43.5 / 56.0 | **53.3 / 63.0** | 44.5 / 58.0 | 49.8 / 57.9 | 41.4 / 52.2 | — |

**Take:** Kimi K3 is competitive with GPT-5.6 Sol on GPQA Diamond and leads on AA-LCR. Lags behind Claude Fable 5 significantly on HLE-Full (hardest reasoning benchmark).

## Coding

| Benchmark | Kimi K3 (max) | Claude Fable 5 (max) | GPT-5.6 Sol (max) | Claude Opus 4.8 (max) | GPT-5.5 (xhigh) | GLM-5.2 (max) |
|-----------|---------------|----------------------|--------------------|----------------------|------------------|---------------|
| DeepSWE | 67.5 | 70.0 | **73.0** | 59.0 | 67.0 | 46.2 |
| ProgramBench | **77.8** | 76.8 | 77.6 | 71.9 | 70.8 | 63.7 |
| Terminal-Bench 2.1 | 88.3 | 88.0 | **88.8** | 84.6 | 83.4 | 82.7 |
| FrontierSWE | 81.2 | **86.6** | 71.3 | 66.7 | 64.9 | 67.3 |
| SWE-Marathon | **42.0** | 35.0 | 39.0 | 40.0 | 14.0 | 13.0 |
| PostTrainBench | 36.6 | **41.4** | 34.6 | 34.1 | 28.4 | 34.3 |
| MLS-Bench-Lite | 48.3 | **49.9** | 46.2 | 42.8 | 35.5 | 40.4 |
| SciCode | 58.7 | **60.2** | 56.1 | 53.5 | 56.1 | 50.5 |
| Kimi Code Bench 2.0 | 72.9 | **76.9** | 64.8 | 71.7 | 69.0 | 64.2 |

**Take:** Kimi K3 wins on SWE-Marathon (sustained engineering) and ProgramBench. Competitive on Terminal-Bench. Claude Fable 5 leads on FrontierSWE and Kimi Code Bench. The **SWE-Marathon dominance (42.0 vs second-place 40.0)** is the most notable result — Kimi K3 sustains long engineering sessions better than any other model tested.

## Agentic

| Benchmark | Kimi K3 (max) | Claude Fable 5 (max) | GPT-5.6 Sol (max) | Claude Opus 4.8 (max) | GPT-5.5 (xhigh) | GLM-5.2 (max) |
|-----------|---------------|----------------------|--------------------|----------------------|------------------|---------------|
| BrowseComp | **91.2** | 88.0 | 90.4 | 84.3 | 84.4 | — |
| DeepSearchQA (F1) | **95.0** | 94.2 | — | 93.1 | — | — |
| ResearchRubrics | **76.2** | — | 73.8 | 73.5 | 64.0 | 71.1 |
| GDPval-AA v2 (Elo) | 1686 | **1747** | 1736 | 1593 | 1491 | 1510 |
| Toolathlon-Verified | 76.5 | **77.9** | 74.9 | 76.2 | 73.5 | 59.9 |
| MCPMark-Verified | **94.5** | 87.4 | 92.9 | 76.4 | 92.9 | — |
| MCP-Atlas | 84.2 | **84.7** | 83.6 | 83.6 | 82.8 | 82.6 |
| AutomationBench | **30.8** | 29.1 | 29.7 | 27.2 | 22.7 | 12.9 |
| JobBench | 54.3 | **57.4** | 45.4 | 48.4 | 38.3 | 43.4 |
| AA-Briefcase (Elo) | 1548 | **1583** | 1495 | 1354 | 1158 | 1260 |
| Agents' Last Exam | 28.3 | 25.7† | **29.6** | 27.0 | 26.6 | 20.4 |
| APEX-Agents | 41.0 | **43.3** | 39.9 | 39.4 | 38.5 | 35.6 |
| OfficeQA Pro | 63.3 | **69.9** | 63.2 | 63.9 | 60.9 | 41.4 |
| SpreadsheetBench 2 | **34.8** | 34.7 | 32.4 | 31.6 | 29.1 | 28.1 |
| OSWorld-Verified | 84.8 | **85.0** | 83.0 | 83.4 | 79.0 | — |
| OSWorld 2.0 | 58.3 | **66.1** | 62.6 | 55.7 | 49.5 | — |
| SaaS-Bench | 60.1 | — | **61.4** | 56.1 | 43.8 | — |

**The standout result:** **MCPMark-Verified 94.5** — Kimi K3 leads all models on MCP tool usage by a significant margin (+2.6 over GPT-5.6, +7.1 over Claude Fable 5). If your agent workflow is MCP-heavy, Kimi K3 is the best model available.

## Vision

| Benchmark | Kimi K3 (max) | Claude Fable 5 (max) | GPT-5.6 Sol (max) | Claude Opus 4.8 (max) | GPT-5.5 (xhigh) |
|-----------|---------------|----------------------|--------------------|----------------------|------------------|
| WorldVQA ForceAnswer | 51.0 | **56.7** | 41.8 | 39.1 | 38.5 |
| OmniDocBench | **91.1** | 89.8 | 85.8 | 87.9 | 89.4 |
| PerceptionBench | 58.5 | 57.2 | **59.7** | 47.2 | 55.8 |
| Video-MME (w. sub) | **90.0** | — | 89.5 | 86.0 | 89.3 |
| MMVU | **82.1** | — | 81.2 | 79.2 | 81.7 |
| MMMU-Pro | 81.6 / 83.4 | 81.2 / 86.5 | **83.0 / 84.6** | 78.9 / 82.7 | 81.2 / 83.2 |
| CharXiv (RQ) | 84.8 / 91.3 | **88.9 / 93.5** | 84.6 / 89.1 | 80.5 / 89.9 | 84.1 / 89.0 |

**Take:** Kimi K3 leads on OmniDocBench (document understanding) and Video-MME (video). Competitive on MMMU-Pro. Lags significantly on WorldVQA ForceAnswer.

## Summary: Where Kimi K3 Wins

| Domain | Leader | Margin |
|--------|--------|--------|
| **MCP tool use** | Kimi K3 (94.5) | +7.1 over Claude Fable 5 |
| **Sustained coding (SWE-Marathon)** | Kimi K3 (42.0) | +2.0 over Claude Opus 4.8 |
| **Program synthesis (ProgramBench)** | Kimi K3 (77.8) | +0.2 over GPT-5.6 |
| **Document understanding (OmniDocBench)** | Kimi K3 (91.1) | +1.3 over Claude Fable 5 |
| **Deep search (DeepSearchQA)** | Kimi K3 (95.0) | +1.9 over Claude Fable 5 |
| **Web browsing (BrowseComp)** | Kimi K3 (91.2) | +0.8 over GPT-5.6 |
| **Spreadsheets** | Kimi K3 (34.8) | +0.1 over Claude Fable 5 |

## Where Kimi K3 Lags

| Domain | Kimi K3 | Best Model | Gap |
|--------|---------|------------|-----|
| **Hard reasoning (HLE-Full)** | 43.5/56.0 | Claude Fable 5 (53.3/63.0) | -9.8 |
| **Critical thinking (CritPt)** | 23.4 | GPT-5.6 Sol (32.3) | -8.9 |
| **OS interaction (OSWorld 2.0)** | 58.3 | Claude Fable 5 (66.1) | -7.8 |
| **Office tasks (OfficeQA Pro)** | 63.3 | Claude Fable 5 (69.9) | -6.6 |
| **Post-training (PostTrainBench)** | 36.6 | Claude Fable 5 (41.4) | -4.8 |

The pattern: Kimi K3 dominates on **agentic tool use and sustained engineering** but struggles with **pure reasoning depth and office productivity** compared to Claude Fable 5.

## Sources

- Official model card benchmark table: https://huggingface.co/moonshotai/Kimi-K3
- Full Report: linked from the model card
