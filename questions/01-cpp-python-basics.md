# 一、编程基础（C++ / Python & 混合编程）

[← 返回总目录](../README.md)

## 1.1 C++ 核心基础与高性能内存/并发

- [ ] **Q1.** `std::unique_ptr`、`std::shared_ptr`、`std::weak_ptr` 的底层实现与线程安全边界是什么？为什么推理引擎热路径（Critical Path）应避免频繁拷贝 `shared_ptr`？`🔥🔥🔥🔥🔥` `一面`
  - 追问 1：`shared_ptr` 的引用计数是线程安全的，读写它指向的对象线程安全吗？
  - 追问 2：为什么推荐用 `std::make_shared` 而不是直接 `new` 构造 `shared_ptr`？有什么副作用？
- [ ] **Q2.** 右值引用、移动语义（`std::move`）、完美转发（`std::forward`）和 RVO/NRVO 的原理是什么？它们在张量传递与避免拷贝中如何起作用？`🔥🔥🔥🔥🔥` `一面`
- [ ] **Q3.** 简述 C++ 内存布局、内存对齐（`alignas`）与 CPU Cache Line（伪共享 False Sharing）问题；推理框架为什么普遍自建 Memory Pool / Allocator 替代频繁 `malloc/new`？`🔥🔥🔥🔥` `一面/二面`
- [ ] **Q4.** C++ 多线程同步机制（`mutex`、读写锁、`condition_variable`、`atomic`）如何选型？什么是内存序（`memory_order`）和虚假唤醒（Spurious Wakeup）？`🔥🔥🔥🔥🔥` `一面/二面`
  - 追问 1：线上 C++ 推理服务发生死锁或 CPU 飙高，怎么用 `gdb` / `perf` 快速定位？
- [ ] **Q5.** 虚函数表（vtable）的底层机制和性能开销是什么？高性能算子库或推理引擎什么时候会用模板静态多态（如 CRTP）替代运行时多态？`🔥🔥🔥` `一面`

## 1.2 Python 机制、C++ 扩展与 PyTorch 底层

- [ ] **Q6.** Python 的 GIL（全局解释器锁）是什么？在 AI 推理服务中，GIL 如何影响多线程预处理与并发调度，工程上有哪些绕过方案？`🔥🔥🔥🔥🔥` `一面/二面`
- [ ] **Q7.** `pybind11` 的工作原理是什么？如何在 C++ 扩展中安全释放 GIL（`py::gil_scoped_release`），以及如何实现 NumPy / Tensor 与 C++ 之间的 Zero-Copy 数据传递？`🔥🔥🔥🔥` `一面/二面`
  - 追问 1：直接把 `std::vector` 绑定到 Python 会有什么性能隐患？
- [ ] **Q8.** Python 的内存管理与 GC（引用计数 + 分代垃圾回收）为什么容易在在线推理服务里引发 P99 延迟毛刺（GC Pause）？怎么排查和缓解？`🔥🔥🔥` `二面`
- [ ] **Q9.** 简述 PyTorch Tensor 的底层存储结构（`Storage`、`stride`、`offset`、`contiguous`），`view` 和 `reshape` 有什么区别？PyTorch 的 `CUDACachingAllocator` 是如何管理显存的？`🔥🔥🔥🔥` `一面/二面`
