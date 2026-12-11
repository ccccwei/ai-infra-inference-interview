# 八、高频手撕代码与算子清单

[← 返回总目录](../README.md)

- [ ] **Q63.** **C++ 与系统并发手撕清单** `🔥🔥🔥🔥🔥`
  - 线程安全阻塞队列（Producer-Consumer）
  - 手写简易 `shared_ptr`（原子引用计数与线程安全）
  - 并发 LRU Cache
  - 固定大小块内存池（Memory Pool）
  - 简易线程池（ThreadPool）

- [ ] **Q64.** **PyTorch / LLM 核心模块与调度模拟手撕清单** `🔥🔥🔥🔥🔥`
  - 带 KV Cache 与 Causal Mask 的 Multi-Head Attention / GQA
  - 数值稳定 Online Softmax、RMSNorm、RoPE
  - 简易 KV Block Manager（`allocate` / `free` / `fork` 写时复制引用计数）
  - 简易 Continuous Batching Scheduler、Radix Tree 最长前缀匹配

- [ ] **Q65.** **CUDA Kernel 高频手撕与逐级优化题** `🔥🔥🔥🔥`
  - Warp / Block 级 Reduce Sum / Reduce Max（从基础版到 `__shfl_down_sync` + `float4` 向量化逐级优化）
  - 高性能矩阵转置（Shared Memory 分块 + 去 Bank Conflict）
  - Fused Softmax / LayerNorm / RMSNorm Kernel
  - Tiling SGEMM（Shared Memory 分块 + Register Tiling + 双缓冲）
  - 支持 `float4` 向量化的 Elementwise 算子
