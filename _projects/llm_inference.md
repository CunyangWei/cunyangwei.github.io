---
layout: page
title: LLM inference
description: Jun 2026 – Present
img:
importance: 0
category: research
---

CacheSplice is a self-speculative inference system for long-context LLMs that achieves low
GPU memory, high speed, and high accuracy together.

- Shares a **single KV cache** between drafting and verification at different precisions,
  eliminating both the draft model and the extra KV cache.
- Drafts with a **low-bit KV cache** on the GPU, and splices residual bits back from host
  memory for only the important entries during verification.
- Designed **attention kernels** that compute directly on the packed bits.
- Reduced KV cache usage in GPU memory by up to **5.5x** and improved decoding throughput by
  up to **3.3x** over vLLM on A100 systems, while matching full-precision accuracy.

Preprint, 2026. [arXiv](https://arxiv.org/abs/2612.45583) &middot; [PDF](https://arxiv.org/pdf/2612.45583)
