---
title: "在线后训练基础设施"
weight: 13
---

# 在线后训练基础设施

离线微调从固定数据集读取样本，在线推理向用户返回生成结果。在线后训练则把这两套基础设施接成闭环。推理引擎用指定版本的模型采集训练样本（Rollout），训练器消费评分后的样本，更新权重，再把新版本发布给推理引擎。在线强化学习是这种工作负载的一个典型例子。

::: mermaid
flowchart TB
    accTitle: 在线后训练的数据流和权重流
    Prompt["任务输入"] --> Rollout["Rollout 引擎"]
    Rollout --> Verify["评分或验证"]
    Verify --> Buffer["带版本的样本队列"]
    Buffer --> Trainer["训练器"]
    Trainer -. "导出、重分片、发布权重" .-> Rollout
:::

例如，推理实例用权重版本 42 为一道题生成回答，保留实际生成的 Token 和版本号。验证器按样本 ID 回传评分，训练器使用这批数据完成更新，发布版本 43。如果训推两端的并行布局不同，发布还要重新组织参数分片。推理实例校验新权重后开始接收版本 43 的请求，并按版本隔离缓存。

同步调度下，训练器可能等最慢的轨迹或评分。异步调度允许两端重叠执行，版本 42 生成的样本可能到训练器已推进到版本 44 时才被消费。此时样本处理既要看系统积压，也要遵守训练端接收样本的版本约束。

| 阶段 | 主要负载 | 先看什么 |
| --- | --- | --- |
| 生成 | Prefill、逐 Token 解码、KV Cache | 长度分布、批次长尾、有效轨迹吞吐 |
| 评分或验证 | 模型前向、规则检查或隔离环境执行 | 等待与执行耗时、环境配额、失败原因 |
| 训练 | 前向、反向、优化器、并行通信 | 有效 Token 吞吐、样本等待、显存峰值 |
| 发布 | 参数导出、重分片、传输、加载和校验 | 各阶段耗时、实例可用版本、切换失败率 |

## 阅读顺序

1. [Rollout 与样本交付](/knowledge-planet/ai-infra/online-post-training/rollout) · 从任务输入到可训练样本，理解批处理、长尾和完成状态。
2. [训推部署与权重发布](/knowledge-planet/ai-infra/online-post-training/deployment-and-weight-sync) · 选择 GPU 放置，跟踪一轮参数重分片和发布。
3. [异步调度与样本版本](/knowledge-planet/ai-infra/online-post-training/async-scheduling) · 管理同步屏障、背压、样本版本差和在途请求。
4. [训推一致性与数据校验](/knowledge-planet/ai-infra/online-post-training/data-correctness) · 核对 Token、Mask 和 Logprob 的语义与数值。
5. [Agent 轨迹与执行环境](/knowledge-planet/ai-infra/online-post-training/agent-environments) · 处理多轮工具调用、环境隔离、超时和结果回传。
6. [可观测性、恢复与性能分析](/knowledge-planet/ai-infra/online-post-training/operations-and-performance) · 定位闭环瓶颈，建立恢复边界，验证端到端收益。

[后训练](/knowledge-planet/ai-infra/training/post-training)比较不同数据来源带来的训练负载。[并行策略](/knowledge-planet/ai-infra/parallelism/)和[推理引擎](/knowledge-planet/ai-infra/inference/)解释本章复用的训练与生成组件。
