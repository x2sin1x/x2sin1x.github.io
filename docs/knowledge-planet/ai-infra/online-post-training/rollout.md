---
title: "Rollout 与样本交付"
weight: 10
---

# Rollout 与样本交付

在线后训练的采样端可以复用 [vLLM 或 SGLang](/knowledge-planet/ai-infra/inference/engine-landscape) 的推理执行能力。交付接口面向训练器，需要把原始生成记录和评分结果按样本关联起来，让训练器能重建上下文和对齐目标 Token。

## 一条样本记录哪些信息

请求携带样本 ID、输入 Token、生成限制和任务配置。同一个输入有多个候选时，再带上组 ID。结果中记录实例实际加载的权重版本、实际输出 Token、有效长度和结束原因。训练器需要实际采样概率时，由采样端按约定提供所选 Token 的对数概率（Logprob）。温度、Top-k、Top-p 等设置会改变生成时的概率分布，接口需说明返回值来自哪个处理阶段。

下面是一个示意数据契约，Token ID 和概率仅用于说明字段对应关系。

```json
{
  "sample_id": "task-17-candidate-0",
  "group_id": "task-17",
  "policy_version": 42,
  "prompt_ids": [101, 205],
  "response_ids": [88, 2],
  "behavior_logprobs": [-0.7, -0.1],
  "finish_reason": "eos"
}
```

| 结束原因 | 交付约定 |
| --- | --- |
| EOS | 记为模型正常结束，按任务约定决定 EOS 是否计入训练。 |
| 停止字符串 | 记录停止规则和原始 Token。展示文本可以裁掉停止字符串。 |
| 长度上限 | 标记已截断，评分和训练分别按配置处理。 |
| 超时或取消 | 记录执行状态，由调度器决定重试、丢弃或按协议续采。 |

完成生成和通过验证是两个事件。一个答案可以正常生成、随后被验证器判错，也可能因为验证服务故障而暂时无评分。重试场景下用样本 ID 关联结果，用尝试 ID 区分执行，避免两次完成都进入训练队列。

## 变长请求与训练批次

[连续批处理](/knowledge-planet/ai-infra/inference/continuous-batching)可以在较短请求结束时及时补位，[前缀缓存](/knowledge-planet/ai-infra/inference/prefix-caching)可复用相同提示的计算。同步训练仍可能需要等齐一批完整样本，尤其是输入很长或单组候选完成时间相差很大时。长上下文要同时看 Prefill 计算、驻留 KV Cache 和续采时的重算成本。采用[投机采样](/knowledge-planet/ai-infra/inference/speculative-decoding)时，训练记录要对应引擎最终接受的 Token 及其采样概率语义，草稿提案属于引擎内部中间状态。

交付给训练端后，Padding 用占位 Token 补齐变长样本，Packing 则把独立样本放入同一序列以减少空算。Packing 需要保持样本边界、注意力隔离、位置编码和标签对齐。按长度重新组批时，还要保留样本与组 ID，保证评分和每段 Token 对得上。[训推一致性与数据校验](/knowledge-planet/ai-infra/online-post-training/data-correctness)

## 系统案例：RollPacker 的长尾批处理

![RollPacker 图 3。短轮先收集最先完成的一批请求，未完成的 Prompt 进入长轮处理。](rollout/rollpacker-tail-batching.png)

短轮启动多于所需数量的 Prompt，先收集完成的一批。仍未完成的 Prompt 进入队列，集中到长轮处理。这样同步边界仍然存在，但多数轮次等待长尾请求的时间可以减少。评估时还要统计被延后样本的长度和任务分布，防止吞吐收益掩盖覆盖变化。[RollPacker，arXiv v1 原图 3](https://arxiv.org/html/2509.21009v1#S3.F3) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
