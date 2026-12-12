# 按岗位选择刷题路线

[返回题库](../README.md) · [必刷 20 题](top-20.md) · [项目深挖](project-deep-dive.md)

[编程基础 12 题](#foundation) · [LLM / VLM 推理引擎](#engine) · [模型部署 / GPU 推理工程](#deployment) · [推理算子 / HPC 优化](#kernel) · [推理平台 / Serving 架构](#serving)

选择最接近目标岗位的一条路线。先尝试回答开头的问题，再按顺序补知识点，最后做一次模拟面试。

<a name="foundation"></a>

## 一面自测 · 编程基础 12 题

每组任选一道先口述，再用其余两道追问自己。答不清时回到 [编程基础全章](../questions/01-cpp-python-basics.md) 逐题练习。

| 主题 | 建议顺序 | 自检目标 |
| --- | --- | --- |
| C++ 生命周期 | [Q74 指针、引用与 const](../questions/01-cpp-python-basics.md#q74) → [Q75 内存分配与 RAII](../questions/01-cpp-python-basics.md#q75) → [Q76 深浅拷贝与特殊成员函数](../questions/01-cpp-python-basics.md#q76) | 能指出谁拥有资源、何时释放、拷贝后是否重复释放。 |
| 容器与并发 | [Q78 vector 扩容与迭代器失效](../questions/01-cpp-python-basics.md#q78) → [Q4 线程同步与内存序](../questions/01-cpp-python-basics.md#q4) → [Q82 死锁与锁粒度](../questions/01-cpp-python-basics.md#q82) | 画出一次指针失效和一次死锁的具体时序，分别修复。 |
| Python 语义 | [Q86 对象绑定、可变默认值与拷贝](../questions/01-cpp-python-basics.md#q86) → [Q89 闭包、装饰器与上下文管理](../questions/01-cpp-python-basics.md#q89) → [Q90 协程、线程与阻塞调用](../questions/01-cpp-python-basics.md#q90) | 预测两次调用的结果，解释闭包绑定时机和阻塞点。 |
| 推理代码 | [Q92 eval、no_grad 与 inference_mode](../questions/01-cpp-python-basics.md#q92) → [Q9 Tensor 存储与显存分配](../questions/01-cpp-python-basics.md#q9) → [Q93 detach、clone 与存储共享](../questions/01-cpp-python-basics.md#q93) | 区分模型状态、梯度记录和存储共享，判断何时需要复制。 |

**动手验证**　C++ 选 [Q63-F RAII 缓冲区](../questions/10-coding.md#q63-f)，Python 选 [Q64-F 异步客户端](../questions/10-coding.md#q64-f)。先给出一个能暴露错误的输入，再写实现。

<a name="engine"></a>

## LLM / VLM 推理引擎

解释为什么长提示词进入队列后，正在生成的请求也会变慢。

1. **估算单卡容量**　[Q44 Prefill 与 Decode 瓶颈](../questions/06-llm-vlm-inference.md#q44) → [Q45 KV Cache 显存估算](../questions/06-llm-vlm-inference.md#q45) → [Q47 从 MHA 到 MLA](../questions/06-llm-vlm-inference.md#q47) → [Q72 Decode 速度上界](../questions/08-profiling-debugging.md#q72)
2. **跟踪请求从入队到释放 KV 块的过程**　[Q48 PagedAttention 与分页管理](../questions/06-llm-vlm-inference.md#q48) → [Q49 Continuous Batching](../questions/06-llm-vlm-inference.md#q49) → [Q50 Chunked Prefill](../questions/06-llm-vlm-inference.md#q50) → [Q53 vLLM V1 架构](../questions/06-llm-vlm-inference.md#q53)
3. **根据岗位补充前缀复用、投机解码与多模态**　[Q54 SGLang 前缀复用与调度](../questions/06-llm-vlm-inference.md#q54) → [Q55 投机解码与 MTP](../questions/06-llm-vlm-inference.md#q55) → [Q57 多模态推理流水线](../questions/06-llm-vlm-inference.md#q57)

**专项加练**　[Q106 手推 Transformer 前向](../questions/06-llm-vlm-inference.md#q106) → [Q107 RoPE 与位置索引](../questions/06-llm-vlm-inference.md#q107) → [Q108 解码与采样策略](../questions/06-llm-vlm-inference.md#q108) → [Q64-G Top-P 采样](../questions/10-coding.md#q64-g)

**模拟面试**　给两条共享前缀的请求分配 KV 块。让其中一条提前结束，再画出引用计数和空闲块列表的变化。

[Q64-C KV 块管理器](../questions/10-coding.md#q64-c) → [Q62-B 多级 KV 缓存](../questions/09-serving-system-design.md#q62-b)

<a name="deployment"></a>

## 模型部署 / GPU 推理工程

把一个动态分辨率模型从 PyTorch 部署到 GPU，说明如何同时验证精度和延迟。

1. **检查导出图与动态形状**　[Q30 ONNX 图优化与 torch.compile](../questions/04-deployment-compilers.md#q30) → [Q31 TensorRT 构建与调优](../questions/04-deployment-compilers.md#q31) → [Q33 动态形状与优化配置](../questions/04-deployment-compilers.md#q33)
2. **处理不支持的算子和量化误差**　[Q34 自定义 Plugin](../questions/04-deployment-compilers.md#q34) → [Q15 数值格式与混合精度](../questions/02-system-cpu-gpu-basics.md#q15) → [Q35 PTQ、QAT 与校准](../questions/05-quantization.md#q35) → [Q36 大模型权重与激活量化](../questions/05-quantization.md#q36)
3. **定位服务开销与并发瓶颈**　[Q32 TensorRT 对象生命周期](../questions/04-deployment-compilers.md#q32) → [Q40 动态批处理与序列批处理](../questions/09-serving-system-design.md#q40) → [Q42 单卡多模型隔离](../questions/09-serving-system-design.md#q42) → [Q60 端到端非模型瓶颈](../questions/08-profiling-debugging.md#q60)

**专项加练**　[Q102 图中断与重复编译](../questions/04-deployment-compilers.md#q102) → [Q103 导出后的数值对齐](../questions/04-deployment-compilers.md#q103) → [Q104 线性量化与反量化](../questions/05-quantization.md#q104) → [Q105 量化粒度与实际压缩率](../questions/05-quantization.md#q105)

**模拟面试**　为两种输入分辨率设计对照实验。若单模型推理变快而服务 P99 变差，列出下一步要采集的时间戳。

[Q71 压测负载与容量上限](../questions/08-profiling-debugging.md#q71) → [Q62-C 多模型混部](../questions/09-serving-system-design.md#q62-c)

<a name="kernel"></a>

## 推理算子 / HPC 优化

从理论上限出发，解释一次 Kernel 优化的收益和代价。

1. **判断受限资源**　[Q16 Roofline 与算术强度](../questions/02-system-cpu-gpu-basics.md#q16) → [Q17 GPU 执行模型与 Occupancy](../questions/03-gpu-cuda-operators.md#q17) → [Q18 合并访存与向量化](../questions/03-gpu-cuda-operators.md#q18) → [Q19 共享内存与 Bank Conflict](../questions/03-gpu-cuda-operators.md#q19)
2. **从数据搬运推导计算流水线**　[Q20 Tensor Core 指令层次](../questions/03-gpu-cuda-operators.md#q20) → [Q21 异步搬运与多级流水线](../questions/03-gpu-cuda-operators.md#q21) → [Q27 GEMM 优化路径](../questions/03-gpu-cuda-operators.md#q27)
3. **对照具体实现和性能指标**　[Q24 FlashAttention 与 FlashDecoding](../questions/03-gpu-cuda-operators.md#q24) → [Q26 算子融合与性能瓶颈](../questions/03-gpu-cuda-operators.md#q26) → [Q28 Triton DSL 与 CUTLASS](../questions/03-gpu-cuda-operators.md#q28) → [Q59 Nsight 性能分析](../questions/08-profiling-debugging.md#q59)

**专项加练**　[Q99 CUDA 存储层次](../questions/03-gpu-cuda-operators.md#q99) → [Q100 同步屏障与原子操作](../questions/03-gpu-cuda-operators.md#q100) → [Q112 GPU 计时与隐式同步](../questions/08-profiling-debugging.md#q112) → [Q65-F Triton Softmax](../questions/10-coding.md#q65-f)

**模拟面试**　写出共享内存分块的矩阵转置。比较加 Padding 前后的耗时和 Bank Conflict 指标，并验证矩阵边长无法整除分块大小时的结果。

[Q65-B 矩阵转置](../questions/10-coding.md#q65-b) → [Q65-D 分块 SGEMM](../questions/10-coding.md#q65-d)

<a name="serving"></a>

## 推理平台 / Serving 架构

设计一个同时满足首 Token 延迟和吞吐目标的在线推理集群。

1. **明确指标与流量模型**　[Q70 首 Token 延迟、生成速度与有效吞吐](../questions/08-profiling-debugging.md#q70) → [Q71 压测负载与容量上限](../questions/08-profiling-debugging.md#q71) → [Q13 事件通知、RPC 与 RDMA](../questions/02-system-cpu-gpu-basics.md#q13)
2. **选择并行方式和跨机通信方案**　[Q58 多卡并行策略](../questions/07-distributed-inference.md#q58) → [Q67 集合通信与通信量](../questions/07-distributed-inference.md#q67) → [Q69 拓扑与跨机部署](../questions/07-distributed-inference.md#q69) → [Q51 Prefill 与 Decode 分离](../questions/07-distributed-inference.md#q51)
3. **处理隔离、过载与故障**　[Q42 单卡多模型隔离](../questions/09-serving-system-design.md#q42) → [Q73 过载保护与请求取消](../questions/09-serving-system-design.md#q73) → [Q61 长尾延迟与 OOM](../questions/08-profiling-debugging.md#q61)

**专项加练**　[Q109 列并行与行并行](../questions/07-distributed-inference.md#q109) → [Q111 集合通信超时](../questions/07-distributed-inference.md#q111) → [Q114 前缀感知路由与负载均衡](../questions/09-serving-system-design.md#q114) → [Q115 弹性扩缩容与平滑下线](../questions/09-serving-system-design.md#q115)

**模拟面试**　画出请求经过网关、调度器和执行节点的路径。流量翻倍时，指出在哪里限流、如何释放已取消请求的资源，以及用哪些指标验证。

[Q62-A 长短请求混部](../questions/09-serving-system-design.md#q62-a) → [Q62-C 多模型混部](../questions/09-serving-system-design.md#q62-c)
