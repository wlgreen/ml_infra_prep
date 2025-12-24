# GPU Utilization & Efficiency

**Core insight**: 100% GPU utilization ≠ efficient training. GPU can be 100% busy waiting on data I/O.

**MFU (Model FLOPs Utilization)** = Actual FLOPs / Theoretical Peak FLOPs

**Good targets**:
- Training large models (GPT-scale): 40-60% MFU
- Training small models: 20-40% MFU
- Inference: 10-30% MFU

**Bottlenecks**:
1. **Data loading**: GPU starved waiting for CPU preprocessing
2. **Memory bandwidth**: GPU waiting on memory transfers
3. **Small batch size**: GPU underutilized (poor parallelism)

**Optimizations**:
- Increase batch size (better GPU utilization)
- Mixed precision (FP16/BF16, 2× throughput)
- Gradient accumulation (simulate large batch on small GPU)
- Data loader workers (parallel CPU preprocessing)

**Staff-level principle**: Measure MFU, not GPU %. Optimize the bottleneck (data I/O, memory, compute).
