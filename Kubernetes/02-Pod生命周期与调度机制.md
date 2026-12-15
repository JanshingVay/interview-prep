# 二、Pod 生命周期与调度机制

## 1. Pod 核心概念与 Pause 容器的作用

**Pod 是 K8s 中最小的可调度和部署单元**（而非单个容器），一个 Pod 内可以运行一个主容器和多个辅助容器（Sidecar）。

### 为什么需要 Pause（Infra）容器？
每个 Pod 启动时，kubelet 都会先启动一个极轻量的 **`registry.k8s.io/pause`** 容器：
1. **共享网络命名空间（Network Namespace）**：Pod 内所有业务容器都加入 Pause 容器的 Network Namespace，因此它们**共享同一个 IP 地址和端口空间**，彼此之间直接通过 `localhost` 通信（同时共享 IPC、UTS 命名空间）。
2. **作为根进程与僵尸进程收割者（PID 1）**：Pause 容器充当 Pod 生命周期的锚点，只要 Pause 容器存活，Pod 的网络和 IP 就不会因为某个业务容器重启而丢失；同时在开启共享 PID 命名空间时负责回收孤儿/僵尸进程。

---

## 2. Pod 生命周期与钩子（Hook）

### 2.1 Pod 常见 Phase 状态
- **`Pending`**：Pod 已被 APIServer 接收，但尚未完成调度，或正在拉取镜像中。
- **`Running`**：Pod 已绑定到节点，且所有容器都已创建，至少有一个容器正在运行或重启中。
- **`Succeeded`**：Pod 中所有容器均正常退出（Exit Code 0），且不会再重启（常见于 Job）。
- **`Failed`**：Pod 中所有容器已终止，且至少有一个容器以非 0 状态码失败退出。
- **`Unknown`**：控制平面无法获取 Pod 状态（通常是节点 `kubelet` 失联）。

### 2.2 InitContainer（初始化容器）与生命周期钩子
- **InitContainer**：在所有业务容器启动**之前**按顺序串行执行，必须全部运行成功（退出码 0）后，主容器才会启动。常用于等待依赖服务就绪、动态生成配置文件、执行权限初始化等。
- **生命周期钩子（Container Hooks）**：
  - **`PostStart`**：容器创建后立即触发（**与容器主进程异步并发执行**，不保证先后顺序；若失败会导致容器被杀并重启）。
  - **`PreStop`**：容器被终止前**同步阻塞**触发，常用于优雅下线（如执行 `nginx -s quit`、`sleep 10` 等待网关摘除流量）。

---

## 3. 健康检查探针（Probe）

K8s 提供三种探针（支持 `httpGet`、`tcpSocket`、`exec`、`grpc` 四种探测方式）：

| 探针类型 | 核心作用 | 探测失败后的行为 | 典型应用场景 |
| :--- | :--- | :--- | :--- |
| **`StartupProbe`**（启动探针，1.16+） | 判断容器内应用是否**启动完成**。 | 失败则按策略**重启容器**；在它成功之前，Liveness 和 Readiness **均不生效**。 | **慢启动应用**（如大型 Java SpringBoot 服务启动需 1~2 分钟），防止还没启动完就被 Liveness 误杀。 |
| **`LivenessProbe`**（存活探针） | 判断容器是否**存活**（是否死锁/假死）。 | 连续失败达到 `failureThreshold` 后，**kubelet 会杀死并重启容器**。 | 检测应用死锁、内存泄漏卡死等无法自愈的状态。 |
| **`ReadinessProbe`**（就绪探针） | 判断容器是否**准备好接收外部流量**。 | 失败时**不会重启容器**，而是**将该 Pod IP 从对应 Service 的 Endpoints/EndpointSlice 中摘除**。 | 应用启动预热、连接池建立中、或下游依赖不可用时临时摘流。 |

> **实战避坑**：**千万不要把外部依赖（如 MySQL/Redis 连接检查）写进 `LivenessProbe`！** 一旦数据库短暂抖动，所有微服务 Pod 的 Liveness 同时失败并全部重启，会导致雪崩。外部依赖检查只适合放在 `ReadinessProbe`（或独立降级），`LivenessProbe` 只应检测进程自身是否存活。

---

## 4. Pod 优雅终止（Graceful Shutdown）全流程

当执行 `kubectl delete pod` 或滚动更新缩容时，K8s 内部**并行**发生两条链路（这也是零停机发布的重点）：

1. **摘除流量链路（控制面异步）**：APIServer 将 Pod 标记为 `Terminating` $\to$ `EndpointSliceController` 监听到变更，将该 Pod IP 从 Endpoints 中移除 $\to$ 各节点 `kube-proxy` 监听到 Endpoints 变化，刷新节点上的 iptables/IPVS 规则。
2. **停止容器链路（节点 kubelet）**：
   - kubelet 监听到 Pod 变为 `Terminating`，首先执行容器的 **`PreStop` Hook**；
   - `PreStop` 执行完毕后，kubelet 向容器主进程（PID 1）发送 **`SIGTERM` 信号**；
   - 等待进程优雅处理完存量请求并退出；
   - 如果超过 **`terminationGracePeriodSeconds`（默认 30s，包含 PreStop 耗时）** 仍未退出，kubelet 发送 **`SIGKILL`（`kill -9`）** 强制杀掉进程。

> **为什么需要 `PreStop: sleep 5~15`？**
> 因为 `kube-proxy` 刷新网络规则是异步的！可能容器已经收到 `SIGTERM` 退出并关闭了端口，但其他节点上的 iptables 规则还没来得及删掉该 Pod IP，导致新流量打过来报 `Connection Refused`。加上 `PreStop sleep` 可以让容器多存活几秒，确保全集群路由摘除完毕后再收 `SIGTERM`。

---

## 5. 调度器（`kube-scheduler`）核心流程与调度策略

### 5.1 调度三阶段
1. **Filtering（预选 / 过滤）**：淘汰不满足硬性条件的节点（如 CPU/内存资源不足、端口冲突、不满足 `nodeSelector` / 硬亲和性、存在未容忍的污点 Taint）。若没有节点通过预选，Pod 保持 `Pending`。
2. **Scoring（优选 / 打分）**：对通过预选的节点按多个插件规则打分（如资源均衡度 `LeastAllocated`、镜像本地已存在 `ImageLocality`、Pod 拓扑分布 `PodTopologySpread`），选出总分最高的节点。
3. **Binding（绑定）**：通知 APIServer 将 Pod 的 `spec.nodeName` 设为目标节点名称。

### 5.2 常用调度控制机制
- **`nodeSelector`**：最简单的节点标签精确匹配（硬性要求）。
- **节点亲和性（`nodeAffinity`）**：
  - `requiredDuringSchedulingIgnoredDuringExecution`（硬亲和，必须满足）；
  - `preferredDuringSchedulingIgnoredDuringExecution`（软亲和，尽量满足，带权重）。
- **Pod 亲和性与反亲和性（`podAffinity` / `podAntiAffinity`）**：
  - 根据节点上**已运行 Pod 的标签**决定调度。典型应用：通过 `podAntiAffinity` 将同一个微服务的多个副本**打散部署到不同节点或不同可用区（AZ）**，实现高可用容灾。
- **污点（Taint）与容忍度（Toleration）**：
  - 污点打在 **Node** 上，排斥不想被调度上来的 Pod；容忍度配在 **Pod** 上，允许 Pod 调度到有对应污点的节点。
  - 三种 Effect：`NoSchedule`（不调度新 Pod）、`PreferNoSchedule`（尽量不调度）、`NoExecute`（不调度且**驱逐节点上已运行的无容忍 Pod**，常用于节点故障 `node.kubernetes.io/unreachable` 自动驱逐）。
- **`topologySpreadConstraints`（拓扑分布约束）**：更精细地控制 Pod 在不同机房/可用区/节点间的分布均匀度（`maxSkew`）。
