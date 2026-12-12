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

<a name="q63-f"></a>

- [ ] **Q63-F** · `补充练习` 手写只支持移动的 RAII 缓冲区，禁止拷贝，实现移动构造与移动赋值。用自移动和空对象析构检查是否重复释放资源。

<a name="q63-g"></a>

- [ ] **Q63-G** · `补充练习` 用大小为 K 的堆从分数流中选出 Top-K，分数相同时优先保留较小的 ID。覆盖 K 为 0、超过总数和大量并列的情况。

<a name="q63-h"></a>

- [ ] **Q63-H** · `补充练习` 实现单生产者、单消费者的固定容量环形队列。明确如何区分空和满，测试索引回绕及生产者快于消费者的情况。

## Python、PyTorch 与推理调度

<a name="q64-a"></a>

- [ ] **Q64-A** · 带 KV Cache 与 Causal Mask 的 Multi-Head Attention / GQA

<a name="q64-b"></a>

- [ ] **Q64-B** · 数值稳定 Online Softmax、RMSNorm、RoPE

<a name="q64-c"></a>

- [ ] **Q64-C** · 简易 KV Block Manager（`allocate` / `free` / `fork` 写时复制引用计数）

<a name="q64-d"></a>

- [ ] **Q64-D** · 简易 Continuous Batching Scheduler、Radix Tree 最长前缀匹配

<a name="q64-e"></a>

- [ ] **Q64-E** · `补充练习` 写一个 Python 生成器，按输入顺序将变长请求装入有 Token 上限的批次。明确单条超限时的处理，保证最后一个不满的批次也能返回。

<a name="q64-f"></a>

- [ ] **Q64-F** · `补充练习` 用 `asyncio` 实现最多同时执行 K 个请求的异步推理客户端，保持返回结果与输入顺序一致。验证单个请求超时、异常与整批取消后并发名额都能归还。

<a name="q64-g"></a>

- [ ] **Q64-G** · `补充练习` 用 PyTorch 实现批量 Top-P 采样，保留累计概率第一次达到阈值的 Token，重新归一化。测试阈值小于最大单项概率以及阈值等于 1 的情况。

<a name="q64-h"></a>

- [ ] **Q64-H** · `补充练习` 实现每对相邻通道旋转的 RoPE，支持批内不同起始位置。对比整段计算和先 Prefill 再逐 Token 计算的结果。

## CUDA 与 Triton 算子实现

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

<a name="q65-f"></a>

- [ ] **Q65-F** · `补充练习` 用 Triton DSL 实现按行 Softmax，处理列数不是 2 的幂的输入。用大幅值数据与 `torch.softmax` 比对，再分别测连续和跨行带步长的输入。

---

[09 推理服务与系统设计](09-serving-system-design.md) · [返回题库](../README.md)
