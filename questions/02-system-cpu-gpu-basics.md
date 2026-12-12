# 02 · 计算机系统与硬件基础

[返回题库](../README.md) · [必刷 20 题](../guides/top-20.md) · [岗位路线](../guides/learning-roadmap.md)

[CPU、操作系统与网络](#q10) · [异构计算与性能估算](#q14)

## CPU、操作系统与网络

<a name="q10"></a>

### Q10 · CPU 缓存与数据局部性

- [ ] `重点` `一面` CPU 多级缓存（L1/L2/L3）与 Cache Line 的工作原理是什么？为什么按列遍历行优先存储的大矩阵性能会急剧下降？
  - 追问 1：什么是分支预测失败（Branch Misprediction）？SIMD（AVX2 / AVX-512 / NEON）向量化是如何加速 CPU 推理或预处理的？
  - 追问 2：什么是 NUMA 架构？多路 CPU 部署推理服务时，忽略 NUMA 亲和性会带来什么问题？

<a name="q11"></a>

### Q11 · 虚拟内存与上下文切换

- [ ] `重点` `一面` 简述操作系统虚拟内存与页表机制（Page Table / TLB / 缺页中断），以及进程、线程、协程的切换开销差异？
  - 追问 1：操作系统虚拟内存分页机制与 vLLM PagedAttention 有哪些异同？

关联题　[Q48 PagedAttention 与分页管理](./06-llm-vlm-inference.md#q48)

<a name="q97"></a>

### Q97 · 进程、线程与进程间通信

- [ ] `重点` `补充练习` 同一模型开 8 个线程和 8 个进程时，地址空间、栈、堆和文件描述符分别如何共享？两个进程频繁交换大数组时，管道、Unix 域套接字和共享内存怎么选？
  - 追问 1：`fork` 后的写时复制什么时候分配新页？共享内存如何通知对方数据写完了？

关联题　[Q91 多进程启动与 CUDA](./01-cpp-python-basics.md#q91)

<a name="q12"></a>

### Q12 · DMA 与锁页内存

- [ ] `必刷` `一面/二面` 什么是 DMA 与零拷贝（Zero-Copy：`mmap`、`sendfile`、Shared Memory）？为什么 GPU 异步拷贝（`cudaMemcpyAsync`）要求 Host 端使用 Pinned Memory（锁页内存）？

关联题　[Q22 CUDA Stream 与隐式同步](./03-gpu-cuda-operators.md#q22) · [Q60 端到端非模型瓶颈](./08-profiling-debugging.md#q60)

<a name="q13"></a>

### Q13 · 事件通知、RPC 与 RDMA

- [ ] `重点` `一面/二面` 高并发推理服务网络层中，Linux `epoll`（LT vs ET）、HTTP/1.1 vs HTTP/2（gRPC）以及 RDMA（RoCE v2 / InfiniBand 绕过内核）各自解决什么性能瓶颈？

关联题　[Q69 拓扑与跨机部署](./07-distributed-inference.md#q69)

<a name="q98"></a>

### Q98 · TCP 连接与消息边界

- [ ] `重点` `补充练习` TCP 为什么需要三次握手？主动关闭的一端为什么通常会进入 TIME_WAIT？短连接压测时连接数增加，如何判断是否值得改用连接池？
  - 追问 1：连续发送两条推理请求，接收方一次 `recv` 能否拿到恰好一条？长度前缀协议如何处理消息不完整的情况？

关联题　[Q13 事件通知、RPC 与 RDMA](#q13)

## 异构计算与性能估算

<a name="q14"></a>

### Q14 · 异构计算与 PCIe 带宽

- [ ] `重点` `一面` CPU 与 GPU 在硬件架构设计上的根本区别是什么？为什么 GPU 更适合大规模并行矩阵计算，而不适合复杂分支逻辑控制？
  - 追问 1：什么是 PCIe 带宽墙？为什么推理流水线里要极力避免 Host 与 Device 之间频繁同步拷贝？

<a name="q15"></a>

### Q15 · 数值格式与混合精度

- [ ] `重点` `一面/二面` 对比 FP32、TF32、FP16、BF16、FP8（E4M3 / E5M2）、INT8 的符号位/指数位/尾数位排布与数值特性：为什么 BF16 不容易溢出而 FP16 更容易溢出或下溢？
  - 追问 1：低精度计算（FP16 / BF16 / FP8）除了省显存和带宽，为什么还能在 GPU 上获得更高的理论峰值算力？
  - 追问 2：混合精度推理中，为什么 Softmax、LayerNorm / RMSNorm 或大规约累加往往需要保留 FP32 精度？

关联题　[Q36 大模型权重与激活量化](./05-quantization.md#q36) · [Q37 分块 FP8 量化](./05-quantization.md#q37)

<a name="q16"></a>

### Q16 · Roofline 与算术强度

- [ ] `必刷` `一面/二面` 如何从第一性原理估算一个矩阵乘（GEMM）或 Transformer Layer 的计算量（FLOPs）与访存量（Bytes），并结合硬件 Roofline 算存比拐点判断它属于 Compute-bound 还是 Memory-bound？

关联题　[Q44 Prefill 与 Decode 瓶颈](./06-llm-vlm-inference.md#q44) · [Q72 Decode 速度上界](./08-profiling-debugging.md#q72)

---

[01 C++ / Python 与高性能编程](01-cpp-python-basics.md) · [03 GPU 架构与 CUDA 算子优化](03-gpu-cuda-operators.md) · [返回题库](../README.md)
