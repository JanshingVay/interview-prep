# MySQL 面试常见题提纲与知识库

> 说明：本文件为 MySQL 面试高频考点总提纲，各模块均已补充详细知识点与面试回答要点，点击各章节标题即可跳转阅读。

## [一、基础架构与存储引擎](./01-基础架构与存储引擎.md)
1. MySQL 整体逻辑架构（连接器、查询缓存、分析器、优化器、执行器、存储引擎层）
2. 一条 SQL 查询语句和更新语句的完整执行流程
3. 常见存储引擎对比（InnoDB vs MyISAM vs Memory）
4. InnoDB 核心特性（聚簇索引、事务、行锁、外键、缓冲池 Buffer Pool）
5. InnoDB 行格式与数据页结构（Compact/Dynamic、页分裂与页合并）

## [二、索引与数据结构](./02-索引与数据结构.md)
1. 为什么 MySQL 选择 B+ 树作为索引结构（对比 Hash、二叉树、AVL/红黑树、B 树）
2. 聚簇索引（主键索引）与非聚簇索引（二级索引/辅助索引）的区别
3. 回表查询、覆盖索引（Covering Index）、索引下推（ICP）
4. 联合索引与最左前缀匹配原则（及底层原理）
5. 索引失效的常见场景（隐式类型转换、函数/运算、`like '%xx'`、`or`、负向查询等）
6. 自增主键 vs UUID（为什么推荐单调递增主键）
7. 前缀索引、唯一索引与普通索引的选择（Change Buffer 的影响）
8. 索引设计原则与建表规范

## [三、事务与并发控制](./03-事务与并发控制.md)
1. 事务的 ACID 特性及各自在 InnoDB 中的实现机制
2. 并发事务带来的问题（脏读、不可重复读、幻读）
3. 四种事务隔离级别（RU、RC、RR、Serializable）及对比
4. InnoDB 在可重复读（RR）下如何解决幻读（快照读 MVCC + 当前读 Next-Key Lock）
5. 大事务的危害与优化思路

## [四、锁机制](./04-锁机制.md)
1. 锁的粒度分类（全局锁、表级锁、行级锁）
2. 表级锁：表锁、元数据锁（MDL）、意向锁（IS/IX）的作用
3. 行级锁：记录锁（Record Lock）、间隙锁（Gap Lock）、临键锁（Next-Key Lock）
4. 共享锁（S 锁）与排他锁（X 锁）
5. 常见 SQL 语句的加锁规则（等值查询、范围查询、唯一索引 vs 普通索引、无索引退化为表锁）
6. 死锁的产生条件、排查方法（`SHOW ENGINE INNODB STATUS`）与避免策略
7. 乐观锁与悲观锁在业务中的实现

## [五、MVCC 与日志系统](./05-MVCC与日志系统.md)
1. MVCC 实现原理（隐藏字段 `trx_id`/`roll_pointer`、undo log 版本链、ReadView 生成与可见性判断规则）
2. RC 与 RR 隔离级别下 ReadView 的生成时机差异
3. `redo log`（重做日志）：作用、WAL 机制、两阶段提交（2PC）原因、刷盘策略（`innodb_flush_log_at_trx_commit`）
4. `undo log`（回滚日志）：作用、何时删除（Purge 线程）
5. `binlog`（归档日志）：三种格式（Statement、Row、Mixed）、刷盘策略（`sync_binlog`）
6. `redo log` 与 `binlog` 的区别与协同工作过程

## [六、SQL 优化与性能调优](./06-SQL优化与性能调优.md)
1. 慢查询定位（慢查询日志、`EXPLAIN`、`SHOW PROFILE`）
2. `EXPLAIN` 执行计划核心字段详解（`id`、`select_type`、`type`、`possible_keys`、`key`、`key_len`、`ref`、`rows`、`Extra`）
3. `type` 常见访问类型性能排序（`system` > `const` > `eq_ref` > `ref` > `range` > `index` > `ALL`）
4. 常见慢 SQL 优化技巧：
   - 深分页优化（`LIMIT 1000000, 10` 延迟关联/游标分页）
   - `COUNT(*)`、`COUNT(1)`、`COUNT(字段)` 的区别与优化
   - `ORDER BY`、`GROUP BY` 优化（Using filesort / Using temporary）
   - `JOIN` 原理（NLJ、BNL/Hash Join）与小表驱动大表原则
5. 缓冲池（Buffer Pool）淘汰策略（改进版 LRU 算法：young/old 区）

## [七、高可用、主从复制与分库分表](./07-高可用主从与分库分表.md)
1. 主从复制原理（三个线程：binlog dump、I/O 线程、SQL 线程）及同步方式（异步、半同步、全同步）
2. 主从延迟的原因与解决方案（并行复制、读写分离一致性处理）
3. 高可用架构方案（MHA、MGR、Orchestrator）
4. 分库分表策略（垂直拆分、水平拆分）、分片键选择与跨库问题（分页、JOIN、全局 ID、分布式事务）
5. 大表 DDL 变更方案（Online DDL、`pt-osc`、`gh-ost`）

## [八、高频实战与场景题](./08-高频实战与场景题.md)
1. 线上突然出现慢查询或 CPU 飙高如何排查
2. 百万/千万级大表如何优化与平稳迁移
3. 数据库与缓存（Redis）双写一致性方案
4. 事务不生效的常见原因（如 Spring `@Transactional` 坑点与 MySQL 自身引擎问题）
5. `DELETE`、`TRUNCATE`、`DROP` 的区别及误删数据恢复思路
