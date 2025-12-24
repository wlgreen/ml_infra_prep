# Distributed Training Paradigms
#training #distributed-systems #gpu #parallelism

← [[README|Training Systems]] | [[../00-index|Index]]

---

## Why Distributed Training Is Necessary

**Problem**: Modern ML models are too large and datasets are too big for single-GPU training

**Constraints**:
- Single GPU memory: 16-80 GB (A100 has 80GB)
- Large models: 10B-100B+ parameters (100B params ≈ 400GB at FP32)
- Training datasets: Billions of examples (can't fit in memory)
- Training time: Days/weeks on single GPU (too slow for iteration)

**Solution**: Distribute training across multiple GPUs/machines

**Staff-level insight**: Understanding **when and how** to parallelize is more important than knowing the algorithms. Wrong parallelism strategy → wasted resources.

---

## The Four Main Paradigms

### Overview Matrix

| Paradigm | Splits | Communication | When to Use | Complexity |
|----------|--------|---------------|-------------|------------|
| **Data Parallel (DP)** | Batch | Gradient sync | Model fits on GPU, large batch | Low |
| **Model Parallel (MP)** | Model layers | Activations/gradients | Model doesn't fit on GPU | Medium |
| **Pipeline Parallel (PP)** | Model stages | Micro-batches | Large models, reduce bubble | High |
| **ZeRO** | Optimizer state | Sharded parameters | Save memory without MP | Medium |

---

## 1. Data Parallelism (DP)

### How It Works

**Concept**: Each GPU has a **full copy of the model**, processes **different data**.

```
GPU 0: Model copy → Batch 0 (examples 0-255)
GPU 1: Model copy → Batch 1 (examples 256-511)
GPU 2: Model copy → Batch 2 (examples 512-767)
GPU 3: Model copy → Batch 3 (examples 768-1023)

After forward/backward:
  AllReduce gradients across GPUs
  Each GPU updates its model copy (now synchronized)
```

### Implementation (PyTorch DDP)

```python
import torch
import torch.distributed as dist
from torch.nn.parallel import DistributedDataParallel as DDP

# Initialize process group
dist.init_process_group(backend="nccl")  # NCCL for GPU

# Create model and move to GPU
model = MyModel().to(f"cuda:{local_rank}")

# Wrap with DDP
model = DDP(model, device_ids=[local_rank])

# Training loop
for batch in dataloader:
    inputs, labels = batch
    inputs = inputs.to(f"cuda:{local_rank}")
    labels = labels.to(f"cuda:{local_rank}")

    # Forward pass (independent on each GPU)
    outputs = model(inputs)
    loss = criterion(outputs, labels)

    # Backward pass (independent on each GPU)
    loss.backward()

    # AllReduce gradients (synchronized across GPUs)
    # DDP handles this automatically

    # Update weights (synchronized)
    optimizer.step()
    optimizer.zero_grad()
```

### Gradient Synchronization: AllReduce

**Naive approach** (Parameter Server):
```
GPU 0 → send gradients → Parameter Server
GPU 1 → send gradients → Parameter Server
GPU 2 → send gradients → Parameter Server
GPU 3 → send gradients → Parameter Server

Parameter Server:
  - Sum all gradients
  - Send averaged gradients back to all GPUs

Bottleneck: Parameter server bandwidth (single point)
```

**Optimized approach** (Ring AllReduce):
```
Ring topology: GPU 0 ↔ GPU 1 ↔ GPU 2 ↔ GPU 3 ↔ GPU 0

Phase 1 (Reduce-Scatter): Each GPU gets 1/N of summed gradients
Phase 2 (AllGather): Each GPU broadcasts its summed chunk

Communication: O(N) where N = number of GPUs (no bottleneck!)
```

**Efficiency**:
- 2-8 GPUs: Near-linear speedup (1.9x on 2 GPUs, 7.5x on 8 GPUs)
- 8-64 GPUs: Sub-linear (gradient sync overhead increases)
- 64+ GPUs: Diminishing returns (communication dominates)

### When Data Parallelism Breaks

**Limit 1: Model doesn't fit on single GPU**
- Example: 20B parameter model = 80GB (A100 only has 80GB)
- Can't replicate model on each GPU
- **Solution**: Model parallelism or ZeRO

**Limit 2: Batch size too small**
- Need batch size ≥ N×min_batch_per_GPU
- Example: 64 GPUs, min_batch_per_GPU = 32 → total batch size ≥ 2048
- Large batch size can hurt model quality (generalization)
- **Solution**: Gradient accumulation or reduce GPU count

**Limit 3: Gradient sync overhead**
- Communication time grows with #GPUs
- At 64+ GPUs, sync overhead >50% of iteration time
- **Solution**: Pipeline parallelism, reduce sync frequency (local SGD)

---

## 2. Model Parallelism (MP)

### How It Works

**Concept**: **Split model across GPUs**, each GPU computes part of the model.

```
Model with 4 layers:

GPU 0: Layer 0 → Layer 1
GPU 1: Layer 2 → Layer 3

Forward pass:
  Input → GPU 0 (Layer 0, 1) → GPU 1 (Layer 2, 3) → Output

Backward pass:
  Gradients ← GPU 1 (Layer 2, 3) ← GPU 0 (Layer 0, 1)
```

### Two Types of Model Parallelism

**Tensor Parallelism (Intra-layer)**:
- Split individual layer across GPUs
- Example: Split attention heads in transformer across GPUs
- Fine-grained parallelism (high communication)

**Layer Parallelism (Inter-layer)**:
- Assign different layers to different GPUs
- Coarse-grained parallelism (lower communication)

### Implementation (Megatron-LM style)

```python
class ModelParallelTransformer(nn.Module):
    def __init__(self, num_layers, num_gpus):
        super().__init__()
        self.layers = nn.ModuleList([
            TransformerLayer().to(f"cuda:{i % num_gpus}")
            for i in range(num_layers)
        ])

    def forward(self, x):
        for i, layer in enumerate(self.layers):
            # Move activations to layer's GPU
            x = x.to(layer.device)
            x = layer(x)
        return x
```

### Efficiency Challenges

**Problem: GPU Bubble Time**

```
GPU 0: [Forward] [Idle] [Backward]
GPU 1: [Idle] [Forward] [Idle] [Backward]

50% of time idle waiting for other GPU!
```

**Impact**:
- 2 GPUs with MP: ~1.5x speedup (not 2x, due to bubble)
- 4 GPUs with MP: ~2x speedup (severe bubble problem)

**Solution**: Pipeline parallelism (reduces bubble)

---

## 3. Pipeline Parallelism (PP)

### How It Works

**Concept**: Split model into **stages**, process **micro-batches** in pipeline to reduce bubble time.

```
Model stages:
  GPU 0: Layers 0-7
  GPU 1: Layers 8-15
  GPU 2: Layers 16-23
  GPU 3: Layers 24-31

Naive MP (sequential):
  GPU 0: [Batch] [Idle] [Idle] [Idle]
  GPU 1: [Idle] [Batch] [Idle] [Idle]
  GPU 2: [Idle] [Idle] [Batch] [Idle]
  GPU 3: [Idle] [Idle] [Idle] [Batch]
  Utilization: 25%

Pipeline PP (micro-batches):
  Split batch into 4 micro-batches (MB1, MB2, MB3, MB4)

  GPU 0: [MB1] [MB2] [MB3] [MB4] [Backward MB1] [Backward MB2] ...
  GPU 1: [Idle] [MB1] [MB2] [MB3] [MB4] [Backward MB1] [Backward MB2] ...
  GPU 2: [Idle] [Idle] [MB1] [MB2] [MB3] [MB4] [Backward MB1] ...
  GPU 3: [Idle] [Idle] [Idle] [MB1] [MB2] [MB3] [MB4] [Backward MB1] ...

  Utilization: ~75-85% (much better!)
```

### GPipe Schedule

**Forward pass**: Fill pipeline with micro-batches
**Backward pass**: Drain pipeline in reverse

```
Time steps:
t0:  [F1_GPU0]
t1:  [F2_GPU0] [F1_GPU1]
t2:  [F3_GPU0] [F2_GPU1] [F1_GPU2]
t3:  [F4_GPU0] [F3_GPU1] [F2_GPU2] [F1_GPU3]
t4:  [B4_GPU0] [F4_GPU1] [F3_GPU2] [F2_GPU3]
t5:  [B3_GPU0] [B4_GPU1] [F4_GPU2] [F3_GPU3]
t6:  [B2_GPU0] [B3_GPU1] [B4_GPU2] [F4_GPU3]
t7:  [B1_GPU0] [B2_GPU1] [B3_GPU2] [B4_GPU3]
t8:           [B1_GPU1] [B2_GPU2] [B3_GPU3]
t9:                     [B1_GPU2] [B2_GPU3]
t10:                              [B1_GPU3]

F = Forward, B = Backward, number = micro-batch
```

**Bubble time**: Warmup (filling) + cooldown (draining) phases
- Bubble = `(num_stages - 1) / num_microbatches × 100%`
- Example: 4 stages, 16 micro-batches → bubble = 3/16 = 18.75%

### Tradeoff: Micro-Batch Count

- **More micro-batches** → less bubble → better efficiency
- **More micro-batches** → more activations to store → higher memory usage
- Typical: 4-16 micro-batches per batch

---

## 4. ZeRO (Zero Redundancy Optimizer)

### The Memory Problem in Data Parallelism

**Full model replication wastes memory**:

```
Model parameters: 10B × 4 bytes (FP32) = 40GB
Gradients: 10B × 4 bytes = 40GB
Optimizer states (Adam): 10B × 8 bytes = 80GB (momentum + variance)
Total per GPU: 160GB

With 8 GPUs (DP): 8 × 160GB = 1280GB total (but all redundant!)
```

**Insight**: Each GPU only needs its partition of parameters for update, but stores full copy.

### ZeRO Stages

**ZeRO-1: Partition Optimizer States**
- Each GPU stores 1/N of optimizer states
- Communication: AllGather optimizer states for update
- Memory savings: ~4x (optimizer states are largest)

**ZeRO-2: Partition Gradients**
- Each GPU stores 1/N of gradients
- Communication: Reduce-Scatter gradients
- Memory savings: ~8x

**ZeRO-3: Partition Parameters**
- Each GPU stores 1/N of parameters
- Communication: AllGather parameters for forward/backward
- Memory savings: ~N× (N = number of GPUs)
- Tradeoff: More communication (fetch params every forward pass)

### Implementation (DeepSpeed)

```python
import deepspeed

model_engine, optimizer, _, _ = deepspeed.initialize(
    model=model,
    model_parameters=model.parameters(),
    config={
        "train_batch_size": 2048,
        "zero_optimization": {
            "stage": 2,  # ZeRO-2
            "offload_optimizer": {
                "device": "cpu",  # Offload to CPU for even more memory
            },
        },
    },
)

# Training loop (same as before)
for batch in dataloader:
    loss = model_engine(batch)
    model_engine.backward(loss)
    model_engine.step()
```

### When to Use ZeRO

**Use ZeRO when**:
- Model fits on single GPU (parameters only), but not with optimizer states
- Want larger batch sizes (more memory available)
- Have fast interconnect (InfiniBand) for communication

**Don't use ZeRO when**:
- Model doesn't fit on single GPU (parameters alone) → need model parallelism
- Slow network → communication overhead too high

---

## Combining Paradigms: 3D Parallelism

**For very large models (100B+ parameters)**: Combine DP + MP + PP

```
Example: Train 175B parameter model on 1024 GPUs

Dimensions:
- Data parallelism: 8-way (8 replicas)
- Pipeline parallelism: 16-way (16 stages)
- Tensor parallelism: 8-way (8 GPUs per layer)

Total: 8 × 16 × 8 = 1024 GPUs

Benefits:
- DP: Scale batch size
- PP: Reduce bubble time from MP
- TP: Fit model layers on GPUs
```

**Configuration decisions**:

| Model Size | GPUs | DP | PP | TP | Strategy |
|------------|------|----|----|----|----|
| 1B | 8 | 8 | 1 | 1 | DP only |
| 10B | 64 | 8 | 1 | 8 | DP + TP |
| 50B | 256 | 8 | 4 | 8 | DP + PP + TP |
| 175B | 1024 | 8 | 16 | 8 | 3D parallelism |

---

## Efficiency Metrics

### Scaling Efficiency

**Strong scaling** (fixed total batch, increase GPUs):
- Ideal: 2x GPUs → 2x speedup
- Reality: Communication overhead → sub-linear
- Example: 8 GPUs → 7x speedup (87.5% efficiency)

**Weak scaling** (fixed batch per GPU, increase GPUs):
- Ideal: 2x GPUs → same time (2x total batch)
- Easier to maintain efficiency
- Example: 8 GPUs → 0.95x time per iteration (95% efficiency)

### Communication vs Computation Ratio

**Optimal**: Computation time >> Communication time

```
Iteration time = Compute + Communication

DP (8 GPUs):
  Compute: 100ms
  Communication (AllReduce): 20ms
  Efficiency: 100 / (100 + 20) = 83%

MP (4 GPUs):
  Compute per stage: 25ms
  Communication (activations): 10ms per stage
  Efficiency: 25 / (25 + 10) = 71%
```

**Staff insight**: When communication >30% of iteration time, you've hit scaling limit for that paradigm.

---

## Interview Application

### Question: "How would you train a 100B parameter model?"

#### Weak Answer (Senior-level)
"Use model parallelism to split the model across GPUs."

**What's missing**: Which type of parallelism? How many GPUs? What about efficiency?

#### Strong Answer (Staff-level)
"A 100B parameter model is ~400GB at FP32 (or ~200GB at FP16), which doesn't fit on a single GPU (A100 has 80GB). I'd use **3D parallelism**:

**1. Tensor Parallelism (8-way)**:
- Split each transformer layer across 8 GPUs
- Reduces per-GPU memory for parameters
- Example: 100B params / 8 = 12.5B params per GPU = ~50GB (fits!)

**2. Pipeline Parallelism (16 stages)**:
- Split model vertically into 16 stages
- Process micro-batches in pipeline to reduce bubble time
- With 16 micro-batches → bubble time ~5-10%

**3. Data Parallelism (8 replicas)**:
- 8 independent pipeline groups train in parallel
- Gradient synchronization via AllReduce across replicas
- Scales batch size (8× larger total batch)

**Total GPUs**: 8 (TP) × 16 (PP) × 8 (DP) = 1024 GPUs

**Memory breakdown per GPU**:
- Parameters: 50GB (after TP sharding)
- Gradients: 50GB
- Optimizer states: Can use ZeRO-1 to partition → 12.5GB per GPU
- Activations: ~10GB (with activation checkpointing)
- **Total: ~122GB → Use A100 80GB with ZeRO CPU offload**

**Efficiency considerations**:
- Pipeline bubble: ~5-10% with 16 micro-batches
- DP communication: AllReduce every N steps (gradient accumulation)
- TP communication: Within node (fast NVLink), minimize cross-node
- Expected scaling efficiency: 60-70% (vs ideal linear)

**Training time estimate**:
- Dataset: 300B tokens
- Batch size: 8M tokens (across 1024 GPUs)
- Iterations: 300B / 8M = 37,500 iterations
- Time per iteration: ~30 seconds
- **Total training time**: 13 days

**Cost estimate**:
- 1024 × A100 GPUs × $2.50/hour × 13 days × 24 hours = ~$800k

**Tradeoffs discussed**:
- Could use ZeRO-3 instead of TP (simpler, but more communication)
- Could reduce TP (less communication), increase PP (more bubble)
- Preemptible VMs to save 70% cost (with checkpointing overhead)

This design is similar to how GPT-3 175B was trained."

**Why this is Staff-level**:
- Combines multiple paradigms (shows depth)
- Quantifies memory breakdown (shows calculation ability)
- Estimates time and cost (shows business awareness)
- Discusses efficiency and tradeoffs (shows systems thinking)
- References real-world example (shows experience/research)

---

## Summary: Decision Tree

```
START: Does model fit on single GPU?
  ├─ YES: Use Data Parallelism (DP)
  │   └─ <64 GPUs: DDP (PyTorch)
  │   └─ 64+ GPUs: ZeRO-2 (DeepSpeed)
  │
  └─ NO: Model too large for single GPU
      └─ Does model fit with ZeRO-3?
          ├─ YES: Use DP + ZeRO-3
          └─ NO: Use Model Parallelism
              └─ Use Pipeline Parallelism (reduce bubble)
                  └─ Still need more parallelism?
                      └─ Use 3D Parallelism (DP + PP + TP)
```

---

## Key Takeaways

1. **Data Parallelism (DP)**: Default choice, scales to 64 GPUs well
2. **Model Parallelism (MP)**: When model doesn't fit on single GPU
3. **Pipeline Parallelism (PP)**: Reduces MP bubble time with micro-batches
4. **ZeRO**: Saves memory without model parallelism (partition optimizer states)
5. **3D Parallelism**: Combine DP+PP+TP for 100B+ parameter models
6. **Scaling efficiency**: Communication overhead limits scaling (aim for <30% communication time)

**Interview relevance**: Distributed training questions are **extremely high-frequency** for Staff ML infrastructure roles. Understanding when to use each paradigm is critical.

---

**Related Notes**:
- [[gpu-utilization-efficiency|GPU Efficiency]] - Measuring and optimizing utilization
- [[checkpointing-fault-tolerance|Checkpointing]] - Fault tolerance for long training runs
- [[../09-benchmarking/model-benchmarking|Model Benchmarking]] - Measuring training performance
- [[../01-mental-models/tradeoff-framework|Tradeoff Framework]] - How to analyze parallelism choices

← [[README|Training Systems]] | [[../00-index|Index]]
