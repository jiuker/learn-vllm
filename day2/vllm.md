# vLLM 运行机制：基于第一性原理的深度拆解

## 1. 第一性原理基石：LLM 推理的物理约束

vLLM 的架构并非工程技巧的堆砌，而是对以下三个不可违背事实的系统级响应：

| 约束维度 | 物理/数学事实 | 传统框架的必然崩溃点 | vLLM 的第一性破局 |
| :--- | :--- | :--- | :--- |
| **内存** | KV Cache 逻辑连续 ≠ 物理连续；序列长度生成前未知 | 按最大长度预分配连续显存 → 碎片率 60%~80% | **PagedAttention**：OS 虚拟分页思想迁移至 GPU |
| **调度** | 自回归生成中，请求完成时间高度随机 | Static Batching 等最长请求 → GPU 尾部空转 | **Continuous Batching**：Token 级迭代调度 |
| **计算** | Prefill (Compute-bound) 与 Decode (Memory-bound) 物理不对称 | 阶段隔离 → 算力/带宽利用率不均 | **Chunked Prefill (V1)**：统一 Token 预算，混合执行 |

---

## 2. 核心机制推导与函数级实现

### 2.1 PagedAttention：从“显存墙”到“分页寻址”

**【原理推导】**
既然 KV Cache 只需逻辑顺序读取，物理连续性就是伪需求。将显存切分为固定 Block（默认 16 tokens），通过映射表间接寻址，可将显存利用率从 ~40% 提升至 >96%。

**【关键函数与数据结构】**

-   **`KVCacheManager`** (`vllm/v1/core/kv_cache/`)：V1 引擎的显存管家。启动时一次性预分配全部 KV Block 池，运行时 O(1) 分配/回收，彻底消除 `cudaMalloc` 开销。
-   **`BlockTable`**：每个请求维护的逻辑→物理映射表。例如 `[逻辑0→物理7, 逻辑1→物理3]`，允许 KV 数据在物理显存上完全离散存储。
-   **`paged_attention_kernel`** (`csrc/attention/attention_kernels.cu`)：自定义 CUDA Kernel。接收 `block_tables` 参数，在 Attention 计算内部通过 `block_idx = block_table[logical_pos / BLOCK_SIZE]` 完成 Gather 操作，将分页读取与矩阵乘融合在单次 Kernel Launch 中。
-   **`slot_mapping`**：ModelRunner 准备的张量，将每个 token 的逻辑位置翻译为物理写入槽位，是 PagedAttention Kernel 与普通 Attention Kernel 的唯一接口差异。

### 2.2 Continuous Batching：从“批次锁定”到“流水调度”

**【原理推导】**
打破请求级 Batch 边界，将调度粒度下沉至单次前向传播（Step）。每步结束后立即重评估队列，实现“动态上下客”，GPU 利用率稳定在 85%~92%。

**【关键函数调用链】**

1.  **`EngineCore.step()`** (`vllm/v1/engine/core.py`)：引擎主循环心脏，每次调用 = 一个 Token 生成迭代。
2.  **`Scheduler.schedule()`** (`vllm/v1/core/sched/scheduler.py`)：
    -   检查 `running` 队列，已完成请求调用 `KVCacheManager.free()` 立即归还 Block。
    -   检查 `waiting` 队列，若有空闲 Block 则塞入当前 Batch。
    -   显存不足时触发抢占（V1 默认 `RECOMPUTE` 模式，优于 V0 的 `SWAP`）。
    -   输出 `SchedulerOutputs`，精确描述本轮每个请求的 Token 预算。
3.  **`ModelRunner.execute_model()`**：接收调度结果，执行一次前向传播后立即交还控制权。

### 2.3 V1 引擎：统一表示消除阶段界限

**【原理推导】**
V0 严格区分 Prefill/Decode 阶段，长 Prefill 阻塞 Decode 导致 ITL 抖动。V1 将两者统一抽象为 `{request_id: num_tokens}` 的 Token 追赶过程，天然支持 Chunked Prefill。

**【关键行为】**

-   **Chunked Prefill 默认开启**：V1 中无需手动 `--enable-chunked-prefill`。Scheduler 优先调度 Decode 请求，剩余 `max_num_batched_tokens` 预算才分配给 Prefill Chunk。
-   **Prefix Caching**：基于 Block 哈希自动复用相同前缀的 KV Cache。`find_longest_cache_hit()` 线性搜索命中已有 Block，RAG/Agent 场景节省 50%~90% 显存。
-   **CUDA Graph 持久化**：输入张量按最大容量预分配、常驻显存，每步仅增量更新变化行，配合 `FULL_AND_PIECEWISE` 模式将数百次 Kernel Launch 压缩为一次 Replay。

---

## 3. 完整请求生命周期（函数级追踪）

```text
API Server (FastAPI)
  └─ Tokenizer.encode() → Request 对象
      └─ Scheduler.waiting 队列
          └─ EngineCore.step()
              ├─ Scheduler.schedule()
              │   ├─ KVCacheManager.allocate() → 分配物理 Block
              │   └─ 构建 ExecuteModelRequest (token_ids, positions, slot_mapping, block_tables)
              ├─ ModelRunner.execute_model()
              │   ├─ [CPU] 更新持久化张量 + 选择 CUDA Graph 模式
              │   ├─ [GPU] paged_attention_kernel (通过 block_tables 间接读取 KV)
              │   └─ [GPU] Sampler.sample() → 新 token ID
              └─ 新 token 追加至 KV Cache 物理 Block
                  ├─ 未 EOS → 回到 EngineCore.step()
                  └─ 已 EOS → KVCacheManager.free() → 解码返回用户
