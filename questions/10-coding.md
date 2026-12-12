# 10 · 手撕代码与算子实现

[返回题库](../README.md) · [必刷 20 题](../guides/top-20.md) · [岗位路线](../guides/learning-roadmap.md)

每项先写一个正确版本，再用边界输入验证。优化 CUDA 算子时，保留基线，记录输入形状、精度和耗时。

## C++ 与系统并发

<a name="q63-a"></a>

- [ ] **Q63-A** · 线程安全阻塞队列（Producer-Consumer）

<a name="q63-b"></a>

- [ ] **Q63-B** · 手写简易 `shared_ptr`（原子引用计数与线程安全）

<a name="q63-c"></a>

- [ ] **Q63-C** · 并发 LRU Cache

<a name="q63-d"></a>

- [ ] **Q63-D** · 固定大小块内存池（Memory Pool）

<a name="q63-e"></a>

- [ ] **Q63-E** · 简易线程池（ThreadPool）

## PyTorch 与推理调度

<a name="q64-a"></a>

- [ ] **Q64-A** · 带 KV Cache 与 Causal Mask 的 Multi-Head Attention / GQA

<a name="q64-b"></a>

- [ ] **Q64-B** · 数值稳定 Online Softmax、RMSNorm、RoPE

<a name="q64-c"></a>

- [ ] **Q64-C** · 简易 KV Block Manager（`allocate` / `free` / `fork` 写时复制引用计数）

<a name="q64-d"></a>

- [ ] **Q64-D** · 简易 Continuous Batching Scheduler、Radix Tree 最长前缀匹配

## CUDA Kernel 逐级优化

<a name="q65-a"></a>

- [ ] **Q65-A** · Warp / Block 级 Reduce Sum / Reduce Max（从基础版到 `__shfl_down_sync` + `float4` 向量化逐级优化）

<a name="q65-b"></a>

- [ ] **Q65-B** · 高性能矩阵转置（Shared Memory 分块 + 去 Bank Conflict）

<a name="q65-c"></a>

- [ ] **Q65-C** · Fused Softmax / LayerNorm / RMSNorm Kernel

<a name="q65-d"></a>

- [ ] **Q65-D** · Tiling SGEMM（Shared Memory 分块 + Register Tiling + 双缓冲）

<a name="q65-e"></a>

- [ ] **Q65-E** · 支持 `float4` 向量化的 Elementwise 算子

---

[09 推理服务与系统设计](09-serving-system-design.md) · [返回题库](../README.md)
