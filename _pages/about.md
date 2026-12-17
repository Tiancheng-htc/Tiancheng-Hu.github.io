---
permalink: /
title: "About me"
excerpt: "About me"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

I’m a third-year Ph.D. student at Peking University (PKU), advised by Prof. Tao Xie.
# Research

My research focuses on **GPU cluster systems and efficient AI infrastructure**, with an emphasis on resource management, heterogeneous computing, high-performance communication, and large-scale training stability and observability for AI workloads.

- **GPU scheduling and sharing:** microsecond-scale preemption for SLO-oriented GPU sharing ([Hummingbird](https://arxiv.org/abs/2601.04071)).
- **Heterogeneous GPU computing:** kernel-granularity disaggregation for efficient large-model inference ([FluidGPU](https://arxiv.org/abs/2604.10180), SC 2026).
- **Communication for AI systems:** fabric-native communication for production supernodes ([StrataCL](https://arxiv.org/abs/2607.26444)).
- **Serverless LLM serving:** multi-tier lossless-compressed weight loading and cluster scheduling for fast cold starts ([Poppins](https://arxiv.org/abs/2612.15109)).
- **Efficient LLM and MoE inference:** asynchronous expert execution for MoE prefill ([CascadeEP](https://arxiv.org/abs/2609.33252), ICLR 2027), disaggregated indexer-as-a-service for sparse-attention serving ([IndexServe](https://arxiv.org/abs/2611.41127), ICLR 2027), position-independent KV caching ([EPIC](https://arxiv.org/abs/2410.15332), ICML 2025), and sparse attention for reasoning and long decoding ([RaaS](https://aclanthology.org/2025.findings-acl.131/), ACL Findings 2025; [Lil](https://aclanthology.org/2026.findings-acl.91/), ACL Findings 2026).
- **Large-scale RL training stability and observability:** runtime tracing, low-overhead always-on diagnostics, and fault tolerance for large-scale post-training clusters.

My work in software engineering includes synthesizing replay-verified trajectories for coding agents ([ASSERT](https://openreview.net/forum?id=RODTcb3w1P), ICLR 2027) and fine-grained code clone detection ([Tamer](https://dl.acm.org/doi/10.1145/3597926.3598040), ISSTA 2023). I also studied structural mining for LLM reasoning over cybersecurity networks ([GRASP](https://icdm2026.neu.edu.cn/DetailedSessions/list.htm), ICDM 2026).

If you are interested in collaborating with me, please feel free to contact me.

[Email](mailto:tiancheng.hu@stu.pku.edu.cn) (tiancheng.hu@stu.pku.edu.cn)

# Internships

- **ByteDance, Seed Infra.** · July 2026 – Present<br>
  Stability and observability of large-scale reinforcement learning (RL) training.

- **Huawei, Noah's Ark Lab.** · July 2025 – June 2026<br>
  CM384 memory management and communication.

- **Ant Group** · February 2024 – June 2025<br>
  GPU sharing.

# Publications

{% include publications-list.md %}

# Talks

{% include talks-list.md %}
