# 经典的调度
```yaml
kind: ConfigMap
apiVersion: v1
metadata:
  name: volcano-scheduler-configmap
  namespace: volcano-system
data:
  volcano-scheduler.conf: |
    actions: "enqueue, allocate, backfill"
    tiers:
      # ---- Tier 0: 准入与 Gang 保障 ----
      - plugins:
          - name: priority
          - name: gang
            enablePreemptable: false
          - name: conformance

      # ---- Tier 1: 公平分配 + Binpack 防 GPU 碎片 ----
      - plugins:
          - name: drf
          - name: predicates
          - name: proportion
          - name: nodeorder
          - name: binpack
            arguments:
              binpack.weight: 10
              binpack.cpu: 2
              binpack.memory: 2
              binpack.resources: "nvidia.com/gpu"
              binpack.resources.nvidia.com/gpu: 8
              binpack.score.gpu.weight: 10

      # ---- Tier 2: GPU 拓扑感知（可选但强烈推荐）----
      - plugins:
          - name: cce-gpu-topology-predicate   # NVLink/NVSwitch 拓扑预选
          - name: cce-gpu-topology-priority     # 拓扑亲和打分
          - name: cce-gpu                       # GPU 设备绑定

      # ---- Tier 3: 存储/网络等辅助资源（按需）----
      - plugins:
          - name: nodelocalvolume
          - name: nodeemptydirvolume
          - name: nodeCSIscheduling
          - name: networkresource
```
# 单个
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: vllm-mistral-7b
spec:
  replicas: 2
  selector:
    matchLabels:
      app: vllm-mistral-7b
  template:
    metadata:
      labels:
        app: vllm-mistral-7b
    spec:
      schedulerName: volcano          # ← 唯一需要加的字段
      volumes:
      - name: shm
        emptyDir: { medium: Memory, sizeLimit: "2Gi" }
      containers:
      - name: vllm
        image: vllm/vllm-openai:latest
        args:
        - "vllm serve mistralai/Mistral-7B-Instruct-v0.3 --trust-remote-code --max-model-len 4096"
        ports: [{ containerPort: 8000 }]
        resources:
            requests: { cpu: "2", memory: "6Gi", nvidia.com/gpu: "1" }
            limits:   { cpu: "10", memory: "20Gi", nvidia.com/gpu: "1" }
        volumeMounts: [{ name: shm, mountPath: /dev/shm }]
        readinessProbe:
            httpGet: { path: /health, port: 8000 }
            initialDelaySeconds: 60
```
# 分布式
```yaml
apiVersion: batch.volcano.sh/v1alpha1
kind: Job
metadata:
  name: vllm-llama405b
spec:
  minAvailable: 2                     # leader + worker 必须同时调度
  schedulerName: volcano
  queue: ai-inference                 # 可选：指定 Volcano Queue
  tasks:
    # ---- Leader（启动 Ray 集群 + OpenAI API Server）----
    - name: leader
      replicas: 1
      policies:
        - event: TaskCompleted
          action: CompleteJob
      template:
        spec:
          containers:
            - name: vllm-leader
              image: vllm/vllm-openai:latest
              command: ["sh", "-c"]
              args:
                - |
                  bash /vllm-workspace/examples/online_serving/multi-node-serving.sh \
                    leader --ray_cluster_size=2;
                  python3 -m vllm.entrypoints.openai.api_server \
                    --port 8080 \
                    --model meta-llama/Llama-3.1-405B-Instruct \
                    --tensor-parallel-size 8 \
                    --pipeline-parallel-size 2
              resources:
                requests: { cpu: "125", memory: "1124Gi", nvidia.com/gpu: "8" }
                limits:   { cpu: "125", memory: "1124Gi", nvidia.com/gpu: "8" }
              ports: [{ containerPort: 8080 }]
              volumeMounts: [{ name: dshm, mountPath: /dev/shm }]
          volumes:
            - name: dshm
              emptyDir: { medium: Memory, sizeLimit: "15Gi" }

    # ---- Worker（加入 Leader 的 Ray 集群）----
    - name: worker
      replicas: 1
      template:
        spec:
          containers:
            - name: vllm-worker
              image: vllm/vllm-openai:latest
              command: ["sh", "-c"]
              args:
                - |
                  bash /vllm-workspace/examples/online_serving/multi-node-serving.sh \
                    worker --ray_address=$(ENTRY_ADDRESS)
              resources:
                requests: { cpu: "125", memory: "1124Gi", nvidia.com/gpu: "8" }
                limits:   { cpu: "125", memory: "1124Gi", nvidia.com/gpu: "8" }
              volumeMounts: [{ name: dshm, mountPath: /dev/shm }]
          volumes:
            - name: dshm
              emptyDir: { medium: Memory, sizeLimit: "15Gi" }
```
