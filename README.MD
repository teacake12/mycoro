# mycoro — 基于 C++20 与 io_uring 的高性能协程网络并发框架

`mycoro` 是一个基于 **Scheduler-Context-Engine 三层架构** 的高性能多线程无栈（Stackless）协程并发调度与网络通信框架。项目将 C++20 协程机制与 Linux 内核级异步 I/O 引擎 `io_uring` 深度整合，并在用户态自主实现了一套非阻塞协程同步原语。

本项目是个人针对现代 C++ 并发技术与 Linux 内核异步 I/O 进行深度学习、编译与重构的**实践项目**（核心架构设计参考自开源项目 `tinyCoro`）。

---

## 🚀 核心架构与技术实现

1. **三层并发调度架构 (Scheduler / Context / Engine)**
   - **Scheduler (调度器)**: 全局管控线程生命周期与任务分配。
   - **Context (上下文)**: 绑定独立物理线程（`std::jthread`）循环运行。
   - **Engine (执行引擎)**: 独占 MPMC 无锁队列，利用原子状态机（`fetch_or`/`fetch_and`）控制线程自适应休眠与激活。

2. **基于 io_uring + eventfd 的事件引擎**
   - 采用 `io_uring` SQ/CQ 双环结构取代传统 `epoll` 驱动，消除高频网络读写时的内核切换与系统调用损耗。
   - 将 `eventfd` 作为工作线程唯一的事件阻塞等待点，融合任务唤醒与内核 CQE 收割，借助位掩码实现高效事件识别。

3. **用户态非阻塞协程同步组件**
   - 实现了完全不阻塞物理线程的协程级同步组件：`CoMutex`（互斥锁）、`CoEvent`（事件）、`CoWaitGroup`（并发任务同步组）。
   - 在 `CoMutex` 解锁时通过**单向链表反转（List Reversal）**将后进先出（LIFO）重构为先进先出（FIFO）唤醒，解决协程锁饥饿问题。
   - 设计了挂起计数器机制，有效解决协程在同步组件内挂起后，线程本地调度器因误判空闲而进入休眠的静默死锁漏洞。

## 📂 项目模块结构
- `coro/` : 协程调度器核心（Scheduler, Context, Engine）
- `coro/comp/` : 用户态非阻塞同步组件（Mutex, Event, WaitGroup）
- `test/` : 单元测试与性能基准测试代码

## 🛠️ 编译与运行
确保您的 GCC 版本支持 C++20 (GCC 11+)。
```bash
mkdir build && cd build
cmake ..
make -j$(nproc)