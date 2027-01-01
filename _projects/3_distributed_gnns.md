---
layout: page
title: distributed GNNs
description: Dec 2024 – Present
img:
importance: 3
category: research
---

Scaling graph learning to billion-edge graphs and thousands of GPUs, covering full-graph GNN
training, mini-batch GNN training, and graph transformers.

#### Plexus — 3D Parallel Full-graph GNN Training &middot; *SC 2025* &middot; [PDF](/assets/pdf/plexus.pdf)

- Proposed a novel **3D parallel algorithm** that addresses the memory, communication,
  and load-balancing challenges of large-scale GNN training.
- Designed a **performance model** to automatically select optimal 3D virtual GPU grid
  configurations, and a **double-permutation scheme** to achieve near-perfect load
  balancing for sparse graph data.
- Achieved unprecedented scalability up to **2048 GPUs** on the Frontier and Perlmutter
  supercomputers, delivering up to a **54.2x speedup** over state-of-the-art frameworks.

<p>
  <a href="/assets/paper_web/plexus/" class="btn btn-sm z-depth-0" role="button">Website</a>
</p>

#### ScaleGNN — Communication-free Sampling and 4D Hybrid Parallelism &middot; *Preprint 2026* &middot; [arXiv](https://arxiv.org/abs/2604.02651)

- Extended the design to mini-batch training with a **communication-free sampling** scheme
  that removes inter-GPU communication from neighbor sampling and feature gathering.
- Combined 3D parallel matrix multiplication with data parallelism in a **4D hybrid
  parallelism** strategy.
- Scaled to **2048 GPUs** on Perlmutter and **2048 GCDs** on Frontier, with a **3.5x**
  end-to-end training speedup over the state-of-the-art baseline on ogbn-products.

#### Asterism — 3D Parallel Sparse Attention for Graph Transformers &middot; *Preprint 2026* &middot; [arXiv](https://arxiv.org/abs/2612.35924)

- Developed a distributed training framework for graph transformers that scales to graphs
  with **billions of edges** and millions of nodes on over a thousand GPUs.
- Proposed a **3D hybrid parallel** approach and **fused graph attention kernels** for highly
  sparse graphs.
- Achieved up to **3.7x** speedup over the parallel strategies of prior work on Perlmutter.
