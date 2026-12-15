# 四、网络模型与 Service 原理

## 1. K8s 网络模型与 CNI 插件对比

### 1.1 K8s 网络三大基本原则（IP-per-Pod 模型）
1. **所有 Pod 之间无需 NAT 即可直接通信**（无论是否在同一节点）。
2. **所有 Node 与 Pod 之间无需 NAT 即可直接通信**。
3. **Pod 自己看到的 IP 与外部看到的它的 IP 完全一致**。

### 1.2 主流 CNI 网络插件对比
| CNI 插件 | 底层实现机制 | 性能与特点 | 适用场景 |
| :--- | :--- | :--- | :--- |
| **Flannel** | **VXLAN**（UDP 封包解包，跨网段通用）或 **host-gw**（二层直接路由，要求同子网）。 | 架构极简、开箱即用；但 VXLAN 有封包开销，且**不支持 NetworkPolicy**。 | 中小规模集群、测试环境、无网络隔离需求。 |
| **Calico** | **BGP 三层路由**（纯路由无封包，同网段性能极高）或 **IPIP / VXLAN** 跨网段叠加。 | 性能优异、支持完整的 **NetworkPolicy** 网络策略隔离，生产最成熟。 | **绝大多数企业生产环境首选**。 |
| **Cilium** | 基于 Linux 内核 **eBPF** 技术。 | 彻底绕过冗长的 iptables 链，实现 **$O(1)$ 转发**，可完全替代 `kube-proxy`，提供 L7 层可观测性与安全策略（Hubble）。 | 大规模高并发集群、对网络性能与内核级可观测性要求极高的场景（云原生趋势）。 |

---

## 2. Service 类型与原理

Pod 是短暂易逝的，重启后 IP 会变，因此需要 **Service** 提供稳定的虚拟 IP（VIP）与负载均衡：

1. **`ClusterIP`（默认）**：仅在集群内部可访问的虚拟 IP。底层通过 `kube-proxy` 在每个节点上配置转发规则实现。
2. **`NodePort`**：在每个 Worker Node 上开放一个静态端口（默认范围 `30000-32767`），外部流量可通过 `<任意NodeIP>:<NodePort>` 访问（注意会经过节点间 SNAT/二次转发，可通过 `externalTrafficPolicy: Local` 保留源 IP 并减少一跳）。
3. **`LoadBalancer`**：配合云厂商 CCM 自动创建一个外部负载均衡器（如阿里云 SLB / AWS ELB），流量直接打到后端 NodePort/Pod。
4. **`ExternalName`**：通过返回 CNAME 记录，将集群内 Service 映射到外部域名（如外部 RDS 数据库域名），无实际代理转发。
5. **Headless Service（无头服务，`clusterIP: None`）**：
   - 不分配 ClusterIP，也不做 kube-proxy 负载均衡；
   - CoreDNS 解析该 Service 域名时，**直接返回后端所有就绪 Pod 的 IP 列表（A 记录）**。常用于 **StatefulSet** 或客户端自行做负载均衡的场景（如 gRPC、Dubbo、Kafka 集群发现）。

---

## 3. `kube-proxy` 转发模式演进

`kube-proxy` 运行在每个节点上，监听 Service 和 EndpointSlice 变化，将发往 `ClusterIP` 的流量负载均衡到后端 Pod：

| 模式 | 底层原理 | 时间复杂度 | 优缺点 |
| :--- | :--- | :--- | :--- |
| **Userspace**（已废弃） | 流量先进入内核，再转发给用户态 `kube-proxy` 进程代理到 Pod。 | 极慢 | 频繁内核态/用户态上下文切换，性能极差。 |
| **iptables**（旧版默认） | 完全在内核 Netfilter 框架中通过链式规则 + 概率统计（`statistic`）随机转发。 | **$O(N)$**（规则线性遍历） | 性能比 Userspace 好；但当集群 Service 超过几千个时，**规则数量爆炸，全量刷新耗时且转发延迟明显上升**。 |
| **IPVS**（生产推荐） | 基于内核 Linux Virtual Server（`ipvs` 模块）的**哈希表**查找，专门针对负载均衡设计。 | **$O(1)$** | **支持上万级 Service 无性能衰减**；支持多种均衡算法（rr、lc、sh、sed）；连接追踪与扩展性极佳。 |

> **前沿补充**：使用 **Cilium eBPF** 开启 `kubeProxyReplacement=true` 后，可以直接在 Socket 层（`connect`/`sendmsg`）通过 eBPF Map 完成 ClusterIP 到 Pod IP 的直接替换，甚至连 `kube-proxy` 组件都无需部署。

---

## 4. CoreDNS 服务发现与 `ndots: 5` 优化

### 4.1 集群内域名格式
`<service-name>.<namespace>.svc.cluster.local`（同 Namespace 下可直接短写 `<service-name>`）。

### 4.2 高频面试坑：为什么 Pod 内解析外部域名这么慢？
查看任意 Pod 内的 `/etc/resolv.conf`，会发现默认配置了 **`options ndots:5`**：
- **含义**：如果待解析域名中包含的**点号（`.`）数量小于 5 个**，DNS 客户端会认为它可能是集群内部短域名，**优先依次拼接 `search` 域后缀去尝试解析**，全部返回 `NXDOMAIN` 后才去查公网！
- **查询放大效应**：假设 Pod 请求 `api.github.com`（只有 2 个点 `< 5`），实际会触发：
  1. `api.github.com.default.svc.cluster.local`（A + AAAA 两次）
  2. `api.github.com.svc.cluster.local`（A + AAAA 两次）
  3. `api.github.com.cluster.local`（A + AAAA 两次）
  4. 最后才查真正的 `api.github.com.`！
  一次外部请求变成了 **8 次 DNS 查询**，高并发下极易打爆 CoreDNS 或触发内核 conntrack 丢包！
- **优化方案**：
  1. 在 Pod 的 `dnsConfig` 中将 `ndots` 调小为 **`2`**；
  2. 代码/配置中请求外部域名时，在末尾加上根点（FQDN 格式，如 `api.github.com.`），直接跳过 search 域拼接；
  3. 在节点部署 **NodeLocal DNSCache**（DaemonSet 本地 DNS 缓存），将 UDP 查询转为本地 TCP/缓存命中，彻底解决 CoreDNS 瓶颈与 conntrack 丢包。

---

## 5. Ingress 与 Gateway API

- **为什么需要 Ingress？**：Service 工作在四层（TCP/UDP），如果每个 HTTP 服务都开一个 NodePort 或 LoadBalancer，成本高且无法基于域名/路径做七层路由和统一 TLS 卸载。
- **Ingress 工作原理**：
  - **Ingress 资源**只是路由规则的 YAML 声明（Host + Path $\to$ Service）；
  - 真正干活的是 **Ingress Controller**（如 `ingress-nginx`）：它监听 Ingress 和 EndpointSlice 变化，动态生成 `nginx.conf` 并平滑 reload（或通过 Lua 动态更新 upstream，**直接绕过 kube-proxy 将流量转发到后端 Pod IP**）。
- **Gateway API（新一代标准）**：解决了 Ingress 规范过于简单（大量功能依赖各厂商私有 `annotations`）、且缺乏角色分离（基础设施运维 vs 业务开发）的痛点，原生支持流量切分（金丝雀/蓝绿）、Header 匹配、gRPC 与 TCP/UDP 路由。
