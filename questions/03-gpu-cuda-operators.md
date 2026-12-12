# 03 · GPU 架构与 CUDA 算子优化

[返回题库](../README.md) · [必刷 20 题](../guides/top-20.md) · [岗位路线](../guides/learning-roadmap.md)

[执行模型、访存与同步](#q17) · [Tensor Core 与异步流水线](#q20) · [运行时与任务提交](#q22) · [推理算子与开发工具](#q24)

## 执行模型、访存与同步

<a name="q17"></a>

### Q17 · GPU 执行模型与 Occupancy

- [ ] `必刷` `一面/二面` 简述 GPU 的硬件执行层级（Grid / Block / Thread 与 SM / Warp 的映射关系），什么是 Occupancy？为什么 Occupancy 不是越高越好？
  - 追问 1：哪些硬件资源会限制 Occupancy？寄存器溢出（Register Spilling）为什么会导致性能骤降？
  - 追问 2：什么是 Warp Divergence（分支分化）？写 Kernel 时如何规避？

关联题　[Q59 Nsight 性能分析](./08-profiling-debugging.md#q59)

<a name="q99"></a>

### Q99 · CUDA 存储层次

- [ ] `重点` `补充练习` 比较寄存器、Local Memory、Shared Memory、L2 和全局内存的可见范围与访问代价。线程私有数组为什么也可能产生设备内存访问？
  - 追问 1：如何通过编译报告和性能计数器判断展开循环后是否发生寄存器溢出？

关联题　[Q17 GPU 执行模型与 Occupancy](#q17) · [Q19 共享内存与 Bank Conflict](#q19)

<a name="q18"></a>

### Q18 · 合并访存与向量化

- [ ] `必刷` `一面/二面` 什么是 Global Memory 合并访存（Coalescing）和向量化访存（`float4`）？为什么有时用了 `float4` 向量化反而没有加速甚至报错（内存对齐约束）？

关联题　[Q65-E 向量化访存](./10-coding.md#q65-e)

<a name="q19"></a>

### Q19 · 共享内存与 Bank Conflict

- [ ] `重点` `一面/二面` Shared Memory 的 Bank Conflict 是怎么产生的？广播（Broadcast）场景算不算冲突？如何通过 Padding 或 Swizzle 消除？

关联题　[Q65-B 矩阵转置](./10-coding.md#q65-b)

<a name="q66"></a>

### Q66 · Warp 规约与同步

- [ ] `重点` `补充练习` 一个 Block 有 256 个线程，如何用 Warp Shuffle 和共享内存实现 Block 内求和？哪些步骤需要同步？
  - 追问 1：最后一个 Block 的有效元素不足 256 个时，如何处理越界线程和参与规约的掩码？

关联题　[Q65-A 并行规约](./10-coding.md#q65-a)

<a name="q100"></a>

### Q100 · 同步屏障与原子操作

- [ ] `重点` `补充练习` 一个 Block 的线程合作写共享内存，再由部分线程读取。`__syncwarp()`、`__syncthreads()` 和 `atomicAdd` 分别能保证什么？
  - 追问 1：为什么在只有半个 Block 进入的分支里调用 `__syncthreads()` 有风险？内存栅栏能替代集合屏障吗？

关联题　[Q66 Warp 规约与同步](#q66) · [Q65-A 并行规约](./10-coding.md#q65-a)

## Tensor Core 与异步流水线

<a name="q20"></a>

### Q20 · Tensor Core 指令层次

- [ ] `进阶` `二面` Tensor Core 与普通 CUDA Core 的底层区别是什么？`nvcuda::wmma`、PTX `mma.sync` / `ldmatrix` 与 Hopper `wgmma` 有什么层次差异？

<a name="q21"></a>

### Q21 · 异步搬运与多级流水线

- [ ] `进阶` `二面` Ampere 的 `cp.async` 和 Hopper 的 TMA（Tensor Memory Accelerator）分别解决了什么数据搬运瓶颈？在 GEMM 中如何用双缓冲（Double Buffering / Multi-stage Pipeline）隐藏访存延迟？

关联题　[Q27 GEMM 优化路径](#q27)

## 运行时与任务提交

<a name="q22"></a>

### Q22 · CUDA Stream 与隐式同步

- [ ] `重点` `一面/二面` CUDA Stream 异步执行机制是什么？Default Stream（流 0）有哪些隐式同步陷阱？

关联题　[Q68 通信与计算重叠](./07-distributed-inference.md#q68)

<a name="q101"></a>

### Q101 · 拷贝与计算重叠

- [ ] `重点` `补充练习` 把输入分成多个分片，如何用双缓冲、不同的 Stream 和 Event 让第 n+1 片上传、第 n 片计算与第 n−1 片回传重叠？
  - 追问 1：使用了 `cudaMemcpyAsync` 仍然串行，如何检查主机内存类型、拷贝引擎能力和隐式依赖？

关联题　[Q12 DMA 与锁页内存](./02-system-cpu-gpu-basics.md#q12) · [Q95 跨流使用 Tensor](./01-cpp-python-basics.md#q95)

<a name="q23"></a>

### Q23 · CUDA Graph 与动态推理

- [ ] `进阶` `二面` CUDA Graph 的原理和适用场景是什么？在动态推理和多卡 TP 场景下开启 CUDA Graph 容易踩哪些坑？

关联题　[Q53 vLLM V1 架构](./06-llm-vlm-inference.md#q53)

## 推理算子与开发工具

<a name="q24"></a>

### Q24 · FlashAttention 与 FlashDecoding

- [ ] `必刷` `一面/二面` 详细讲讲 FlashAttention（v1 / v2 / v3）的核心优化演进；为什么还需要 FlashDecoding？
  - 追问 1：Online Softmax 如何在不写出完整 N×N 矩阵的情况下保证数值稳定与结果精确？
  - 追问 2：FlashAttention v2 为什么把外层循环改成遍历 Q 而不是 K/V？
  - 追问 3：Hopper 架构的 TMA 和 WGMMA 给 FlashAttention v3 带来了哪些硬件级收益？
  - 追问 4：为什么普通 Attention 的中间矩阵随序列长度平方增长？FlashAttention 如何改变 HBM 读写量，标准稠密注意力的算术复杂度是否也随之降低？

关联题　[Q47 从 MHA 到 MLA](./06-llm-vlm-inference.md#q47) · [Q64-B 归一化与 RoPE](./10-coding.md#q64-b)

<a name="q25"></a>

### Q25 · FlashInfer 与变长推理

- [ ] `进阶` `二面` FlashInfer 为什么被越来越多推理框架用来替代或补充标准 FlashAttention？它在变长序列（Ragged）与 Paged KV Cache 场景下做了哪些针对性优化？

关联题　[Q48 PagedAttention 与分页管理](./06-llm-vlm-inference.md#q48)

<a name="q26"></a>

### Q26 · 算子融合与性能瓶颈

- [ ] `重点` `一面/二面` 什么是算子融合（Kernel Fusion）？为什么像 `Add + RMSNorm` 这类 Memory-bound 算子融合后提速明显？如果 `ncu` 里显示算力和显存带宽利用率都很低，可能是什么原因？

关联题　[Q59 Nsight 性能分析](./08-profiling-debugging.md#q59) · [Q65-C 融合算子](./10-coding.md#q65-c)

<a name="q27"></a>

### Q27 · GEMM 优化路径

- [ ] `必刷` `二面` 高性能 SGEMM / HGEMM 的完整演进优化路线是什么（从 Naive 到 Shared Memory 分块、Register Tiling、去 Bank Conflict、Tensor Core、异步流水线）？

关联题　[Q65-D 分块 SGEMM](./10-coding.md#q65-d)

<a name="q28"></a>

### Q28 · Triton DSL 与 CUTLASS

- [ ] `进阶` `二面` Triton（OpenAI 算子 DSL）、CUTLASS / CuTe（Layout 与 TiledCopy 抽象）与原生 CUDA 相比，各自的优缺点和适用边界是什么？

关联题　[Q39 Triton Inference Server 架构](./09-serving-system-design.md#q39)

---

[02 计算机系统与硬件基础](02-system-cpu-gpu-basics.md) · [04 模型部署与图编译优化](04-deployment-compilers.md) · [返回题库](../README.md)
