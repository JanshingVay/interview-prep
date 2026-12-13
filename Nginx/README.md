# Nginx 面试常见题提纲

> 说明：本文件为 Nginx 面试高频考点提纲，后续按模块逐步补充详细知识点与面试标准话术。

## 一、基础架构与高性能原理
1. Nginx 为什么高并发、低内存（Master-Worker 多进程架构、异步非阻塞、事件驱动 + `epoll` 多路复用）
2. Master 进程与 Worker 进程各自的职责，Worker 数量如何合理配置
3. 什么是惊群效应？Nginx 如何解决（`accept_mutex` 与 Linux `SO_REUSEPORT`）
4. Nginx 热部署/平滑重启原理（`nginx -s reload` 信号机制与新旧 Worker 交替）与日志平滑切割

## 二、核心配置结构与请求处理流程
1. `nginx.conf` 核心块结构（`main`、`events`、`http`、`server`、`location`、`upstream`）
2. Nginx 处理 HTTP 请求的 11 个阶段简介（重点关注重写、权限校验、内容生成、日志）
3. `root` 与 `alias` 指令的路径拼接区别
4. 常见内置变量（`$host`、`$remote_addr`、`$http_x_forwarded_for`、`$request_uri`、`$uri`）

## 三、Location 匹配规则与 Rewrite
1. `location` 修饰符及匹配优先级（`=` > `^~` > `~` / `~*` 正则按顺序 > 普通前缀最长匹配 > `/`）
2. `rewrite` 重写规则与常用 flag 对比（`last`、`break`、`redirect` 302、`permanent` 301）
3. `try_files` 的典型用法（前端 SPA 单页应用路由刷新 404 问题解决）

## 四、反向代理与负载均衡
1. 正向代理与反向代理的区别
2. `proxy_pass` 末尾加不加斜杠 `/` 的 URI 转发差异（高频坑点）
3. 真实客户端 IP 透传（`X-Real-IP`、`X-Forwarded-For` 配置与伪造防范）
4. 负载均衡内置策略及适用场景：
   - 轮询（Round Robin）与加权轮询（Weight）
   - `ip_hash`（会话保持及缺陷）
   - `least_conn`（最少连接数）
   - `url_hash` / 一致性哈希
5. 后端节点健康检查（被动检查 `max_fails`/`fail_timeout` vs 主动检查模块）与故障转移（`proxy_next_upstream`）

## 五、性能优化、缓存与安全防护
1. 动静分离架构配置与静态资源浏览器缓存（`expires`、`Cache-Control`）
2. Gzip / Brotli 压缩配置及性能优化（`sendfile`、`tcp_nopush`、`tcp_nodelay`、`keepalive` 长连接）
3. HTTPS 配置、SSL 卸载（SSL Termination）、HTTP/2 开启与优化
4. 跨域问题（CORS）在 Nginx 层的统一解决与预检请求（OPTIONS）处理
5. 安全防护与限流：
   - 请求限流（`limit_req_zone` 漏桶算法）与连接数限制（`limit_conn_zone`）
   - IP 黑白名单、防盗链（`valid_referers`）、隐藏版本号

## 六、高可用与线上排错实战
1. Nginx 单点故障解决：Nginx + Keepalived（VRRP 协议）双机主备/双主架构与脑裂处理
2. 常见状态码排查思路：
   - `502 Bad Gateway`（后端挂了、连接拒接、缓冲区不足）
   - `504 Gateway Timeout`（`proxy_read_timeout` 超时、后端处理慢）
   - `499 Client Closed Request`（客户端主动断开）
   - `413 Request Entity Too Large`（`client_max_body_size`）
3. OpenResty（Nginx + LuaJIT）的应用场景简介（网关鉴权、动态路由、WAF）
