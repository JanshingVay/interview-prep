# Redis 面试常见题提纲与知识库

> 说明：本文件为 Redis 面试高频考点总提纲，各模块均已补充详细知识点与面试回答要点，点击各章节标题即可跳转阅读。

## [一、核心基础与数据结构](./01-核心基础与数据结构.md)
1. Redis 为什么这么快（纯内存操作、单线程避免上下文切换、IO 多路复用、高效底层数据结构）
2. 5 种基础数据类型及典型应用场景（String、List、Hash、Set、ZSet）
3. 扩展数据类型及应用（Bitmap、HyperLogLog、GEO、Stream）
4. 底层数据结构详解：
   - SDS（简单动态字符串）与 C 字符串的区别
   - `ziplist` / `listpack`（Redis 7.0 取代 ziplist 解决连锁更新）
   - `quicklist`、`hashtable`（渐进式 Rehash 过程）
   - `skiplist`（跳表原理及 ZSet 为什么不用红黑树）
   - `intset`（整数集合与升级机制）

## [二、线程模型与网络 IO](./02-线程模型与网络IO.md)
1. Redis 6.0 之前为什么是单线程，单线程模型是如何处理并发请求的（Reactor 模式 + IO 多路复用）
2. Redis 6.0 引入多线程的原因与具体职责（网络 IO 解析多线程，命令执行仍为单线程）
3. Redis 与 Memcached 的核心区别

## [三、持久化机制](./03-持久化机制.md)
1. RDB 快照持久化（`save` vs `bgsave`、`fork` 阻塞与 COW 写时复制原理、优缺点）
2. AOF 追加日志持久化（写回策略 `always`/`everysec`/`no`、AOF 重写触发与流程）
3. Redis 4.0+ 混合持久化（RDB + AOF 增量）的工作原理与恢复流程
4. 持久化策略线上选型建议

## [四、过期策略与内存淘汰](./04-过期策略与内存淘汰.md)
1. 键过期删除策略（定时删除、惰性删除、定期删除）及 Redis 采用的组合方式
2. 内存淘汰机制（8 种淘汰策略：`noeviction`、`allkeys-lru`、`volatile-lru`、`allkeys-lfu`、`allkeys-random` 等）
3. Redis 近似 LRU 与 LFU 算法实现细节（避免全量链表维护开销）
4. 从库如何处理过期 Key

## [五、高可用与集群架构](./05-高可用与集群架构.md)
1. 主从复制原理（全量同步、增量同步、`repl_backlog_buffer` 环形缓冲区、无盘复制）
2. 哨兵机制（Sentinel）：监控、主观下线与客观下线、Leader 选举（Raft）、故障转移流程
3. Redis Cluster 分片集群：
   - 16384 个哈希槽（Hash Slot）设计原因及路由原理（MOVED / ASK 重定向）
   - Gossip 协议通信与节点故障转移
   - 集群脑裂产生原因与防丢数据配置（`min-replicas-to-write`、`min-replicas-max-lag`）

## [六、缓存经典问题与实战治理](./06-缓存经典问题与实战治理.md)
1. 缓存穿透（布隆过滤器、空值缓存）
2. 缓存击穿（互斥锁、逻辑过期）
3. 缓存雪崩（随机过期时间、高可用集群、服务降级熔断）
4. 热点 Key 发现与解决（本地二级缓存、Key 拆分打散）
5. 大 Key 危害、定位方法（`--bigkeys`、`MEMORY USAGE`）与优雅删除（`UNLINK` / 渐进式删除）
6. 数据库与 Redis 缓存一致性方案（Cache-Aside 旁路缓存模式、先删缓存 vs 先更新库、延迟双删、基于 Binlog/Canal 异步删除）

## [七、分布式锁、事务与高级特性](./07-分布式锁事务与高级特性.md)
1. Redis 分布式锁演进（`SET NX PX` + Lua 释放锁、Redisson 看门狗自动续期、可重入锁）
2. Redlock 红锁的原理及行业争议（GC/时钟跳跃问题）
3. Redis 事务（`MULTI`/`EXEC`/`WATCH`）为什么不支持严格回滚
4. Lua 脚本原子性原理及注意事项
5. Pipeline 管道技术与批量操作性能提升
6. Redis 实现延时队列（ZSet / Stream / Keyspace Notification 对比）与限流（滑动窗口/令牌桶）
