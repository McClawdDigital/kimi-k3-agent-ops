# 1. Architecture & Model Summary

## What is Kimi K3?

Kimi K3 is Moonshot AI's most capable open-weight model. It is the **world's first open 3T-class model** — a 2.8 trillion-parameter Mixture-of-Experts architecture designed for frontier intelligence across long-horizon coding, knowledge work, and reasoning.

Released under the **Kimi K3 License**, the full weights are available on Hugging Face at [moonshotai/Kimi-K3](https://huggingface.co/moonshotai/Kimi-K3). [CERTAINTY: HIGH]

## Key Innovations

### Kimi Delta Attention (KDA) & Attention Residuals (AttnRes)

The architectural breakthrough. KDA replaces standard attention in 69 of 93 layers (remaining 24 use Gated MLA). Combined with AttnRes, this yields **~2.5× improvement in overall scaling efficiency** over Kimi K2 (K2.6). [CERTAINTY: HIGH]

### Stable LatentMoE

The MoE router activates **16 out of 896 experts** per token (plus 2 shared experts), using a Stable LatentMoE framework that prevents the training instability common in large MoE models. **104B activated parameters** out of 2.8T total — massive capacity with reasonable inference cost. [CERTAINTY: HIGH]

### Native Multimodality

Kimi K3 is natively multimodal — text and images are processed within the same model, not via a separate vision adapter. The vision encoder is **MoonViT-V2** (401M parameters). Video is also supported. [CERTAINTY: HIGH]

### 1-Million-Token Context Window

Full 1,048,576-token context, making it suitable for massive repository analysis, long engineering sessions, and deep research. [CERTAINTY: HIGH]

## Model Specs at a Glance

| Parameter | Value |
|-----------|-------|
| Architecture | Mixture-of-Experts (MoE) |
| Total Parameters | 2.8T |
| Activated Parameters | 104B |
| Layers | 93 (1 dense, 92 MoE) |
| Attention Layers | 69 KDA + 24 Gated MLA |
| Attention Hidden Dim | 7168 |
| Attention Heads | 96 |
| Latent MoE Dim | 3584 |
| MoE Hidden Dim (per Expert) | 3072 |
| Experts | 896 |
| Selected per Token | 16 |
| Shared Experts | 2 |
| Vocabulary | 160K |
| Context Length | 1,048,576 |
| Quantization | MXFP4 weights / MXFP8 activations (QAT) |
| Vision Encoder | MoonViT-V2 (401M) |
| Activation | SiTU-GLU |
| Modalities | Text, Image |

[CERTAINTY: HIGH — from official model card]

## Quantization: MXFP4

Kimi K3 applies **quantization-aware training (QAT)** from the SFT stage onward. Weights are stored in MXFP4 format with MXFP8 activations. This is not post-training quantization — the model was trained to be quantization-aware, making it broadly compatible with hardware that supports MX formats. [CERTAINTY: HIGH]

## License

Weights released under the **Kimi K3 License**. Read the full terms at the Hugging Face model page. The license permits research and deployment but is not a standard open-source license (not MIT/Apache). Check the specific terms before commercial deployment. [CERTAINTY: HIGH]

## Sources

- Official model card: https://huggingface.co/moonshotai/Kimi-K3
- Tech Blog: https://platform.kimi.ai/blog/kimi-k3
- Full Report: linked from the model card
