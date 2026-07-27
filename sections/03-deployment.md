# 3. Deployment & Inference

## API Access (Easiest Path)

Kimi K3 is available via API at **[platform.kimi.ai](https://platform.kimi.ai)** — select `kimi-k3` as the model. The API is **OpenAI/Anthropic-compatible**, meaning you can use existing SDKs with minimal changes. [CERTAINTY: HIGH]

```python
import openai

client = openai.OpenAI(
    base_url="https://api.kimi.ai/v1",
    api_key="your-api-key"
)

response = client.chat.completions.create(
    model="kimi-k3",
    messages=[{"role": "user", "content": "Explain MoE routing"}],
    reasoning_effort="max",  # Kimi K3 always has thinking enabled
    max_tokens=4096
)
```

## Self-Hosted Inference

Kimi K3 is recommended to run on three inference engines. All require significant hardware due to the 2.8T total parameter size (104B active).

### vLLM

Recommended engine. See the [vLLM recipes](https://github.com/vllm-project/vllm) for Kimi K3 configuration. [CERTAINTY: MEDIUM — referenced in model card, exact config may vary]

### SGLang

See the [SGLang cookbook](https://github.com/sgl-project/sglang) for specific Kimi K3 setup. [CERTAINTY: MEDIUM]

### TokenSpeed

See the [TokenSpeed recipes](https://github.com/tokenspeed/tokenspeed) for Kimi K3. [CERTAINTY: MEDIUM]

## Hardware Requirements (Estimated)

Kimi K3 uses **MXFP4 weights** (approximately 0.5 bytes per parameter) with **MXFP8 activations**. The 2.8T total parameters translate roughly to:

| Component | Size Estimate |
|-----------|---------------|
| Weights (MXFP4) | ~1.4 TB |
| Activations (MXFP8) | Variable (batch/context dependent) |
| KV Cache (1M context, 93 layers) | Significant — multi-GB per request |
| **Minimum GPUs** | 8× H100 (80GB) for basic inference |
| **Recommended** | 16× H100 or 8× H200 for production |

[CERTAINTY: MEDIUM — estimated from model specs; not officially published by Moonshot AI]

**Important:** The 104B activated parameters means inference cost is closer to a ~100B dense model than a 2.8T model. The 16/896 expert sparsity is the key efficiency gain.

## Quantization Details

- **MXFP4 weights**: 4-bit micro-exponent floating point — roughly 0.5 bytes per parameter
- **MXFP8 activations**: 8-bit micro-exponent floating point for activations during inference
- **Quantization-aware training (QAT)**: Applied from the SFT stage onward, meaning the model was trained to expect quantization — not a post-hoc conversion
- **Hardware compatibility**: MX formats are supported by NVIDIA H100/H200 (via FP8 with MX emulation) and upcoming hardware

[CERTAINTY: HIGH — from official model card]

## API Compatibility Notes

The Kimi API is **OpenAI/Anthropic-compatible**, which means:

- Standard `/v1/chat/completions` endpoint
- Standard message format (`role`, `content`)
- Tool calling via the standard `tools` array
- **Differences:** Kimi K3 always has thinking enabled; `reasoning_effort` is a top-level field (not inside messages). The `reasoning_content` field in responses must be preserved across multi-turn conversations.

## Sources

- Official model card (Deployment section): https://huggingface.co/moonshotai/Kimi-K3
- Kimi Platform API: https://platform.kimi.ai
- vLLM, SGLang, TokenSpeed: linked from model card
