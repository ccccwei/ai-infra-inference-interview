# AI Infra 推理与部署高频面试真题汇总（持续更新）

> **LLM 推理引擎 / TensorRT / Triton / CUDA / Profiling**
>
> 本仓库聚焦 **AI Infra 推理与部署方向**，按八大模块持续整理公开社区（知乎、牛客、开源面经笔记等）中反复出现的真实高频面试题与连环追问。
>
> **当前状态**：纯题库与学习自检清单（不含套话八股答案），后续会结合个人源码阅读、工程实践与实测 Profiling 案例逐题补充解答与知乎专栏链接。欢迎提 Issue / PR 补充你遇到的最新推理部署真题！

---

## 更新日志（Changelog）

- **2026.12.11（v0.6）**：仓库初始化首发，确定八大核心模块分类骨架，首批收录 **65 道**高频真题与常见连环追问（涵盖 C++/Python、CPU/GPU 与 OS 基础、CUDA 与 Tensor Core/异步流水线、ONNX/TensorRT/Triton/量化、vLLM V1/SGLang/DeepSeek MLA & MTP/VLM、多卡与 Profiling 排障、系统设计与手撕清单）。

---

## 模块目录与导航

| 模块 | 文件路径 | 核心覆盖内容 | 题数 |
| :--- | :--- | :--- | ---: |
| **一、编程基础（C++ / Python）** | [01-cpp-python-basics.md](./questions/01-cpp-python-basics.md) | 智能指针、移动语义、内存池、多线程与内存序、GIL、`pybind11`、PyTorch 底层 | 9 题 |
| **二、计算机系统与 CPU/GPU 基础** | [02-system-cpu-gpu-basics.md](./questions/02-system-cpu-gpu-basics.md) | CPU 缓存/SIMD/NUMA、虚拟内存、DMA/Pinned Memory、gRPC/RDMA、FP16/BF16/FP8、算存比估算 | 7 题 |
| **三、GPU 架构、CUDA 与算子优化** | [03-gpu-cuda-operators.md](./questions/03-gpu-cuda-operators.md) | SM/Warp/Occupancy、合并访存、Bank Conflict、Tensor Core、`cp.async`/TMA、FlashAttention/FlashInfer、GEMM、CUDA Graph | 12 题 |
| **四、通用模型部署、图编译与服务化** | [04-deployment-onnx-trt-triton.md](./questions/04-deployment-onnx-trt-triton.md) | ONNX、`torch.compile`、TensorRT Build/API/Plugin、PTQ/QAT/W4A16/Block-wise FP8、2:4 稀疏、Triton Server、MPS/MIG、边缘部署 | 15 题 |
| **五、LLM / VLM 推理引擎与调度** | [05-llm-vlm-inference.md](./questions/05-llm-vlm-inference.md) | Prefill/Decode、KV Cache、MLA、PagedAttention、Continuous Batching、Chunked Prefill、PD 分离、vLLM V1、SGLang、MTP、MoE、VLM | 14 题 |
| **六、多卡推理、Profiling 与线上排障** | [06-parallel-profiling-ops.md](./questions/06-parallel-profiling-ops.md) | TP/PP/DP/EP 选型、`nsys`/`ncu` 闭环排查、端到端非模型瓶颈、TTFT/TPOT 长尾与 OOM 监控 | 4 题 |
| **七、高并发推理服务系统设计** | [07-system-design.md](./questions/07-system-design.md) | 长短混部 LLM 集群、多级 KV Cache 缓存、多模型混部推理平台 | 1 组（3 场景） |
| **八、高频手撕代码与算子清单** | [08-coding-kernels.md](./questions/08-coding-kernels.md) | C++ 并发与内存池、PyTorch Attention 与调度模拟、CUDA Kernel 逐级优化手撕 | 3 类清单 |

---

## 细分方向刷题路线

| 目标细分方向 | 核心必看模块 | 辅助参考模块 | 常见核心技术栈 |
| :--- | :--- | :--- | :--- |
| **LLM / VLM 推理引擎开发** | 一、二、三、五、七、八 | 六 | C++/Python, vLLM (V1), SGLang, TensorRT-LLM, FlashAttention/FlashInfer |
| **模型部署 / GPU 推理工程** | 一、二、三、四、六、八 | 五 | C++, ONNX, TensorRT, Triton Server, CUDA, Nsight, MPS/MIG |
| **推理算子 / HPC 优化** | 一（C++）、二、三、八（CUDA） | 五、六 | C++, CUDA, Tensor Core, Triton DSL, CUTLASS/CuTe, Nsight Compute |
| **推理平台 / Serving 架构** | 二（OS/网络）、四（Triton）、五、六、七 | 一 | PD 分离, 前缀路由, 多级缓存, gRPC, 监控与压测 |

---

## 目录结构

```text
ai-infra-inference-interview/
├── README.md                            # 项目总览、导航表与更新日志
├── questions/                           # 按八大类拆分的结构化题库（持续增补与挂接解答）
│   ├── 01-cpp-python-basics.md
│   ├── 02-system-cpu-gpu-basics.md
│   ├── 03-gpu-cuda-operators.md
│   ├── 04-deployment-onnx-trt-triton.md
│   ├── 05-llm-vlm-inference.md
│   ├── 06-parallel-profiling-ops.md
│   ├── 07-system-design.md
│   └── 08-coding-kernels.md
└── raw-sources/                         # 按月归档的脱敏原始面经采集池
    └── 2026-12-inbox.md
```

---

## 后续计划增补方向

- [ ] 语音 / Diffusion 生成式模型推理加速高频题（流式 TTS/ASR、TeaCache、CFG 并行等）
- [ ] 国产算力与端侧推理框架专题（昇腾 CANN / llama.cpp / ONNX Runtime / MNN / NCNN）
- [ ] 逐题补充工程级精解、源码阅读笔记与实测 Profiling 案例链接

---

## 欢迎共建

如果你近期面试遇到新的 AI Infra 推理/部署真题，欢迎提交 **Issue** 或 **PR**（注意对公司内部信息与隐私脱敏），一起把这份题库持续打磨得更实用。
