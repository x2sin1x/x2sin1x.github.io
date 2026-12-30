---
title: "训练 / 微调"
date: 2026-09-22T18:00:00+08:00
weight: 7
---

# 训练 / 微调

这一章介绍训练系统如何支持预训练、后训练和资源受限的参数高效微调，并讨论框架选型、显存优化与训练平台的工程取舍。

本章节内容：

1. [预训练](/knowledge-planet/ai-infra/training/pretraining)——scaling law、数据管道与训练循环。
2. [后训练](/knowledge-planet/ai-infra/training/post-training)——监督微调、离线偏好训练和在线后训练的负载差异。
3. [参数高效微调](/knowledge-planet/ai-infra/training/peft)——LoRA 家族：不动基座，只训增量。
4. [训练框架选型](/knowledge-planet/ai-infra/training/training-frameworks)——Megatron、DeepSpeed、FSDP 与 Accelerate 的结构与取舍。
5. [显存优化与 Offload](/knowledge-planet/ai-infra/training/memory-optimization)——显存四要素估算、激活检查点、ZeRO-Offload 与 CPU/NVMe offload。
6. [训练 Infra](/knowledge-planet/ai-infra/training/training-infra)——数据管道、恢复一致性、实验管理与长上下文/多模态挑战。

采样、评分、训练和权重发布如何形成闭环，见 [在线后训练基础设施](/knowledge-planet/ai-infra/online-post-training/)。

并行策略（DP/TP/PP/SP/EP 的机制与数学）已独立成[并行策略](/knowledge-planet/ai-infra/parallelism/)章。贯穿本章的分析工具是[芯片架构](/knowledge-planet/ai-infra/hardware/chip-architecture)篇建立的 Roofline 与 $6ND$ 计算量公式：&#8203;**每种显存技巧、每个框架组件，本质上都是在算力、显存、带宽、通信四本账之间找新的平衡点**&#8203;。
