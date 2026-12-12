# AI Infra 推理与部署面试题库

面向推理引擎、模型部署、CUDA 算子和推理平台岗位。题目整理自公开面经与社区笔记，另附专项练习。当前以问题和追问为主，适合自测或模拟面试。

**10 个模块 · 114 道知识题 · 118 个追问 · 3 个系统设计场景 · 22 项手撕练习**

## 从这里开始

- **准备一面**　从 [编程基础 12 题](guides/learning-roadmap.md#foundation) 开始，练习判断对象生命周期、线程同步、Python 引用和 Tensor 共享。
- **临近面试**　先做 [必刷 20 题](guides/top-20.md)，每组四题，对照自检目标找出薄弱环节。
- **专项准备**　任选下方一条岗位路线，从基础题练到系统设计或代码实现。
- **准备项目面**　用 [项目深挖清单](guides/project-deep-dive.md) 复盘一次优化，讲清基线、证据和取舍。

## 按岗位刷题

| 岗位路线 | 练完后试着回答 |
| --- | --- |
| [LLM / VLM 推理引擎](guides/learning-roadmap.md#engine) | 解释为什么长提示词进入队列后，正在生成的请求也会变慢。 |
| [模型部署 / GPU 推理工程](guides/learning-roadmap.md#deployment) | 把一个动态分辨率模型从 PyTorch 部署到 GPU，说明如何同时验证精度和延迟。 |
| [推理算子 / HPC 优化](guides/learning-roadmap.md#kernel) | 从理论上限出发，解释一次 Kernel 优化的收益和代价。 |
| [推理平台 / Serving 架构](guides/learning-roadmap.md#serving) | 设计一个同时满足首 Token 延迟和吞吐目标的在线推理集群。 |

## 完整题库

| 模块 | 关键词 | 数量 |
| --- | --- | ---: |
| [01 · C++ / Python 与高性能编程](questions/01-cpp-python-basics.md) | 对象生命周期、STL、并发、Python、PyTorch | 35 题 |
| [02 · 计算机系统与硬件基础](questions/02-system-cpu-gpu-basics.md) | 缓存、I/O、网络、精度、Roofline | 9 题 |
| [03 · GPU 架构与 CUDA 算子优化](questions/03-gpu-cuda-operators.md) | 访存、Tensor Core、GEMM、Attention | 16 题 |
| [04 · 模型部署与图编译优化](questions/04-deployment-compilers.md) | ONNX、TensorRT、边缘部署 | 9 题 |
| [05 · 模型量化与压缩](questions/05-quantization.md) | PTQ、QAT、W4A16、FP8、稀疏化 | 6 题 |
| [06 · LLM / VLM 推理引擎与调度](questions/06-llm-vlm-inference.md) | KV Cache、vLLM、SGLang、MoE | 16 题 |
| [07 · 分布式推理与通信优化](questions/07-distributed-inference.md) | 并行策略、NCCL、拓扑、PD 分离 | 8 题 |
| [08 · 性能分析与线上排障](questions/08-profiling-debugging.md) | 性能估算、压测、Nsight、OOM | 8 题 |
| [09 · 推理服务与系统设计](questions/09-serving-system-design.md) | Triton Server、资源隔离、集群设计 | 7 题 + 3 场景 |
| [10 · 手撕代码与算子实现](questions/10-coding.md) | C++、Python、PyTorch、CUDA、Triton | 22 项 |

## 如何自测

先独立回答主问题，再逐条回答追问。想保存进度，可以在自己的副本中把 `- [ ]` 改为 `- [x]`。点击题目下方的关联题，可以从原理跳到实现、性能分析或系统设计。

- `必刷` 对应首页精选的 20 题，`重点` 用于补齐岗位知识，`进阶` 涉及专项实现与深入分析。优先级是复习建议，未按出现频次统计。
- `一面`、`二面`、`三面` 是面试轮次参考。`补充练习` 是为覆盖知识点编写的练习，未计作面经原题。
- 题号固定，按主题排列。旧版 Q62 的三个场景见 [Q62-A 至 Q62-C](questions/09-serving-system-design.md#q62-a)，Q63–Q65 的子项见 [手撕清单](questions/10-coding.md)。

## 更新日志

- **2026-12-12 · v0.8**　新增 45 道知识题（含 26 道编程基础题）、69 个追问和 8 项手撕练习。新增一面自测路线，详见[选题说明](raw-sources/2026-12-inbox.md#v08)。
- **2026-12-12 · v0.7**　拆分量化、分布式推理和性能分析等主题，新增 Q66–Q73 及配套追问。增加必刷题、岗位路线和项目复盘指南。
- **2026-12-11 · v0.6**　首版按八个模块收录 Q1–Q65，含 61 道知识题、1 组系统设计和 3 组手撕清单。

## 后续计划

- [ ] 补充源码阅读笔记、实测 Profiling 案例、题解与知乎专栏链接。
- [ ] 扩展语音与 Diffusion 推理，如流式 TTS / ASR、TeaCache、CFG 并行。
- [ ] 补充国产算力与端侧推理，如昇腾 CANN、llama.cpp、ONNX Runtime、MNN、NCNN。

## 参与贡献

欢迎通过 Issue 或 PR 分享脱敏面经、补充追问或纠正技术细节。请先阅读 [贡献指南](CONTRIBUTING.md)，待整理的题目可放入 [按月归档的采集池](raw-sources/)。
