# Kubernetes 面试常见题提纲与知识库

> 说明：本文件为 Kubernetes（K8s）面试高频考点总提纲，各模块均已补充详细知识点与面试回答要点，点击各章节标题即可跳转阅读。

## [一、核心架构与控制平面组件](./01-核心架构与控制平面组件.md)
1. K8s 整体架构（Control Plane 控制平面 vs Worker Node 工作节点）
2. 控制平面核心组件职责（`kube-apiserver`、`etcd`、`kube-scheduler`、`kube-controller-manager`、`cloud-controller-manager`）
3. 工作节点核心组件与三大接口（`kubelet`、`kube-proxy`、CRI / CNI / CSI）
4. 一次 `kubectl apply` 创建 Pod 的完整请求链路
5. List-Watch 机制与 Informer 原理（Reflector、DeltaFIFO、Indexer、WorkQueue、ResourceVersion）

## [二、Pod 生命周期与调度机制](./02-Pod生命周期与调度机制.md)
1. Pod 核心概念与 Pause（Infra）容器的作用（共享网络/IPC/UTS 命名空间、PID 1 僵尸收割）
2. Pod 生命周期状态机、InitContainer 与 `PostStart`/`PreStop` 钩子
3. 健康检查探针（`StartupProbe`、`LivenessProbe`、`ReadinessProbe` 区别与避坑）
4. Pod 优雅终止（Graceful Shutdown）全流程与 Endpoints 异步摘除问题
5. 调度器核心流程（Filtering $\to$ Scoring $\to$ Binding）与调度控制（亲和性/反亲和性、Taint 污点与 Toleration 容忍度）

## [三、核心工作负载与弹性伸缩](./03-核心工作负载与弹性伸缩.md)
1. Deployment 原理与滚动更新（控制 ReplicaSet、`maxSurge` / `maxUnavailable`、版本回滚）
2. StatefulSet 核心特性（稳定网络标识、Headless Service、`volumeClaimTemplates`、有序启停）
3. DaemonSet、Job 与 CronJob 典型应用场景
4. 资源管理（`requests` vs `limits`、CPU 限流与内存 OOMKilled）与三种 QoS 服务质量等级（Guaranteed/Burstable/BestEffort）
5. 弹性伸缩体系（HPA 水平扩缩与防抖窗口、VPA、Cluster Autoscaler / Karpenter）

## [四、网络模型与 Service 原理](./04-网络模型与Service原理.md)
1. K8s 网络三大原则与主流 CNI 插件对比（Flannel vs Calico vs Cilium eBPF）
2. Service 五种类型与原理（ClusterIP、NodePort、LoadBalancer、ExternalName、Headless）
3. `kube-proxy` 转发模式演进（Userspace $\to$ iptables $\to$ IPVS 性能对比与 eBPF 替代）
4. CoreDNS 服务发现与 `ndots: 5` 查询放大问题优化（NodeLocal DNSCache）
5. Ingress 工作原理与 Gateway API 演进

## [五、存储卷与安全权限体系](./05-存储卷与安全权限体系.md)
1. 存储抽象体系（`emptyDir`/`hostPath`、PV、PVC、StorageClass 动态制备、访问模式与回收策略）
2. 配置管理（ConfigMap 与 Secret 区别、热更新原理及 `subPath` 不更新的坑）
3. 集群安全三道防线（Authentication 认证、Authorization 鉴权、Mutating/Validating 准入控制）
4. RBAC 权限模型（Role/ClusterRole、RoleBinding/ClusterRoleBinding、ServiceAccount）
5. 容器与 Pod 安全加固（`securityContext`、Capabilities 降权、PSA、NetworkPolicy）

## [六、故障排查与生产实战](./06-故障排查与生产实战.md)
1. Pod 常见异常状态排查 SOP（`Pending`、`ImagePullBackOff`、`CrashLoopBackOff`、`OOMKilled`、`Terminating` 卡死、`Evicted`）
2. 集群高可用与 `etcd` 运维要点（奇数节点、磁盘 I/O 敏感性、配额压缩与快照恢复）
3. 优雅发布与零停机实践（探针 + `maxUnavailable: 0` + `PreStop` + 信号处理）
4. 大规模集群性能调优与常见线上坑（Conntrack 表满、IPVS 切换、JVM 容器化内存参数踩坑）
