# 09 · 推理服务与系统设计

[返回题库](../README.md) · [必刷 20 题](../guides/top-20.md) · [岗位路线](../guides/learning-roadmap.md)

[服务框架与批处理](#q39) · [资源隔离与过载保护](#q42) · [系统设计](#q62-a)

## 服务框架与批处理

<a name="q39"></a>

### Q39 · Triton Inference Server 架构

- [ ] `重点` `一面/二面` 简述 NVIDIA Triton Inference Server 的核心架构，它与 TensorRT、vLLM / TensorRT-LLM 是什么协作关系？

关联题　[Q28 Triton DSL 与 CUTLASS](./03-gpu-cuda-operators.md#q28) · [Q52 主流推理引擎选型](./06-llm-vlm-inference.md#q52)

<a name="q40"></a>

### Q40 · 动态批处理与序列批处理

- [ ] `必刷` `一面/二面` Triton 的 Dynamic Batching 和 Sequence Batching 原理与适用场景分别是什么？`max_queue_delay_microseconds` 如何调优？
  - 追问 1：为什么跑 LLM 不能只靠 Triton 自带的 Dynamic Batching？

关联题　[Q49 Continuous Batching](./06-llm-vlm-inference.md#q49)

<a name="q41"></a>

### Q41 · 模型编排与并发实例

- [ ] `进阶` `二面` Triton 的 Instance Group、Model Ensemble 和 BLS（Business Logic Scripting）分别解决什么问题？Python Backend 在高并发下为什么容易成为瓶颈？

## 资源隔离与过载保护

<a name="q42"></a>

### Q42 · 单卡多模型隔离

- [ ] `重点` `二面/三面` 单张 GPU 上需要并发部署多个模型/多路算法时，多 CUDA Stream、NVIDIA MPS 和 MIG 三种方案怎么选？各自有哪些隔离边界与坑点？
  - 追问 1：多算法混部时如何避免频繁 `cudaMalloc/Free` 导致的显存碎片和延迟毛刺？

关联题　[Q62-C 多模型混部](#q62-c)

<a name="q73"></a>

### Q73 · 过载保护与请求取消

- [ ] `重点` `补充练习` 某推理服务的请求到达率短时翻倍，长请求逐渐占满 KV Cache。如何设计准入控制、排队上限和超时策略，保护已接收请求？
  - 追问 1：客户端断开后，如何让网关、调度器和执行端及时停止计算并安全回收 KV 块？

关联题　[Q61 长尾延迟与 OOM](./08-profiling-debugging.md#q61) · [Q62-C 多模型混部](#q62-c)

## 系统设计

<a name="q62-a"></a>

### Q62-A · 高并发混部推理集群

- [ ] `重点` `二面/三面` 设计一个支持长短请求混杂、高并发的大模型（如 DeepSeek-R1 或多模态 VLM）在线推理系统，如何在满足 TTFT / TPOT SLA 的前提下最大化吞吐并控制单位 Token 成本？

关联题　[Q50 Chunked Prefill](./06-llm-vlm-inference.md#q50) · [Q51 Prefill 与 Decode 分离](./07-distributed-inference.md#q51) · [Q71 压测负载与容量上限](./08-profiling-debugging.md#q71)

<a name="q62-b"></a>

### Q62-B · 多级 KV Cache 缓存系统

- [ ] `重点` `二面/三面` 设计一套跨 GPU HBM、Host DRAM 与分布式存储的多级 KV Cache 缓存方案，如何设计前缀索引、异步写回/预取、淘汰策略以及“回填 vs 重算”的收益判断？

关联题　[Q48 PagedAttention 与分页管理](./06-llm-vlm-inference.md#q48) · [Q54 SGLang 前缀复用与调度](./06-llm-vlm-inference.md#q54)

<a name="q62-c"></a>

### Q62-C · 多模型混部推理平台

- [ ] `重点` `二面/三面` 单集群需要同时托管多路 CV/多模态小模型与大语言模型，如何做算力切分与混部调度、避免互相干扰，并保障高优先级业务的 P99 延迟？

关联题　[Q42 单卡多模型隔离](#q42) · [Q73 过载保护与请求取消](#q73)

---

[08 性能分析与线上排障](08-profiling-debugging.md) · [10 手撕代码与算子实现](10-coding.md) · [返回题库](../README.md)
