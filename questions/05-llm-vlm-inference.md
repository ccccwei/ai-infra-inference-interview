# 五、LLM / VLM 推理引擎与核心调度（vLLM / SGLang / TRT-LLM）

[← 返回总目录](../README.md)

## 5.1 计算特征与 KV Cache

- [ ] **Q44.** 为什么 LLM 推理的 Prefill 和 Decode 阶段硬件瓶颈完全不同？`🔥🔥🔥🔥🔥` `一面/二面`
  - 追问 1：Decode 既然是访存受限，为什么增大 Batch Size 不能无限制提升吞吐？
  - 追问 2：长上下文 Decode 时，为什么 Attention 比 FFN 线性层更吃显存带宽？
- [ ] **Q45.** 现场推导：给定模型层数、Head 数、精度、上下文长度和并发 Batch Size（如 Llama-3-70B，8K 上下文，并发 32），KV Cache 占用多少显存？`🔥🔥🔥🔥🔥` `一面/二面`
- [ ] **Q46.** 除了模型权重和 KV Cache，大模型推理时 GPU 显存还有哪些“隐藏大户”？vLLM 里 `--gpu-memory-utilization 0.9` 剩下的 10% 显存留给了什么？`🔥🔥🔥🔥` `一面/二面`
- [ ] **Q47.** 从 MHA → MQA → GQA → DeepSeek MLA，注意力机制是如何一步步压缩 KV Cache 的？`🔥🔥🔥🔥🔥` `一面/二面`
  - 追问 1：MLA 在推理 Decode 阶段是如何通过“矩阵吸收”避免还原完整 K/V 的？
  - 追问 2：MLA 中为什么需要解耦 RoPE（Decoupled RoPE）？
  - 追问 3：当 TP 度大于 GQA 的 KV Head 数时，显存和通信会发生什么变化？

## 5.2 显存管理与批处理调度

- [ ] **Q48.** vLLM 的 PagedAttention 解决了传统推理的哪些显存痛点？Logical Block 与 Physical Block 是怎么映射管理的？`🔥🔥🔥🔥🔥` `一面/二面`
  - 追问 1：分页管理会带来哪些额外开销？`block_size` 设太大或太小各有什么问题？
  - 追问 2：Copy-on-Write（写时复制）在 Beam Search 和 Prefix Caching 里是怎么配合工作的？
  - 追问 3：显存打满触发抢占（Preemption）时，Swap 和 Recompute 两种策略如何取舍？
- [ ] **Q49.** Continuous Batching（迭代级调度）相比 Static Batching 解决了什么问题？核心调度流程是什么？`🔥🔥🔥🔥🔥` `一面/二面`
- [ ] **Q50.** 什么是 Chunked Prefill？它如何平衡长 Prompt 的 TTFT 与同卡 Decode 请求的 TPOT？`🔥🔥🔥🔥🔥` `一面/二面`
- [ ] **Q51.** 为什么要做 PD 分离（Prefill-Decode Disaggregation）？跨节点 KV Cache 传输瓶颈怎么解？`🔥🔥🔥🔥🔥` `二面/三面`
  - 追问 1：什么业务场景下不适合上 PD 分离？
  - 追问 2：如何实现 Layer-wise 异步 KV 传输并与计算重叠？
  - 追问 3：线上流量输入/输出长度比例波动时，P 节点和 D 节点配比怎么动态调整？

## 5.3 主流引擎源码架构、投机解码与 MoE

- [ ] **Q52.** vLLM、SGLang、TensorRT-LLM 在架构设计和工程选型上各有什么优劣？`🔥🔥🔥🔥` `一面/二面`
- [ ] **Q53.** vLLM V1 相比 V0 在进程解耦（API Server / EngineCore / ZeroMQ）、统一 Scheduler 与降低 Python 调度开销上做了哪些重大重构？`🔥🔥🔥🔥` `二面`
- [ ] **Q54.** SGLang 的 RadixAttention 如何实现自动前缀缓存？SGLang 的 Overlap Scheduling（Zero-Overhead Scheduler）与前端 DSL 解耦又各自解决了什么问题？`🔥🔥🔥🔥` `一面/二面`
  - 追问 1：结构化输出（JSON Schema / Regex）为什么在传统推理中很慢？压缩有限状态机（Compressed FSM）和 Jump-forward 是怎么加速的？
- [ ] **Q55.** 投机解码（Speculative Decoding）如何做到提速且数学上无损？DeepSeek 的 MTP（Multi-Token Prediction）在推理侧如何充当自投机草稿头？`🔥🔥🔥🔥` `二面`
  - 追问 1：独立小模型 Draft、Medusa、EAGLE、MTP 各有什么区别？
  - 追问 2：推理框架接入投机解码时，KV Cache 回滚与批处理调度需要做哪些改造？
  - 追问 3：为什么高并发大 Batch 场景下，投机解码收益会衰减甚至变成负优化？
- [ ] **Q56.** MoE（混合专家）模型在推理部署时会遇到哪些特有瓶颈（显存、EP All-to-All 通信、负载不均、算子碎片化）？常见优化手段有哪些？`🔥🔥🔥🔥` `二面`

## 5.4 多模态（VLM）推理部署

- [ ] **Q57.** 现代多模态大模型（VLM，如 LLaVA / Qwen-VL）的端到端推理流程是什么？部署时如何应对高分辨率带来的视觉 Token 膨胀、动态分辨率 Batching、Vision Encoder 异构算子调度以及多模态 KV Cache 复用？`🔥🔥🔥🔥` `二面`
