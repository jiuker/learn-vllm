# NodeShard

NodeShard 是 Volcano 定义的一个 Kubernetes 自定义资源（CRD），用来回答一个问题：

“这个调度器负责管哪些节点？”
它长这样（简化）：
```yaml
apiVersion: shard.volcano.sh/v1alpha1
kind: NodeShard
metadata:
  name: volcano-scheduler-a
spec:
  nodesDesired:        # 我希望负责的节点
  - node-1
  - node-2
  - node-3
status:
  nodesInUse:          # 我实际正在用的节点
  - node-1
  - node-2
  nodesToRemove:       # 准备移出的节点
  - node-3
  nodesToAdd:          # 准备加入的节点
  - node-4
```
字段含义很直白：

字段	大白话
spec.nodesDesired	这块“责任田”应该包含哪些节点
status.nodesInUse	这块“责任田”当前实际在用哪些节点
status.nodesToRemove	哪些节点准备移出
status.nodesToAdd	哪些节点准备加入
为什么需要 NodeShard
假设集群有 100 个节点，跑了两个调度器 A 和 B。

如果没有 NodeShard：

A 觉得 100 个节点都归它管；
B 也觉得 100 个节点都归它管；
两边可能把 Pod 调到同一个节点上，互相打架。
有了 NodeShard，就可以约定：

NodeShard A：nodesDesired = node-1 ~ node-50
NodeShard B：nodesDesired = node-51 ~ node-100
这样 A 只在自己的 50 个节点里调度，B 只在另外 50 个里调度，互不抢地盘。

所以 NodeShard 就是“节点归属名单”，告诉每个调度器：你的责任田是哪一块。

# session 和 NodeShard 怎么配合
调度器在每一轮 session 开始前，会先算一下：

“我的责任田里，扣掉别的调度器已经占用的节点，这一轮我实际能用哪些节点？”
算出来的结果放在 sc.InUseNodesInShard，然后通过快照带进 session，变成 ssn.NodesInShard。后面的 allocate、backfill、preempt 就会参考这个集合：

hard 模式：只能用自己 shard 里的节点；
soft 模式：优先用自己 shard 里的节点，自己不够才去别的节点；
none 模式：不分片，全集群随便用。

# node-selector
举个具体例子
假设节点：
```
node-a: labels { volcano.sh/role: train }
node-b: labels { volcano.sh/role: serving }
node-c: labels { disk: ssd }
```
启动参数：
```
--node-selector=volcano.sh/role:train
```
那么：
```
node-a 命中 → 进缓存，可以调度；
node-b 不命中 → 忽略；
node-c 不命中 → 忽略。
```
# 多调度器
一致性哈希是干嘛的（大白话）
可以把它想成“发牌”：

有一堆任务（Pod、节点、PodGroup）；
有几个调度器（volcano-scheduler-0/1/2）；
用任务的名字算一下哈希，固定发给某个调度器。
特点：

同一个名字，每次算出来都是同一个调度器；
不同名字尽量均匀分给各个调度器；
增加或减少调度器时，只影响一部分映射，不会全部重新洗牌。
比如：
```
Pod/job-a      -> volcano-scheduler-0
Pod/job-b      -> volcano-scheduler-1
Node/node-1    -> volcano-scheduler-2
PodGroup/job-a -> volcano-scheduler-0
```
这样每个调度器只处理自己那一份，避免多个调度器同时抢同一个 Pod/节点。

三、什么时候被处理
1. 启动时初始化一次
在 newSchedulerCache 里：

sc.schedulerPodName, sc.c = getMultiSchedulerInfo()
也就是说，调度器进程启动、创建缓存的时候调用一次，之后不会每个调度周期都重新算。

2. 之后每次处理资源事件时使用
返回的 c 会保存到 SchedulerCache，然后在资源过滤时使用：
在处理事件回调的时候就能看到。
```
responsibleForPod：这个 Pod 归不归我管；
responsibleForNode：这个节点归不归我管；
responsibleForPodGroup：这个 PodGroup 归不归我管。
```
具体哈希用的 key：

资源	用什么当 key
Pod	有 OwnerReference 用第一个 Owner 的名字，否则用 Pod 自己的名字
PodGroup	有 OwnerReference 用第一个 Owner 的名字，否则用 PodGroup 自己的名字
Node	节点名
用 Owner 名字的好处是：同一个作业的 Pod 和 PodGroup 会落到同一个调度器，不会一个 Pod 在这台、它的 PodGroup 在那台。

3. 最终效果
资源归我 → 进入我的缓存，参与调度；
资源不归我 → 直接忽略，不处理。
```yaml
env:
- name: MULTI_SCHEDULER_ENABLE
  value: "true"
- name: SCHEDULER_NUM
  value: "3"
- name: SCHEDULER_POD_NAME
  valueFrom:
    fieldRef:
      fieldPath: metadata.name
```
# 批量提交未绑定的任务到绑定处理中

```
setBatchBindParallel 就是：开一个最多能排 5000 个待绑定任务的队列，再根据环境变量 BATCH_BIND_NUM 决定攒几个任务一起绑定；不配就默认来一个绑一个。 它只在调度器启动时执行一次，后续由后台 processBindTask 协程消费这个队列。
```

# 监听的event

## 各类资源的挂法
按“谁来处理”分三档：

### 走 registerHintEventHandler
（pvc/pv/storageClass/volumeAttachment/csiDriver/csiStorageCapacity/resourceClaim/deviceClass/resourceSlice）：只管喂 hint 缓存，不碰调度缓存。所以它们只是“顺带挂上”。
### 手工 AddEventHandler + 自己的缓存方法：
csiNode（805-827）：除了 AddOrUpdateCSINode/UpdateCSINode/DeleteCSINode，还额外通知 unschedulableJobCache。因为它既是 DRA/CSI 调度要用的缓存，也是 hint 关心的资源，两边都得喂。
pod（838-870）：FilterFunc 是重点——
```golang

if !responsibleForPod(v, sc.schedulerNames, sc.schedulerPodName, sc.c) {
    if len(v.Spec.NodeName) == 0 { return false }        // 没调度的、又不归我管 → 忽略
    if !responsibleForNode(v.Spec.NodeName, ...) { return false } // 已调度到别人管的节点 → 忽略
}
```
### 多调度器并存的场景下，每个实例只处理“自己的 Pod”和“自己节点上的 Pod”，否则大家会互相打架。删除事件的 DeletedFinalStateUnknown 一律放行，理由同上：要能清理脏数据。
priorityClass、resourceQuota（872-888）：feature gate / EnablePriorityClass 控制。
Volcano 资源：podGroupInformerV1beta1（同样用 responsibleForPodGroup 过滤）、queueInformerV1beta1、namespaceQueueInformerV1beta1（NamespaceQueue gate）、cpuInformer（NumaTopology，ResourceTopology gate）、hyperNodeInformer、nodeShardInformer（只有 hard/soft sharding 模式才建，969）。
