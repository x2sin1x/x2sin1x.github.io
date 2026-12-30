---
title: "训推一致性与数据校验"
weight: 40
---

# 训推一致性与数据校验

给定同一个模型版本和输入，训推两端需要先确认在比较同一个目标 Token、同一个有效前缀和同一种概率定义。只对照解码后的文本容易漏掉聊天模板、特殊 Token、停止字符串裁剪和重新分词产生的差别。

## Token 和 Mask 如何对齐

序列 `[BOS, Q, A, EOS, PAD]` 中，预测 `A` 的 logits 来自 `Q` 所在位置，预测 `EOS` 的 logits 来自 `A` 所在位置。保存原始 Token ID、有效长度和结束原因，再按训练端移位后的目标位置构造 Loss Mask。EOS 和 PAD 共用 ID 时，按真实长度与结束规则划分，直接按 ID 过滤可能误删真实的 EOS。

Attention Mask 决定每个位置能读哪些上下文，Loss Mask 决定哪些目标位置计入训练。Packing 后，多条样本的注意力边界与目标位置都要保持。多轮工具返回属于可见上下文，相应位置通常不计入模型生成部分的损失。动作区间、组 ID 和评分应继续与原样本对应。

## 从结构到数值排查 Logprob

1. **核对身份**&#8203;。固定权重与 Tokenizer 版本、聊天模板、原始输入和引擎加载状态。逐项检查目标 Token ID、序列位置及有效前缀。
2. **核对概率定义**&#8203;。确认推理侧记录的是模型原始概率，还是温度变换、候选截断与重新归一化后的概率。比较前先统一定义，并排除意外的训练态 Dropout。
3. **定位首次偏差**&#8203;。比较有效位置的逐 Token 误差，记录绝对误差的分位数和极值。首个生成 Token 差异大时从提示边界与标签移位入手，长序列后段出现偏差时再查位置处理、缓存、精度和算子。
4. **分离后端差异**&#8203;。在相同输入上逐项改变 BF16 或低精度配置、注意力内核、并行归约和缓存设置。MoE 模型也要核对专家路由与后端配置。只报告带测量条件的误差容限，重复运行时同时记录配置与输入。

若训练器推进到了新权重，保存的采样 Logprob 仍描述生成时的行为。分段续采时，每段的该值都应和实际权重版本配对。可比较固定同版本的数值误差来定位系统问题，再单独观察版本变化造成的差异。

## 校验按三层执行

- **单步对齐**&#8203;。用固定权重、少量样本检查原始 Token、目标位置、Mask 和 Logprob。覆盖 EOS 与 PAD 同 ID、截断、工具观察和 Packing 边界。
- **端到端冒烟**&#8203;。串通生成、评分、训练和新权重发布。检查各边界的样本 ID、加载版本和完成状态，确认新版本能接收下一批请求。
- **恢复检查**&#8203;。在样本出队之后、训练更新提交之前，以及权重刚传完但未发布时分别注入故障。核对重启后的数据游标、训练版本和实际路由，检查重复消费和错标版本。

[PyTorch 数值精度](https://docs.pytorch.org/docs/stable/notes/numerical_accuracy.html) · [PyTorch 可复现性](https://docs.pytorch.org/docs/stable/notes/randomness.html) · [SGLang 固定版本采样器](https://github.com/sgl-project/sglang/blob/c8dc16dc2340673dbb8408129cd7897ad5aef4ec/python/sglang/srt/layers/sampler.py) · [verl 的采样概率字段说明](https://github.com/verl-project/verl/blob/565bc5ca267d56eaaf45a6f5d10a82ad4ca9ba29/docs/algo/rollout_corr.md)
