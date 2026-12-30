---
title: "训推部署与权重发布"
weight: 20
---

# 训推部署与权重发布

训练器、Rollout 引擎和评分组件各自占用不同资源。训练器需要优化器状态和训练激活，推理引擎需要推理权重和 KV Cache，评分可以由独立的 GPU 模型或 CPU 验证服务执行。训练方法若需要参考模型前向或价值模型，还要将对应权重、激活和通信计入容量。冻结参数可以省去该角色的优化器状态，前向计算与参数驻留仍有成本。

## GPU 放置与执行时序

| 方式 | 收益 | 需要预算的成本 |
| --- | --- | --- |
| 训推共置 | 复用 GPU，训练和采样分阶段占用设备 | 切换时释放或迁移优化器状态、权重和缓存，必要时重分片 |
| 训推分离 | 独立配置池规模、并行方式和批大小 | 跨设备池传输权重和样本，多机拓扑、网络争用及各池空闲时间 |

放置与时序是两个决策。训推分离也可以采用同步批次屏障。训推同卡切换时，即使 GPU 已经就位，显存装得下的训练布局也可能与推理布局不同。多机部署还要明确各角色的设备和通信组，避免权重发布与训练集合通信争用同一链路。[集群调度](/knowledge-planet/ai-infra/platform/cluster-scheduling) · [集合通信](/knowledge-planet/ai-infra/distributed/collective-communication)

OpenRLHF 的 Ray 编排可用来观察控制器如何启动不同角色和分配资源。Ray 的资源声明用于调度，实际设备可见性、GPU 显存和进程隔离仍需核对。slime 将 Megatron 训练端和 SGLang 采样端通过数据缓冲衔接，便于分别追踪训练完成、样本交付和权重更新。[OpenRLHF 固定入口](https://github.com/OpenRLHF/OpenRLHF/blob/26494490bc237f6c3af62dab6117e6bbb0a78dba/openrlhf/cli/train_ppo_ray.py) · [slime 固定入口](https://github.com/THUDM/slime/blob/79aa41a884ab0bf65222c94418f6357d3c31192b/train.py)

## 一次发布的五个步骤

1. **导出**&#8203;。从已完成的训练更新获取一致的参数快照。训练恢复用的优化器状态和数据游标由 Checkpoint 管理。
2. **重分片**&#8203;。按逻辑参数名、形状、精度和切分轴建立映射。还原融合 QKV、专家分片和量化尺度的对应关系。比如沿同一轴从四片变两片，需要按原顺序拼接相邻分片。
3. **传输**&#8203;。通过适合拓扑的通信通道、共享内存或文件发送权重，记录目标版本和分片清单。传输通道完成后，目标 Worker 才能确认接收状态。
4. **加载**&#8203;。在约定的请求边界更新参数，并按版本处理缓存。保留旧实例服务时，请求路由必须能区分版本。
5. **校验并发布**&#8203;。核对参数结构和实例加载状态，并用固定输入比较输出或目标 Token 的 Logprob。只把校验完成的实例纳入新版本路由。失败时继续由完整旧实例提供服务，或者回滚、重载上一个可用版本后再恢复接单。

[vLLM 权重更新文档](https://docs.vllm.ai/en/stable/training/weight_updates/) · [NeMo RL 权重更新文档](https://docs.nvidia.com/nemo/rl/latest/guides/refit.html)

## 系统案例：HybridFlow 的共卡重分片

::: mermaid
flowchart TB
    accTitle: HybridFlow 在四张 GPU 上切换训练和生成布局
    Train["训练：TP 2，DP 2<br/>GPU 0＋1 和 GPU 2＋3 各承载一份分片模型"]
    Generate["生成：TP 1，4 个副本<br/>每张 GPU 持有一份完整模型"]
    Next["回到训练：TP 2，DP 2<br/>恢复两组训练布局"]
    Train -->|"组内聚合权重分片"| Generate
    Generate -->|"汇总生成结果，恢复分片"| Next
:::

训练时，GPU 0 和 GPU 1 各持有部分参数。切到生成时，它们组内聚合权重，各自拿到完整模型，独立处理不同输入。生成完成后，再汇总结果并恢复训练布局。相同的设备放置仍要承担布局切换成本。上图是根据原图绘制的四卡示意。[HybridFlow，EuroSys 2025，原图 7](https://arxiv.org/html/2409.19256v2#S5.F7) · [verl 固定源码入口](https://github.com/verl-project/verl/blob/565bc5ca267d56eaaf45a6f5d10a82ad4ca9ba29/verl/trainer/main_ppo.py)
