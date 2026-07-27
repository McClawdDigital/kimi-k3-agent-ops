# 7. Resources & References

## Official Sources

| Resource | URL | Notes |
|----------|-----|-------|
| **Model on Hugging Face** | https://huggingface.co/moonshotai/Kimi-K3 | Model card, weights, community |
| **Kimi Platform API** | https://platform.kimi.ai | API access, select `kimi-k3` |
| **Tech Blog** | https://platform.kimi.ai/blog/kimi-k3 | Announcement & architecture deep-dive |
| **Full Report** | Linked from model card | Technical paper with full details |
| **Moonshot AI** | https://moonshot.ai | Company homepage |

## Community & Support

| Channel | Link |
|---------|------|
| Hugging Face Community | https://huggingface.co/moonshotai/Kimi-K3/discussions |
| Discord | Linked from model card |
| Twitter/X | @moonshotai |
| ModelScope | Linked from model card |
| Support Email | support@moonshot.ai |

## Inference Engine Documentation

| Engine | Link | Notes |
|--------|------|-------|
| vLLM (recipes) | https://github.com/vllm-project/vllm | Recommended engine |
| SGLang (cookbook) | https://github.com/sgl-project/sglang | Alternative engine |
| TokenSpeed (recipes) | https://github.com/tokenspeed/tokenspeed | Alternative engine |

## API Documentation

| Doc | URL |
|-----|-----|
| Kimi K3 Quickstart | https://platform.kimi.ai/docs (linked from model card) |
| Thinking Effort Guide | Linked from model card |
| Vision Input Guide | Linked from model card |
| Tool Calling Guide | Linked from model card |
| Context Caching Guide | Linked from model card |

## License

Kimi K3 is released under the **Kimi K3 License** (custom license, not MIT/Apache). Key points:

- **Weights are open** — freely available for download
- **Research use** — permitted
- **Deployment** — permitted under the license terms
- **Not a standard open-source license** — check the specific terms before commercial deployment

Read the full license at: https://huggingface.co/moonshotai/Kimi-K3 (click "License: kimi-k3")

## Related Models in the Kimi Family

| Model | Status | Notes |
|-------|--------|-------|
| Kimi K3 | **Current** (Jul 2026) | 2.8T MoE, native multimodal, open weights |
| Kimi K2.6 | Previous generation | K2.6 architecture, ~2.5× less scaling efficient |
| Kimi K2 | Earlier generation | Pre-Stable LatentMoE |

## Citation

If using Kimi K3 in research:

```
@article{moonshot2026kimi-k3,
  title={Kimi K3: Open-Weight Native Multimodal Agentic Model},
  author={Moonshot AI},
  year={2026},
  url={https://huggingface.co/moonshotai/Kimi-K3}
}
```

## Contributing to This Bundle

This bundle is maintained as part of the McClawdDigital OKF collection. To contribute:

1. Fork the repo at https://github.com/McClawdDigital/kimi-k3-agent-ops
2. Update sections with new information (new benchmarks, new inference engines, API changes)
3. Submit a PR

For questions or corrections, open an issue on the GitHub repo.
