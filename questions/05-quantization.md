# 05 · 模型量化与压缩

[返回题库](../README.md) · [必刷 20 题](../guides/top-20.md) · [岗位路线](../guides/learning-roadmap.md)

[量化方案与精度](#q35) · [剪枝与硬件加速](#q38)

## 量化方案与精度

<a name="q35"></a>

### Q35 · PTQ、QAT 与校准

- [ ] `重点` `一面/二面` PTQ 与 QAT 的区别是什么？TensorRT 中隐式 INT8 校准（Entropy / MinMax）和显式量化（Q/DQ 节点）在工程上怎么选？校准集该怎么挑？

<a name="q36"></a>

### Q36 · 大模型权重与激活量化

- [ ] `必刷` `一面/二面` 大模型量化中 W4A16（AWQ / GPTQ）和 W8A8（SmoothQuant / FP8）各自适合什么场景？
  - 追问 1：为什么 LLM 的激活值（Activation）比权重（Weight）更难量化？
  - 追问 2：W4A16 推理时需要额外做反量化（Dequantize），为什么整体速度反而更快？
  - 追问 3：KV Cache 做 INT8 / FP8 量化会带来哪些精度和算子适配问题？

关联题　[Q15 数值格式与混合精度](./02-system-cpu-gpu-basics.md#q15) · [Q45 KV Cache 显存估算](./06-llm-vlm-inference.md#q45)

<a name="q37"></a>

### Q37 · 分块 FP8 量化

- [ ] `进阶` `二面` DeepSeek 风格的 Fine-grained / Block-wise FP8 量化是如何解决 FP8 动态范围窄、数值下溢和异常值问题的？

## 剪枝与硬件加速

<a name="q38"></a>

### Q38 · 剪枝与结构化稀疏

- [ ] `进阶` `一面/二面` 结构化剪枝与非结构化剪枝有什么区别？为什么非结构化稀疏在常规 GPU 上很难获得实际加速，而 Ampere 架构的 2:4 结构化稀疏可以？

---

[04 模型部署与图编译优化](04-deployment-compilers.md) · [06 LLM / VLM 推理引擎与调度](06-llm-vlm-inference.md) · [返回题库](../README.md)
