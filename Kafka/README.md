# Kafka 面试常见题提纲与知识库

> 说明：本文件为 Kafka 面试高频考点总提纲，各模块均已补充详细知识点与面试回答要点，点击各章节标题即可跳转阅读。

## [一、核心概念与整体架构](./01-核心概念与整体架构.md)
1. Kafka 架构核心组件（Producer、Broker、Consumer、Consumer Group、Topic、Partition）
2. 副本机制：AR、ISR、OSR 的含义，HW（高水位）与 LEO（日志末端偏移量）
3. 控制器（Controller）的作用与选举机制
4. ZooKeeper 在老版本 Kafka 中的作用，以及 KRaft 模式（去 ZooKeeper 化）带来的优势
5. Kafka 与 RabbitMQ、RocketMQ 的对比与技术选型

## [二、存储机制与高性能原理](./02-存储机制与高性能原理.md)
1. Kafka 为什么吞吐量极高：
   - 磁盘顺序写（Append-only）
   - Page Cache（页缓存）利用
   - 零拷贝技术（Zero-Copy：`sendfile` vs 传统读写路径）
   - 批量发送（Batch）与数据压缩（Gzip/Snappy/LZ4/Zstd）
2. 分区日志物理存储结构（Segment 分段、`.log` 数据文件、`.index` 稀疏索引、`.timeindex` 时间索引）
3. 消息查找流程（二分查找稀疏索引 + 顺序扫描）与日志清理策略（Delete vs Compact 日志压缩）

## [三、生产者（Producer）核心机制](./03-生产者核心机制.md)
1. 消息发送完整流程（拦截器、序列化器、分区器、RecordAccumulator 缓冲池、Sender 线程）
2. 分区分配策略（指定 Partition、Key Hash、粘性分区 Sticky Partitioner）
3. ACK 确认机制（`acks=0`、`acks=1`、`acks=-1/all`）与 `min.insync.replicas` 配合
4. 生产者幂等性原理（PID + Sequence Number，解决单分区单会话内重复问题）
5. Kafka 事务消息机制（跨分区原子写入与 2PC 协调器）

## [四、消费者（Consumer）核心机制](./04-消费者核心机制.md)
1. 消费组（Consumer Group）模型：为什么一个分区同一时刻只能被组内一个消费者消费
2. Rebalance（重平衡）触发条件、危害与避免方法（静态成员、`session.timeout.ms`、`max.poll.interval.ms`）
3. 分区分配策略（Range、RoundRobin、Sticky、CooperativeSticky 渐进式重平衡）
4. 偏移量（Offset）管理：`__consumer_offsets` 内部主题、自动提交 vs 手动同步/异步提交
5. 为什么 Kafka 消费端采用 Pull（拉取）模式而不是 Push 模式

## [五、可靠性与一致性保证](./05-可靠性与一致性保证.md)
1. 如何保证消息不丢失（Producer 端、Broker 端、Consumer 端全链路排查）
2. 如何保证消息不重复消费（消费端幂等性设计方案）
3. 如何保证消息的顺序性（全局有序 vs 局部有序、重试导致的乱序与 `max.in.flight.requests.per.connection`）
4. 语义保证：At-most-once、At-least-once、Exactly-once 的实现条件

## [六、实战排查与性能调优](./06-实战排查与性能调优.md)
1. 消息积压（Lag 飙升）排查思路与紧急处理方案（消费端优化、临时扩容分区或转发 Topic）
2. Kafka 如何实现延迟队列与死信队列（对比 RocketMQ 原生支持）
3. 常见线上异常排查：脑裂、ISR 频繁收缩/扩张、OOM 与 GC 导致掉线
4. 吞吐量与延迟关键参数调优（`batch.size`、`linger.ms`、`buffer.memory`、`fetch.min.bytes` 等）
