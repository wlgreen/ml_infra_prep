# GPU Utilization Metrics
## Beyond nvidia-smi Percentages 🎯

**The lie**: "GPU utilization is 95%, we're maxing out the GPU!"

**The truth**: GPU utilization % measures if GPU is doing *something*, not if it's being used *efficiently*. 95% utilization might be 20% actual compute efficiency.

---

## Why GPU % Is Misleading

**nvidia-smi shows**: % of time GPU is active (SM utilization)

**What it doesn't show**:
- Are you memory bandwidth bound? (GPU active but waiting on memory)
- Are you compute bound? (GPU doing actual math)
- Are you kernel launch bound? (GPU active but overhead dominates)

**Example**:
```
nvidia-smi: 90% GPU utilization

Reality:
  - 70% waiting on memory transfers
  - 15% kernel launch overhead
  - 5% actual compute
  → Only 5% MFU (Model FLOPs Utilization)
```

---

## Better Metrics

### 1. MFU (Model FLOPs Utilization)

**Definition**: (Actual FLOPs achieved) / (Theoretical peak FLOPs)

**Example**:
```
GPU: A100 (312 TFLOPS theoretical peak for FP16)
Model: Transformer inference achieving 50 TFLOPS

MFU = 50 / 312 = 16%
```

**Good MFU values**:
- Training large models: 40-60%
- Inference (small batch): 10-30%
- Inference (large batch): 30-50%

### 2. HFU (Hardware FLOPs Utilization)

**Definition**: (Achieved FLOPs) / (Peak FLOPs accounting for data types and ops)

**More realistic than MFU** (accounts for mixed precision, sparse ops)

### 3. Memory Bandwidth Utilization

**Definition**: (Actual memory throughput) / (Peak memory bandwidth)

**Example**:
```
GPU: A100 (1.5 TB/s memory bandwidth)
Workload: Achieving 200 GB/s

Memory bandwidth utilization = 200 / 1500 = 13%
```

**If memory bandwidth util >> compute util**: Memory bound (need to reduce memory access, optimize kernel fusion)

---

## Diagnosing Bottlenecks

**Scenario 1: High GPU %, Low MFU**
- **Diagnosis**: Memory bound or kernel launch overhead
- **Solution**: Increase batch size, kernel fusion, use mixed precision

**Scenario 2: Low GPU %, Low MFU**
- **Diagnosis**: CPU bottleneck (data loading, preprocessing)
- **Solution**: Optimize data pipeline, increase worker threads

**Scenario 3: High MFU (>50%)**
- **Diagnosis**: Compute bound (good! GPU well utilized)
- **Solution**: This is optimal

---

## Key Takeaways

1. **GPU % ≠ efficiency**: High utilization doesn't mean efficient compute
2. **MFU is better**: Measures actual compute vs theoretical peak
3. **Memory vs compute bound**: Diagnose where bottleneck is
4. **Target 30-50% MFU for inference**: Anything higher is excellent
5. **Profile don't guess**: Use nvprof, PyTorch profiler to measure actual bottlenecks

**Staff-level principle**: "Our GPU is at 90%" is meaningless without MFU. Always measure actual compute efficiency, not just whether GPU is busy.
