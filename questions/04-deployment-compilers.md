# 04 · 模型部署与图编译优化

[返回题库](../README.md) · [必刷 20 题](../guides/top-20.md) · [岗位路线](../guides/learning-roadmap.md)

[模型导出与图编译](#q29) · [TensorRT 构建与运行](#q31) · [端侧部署](#q43)

## 模型导出与图编译

<a name="q29"></a>

### Q29 · 训练与推理框架

- [ ] `重点` `一面` 为什么训练好的 PyTorch 模型（`.pt`/`.pth`）通常不直接上线？推理框架与训练框架在计算图、显存管理和调度上的本质区别是什么？

<a name="q30"></a>

### Q30 · ONNX 图优化与 torch.compile

- [ ] `重点` `一面/二面` 模型导出 ONNX 与计算图优化的常见 Pass 有哪些（常量折叠、死代码消除、算子融合、布局重排）？`torch.compile`（TorchDynamo + TorchInductor）的基本工作流程是什么？

关联题　[Q26 算子融合与性能瓶颈](./03-gpu-cuda-operators.md#q26)

## TensorRT 构建与运行

<a name="q31"></a>

### Q31 · TensorRT 构建与调优

- [ ] `必刷` `一面/二面` TensorRT 相比原生 PyTorch 推理快在哪里？离线 Build 阶段具体做了哪些图优化（垂直融合/水平融合）与硬件调优？
  - 追问 1：为什么 TensorRT 生成的 `.engine` 文件不能跨 GPU 架构和 TRT 版本通用？
  - 追问 2：转完 TensorRT 后出现精度下降或性能反而变慢，常见排查思路是什么？

关联题　[Q35 PTQ、QAT 与校准](./05-quantization.md#q35)

<a name="q32"></a>

### Q32 · TensorRT 对象生命周期

- [ ] `重点` `一面/二面` 简述 TensorRT C++ API 核心对象（`IBuilder`、`INetworkDefinition`、`ICudaEngine`、`IExecutionContext`）的生命周期；多线程/多流并发推理时如何复用 Engine 权重显存？

<a name="q33"></a>

### Q33 · 动态形状与优化配置

- [ ] `重点` `一面/二面` TensorRT 中 Dynamic Shape（动态 Batch / 动态分辨率）是如何通过 Optimization Profile 处理的？输入尺寸跨度极大时怎么配置？

<a name="q34"></a>

### Q34 · 自定义 Plugin

- [ ] `进阶` `二面` 遇到 TensorRT 不支持的算子或需要把前后处理融进计算图时，自定义 Plugin 开发有哪些关键接口（如 `getOutputDimensions`、`enqueue`）和注意事项？

## 端侧部署

<a name="q43"></a>

### Q43 · 边缘与车端部署

- [ ] `进阶` `一面/二面` 在边缘端或车端（如 Jetson Orin / BPU / 端侧 NPU）部署感知/推理模型时，内存复用、多线程异步 Pipeline 和硬件算子/激活函数约束有哪些常见工程经验？

---

[03 GPU 架构与 CUDA 算子优化](03-gpu-cuda-operators.md) · [05 模型量化与压缩](05-quantization.md) · [返回题库](../README.md)
