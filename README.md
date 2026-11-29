# Sri Harsha Gouru

[![Email](https://img.shields.io/badge/email-gourusriharsha1507%40gmail.com-111?style=flat-square)](mailto:gourusriharsha1507@gmail.com)

I take things apart until I understand them — models, kernels, protocols, binaries. Focused on **local LLM inference (AMD RDNA 4 / Vulkan, Apple ANE)**, **post-training RL**, and **multi-agent systems**.

### Selected Work

- **[inkling-vulkan](https://github.com/harsha-gouru/inkling-vulkan)** — Zero-framework C++17 + Vulkan 1.3 engine for `Inkling-2-Mini` on 1× AMD R9700 (native NVFP4/MXFP8): **500/500** exact match vs F32 `llama.cpp`, **111.9 tok/s** `--fp8` decode, **167.7 tok/s** speculative code decode, **1,380 tok/s** prefill.
- **[peft-hybrid-paper](https://github.com/harsha-gouru/peft-hybrid-paper)** — LoRA placement in hybrid SSM-attention models (Qwen3.5, Jamba): attention-only LoRA achieves 9× lower continual-learning perplexity with 5.6× fewer params.
- **[ane-gpu-speculative](https://github.com/harsha-gouru/ane-gpu-speculative)** — Speculative decoding on Apple Silicon using the Neural Engine as draft + GPU as verifier ([ANE notes](https://github.com/harsha-gouru/apple-neural-engine-notes)).
- **[devswarm](https://github.com/harsha-gouru/devswarm)** — Parallel multi-agent coding orchestrator with isolated git worktrees, budgets, and failure handling.

---

Open to **AI systems, inference, and agent-infra** roles or hard technical collaborations — reach out by email.
