# 08 · 性能分析与线上排障

[返回题库](../README.md) · [必刷 20 题](../guides/top-20.md) · [岗位路线](../guides/learning-roadmap.md)

[指标与性能估算](#q70) · [瓶颈定位与故障排查](#q59)

## 指标与性能估算

<a name="q70"></a>

### Q70 · 首 Token 延迟、生成速度与有效吞吐

- [ ] `重点` `补充练习` 一条流式请求在 0 ms 发出，客户端在 120、150、210、240 ms 各收到一个 Token。如何计算 TTFT、各次 ITL 和平均 TPOT？若服务目标为 TTFT ≤ 150 ms 且每次 ITL ≤ 50 ms，这条请求达标吗？
  - 追问 1：在固定观测窗口内，如何分别报告总输出 Token 吞吐和满足全部延迟目标的请求数每秒（Goodput）？

关联题　[Q50 Chunked Prefill](./06-llm-vlm-inference.md#q50) · [Q71 压测负载与容量上限](#q71)

<a name="q72"></a>

### Q72 · Decode 速度上界

- [ ] `重点` `补充练习` 单卡每个 Decode 步骤需从显存读取 14 GB 权重，可用带宽为 2 TB/s。忽略其余开销，Batch 为 1 和 8 时，每步至少耗时多久？每个请求和整批的 Token 吞吐上界分别是多少？
  - 追问 1：随着上下文增长，如何把 KV Cache 读取量加入估算？什么情况下还要考虑算力上限？

关联题　[Q16 Roofline 与算术强度](./02-system-cpu-gpu-basics.md#q16) · [Q44 Prefill 与 Decode 瓶颈](./06-llm-vlm-inference.md#q44) · [Q45 KV Cache 显存估算](./06-llm-vlm-inference.md#q45)

<a name="q71"></a>

### Q71 · 压测负载与容量上限

- [ ] `重点` `补充练习` 比较两个推理引擎时，如何固定输入输出长度分布、采样参数、缓存命中率与预热条件？如何逐步增加到达率，找到满足 P99 延迟目标的最大负载？
  - 追问 1：固定并发数的客户端为什么可能掩盖排队问题？如何记录超时、失败和被拒绝的请求？

关联题　[Q61 长尾延迟与 OOM](#q61) · [Q62-A 长短请求混部](./09-serving-system-design.md#q62-a)

<a name="q112"></a>

### Q112 · GPU 计时与隐式同步

- [ ] `重点` `补充练习` 用 CPU 时钟包住一次 CUDA 前向只测到几十微秒，但紧接着的 `.item()` 花了几毫秒。如何解释？分别怎样测单流设备耗时与客户端可见的端到端时间？
  - 追问 1：如何处理预热、重复采样和多流依赖？每步都调用全设备同步会怎样影响吞吐测量？

关联题　[Q59 Nsight 性能分析](#q59) · [Q95 跨流使用 Tensor](./01-cpp-python-basics.md#q95)

## 瓶颈定位与故障排查

<a name="q59"></a>

### Q59 · Nsight 性能分析

- [ ] `必刷` `二面/三面` 线上推理任务吞吐上不去或 GPU 利用率很低，如何用 Nsight Systems（`nsys`）和 Nsight Compute（`ncu`）做端到端闭环排查？
  - 追问 1：在 `nsys` 时间线上看到密密麻麻的小空洞、或周期性长空洞，分别可能对应什么问题？
  - 追问 2：在 `ncu` 中看到 `Stall Long Scoreboard`、`Stall Barrier`、`MIO Throttle` 偏高，分别指向什么瓶颈？

关联题　[Q17 GPU 执行模型与 Occupancy](./03-gpu-cuda-operators.md#q17) · [Q26 算子融合与性能瓶颈](./03-gpu-cuda-operators.md#q26) · [Q68 通信与计算重叠](./07-distributed-inference.md#q68)

<a name="q60"></a>

### Q60 · 端到端非模型瓶颈

- [ ] `重点` `一面/二面` 端到端推理延迟优化中，除了模型计算本身，还有哪些常见的“非模型瓶颈”（前后处理、Tokenizer、Pageable Memory 退化同步拷贝、HTTP vs gRPC、NUMA/线程竞争）？

关联题　[Q8 GC 与延迟毛刺](./01-cpp-python-basics.md#q8) · [Q12 DMA 与锁页内存](./02-system-cpu-gpu-basics.md#q12)

<a name="q61"></a>

### Q61 · 长尾延迟与 OOM

- [ ] `必刷` `二面/三面` 线上推理服务出现 TTFT / TPOT 长尾延迟突增（P99 飙升）或运行一段时间后突然 OOM，你会按什么监控指标与排查顺序定位？

关联题　[Q46 显存预算与额外开销](./06-llm-vlm-inference.md#q46) · [Q71 压测负载与容量上限](#q71) · [Q73 过载保护与请求取消](./09-serving-system-design.md#q73)

<a name="q113"></a>

### Q113 · 显存泄漏与缓存分配器

- [ ] `重点` `补充练习` 连续请求时 `nvidia-smi` 显示显存上涨。比较 `memory_allocated()`、`memory_reserved()` 和进程总显存，如何区分活跃 Tensor 引用、分配器缓存与框架外分配？
  - 追问 1：把输出加入长期保存的列表后，即使调用 `empty_cache()` 显存仍不下降，如何验证是哪一批对象持有存储？

关联题　[Q9 Tensor 存储与显存分配](./01-cpp-python-basics.md#q9) · [Q61 长尾延迟与 OOM](#q61)

---

[07 分布式推理与通信优化](07-distributed-inference.md) · [09 推理服务与系统设计](09-serving-system-design.md) · [返回题库](../README.md)
