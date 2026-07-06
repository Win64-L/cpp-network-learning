# C++ 网络库和服务端编程学习路线

这条路线以 muduo 为主线，目标是逐步掌握 C++ 服务端基础、Linux 网络编程、Reactor 模型、多线程网络库设计，以及基于网络库开发实际服务。

## 1. C++ 服务端基础

先补齐服务端开发中高频使用的 C++ 和 Linux 基础。

### 必备 C++ 能力

- RAII
- `std::shared_ptr`
- `std::unique_ptr`
- `std::function`
- `std::bind`
- lambda
- 移动语义
- 对象生命周期管理
- 回调函数设计

### 必备 Linux 能力

- 进程和线程
- 文件描述符
- `errno`
- 信号基础
- 阻塞 I/O 与非阻塞 I/O
- TCP 基本状态
- CMake 基础

### muduo 阅读入口

- `muduo/base/Thread.h`
- `muduo/base/Mutex.h`
- `muduo/base/Condition.h`
- `muduo/base/CountDownLatch.h`
- `muduo/base/Logging.h`
- `muduo/base/Timestamp.h`
- `muduo/base/ThreadPool.h`

这一阶段的目标不是读懂全部实现，而是理解一个服务端项目通常需要哪些基础组件。

## 2. 原始 Socket API

在读 muduo 网络层之前，先自己写几个小程序。不要跳过这一阶段，否则读网络库源码时容易只看到封装，看不清底层问题。

### 练习任务

1. 写一个阻塞 TCP echo server。
2. 写一个 TCP client。
3. 写一个一连接一线程的 echo server。
4. 用 `select` 或 `poll` 改写 echo server。
5. 用 `epoll` 改写 echo server。
6. 把 socket 改成非阻塞模式。
7. 处理客户端异常断开、半关闭、写缓冲区满等情况。

### 重点理解

- `socket`
- `bind`
- `listen`
- `accept`
- `connect`
- `read`
- `write`
- `send`
- `recv`
- `close`
- `shutdown`
- `setsockopt`
- `fcntl`
- `epoll_create`
- `epoll_ctl`
- `epoll_wait`

### 必须搞清楚的问题

- 文件描述符到底是什么？
- 阻塞 I/O 和非阻塞 I/O 的区别是什么？
- TCP 为什么是字节流？
- 什么是粘包和拆包？
- 为什么服务端不能简单地一个连接一个阻塞读写？
- `epoll` 解决了什么问题？
- 水平触发和边缘触发有什么区别？

## 3. muduo Reactor 模型

muduo 的核心是 Reactor 模式。建议按下面顺序读源码。

### 阅读顺序

1. `muduo/net/EventLoop.h`
2. `muduo/net/EventLoop.cc`
3. `muduo/net/Channel.h`
4. `muduo/net/Channel.cc`
5. `muduo/net/Poller.h`
6. `muduo/net/Poller.cc`
7. `muduo/net/poller/EPollPoller.h`
8. `muduo/net/poller/EPollPoller.cc`
9. `muduo/net/TimerQueue.h`
10. `muduo/net/TimerQueue.cc`

### 核心概念

- `EventLoop`：事件循环，一个线程最多一个。
- `Channel`：文件描述符、感兴趣事件和回调的封装。
- `Poller`：I/O 多路复用抽象。
- `EPollPoller`：基于 Linux epoll 的具体实现。
- `TimerQueue`：定时器管理。
- `runInLoop`：在 loop 所属线程中执行任务。
- `queueInLoop`：把任务投递到 loop 所属线程。
- `wakeup`：跨线程唤醒事件循环。

### 重点问题

- 为什么 muduo 采用 one loop per thread？
- `EventLoop` 为什么必须在创建它的线程里运行？
- `Channel` 为什么不拥有文件描述符？
- `Poller` 如何把活跃事件返回给 `EventLoop`？
- 定时器如何融入事件循环？
- 跨线程调用如何保证线程安全？

## 4. TCP 连接生命周期

这一层是服务端编程的关键。重点理解连接从建立、收发数据到关闭的完整过程。

### 阅读顺序

1. `muduo/net/Acceptor.h`
2. `muduo/net/Acceptor.cc`
3. `muduo/net/Socket.h`
4. `muduo/net/Socket.cc`
5. `muduo/net/SocketsOps.h`
6. `muduo/net/SocketsOps.cc`
7. `muduo/net/TcpServer.h`
8. `muduo/net/TcpServer.cc`
9. `muduo/net/TcpConnection.h`
10. `muduo/net/TcpConnection.cc`
11. `muduo/net/Buffer.h`
12. `muduo/net/Buffer.cc`

### 重点问题

- 新连接是如何被 `accept` 的？
- `TcpConnection` 在什么时候创建？
- `TcpConnection` 在什么时候销毁？
- 为什么连接对象使用 `shared_ptr` 管理？
- 收到数据后为什么进入 `Buffer`？
- 发送数据时，如果一次写不完怎么办？
- 关闭连接时如何避免对象提前析构？
- 连接回调、消息回调、写完成回调分别在什么时候触发？

## 5. 多线程服务模型

理解单线程 Reactor 后，再看多线程模型。

### 阅读顺序

1. `muduo/net/EventLoopThread.h`
2. `muduo/net/EventLoopThread.cc`
3. `muduo/net/EventLoopThreadPool.h`
4. `muduo/net/EventLoopThreadPool.cc`
5. `muduo/net/TcpServer.cc`

### 重点理解

- 主 `EventLoop` 负责 accept。
- I/O 线程池负责已建立连接的读写事件。
- 新连接通常按 round-robin 分配到不同 I/O loop。
- 业务线程池和 I/O 线程池不是同一个概念。

### 实践任务

1. 给 echo server 设置 `server.setThreadNum(4)`。
2. 打印每个连接所属线程 ID。
3. 观察多个连接是否分布到不同 I/O 线程。
4. 在消息回调中模拟耗时任务，观察对 I/O 线程的影响。
5. 把耗时任务移到业务线程池中执行。

## 6. 协议设计和 Buffer 使用

网络库只处理字节流，业务协议需要自己设计。

### 练习协议

1. 按行协议：以 `\n` 作为一条消息结束。
2. 固定长度协议：每条消息固定 N 字节。
3. length-header 协议：前 4 字节表示包体长度。
4. JSON 协议：length-header + JSON body。
5. Protobuf 协议：length-header + protobuf body。

### 重点问题

- 为什么 TCP 没有消息边界？
- 服务端如何处理半包？
- 服务端如何处理多个包一次到达？
- 如何限制最大包长度，避免恶意客户端撑爆内存？
- 什么时候应该关闭异常连接？

## 7. 基于示例项目实践

从简单示例开始跑、改、压测。

### 推荐顺序

1. `examples/simple/echo`
2. `examples/simple/daytime`
3. `examples/simple/time`
4. `examples/asio/chat`
5. `examples/pingpong`
6. `examples/filetransfer`
7. `examples/protobuf/codec`
8. `examples/protobuf/rpc`
9. `examples/sudoku`
10. `examples/memcached`

### 每个示例都做三件事

1. 跑起来。
2. 改一个功能。
3. 写压测或客户端验证行为。

## 8. 推荐实战项目

按难度递增：

1. TCP echo server
2. 多客户端聊天室
3. 简单 HTTP 状态页
4. 文件传输服务
5. 空闲连接自动踢除服务
6. length-header 协议的 KV server
7. Protobuf RPC demo
8. 简单网关或代理服务
9. 带线程池的任务分发服务器
10. 简化版 memcached server

## 9. 学习节奏

### 第一阶段：2 周

目标：掌握原始 socket、poll、epoll。

产出：

- 阻塞 echo server
- poll echo server
- epoll echo server
- 非阻塞 echo server

### 第二阶段：2 到 4 周

目标：读懂 muduo 核心网络层。

产出：

- 画出 `EventLoop`、`Channel`、`Poller` 的关系图。
- 说明一次 I/O 事件从 epoll 返回到业务回调的完整路径。
- 说明一次新连接从 accept 到 `TcpConnection` 创建的完整路径。

### 第三阶段：4 周以上

目标：基于 muduo 写实际服务。

产出：

- 聊天室
- 文件传输服务
- 自定义协议 KV server
- 简单 RPC demo

## 10. 阅读源码时的三个问题

每读一个类，都问：

1. 它封装了哪个系统概念？
2. 它的生命周期由谁管理？
3. 它在哪个线程里被调用？

服务端编程最容易出问题的地方通常不是语法，而是线程归属、对象生命周期、I/O 边界和错误处理。围绕这四个点学习，效率会更高。

## 11. 建议参考书

- 《Linux 多线程服务端编程：使用 muduo C++ 网络库》
- 《UNIX 网络编程 卷 1》
- 《TCP/IP 详解 卷 1》
- 《Effective Modern C++》

优先顺序建议：先写小程序，再读 muduo，再回头查书。不要先把书从头读完。
