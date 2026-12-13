# 六、SQL 优化与性能调优

## 1. 慢查询定位工具链

1. **开启慢查询日志（Slow Query Log）**：
   - `slow_query_log = ON`
   - `long_query_time = 1`（建议线上设为 0.5s~1s）
   - `log_queries_not_using_indexes = ON`（排查未走索引 SQL）
   - 配合 **`mysqldumpslow`** 或 **`pt-query-digest`** 分析日志，找出耗时最长、扫描行数最多、频率最高的 Top SQL。
2. **`EXPLAIN` / `EXPLAIN ANALYZE`（8.0.18+）**：查看执行计划及实际各算子耗时。
3. **`SHOW PROFILE` / `performance_schema`**：定位单条 SQL 在解析、锁等待、I/O、CPU 等阶段的精准耗时。
4. **`SHOW PROCESSLIST`**：实时查看当前活跃连接状态（如 `Sending data`、`Waiting for table metadata lock`、`Locked`）。

---

## 2. `EXPLAIN` 执行计划核心字段详解

| 字段 | 含义与重点关注点 |
| :--- | :--- |
| **`id`** | 查询序列号。`id` 相同从上往下执行；`id` 不同时，**`id` 越大越先执行**（子查询优先）。 |
| **`select_type`** | 查询类型：`SIMPLE`（简单查询）、`PRIMARY`（主查询）、`SUBQUERY`（子查询）、`DERIVED`（派生表）、`UNION`。 |
| **`table`** | 当前操作的数据表名或衍生表（如 `<derived2>`）。 |
| **`type`** | **访问类型（极重要！）**，决定是否走索引及效率高低（见下文第 3 节）。 |
| **`possible_keys`** | 查询可能用到的候选索引。 |
| **`key`** | **优化器实际选用的索引**（为 `NULL` 表示未走索引）。 |
| **`key_len`** | 实际使用到的索引字节长度，**用于判断联合索引具体用到了哪几列**（如 `INT` 4B、`NOT NULL` 少 1B、`utf8mb4` 每字符 4B + 变长 2B）。 |
| **`ref`** | 显示索引的哪一列或常量（`const`）被用于和索引比较。 |
| **`rows`** | 优化器**估算**需要扫描的行数（越少越好，非精确值）。 |
| **`filtered`** | 按表条件过滤后剩余行数的百分比估值。 |
| **`Extra`** | **额外重要信息**：<br>- `Using index`：使用了**覆盖索引**，无需回表（极佳）<br>- `Using index condition`：使用了**索引下推（ICP）**<br>- `Using where`：在存储引擎返回数据后 Server 层做了过滤<br>- `Using filesort`：**外部文件排序**（无法利用索引有序性，**需优化**）<br>- `Using temporary`：使用了**临时表**保存中间结果（常见于 `GROUP BY`/`DISTINCT`，**需优化**） |

---

## 3. `type` 访问类型性能排序

从最好到最差排序（一般至少要求达到 **`range`**，尽量 **`ref`** 或 **`const`**）：

1. **`system`**：表只有一行记录（系统表，极少见）。
2. **`const`**：通过**主键或唯一索引**一次就查到，且与常量比较（如 `WHERE id = 1`）。
3. **`eq_ref`**：多表 `JOIN` 时，对于前表的每一行，被驱动表使用**主键或唯一非空索引**只匹配到一行。
4. **`ref`**：使用**非唯一索引**进行等值匹配（如 `WHERE name = 'Alice'`），可能匹配多行。
5. **`range`**：使用索引进行**范围检索**（`>`、`<`、`BETWEEN`、`IN`、`LIKE 'abc%'`）。
6. **`index`**：**全索引扫描**（遍历整棵二级索引树，虽然也是全扫但不用回表/比聚簇索引小，通常出现在覆盖索引全扫）。
7. **`ALL`**：**全表扫描**（遍历整棵聚簇索引树，数据量大时性能灾难，必须优化）。

---

## 4. 常见慢 SQL 优化技巧

### 4.1 深分页优化（`LIMIT 1000000, 10`）
- **慢的原因**：MySQL 并不是跳过前 100 万条，而是**回表查出 1000010 条完整记录，排序后再扔掉前 100 万条**，I/O 极大。
- **优化方案 1：延迟关联 / 子查询覆盖索引**：
  ```sql
  -- 先通过覆盖索引只查出 10 个主键 ID，再 JOIN 回表取整行
  SELECT t.* FROM orders t
  INNER JOIN (SELECT id FROM orders WHERE status = 1 ORDER BY id LIMIT 1000000, 10) tmp
  ON t.id = tmp.id;
  ```
- **优化方案 2：游标分页 / 书签法（最推荐）**：
  前端翻页时传上一页最后一条记录的 `id`（如 `last_id = 1000000`）：
  ```sql
  SELECT * FROM orders WHERE status = 1 AND id > 1000000 ORDER BY id LIMIT 10;
  ```
  复杂度瞬间从 $O(N)$ 变为 $O(\log N)$！（缺点是不支持任意跳页）。

### 4.2 `COUNT(*)`、`COUNT(1)`、`COUNT(字段)` 的区别与优化
- **执行效率排序**：`COUNT(*) ≈ COUNT(1) > COUNT(主键) > COUNT(普通字段)`
  - `COUNT(*)` 和 `COUNT(1)`：InnoDB 专门优化了 `COUNT(*)`，**不取值**，直接选最小的那棵二级索引树统计非空行数量（因为主键必非空，所以不用判断 NULL）。
  - `COUNT(字段)`：需要取出字段值并**判断是否为 `NULL`**（若字段允许为 NULL，不统计 NULL 行）。如果该字段无索引，甚至会全表扫。
- **千万级大表统计总行数优化**：
  - 精确值：用 Redis 计数器维护 / 单独建统计汇总表；
  - 近似值（如后台管理系统展示总页数）：用 `EXPLAIN` 中的估算行数或 `SHOW TABLE STATUS`；
  - 禁用 `SELECT SQL_CALC_FOUND_ROWS`。

### 4.3 `ORDER BY` 与 `GROUP BY` 优化
- **核心原则**：尽量利用**索引的天然有序性**避免 `Using filesort` 和 `Using temporary`。
- 建联合索引 `(a, b)`：
  - `WHERE a = 1 ORDER BY b` -> **不会 filesort**（`a` 固定后 `b` 有序）。
  - `ORDER BY a ASC, b DESC` -> 5.7 会 filesort（混合排序方向）；**MySQL 8.0 支持降序索引** `INDEX(a ASC, b DESC)` 可解决。
- 若无法避免 `Using filesort`：注意 **`sort_buffer_size`** 大小（太小会启用磁盘临时文件归并排序），以及只查必要字段（减小单行长度，走**全字段排序**而非两次读表的 **rowid 排序**）。
- **`GROUP BY` 优化**：如果只需要分组不需要排序，旧版本可加 `ORDER BY NULL`（8.0 已默认不再隐式对 `GROUP BY` 排序）；尽量让分组字段走索引覆盖。

### 4.4 `JOIN` 原理与小表驱动大表原则
- **MySQL 常用 JOIN 算法**：
  1. **Index Nested-Loop Join（INL，索引嵌套循环连接）**：驱动表走过滤条件查出数据，每取一行拿着关联键去被驱动表的**索引**里匹配。复杂度 $O(N \cdot \log M)$。
  2. **Block Nested-Loop Join（BNL，块嵌套循环连接，8.0.20 已废弃并由 Hash Join 替代）**：当被驱动表关联字段**无索引**时，将驱动表数据批量读入 `join_buffer`，扫描被驱动表与之在内存中逐行比对。
  3. **Hash Join（MySQL 8.0.18+）**：被驱动表无索引时，对小表构建内存哈希表，大表逐行探测匹配，性能远高于 BNL。
- **为什么小表驱动大表？**
  - 当被驱动表有索引时，总循环成本是 `驱动表行数 N * log(被驱动表行数 M)`。显然 **`N` 越小，整体扫描与匹配代价越低**。
  - 注意：**“小表”指的是按 `WHERE` 条件过滤完之后，实际参与 JOIN 的数据量较小的表**，而不是物理总行数小的表。
  - 生产规范：阿里规约建议超过 3 张表禁止 `JOIN`（改用应用层分次查询内存组装，利于未来分库分表与缓存）。

---

## 5. Buffer Pool 淘汰策略（改进版 LRU 算法）

InnoDB 的缓冲池（Buffer Pool）需要缓存高频热点页，但不能使用标准 LRU（因为一次全表扫描或预读会把所有热点页冲刷出内存，引发**缓存污染**）。

**InnoDB 改进版 LRU（Young / Old 分代链表）**：
1. 链表按 **`innodb_old_blocks_pct`**（默认 **37%**）划分为两段：
   - 前 **5/8** 为 **`young` 区（热数据区）**；
   - 后 **3/8** 为 **`old` 区（冷数据区）**。
2. **新页插入位置**：从磁盘新加载进来的数据页，**先插在 `old` 区的头部**（而不是整个链表的头部）。
3. **晋升条件（`innodb_old_blocks_time`，默认 1000ms）**：
   - 当 `old` 区里的某个页第一次被访问时，记录访问时间，**并不立刻移到 `young` 区**；
   - 只有在 **1 秒（1000ms）之后再次被访问**，才会把它晋升到 `young` 区的头部！
4. **效果**：一次全表扫描会在几十毫秒内瞬间扫完并退出，这些冷页全部停留在 `old` 区尾部很快被淘汰，**完全不会污染 `young` 区的真正热点数据**。
5. **额外优化**：只有位于 `young` 区后 **1/4** 的页被访问时才会移动到 `young` 区头部，减少频繁调整链表带来的互斥锁开销。
