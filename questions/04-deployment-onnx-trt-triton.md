# 四、通用模型部署、图编译与服务化（ONNX / TensorRT / Triton）

[← 返回总目录](../README.md)

## 4.1 推理框架基础、ONNX 与 TensorRT 部署

- [ ] **Q29.** 为什么训练好的 PyTorch 模型（`.pt`/`.pth`）通常不直接上线？推理框架与训练框架在计算图、显存管理和调度上的本质区别是什么？`🔥🔥🔥🔥` `一面`
- [ ] **Q30.** 模型导出 ONNX 与计算图优化的常见 Pass 有哪些（常量折叠、死代码消除、算子融合、布局重排）？`torch.compile`（TorchDynamo + TorchInductor）的基本工作流程是什么？`🔥🔥🔥🔥` `一面/二面`
- [ ] **Q31.** TensorRT 相比原生 PyTorch 推理快在哪里？离线 Build 阶段具体做了哪些图优化（垂直融合/水平融合）与硬件调优？`🔥🔥🔥🔥🔥` `一面/二面`
  - 追问 1：为什么 TensorRT 生成的 `.engine` 文件不能跨 GPU 架构和 TRT 版本通用？
  - 追问 2：转完 TensorRT 后出现精度下降或性能反而变慢，常见排查思路是什么？
- [ ] **Q32.** 简述 TensorRT C++ API 核心对象（`IBuilder`、`INetworkDefinition`、`ICudaEngine`、`IExecutionContext`）的生命周期；多线程/多流并发推理时如何复用 Engine 权重显存？`🔥🔥🔥🔥` `一面/二面`
- [ ] **Q33.** TensorRT 中 Dynamic Shape（动态 Batch / 动态分辨率）是如何通过 Optimization Profile 处理的？输入尺寸跨度极大时怎么配置？`🔥🔥🔥🔥` `一面/二面`
- [ ] **Q34.** 遇到 TensorRT 不支持的算子或需要把前后处理融进计算图时，自定义 Plugin 开发有哪些关键接口（如 `getOutputDimensions`、`enqueue`）和注意事项？`🔥🔥🔥` `二面`

## 4.2 模型量化与压缩（传统模型 + LLM）

- [ ] **Q35.** PTQ 与 QAT 的区别是什么？TensorRT 中隐式 INT8 校准（Entropy / MinMax）和显式量化（Q/DQ 节点）在工程上怎么选？校准集该怎么挑？`🔥🔥🔥🔥` `一面/二面`
- [ ] **Q36.** 大模型量化中 W4A16（AWQ / GPTQ）和 W8A8（SmoothQuant / FP8）各自适合什么场景？`🔥🔥🔥🔥🔥` `一面/二面`
  - 追问 1：为什么 LLM 的激活值（Activation）比权重（Weight）更难量化？
  - 追问 2：W4A16 推理时需要额外做反量化（Dequantize），为什么整体速度反而更快？
  - 追问 3：KV Cache 做 INT8 / FP8 量化会带来哪些精度和算子适配问题？
- [ ] **Q37.** DeepSeek 风格的 Fine-grained / Block-wise FP8 量化是如何解决 FP8 动态范围窄、数值下溢和异常值问题的？`🔥🔥🔥🔥` `二面`
- [ ] **Q38.** 结构化剪枝与非结构化剪枝有什么区别？为什么非结构化稀疏在常规 GPU 上很难获得实际加速，而 Ampere 架构的 2:4 结构化稀疏可以？`🔥🔥🔥` `一面/二面`

## 4.3 Triton Inference Server、多模型并发与边缘部署

- [ ] **Q39.** 简述 NVIDIA Triton Inference Server 的核心架构，它与 TensorRT、vLLM / TensorRT-LLM 是什么协作关系？`🔥🔥🔥🔥` `一面/二面`
- [ ] **Q40.** Triton 的 Dynamic Batching 和 Sequence Batching 原理与适用场景分别是什么？`max_queue_delay_microseconds` 如何调优？`🔥🔥🔥🔥` `一面/二面`
  - 追问 1：为什么跑 LLM 不能只靠 Triton 自带的 Dynamic Batching？
- [ ] **Q41.** Triton 的 Instance Group、Model Ensemble 和 BLS（Business Logic Scripting）分别解决什么问题？Python Backend 在高并发下为什么容易成为瓶颈？`🔥🔥🔥🔥` `二面`
- [ ] **Q42.** 单张 GPU 上需要并发部署多个模型/多路算法时，多 CUDA Stream、NVIDIA MPS 和 MIG 三种方案怎么选？各自有哪些隔离边界与坑点？`🔥🔥🔥🔥` `二面/三面`
  - 追问 1：多算法混部时如何避免频繁 `cudaMalloc/Free` 导致的显存碎片和延迟毛刺？
- [ ] **Q43.** 在边缘端或车端（如 Jetson Orin / BPU / 端侧 NPU）部署感知/推理模型时，内存复用、多线程异步 Pipeline 和硬件算子/激活函数约束有哪些常见工程经验？`🔥🔥🔥` `一面/二面`
