# 06 · LLM / VLM 推理引擎与调度

[返回题库](../README.md) · [必刷 20 题](../guides/top-20.md) · [岗位路线](../guides/learning-roadmap.md)

[计算特征与显存估算](#q44) · [注意力机制与 KV Cache](#q47) · [分页管理与前缀复用](#q48) · [批处理与请求调度](#q49) · [引擎选型与源码架构](#q52) · [投机解码](#q55) · [MoE 推理](#q56) · [多模态推理](#q57)

## 计算特征与显存估算

<a name="q44"></a>

### Q44 · Prefill 与 Decode 瓶颈

- [ ] `必刷` `一面/二面` 为什么 LLM 推理的 Prefill 和 Decode 阶段硬件瓶颈完全不同？
  - 追问 1：Decode 既然是访存受限，为什么增大 Batch Size 不能无限制提升吞吐？
  - 追问 2：长上下文 Decode 时，为什么 Attention 比 FFN 线性层更吃显存带宽？

关联题　[Q16 Roofline 与算术强度](./02-system-cpu-gpu-basics.md#q16) · [Q72 Decode 速度上界](./08-profiling-debugging.md#q72)

<a name="q45"></a>

### Q45 · KV Cache 显存估算

- [ ] `必刷` `一面/二面` 现场推导：给定模型层数、Head 数、精度、上下文长度和并发 Batch Size（如 Llama-3-70B，8K 上下文，并发 32），KV Cache 占用多少显存？

关联题　[Q47 从 MHA 到 MLA](#q47) · [Q72 Decode 速度上界](./08-profiling-debugging.md#q72)

<a name="q46"></a>

### Q46 · 显存预算与额外开销

- [ ] `重点` `一面/二面` 除了模型权重和 KV Cache，大模型推理时 GPU 显存还有哪些“隐藏大户”？vLLM 里 `--gpu-memory-utilization 0.9` 剩下的 10% 显存留给了什么？

关联题　[Q61 长尾延迟与 OOM](./08-profiling-debugging.md#q61)

## 注意力机制与 KV Cache

<a name="q47"></a>

### Q47 · 从 MHA 到 MLA

- [ ] `重点` `一面/二面` 从 MHA → MQA → GQA → DeepSeek MLA，注意力机制是如何一步步压缩 KV Cache 的？
  - 追问 1：MLA 在推理 Decode 阶段是如何通过“矩阵吸收”避免还原完整 K/V 的？
  - 追问 2：MLA 中为什么需要解耦 RoPE（Decoupled RoPE）？
  - 追问 3：当 TP 度大于 GQA 的 KV Head 数时，显存和通信会发生什么变化？

关联题　[Q64-A Attention 实现](./10-coding.md#q64-a)

## 分页管理与前缀复用

<a name="q48"></a>

### Q48 · PagedAttention 与分页管理

- [ ] `必刷` `一面/二面` vLLM 的 PagedAttention 解决了传统推理的哪些显存痛点？Logical Block 与 Physical Block 是怎么映射管理的？
  - 追问 1：分页管理会带来哪些额外开销？`block_size` 设太大或太小各有什么问题？
  - 追问 2：Copy-on-Write（写时复制）在 Beam Search 和 Prefix Caching 里是怎么配合工作的？
  - 追问 3：显存打满触发抢占（Preemption）时，Swap 和 Recompute 两种策略如何取舍？

关联题　[Q11 虚拟内存与上下文切换](./02-system-cpu-gpu-basics.md#q11) · [Q54 SGLang 前缀复用与调度](#q54) · [Q64-C KV 块管理器](./10-coding.md#q64-c)

<a name="q54"></a>

### Q54 · SGLang 前缀复用与调度

- [ ] `重点` `一面/二面` SGLang 的 RadixAttention 如何实现自动前缀缓存？SGLang 的 Overlap Scheduling（Zero-Overhead Scheduler）与前端 DSL 解耦又各自解决了什么问题？
  - 追问 1：结构化输出（JSON Schema / Regex）为什么在传统推理中很慢？压缩有限状态机（Compressed FSM）和 Jump-forward 是怎么加速的？

关联题　[Q62-B 多级 KV 缓存](./09-serving-system-design.md#q62-b) · [Q64-D 调度与前缀匹配](./10-coding.md#q64-d)

## 批处理与请求调度

<a name="q49"></a>

### Q49 · Continuous Batching

- [ ] `必刷` `一面/二面` Continuous Batching（迭代级调度）相比 Static Batching 解决了什么问题？核心调度流程是什么？

关联题　[Q40 动态批处理与序列批处理](./09-serving-system-design.md#q40) · [Q64-D 调度与前缀匹配](./10-coding.md#q64-d)

<a name="q50"></a>

### Q50 · Chunked Prefill

- [ ] `必刷` `一面/二面` 什么是 Chunked Prefill？它如何平衡长 Prompt 的 TTFT 与同卡 Decode 请求的 TPOT？

关联题　[Q51 Prefill 与 Decode 分离](./07-distributed-inference.md#q51) · [Q70 首 Token 延迟、生成速度与有效吞吐](./08-profiling-debugging.md#q70)

## 引擎选型与源码架构

<a name="q52"></a>

### Q52 · 主流推理引擎选型

- [ ] `重点` `一面/二面` vLLM、SGLang、TensorRT-LLM 在架构设计和工程选型上各有什么优劣？

关联题　[Q39 Triton Inference Server 架构](./09-serving-system-design.md#q39) · [Q53 vLLM V1 架构](#q53) · [Q54 SGLang 前缀复用与调度](#q54)

<a name="q53"></a>

### Q53 · vLLM V1 架构

- [ ] `进阶` `二面` vLLM V1 相比 V0 在进程解耦（API Server / EngineCore / ZeroMQ）、统一 Scheduler 与降低 Python 调度开销上做了哪些重大重构？

## 投机解码

<a name="q55"></a>

### Q55 · 投机解码与 MTP

- [ ] `进阶` `二面` 投机解码（Speculative Decoding）如何做到提速且数学上无损？DeepSeek 的 MTP（Multi-Token Prediction）在推理侧如何充当自投机草稿头？
  - 追问 1：独立小模型 Draft、Medusa、EAGLE、MTP 各有什么区别？
  - 追问 2：推理框架接入投机解码时，KV Cache 回滚与批处理调度需要做哪些改造？
  - 追问 3：为什么高并发大 Batch 场景下，投机解码收益会衰减甚至变成负优化？

关联题　[Q49 Continuous Batching](#q49)

## MoE 推理

<a name="q56"></a>

### Q56 · MoE 推理瓶颈

- [ ] `进阶` `二面` MoE（混合专家）模型在推理部署时会遇到哪些特有瓶颈（显存、EP All-to-All 通信、负载不均、算子碎片化）？常见优化手段有哪些？

关联题　[Q58 多卡并行策略](./07-distributed-inference.md#q58) · [Q67 集合通信与通信量](./07-distributed-inference.md#q67)

## 多模态推理

<a name="q57"></a>

### Q57 · 多模态推理流水线

- [ ] `进阶` `二面` 现代多模态大模型（VLM，如 LLaVA / Qwen-VL）的端到端推理流程是什么？部署时如何应对高分辨率带来的视觉 Token 膨胀、动态分辨率 Batching、Vision Encoder 异构算子调度以及多模态 KV Cache 复用？

---

[05 模型量化与压缩](05-quantization.md) · [07 分布式推理与通信优化](07-distributed-inference.md) · [返回题库](../README.md)
