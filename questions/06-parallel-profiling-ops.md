# 六、多卡推理、Profiling 性能调优与线上排障

[← 返回总目录](../README.md)

- [ ] **Q58.** 大模型多卡推理部署时，TP、PP、DP、EP 各自怎么选型组合？为什么机内优先 TP、跨机尽量避开 TP？`🔥🔥🔥🔥🔥` `一面/二面`
  - 追问 1：单层 Transformer 在 Megatron-style TP 下前向有多少次 All-Reduce？发生在哪几个位置？
  - 追问 2：NVLink/NVSwitch、PCIe 和 IB/RoCE RDMA 在推理集群中分别承担什么角色？
- [ ] **Q59.** 线上推理任务吞吐上不去或 GPU 利用率很低，如何用 Nsight Systems（`nsys`）和 Nsight Compute（`ncu`）做端到端闭环排查？`🔥🔥🔥🔥🔥` `二面/三面`
  - 追问 1：在 `nsys` 时间线上看到密密麻麻的小空洞、或周期性长空洞，分别可能对应什么问题？
  - 追问 2：在 `ncu` 中看到 `Stall Long Scoreboard`、`Stall Barrier`、`MIO Throttle` 偏高，分别指向什么瓶颈？
- [ ] **Q60.** 端到端推理延迟优化中，除了模型计算本身，还有哪些常见的“非模型瓶颈”（前后处理、Tokenizer、Pageable Memory 退化同步拷贝、HTTP vs gRPC、NUMA/线程竞争）？`🔥🔥🔥🔥` `一面/二面`
- [ ] **Q61.** 线上推理服务出现 TTFT / TPOT 长尾延迟突增（P99 飙升）或运行一段时间后突然 OOM，你会按什么监控指标与排查顺序定位？`🔥🔥🔥🔥` `二面/三面`
