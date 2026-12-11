# 三、GPU 架构、CUDA 与推理算子优化

[← 返回总目录](../README.md)

## 3.1 GPU 执行模型、访存与异步流水线

- [ ] **Q17.** 简述 GPU 的硬件执行层级（Grid / Block / Thread 与 SM / Warp 的映射关系），什么是 Occupancy？为什么 Occupancy 不是越高越好？`🔥🔥🔥🔥🔥` `一面/二面`
  - 追问 1：哪些硬件资源会限制 Occupancy？寄存器溢出（Register Spilling）为什么会导致性能骤降？
  - 追问 2：什么是 Warp Divergence（分支分化）？写 Kernel 时如何规避？
- [ ] **Q18.** 什么是 Global Memory 合并访存（Coalescing）和向量化访存（`float4`）？为什么有时用了 `float4` 向量化反而没有加速甚至报错（内存对齐约束）？`🔥🔥🔥🔥🔥` `一面/二面`
- [ ] **Q19.** Shared Memory 的 Bank Conflict 是怎么产生的？广播（Broadcast）场景算不算冲突？如何通过 Padding 或 Swizzle 消除？`🔥🔥🔥🔥🔥` `一面/二面`
- [ ] **Q20.** Tensor Core 与普通 CUDA Core 的底层区别是什么？`nvcuda::wmma`、PTX `mma.sync` / `ldmatrix` 与 Hopper `wgmma` 有什么层次差异？`🔥🔥🔥🔥` `二面`
- [ ] **Q21.** Ampere 的 `cp.async` 和 Hopper 的 TMA（Tensor Memory Accelerator）分别解决了什么数据搬运瓶颈？在 GEMM 中如何用双缓冲（Double Buffering / Multi-stage Pipeline）隐藏访存延迟？`🔥🔥🔥🔥` `二面`
- [ ] **Q22.** CUDA Stream 异步执行机制是什么？Default Stream（流 0）有哪些隐式同步陷阱？`🔥🔥🔥🔥` `一面/二面`
- [ ] **Q23.** CUDA Graph 的原理和适用场景是什么？在动态推理和多卡 TP 场景下开启 CUDA Graph 容易踩哪些坑？`🔥🔥🔥🔥` `二面`

## 3.2 高频推理算子与 DSL / 模板库

- [ ] **Q24.** 详细讲讲 FlashAttention（v1 / v2 / v3）的核心优化演进；为什么还需要 FlashDecoding？`🔥🔥🔥🔥🔥` `一面/二面`
  - 追问 1：Online Softmax 如何在不写出完整 N×N 矩阵的情况下保证数值稳定与结果精确？
  - 追问 2：FlashAttention v2 为什么把外层循环改成遍历 Q 而不是 K/V？
  - 追问 3：Hopper 架构的 TMA 和 WGMMA 给 FlashAttention v3 带来了哪些硬件级收益？
- [ ] **Q25.** FlashInfer 为什么被越来越多推理框架用来替代或补充标准 FlashAttention？它在变长序列（Ragged）与 Paged KV Cache 场景下做了哪些针对性优化？`🔥🔥🔥` `二面`
- [ ] **Q26.** 什么是算子融合（Kernel Fusion）？为什么像 `Add + RMSNorm` 这类 Memory-bound 算子融合后提速明显？如果 `ncu` 里显示算力和显存带宽利用率都很低，可能是什么原因？`🔥🔥🔥🔥` `一面/二面`
- [ ] **Q27.** 高性能 SGEMM / HGEMM 的完整演进优化路线是什么（从 Naive 到 Shared Memory 分块、Register Tiling、去 Bank Conflict、Tensor Core、异步流水线）？`🔥🔥🔥🔥🔥` `二面`
- [ ] **Q28.** Triton（OpenAI 算子 DSL）、CUTLASS / CuTe（Layout 与 TiledCopy 抽象）与原生 CUDA 相比，各自的优缺点和适用边界是什么？`🔥🔥🔥🔥` `二面`
