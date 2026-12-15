# RDMA 面试常见题提纲与知识库

> 共 6 章 36 题。默认讨论 Linux libibverbs、硬件 RNIC 和可靠连接（RC），其他传输类型会单独说明。点击章节标题查看对应答案。

初次复习建议先讲清一次 Send/Recv 的全过程，再对照第三章区分各种操作。准备系统设计面试时，可以从第六章的环形队列题开始，追问接收额度、完成语义和断线恢复。

## [一、基础原理与协议选型](./01-基础原理与协议选型.md)

1. 用一分钟解释 RDMA，为什么延迟低？
2. DMA 和 RDMA 有什么关系？
3. 零拷贝、内核旁路和 CPU 卸载各省了什么？
4. InfiniBand、RoCE v1、RoCE v2 和 iWARP 怎么选？
5. RC、UC、UD 有哪些区别？
6. 哪些业务值得从 TCP 迁移到 RDMA？

## [二、Verbs核心对象与建连](./02-Verbs核心对象与建连.md)

1. QP、SQ、RQ、CQ 分别做什么？
2. WR、SGE、WQE、CQE 和 WC 如何串起来？
3. PD、MR、lkey 和 rkey 如何限制访问？
4. RC QP 从创建到收发要经过哪些状态？
5. 手动建连和 RDMA CM 各要做什么？
6. 如何用 Send/Recv 实现一次 Ping-Pong？

## [三、数据操作与完成语义](./03-数据操作与完成语义.md)

1. 双边和单边操作怎么选？
2. 哪些操作消耗对端的接收请求？
3. post 成功、发送完成和业务完成有什么区别？
4. Inline 和非 Inline 何时可以复用缓冲区？
5. 如何避免读到写了一半的记录？
6. CAS 和 Fetch and Add 能解决哪些并发问题？

## [四、内存管理与性能调优](./04-内存管理与性能调优.md)

1. 为什么要注册内存？频繁注册怎么优化？
2. 100 Gbit/s 链路上需要多少个在途请求？
3. 如何用批量投递和选择性完成减少开销？
4. 忙轮询和事件通知怎么选？如何避免漏唤醒？
5. QP 数量太多怎么办？SRQ 能节省什么？
6. 如何判断瓶颈在 CPU、PCIe 还是网络？

## [五、RoCE网络与拥塞控制](./05-RoCE网络与拥塞控制.md)

1. RoCE v2 遇到丢包会怎样？必须开 PFC 吗？
2. PFC 怎样工作？为什么会拖慢无关流量？
3. ECN、CNP、DCQCN 如何配合？
4. ECN 和 PFC 阈值怎么定？
5. 多对一 Incast 为什么让 P99 突然恶化？
6. RoCE 网络为什么能 ping 通却跑不通 RDMA？

## [六、故障排查与系统设计](./06-故障排查与系统设计.md)

1. 收到 RNR Retry Exceeded 怎么查？
2. 如何区分本地保护错误、远端访问错误和重试耗尽？
3. CQ 溢出后还能继续轮询吗？
4. 如何设计一个不会覆盖未读数据的 RDMA 环形队列？
5. 连接断开时，已经发出的写请求可以直接重试吗？
6. 微基准很快，为什么实际 RPC 仍然慢？

## 延伸阅读

- [NVIDIA RDMA 编程手册](https://docs.nvidia.com/rdma-aware-networks-programming-user-manual-1-7.pdf)涵盖传输类型、通信操作和基本对象。
- 对照 [QP 状态迁移](https://man7.org/linux/man-pages/man3/ibv_modify_qp.3.html)、[内存注册](https://man7.org/linux/man-pages/man3/ibv_reg_mr.3.html)和[投递发送请求](https://man7.org/linux/man-pages/man3/ibv_post_send.3.html)核实参数与权限。
- [轮询 CQ](https://man7.org/linux/man-pages/man3/ibv_poll_cq.3.html)和[获取 CQ 事件](https://man7.org/linux/man-pages/man3/ibv_get_cq_event.3.html)列出错误处理规则与事件循环示例。
- [RoCE 网络说明](https://docs.nvidia.com/networking-ethernet-software/cumulus-linux-37/Network-Solutions/RDMA-over-Converged-Ethernet-RoCE/)介绍 PFC 和 ECN 的作用。具体阈值应按实际设备与拓扑验证。
