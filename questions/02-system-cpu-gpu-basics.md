# 二、计算机系统与 CPU/GPU 计算基础

[← 返回总目录](../README.md)

## 2.1 CPU 架构、操作系统与 IO 底层

- [ ] **Q10.** CPU 多级缓存（L1/L2/L3）与 Cache Line 的工作原理是什么？为什么按列遍历行优先存储的大矩阵性能会急剧下降？`🔥🔥🔥🔥` `一面`
  - 追问 1：什么是分支预测失败（Branch Misprediction）？SIMD（AVX2 / AVX-512 / NEON）向量化是如何加速 CPU 推理或预处理的？
  - 追问 2：什么是 NUMA 架构？多路 CPU 部署推理服务时，忽略 NUMA 亲和性会带来什么问题？
- [ ] **Q11.** 简述操作系统虚拟内存与页表机制（Page Table / TLB / 缺页中断），以及进程、线程、协程的切换开销差异？`🔥🔥🔥🔥` `一面`
  - 追问 1：操作系统虚拟内存分页机制与 vLLM PagedAttention 有哪些异同？
- [ ] **Q12.** 什么是 DMA 与零拷贝（Zero-Copy：`mmap`、`sendfile`、Shared Memory）？为什么 GPU 异步拷贝（`cudaMemcpyAsync`）要求 Host 端使用 Pinned Memory（锁页内存）？`🔥🔥🔥🔥🔥` `一面/二面`
- [ ] **Q13.** 高并发推理服务网络层中，Linux `epoll`（LT vs ET）、HTTP/1.1 vs HTTP/2（gRPC）以及 RDMA（RoCE v2 / InfiniBand 绕过内核）各自解决什么性能瓶颈？`🔥🔥🔥🔥` `一面/二面`

## 2.2 CPU vs GPU 异构架构与数值精度基础

- [ ] **Q14.** CPU 与 GPU 在硬件架构设计上的根本区别是什么？为什么 GPU 更适合大规模并行矩阵计算，而不适合复杂分支逻辑控制？`🔥🔥🔥🔥🔥` `一面`
  - 追问 1：什么是 PCIe 带宽墙？为什么推理流水线里要极力避免 Host 与 Device 之间频繁同步拷贝？
- [ ] **Q15.** 对比 FP32、TF32、FP16、BF16、FP8（E4M3 / E5M2）、INT8 的符号位/指数位/尾数位排布与数值特性：为什么 BF16 不容易溢出而 FP16 更容易溢出或下溢？`🔥🔥🔥🔥🔥` `一面/二面`
  - 追问 1：低精度计算（FP16 / BF16 / FP8）除了省显存和带宽，为什么还能在 GPU 上获得更高的理论峰值算力？
  - 追问 2：混合精度推理中，为什么 Softmax、LayerNorm / RMSNorm 或大规约累加往往需要保留 FP32 精度？
- [ ] **Q16.** 如何从第一性原理估算一个矩阵乘（GEMM）或 Transformer Layer 的计算量（FLOPs）与访存量（Bytes），并结合硬件 Roofline 算存比拐点判断它属于 Compute-bound 还是 Memory-bound？`🔥🔥🔥🔥🔥` `一面/二面`
