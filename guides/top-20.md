# 面试必刷 20 题

[返回题库](../README.md) · [按岗位复习](learning-roadmap.md) · [项目深挖](project-deep-dive.md)

每组四题。先盲答，再点击题名查看完整问题和追问。能完成右栏任务后，在题目正文勾选。选题按知识覆盖和前后依赖安排，未统计面试出现次数。

## 编程与系统

| 题目 | 自检目标 |
| --- | --- |
| [Q1 · 智能指针与线程安全](../questions/01-cpp-python-basics.md#q1) | 区分引用计数安全与对象安全 |
| [Q4 · 线程同步与内存序](../questions/01-cpp-python-basics.md#q4) | 说明条件变量为什么要检查谓词 |
| [Q12 · DMA 与锁页内存](../questions/02-system-cpu-gpu-basics.md#q12) | 画出一次异步拷贝的数据路径 |
| [Q16 · Roofline 与算术强度](../questions/02-system-cpu-gpu-basics.md#q16) | 算出算术强度并判断瓶颈 |

## GPU 与算子

| 题目 | 自检目标 |
| --- | --- |
| [Q17 · GPU 执行模型与 Occupancy](../questions/03-gpu-cuda-operators.md#q17) | 举例说明高占用率为何未必更快 |
| [Q18 · 合并访存与向量化](../questions/03-gpu-cuda-operators.md#q18) | 画出一个 Warp 访问的地址分布 |
| [Q24 · FlashAttention 与 FlashDecoding](../questions/03-gpu-cuda-operators.md#q24) | 推导分块计算如何更新最大值与归一化因子 |
| [Q27 · GEMM 优化路径](../questions/03-gpu-cuda-operators.md#q27) | 说明每一步分块优化减少了哪一级访存 |

## 部署与推理

| 题目 | 自检目标 |
| --- | --- |
| [Q31 · TensorRT 构建与调优](../questions/04-deployment-compilers.md#q31) | 解释构建阶段如何选择实现，并定位性能回退 |
| [Q36 · 大模型权重与激活量化](../questions/05-quantization.md#q36) | 比较权重带宽收益与反量化开销 |
| [Q44 · Prefill 与 Decode 瓶颈](../questions/06-llm-vlm-inference.md#q44) | 从计算量与访存量解释两个阶段的差别 |
| [Q45 · KV Cache 显存估算](../questions/06-llm-vlm-inference.md#q45) | 写出包含 KV 头数和元素字节数的公式 |

## 显存与调度

| 题目 | 自检目标 |
| --- | --- |
| [Q48 · PagedAttention 与分页管理](../questions/06-llm-vlm-inference.md#q48) | 画出逻辑块到物理块的映射 |
| [Q49 · Continuous Batching](../questions/06-llm-vlm-inference.md#q49) | 模拟一次请求退出和新请求加入 |
| [Q50 · Chunked Prefill](../questions/06-llm-vlm-inference.md#q50) | 解释分块大小如何影响两类请求的延迟 |
| [Q51 · Prefill 与 Decode 分离](../questions/07-distributed-inference.md#q51) | 判断搬运 KV 的代价何时抵消收益 |

## 多卡与线上服务

| 题目 | 自检目标 |
| --- | --- |
| [Q58 · 多卡并行策略](../questions/07-distributed-inference.md#q58) | 按通信频率与拓扑选择并行组合 |
| [Q59 · Nsight 性能分析](../questions/08-profiling-debugging.md#q59) | 从时间线定位到具体 Kernel 并验证改动 |
| [Q61 · 长尾延迟与 OOM](../questions/08-profiling-debugging.md#q61) | 区分排队、显存压力与计算变慢 |
| [Q40 · 动态批处理与序列批处理](../questions/09-serving-system-design.md#q40) | 解释为什么普通动态批处理难以处理变长生成 |

完成后，任选一个[系统设计场景](../questions/09-serving-system-design.md#q62-a)，把性能估算、调度策略和验证方法串起来讲一遍。
