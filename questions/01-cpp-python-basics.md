# 01 · C++ / Python 与高性能编程

[返回题库](../README.md) · [必刷 20 题](../guides/top-20.md) · [岗位路线](../guides/learning-roadmap.md)

[C++ 对象、内存与并发](#q1) · [Python、C++ 扩展与 PyTorch](#q6)

## C++ 对象、内存与并发

<a name="q1"></a>

### Q1 · 智能指针与线程安全

- [ ] `必刷` `一面` `std::unique_ptr`、`std::shared_ptr`、`std::weak_ptr` 的底层实现与线程安全边界是什么？为什么推理引擎热路径（Critical Path）应避免频繁拷贝 `shared_ptr`？
  - 追问 1：`shared_ptr` 的引用计数是线程安全的，读写它指向的对象线程安全吗？
  - 追问 2：为什么推荐用 `std::make_shared` 而不是直接 `new` 构造 `shared_ptr`？有什么副作用？

关联题　[Q63-B 手写 shared_ptr](./10-coding.md#q63-b)

<a name="q2"></a>

### Q2 · 移动语义与拷贝消除

- [ ] `重点` `一面` 右值引用、移动语义（`std::move`）、完美转发（`std::forward`）和 RVO/NRVO 的原理是什么？它们在张量传递与避免拷贝中如何起作用？

<a name="q3"></a>

### Q3 · 内存布局、伪共享与内存池

- [ ] `重点` `一面/二面` 简述 C++ 内存布局、内存对齐（`alignas`）与 CPU Cache Line（伪共享 False Sharing）问题；推理框架为什么普遍自建 Memory Pool / Allocator 替代频繁 `malloc/new`？

关联题　[Q10 CPU 缓存与数据局部性](./02-system-cpu-gpu-basics.md#q10) · [Q63-D 内存池](./10-coding.md#q63-d)

<a name="q4"></a>

### Q4 · 线程同步与内存序

- [ ] `必刷` `一面/二面` C++ 多线程同步机制（`mutex`、读写锁、`condition_variable`、`atomic`）如何选型？什么是内存序（`memory_order`）和虚假唤醒（Spurious Wakeup）？
  - 追问 1：线上 C++ 推理服务发生死锁或 CPU 飙高，怎么用 `gdb` / `perf` 快速定位？

关联题　[Q63-A 阻塞队列](./10-coding.md#q63-a) · [Q63-E 线程池](./10-coding.md#q63-e)

<a name="q5"></a>

### Q5 · 虚函数与静态多态

- [ ] `进阶` `一面` 虚函数表（vtable）的底层机制和性能开销是什么？高性能算子库或推理引擎什么时候会用模板静态多态（如 CRTP）替代运行时多态？

## Python、C++ 扩展与 PyTorch

<a name="q6"></a>

### Q6 · GIL 与并发预处理

- [ ] `重点` `一面/二面` Python 的 GIL（全局解释器锁）是什么？在 AI 推理服务中，GIL 如何影响多线程预处理与并发调度，工程上有哪些绕过方案？

关联题　[Q7 pybind11 与零拷贝](#q7) · [Q60 端到端非模型瓶颈](./08-profiling-debugging.md#q60)

<a name="q7"></a>

### Q7 · pybind11 与零拷贝

- [ ] `重点` `一面/二面` `pybind11` 的工作原理是什么？如何在 C++ 扩展中安全释放 GIL（`py::gil_scoped_release`），以及如何实现 NumPy / Tensor 与 C++ 之间的 Zero-Copy 数据传递？
  - 追问 1：直接把 `std::vector` 绑定到 Python 会有什么性能隐患？

<a name="q8"></a>

### Q8 · GC 与延迟毛刺

- [ ] `进阶` `二面` Python 的内存管理与 GC（引用计数 + 分代垃圾回收）为什么容易在在线推理服务里引发 P99 延迟毛刺（GC Pause）？怎么排查和缓解？

关联题　[Q61 长尾延迟与 OOM](./08-profiling-debugging.md#q61)

<a name="q9"></a>

### Q9 · Tensor 存储与显存分配

- [ ] `重点` `一面/二面` 简述 PyTorch Tensor 的底层存储结构（`Storage`、`stride`、`offset`、`contiguous`），`view` 和 `reshape` 有什么区别？PyTorch 的 `CUDACachingAllocator` 是如何管理显存的？

关联题　[Q46 显存预算与额外开销](./06-llm-vlm-inference.md#q46)

---

[02 计算机系统与硬件基础](02-system-cpu-gpu-basics.md) · [返回题库](../README.md)
