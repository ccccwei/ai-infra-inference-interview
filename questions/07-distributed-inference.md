# 07 · 分布式推理与通信优化

[返回题库](../README.md) · [必刷 20 题](../guides/top-20.md) · [岗位路线](../guides/learning-roadmap.md)

[并行策略与通信拓扑](#q58) · [集合通信与性能分析](#q67) · [分布式调度](#q51)

## 并行策略与通信拓扑

<a name="q58"></a>

### Q58 · 多卡并行策略

- [ ] `必刷` `一面/二面` 大模型多卡推理部署时，TP、PP、DP、EP 各自怎么选型组合？为什么机内优先 TP、跨机尽量避开 TP？
  - 追问 1：单层 Transformer 在 Megatron-style TP 下前向有多少次 All-Reduce？发生在哪几个位置？
  - 追问 2：NVLink/NVSwitch、PCIe 和 IB/RoCE RDMA 在推理集群中分别承担什么角色？

关联题　[Q56 MoE 推理瓶颈](./06-llm-vlm-inference.md#q56) · [Q67 集合通信与通信量](#q67) · [Q69 拓扑与跨机部署](#q69)

<a name="q69"></a>

### Q69 · 拓扑与跨机部署

- [ ] `进阶` `补充练习` 两台各 8 卡的机器，机内通过 NVSwitch 互联，机间使用 RDMA。模型权重无法放入单机时，如何比较 TP=16 与 TP=8、PP=2 两种方案？
  - 追问 1：短请求低并发和长请求高并发下，流水线气泡与跨机通信分别怎样影响决策？

关联题　[Q58 多卡并行策略](#q58)

## 集合通信与性能分析

<a name="q67"></a>

### Q67 · 集合通信与通信量

- [ ] `重点` `补充练习` 8 张 GPU 用 Ring AllReduce 聚合推理中间结果，每张卡的输入张量为 128 MiB。ReduceScatter 和 AllGather 各有几轮？每张卡分别发送多少数据？
  - 追问 1：固定总数据量，消息从几个大张量变成大量小张量，为什么 NCCL 实测吞吐可能下降？

关联题　[Q58 多卡并行策略](#q58) · [Q68 通信与计算重叠](#q68)

<a name="q68"></a>

### Q68 · 通信与计算重叠

- [ ] `进阶` `补充练习` TP 推理中，如何从一段 Nsight Systems 时间线判断某次 AllReduce 是否处在关键路径上？如何利用独立的微批次或分块重叠通信和计算？
  - 追问 1：把通信移到单独的 Stream 后端到端耗时反而上升，如何区分依赖等待与资源竞争？

关联题　[Q22 CUDA Stream 与隐式同步](./03-gpu-cuda-operators.md#q22) · [Q59 Nsight 性能分析](./08-profiling-debugging.md#q59)

## 分布式调度

<a name="q51"></a>

### Q51 · Prefill 与 Decode 分离

- [ ] `必刷` `二面/三面` 为什么要做 PD 分离（Prefill-Decode Disaggregation）？跨节点 KV Cache 传输瓶颈怎么解？
  - 追问 1：什么业务场景下不适合上 PD 分离？
  - 追问 2：如何实现 Layer-wise 异步 KV 传输并与计算重叠？
  - 追问 3：线上流量输入/输出长度比例波动时，P 节点和 D 节点配比怎么动态调整？

关联题　[Q50 Chunked Prefill](./06-llm-vlm-inference.md#q50) · [Q62-A 长短请求混部](./09-serving-system-design.md#q62-a)

---

[06 LLM / VLM 推理引擎与调度](06-llm-vlm-inference.md) · [08 性能分析与线上排障](08-profiling-debugging.md) · [返回题库](../README.md)
