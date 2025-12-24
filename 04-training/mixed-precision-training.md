# Mixed Precision Training
#training #performance #fp16 #amp #tensor-cores

← [[../04-training/README|Back to Training]]

---

## What This Covers

Mixed precision training uses FP16 (16-bit floats) for most operations and FP32 (32-bit) for critical operations, reducing memory usage 2× and accelerating training 2-3× on modern GPUs (NVIDIA Tensor Cores, Google TPUs). This covers automatic mixed precision (AMP) implementation, loss scaling to prevent underflow, and when FP16 vs BF16 (bfloat16) is appropriate.

**Why it matters**: Company X reduced training time for 10B parameter model from 14 days → 5 days (2.8× speedup) using FP16 AMP on NVIDIA A100 GPUs. Memory savings (2×) enabled 2× larger batch sizes → better convergence.

**When to apply**: Default for all GPU training on NVIDIA V100/A100 or newer. Budget zero extra development time (Automatic Mixed Precision handles everything).

---

## Staff-Level Considerations

### Why Mixed Precision Works

**FP32 vs FP16 vs BF16**:

```
FP32 (single precision):
- Range: ±3.4 × 10³⁸
- Precision: 7 decimal digits
- Memory: 4 bytes
- Speed: 1× (baseline)

FP16 (half precision):
- Range: ±6.5 × 10⁴ (SMALL! Overflow/underflow risk)
- Precision: 3 decimal digits
- Memory: 2 bytes (2× savings)
- Speed: 2-8× faster on Tensor Cores

BF16 (bfloat16):
- Range: ±3.4 × 10³⁸ (same as FP32!)
- Precision: 2 decimal digits
- Memory: 2 bytes
- Speed: 2-8× faster on newer GPUs (A100, TPU)
```

**Key insight**: FP16 has narrow range (underflow/overflow risk). BF16 has FP32 range (safer) but less precision. Use BF16 when available (A100, TPU), FP16 otherwise.

### Automatic Mixed Precision (AMP)

**PyTorch implementation**:

```python
import torch
from torch.cuda.amp import autocast, GradScaler

# Step 1: Enable AMP
scaler = GradScaler()  # Handles loss scaling

model = MyModel().cuda()
optimizer = torch.optim.Adam(model.parameters(), lr=1e-3)

for epoch in range(num_epochs):
    for batch in train_loader:
        optimizer.zero_grad()

        # Step 2: Wrap forward pass in autocast
        with autocast():  # Auto-converts to FP16 where safe
            outputs = model(batch.x)
            loss = criterion(outputs, batch.y)

        # Step 3: Scale loss to prevent FP16 underflow
        scaler.scale(loss).backward()

        # Step 4: Unscale gradients and update
        scaler.step(optimizer)
        scaler.update()

# Result:
# - Training time: 100 hours → 35 hours (2.8× speedup)
# - Memory: 32GB → 16GB (2× reduction)
# - Accuracy: Same as FP32 (no loss!)
```

**What autocast() does automatically**:
```python
# FP16 operations (safe, fast):
- Matrix multiplications (GEMM)
- Convolutions
- Linear layers

# FP32 operations (needs precision):
- Loss functions
- Softmax
- Batch normalization (moving averages)
- Layer normalization

# You don't choose—autocast decides automatically!
```

---

## Loss Scaling (Preventing FP16 Underflow)

**The problem**: FP16 underflow.

```
Gradient in FP32: 0.0000012 (normal)
Gradient in FP16: 0.0 (underflows! FP16 can't represent values <6e-5)

Result: Gradient becomes zero → no learning!
```

**Solution**: Scale loss up before backward pass, then unscale gradients.

```python
# Manual implementation (GradScaler does this automatically)

# Step 1: Scale loss up by large factor (e.g., 2^16 = 65536)
scaled_loss = loss * 65536

# Step 2: Backward pass (gradients also scaled up)
scaled_loss.backward()
# Gradient now: 0.0000012 × 65536 = 0.078 (representable in FP16!)

# Step 3: Unscale gradients before optimizer step
for param in model.parameters():
    param.grad /= 65536  # Restore original magnitude

# Step 4: Update parameters
optimizer.step()
```

**Dynamic loss scaling**:
```python
# GradScaler automatically adjusts scale factor

scaler = GradScaler(
    init_scale=65536,  # Start at 2^16
    growth_factor=2.0,  # Increase scale if no overflow
    backoff_factor=0.5,  # Decrease scale if overflow detected
    growth_interval=2000  # Increase every 2000 steps
)

# Behavior:
# - No overflow for 2000 steps → scale 65536 → 131072 (increase)
# - Overflow detected → scale 131072 → 65536 (decrease)
# - Adapts to model's gradient range automatically
```

---

## FP16 vs BF16 Decision

```python
# FP16 (older GPUs: V100, RTX 2080)
from torch.cuda.amp import autocast

with autocast(dtype=torch.float16):
    outputs = model(inputs)

# BF16 (newer GPUs: A100, H100, TPU)
with autocast(dtype=torch.bfloat16):
    outputs = model(inputs)

# Which to use?
if torch.cuda.is_bf16_supported():
    dtype = torch.bfloat16  # A100, H100
else:
    dtype = torch.float16  # V100, older GPUs
```

**BF16 advantages**:
```
1. Same range as FP32 (no overflow/underflow)
   → No loss scaling needed (simpler!)

2. Better for large models (GPT, LLaMA)
   → FP16 overflows on layer normalization

3. Supported on A100, TPU
   → Use for modern hardware
```

**Example**:
```python
# Training 10B parameter model

# FP16 (older approach):
# - Frequent overflows in layer norm
# - Requires careful loss scaling tuning
# - Training unstable (loss spikes)

# BF16 (modern approach):
# - No overflows (same range as FP32)
# - No loss scaling needed
# - Training stable
```

---

## Memory Savings Enable Larger Batch Sizes

**FP32 memory usage**:
```
Model parameters: 1B params × 4 bytes = 4GB
Gradients: 1B params × 4 bytes = 4GB
Optimizer state (Adam): 1B params × 8 bytes = 8GB
Activations: 2GB (batch size 32)

Total: 4 + 4 + 8 + 2 = 18GB
```

**FP16/BF16 memory usage**:
```
Model parameters: 1B params × 2 bytes = 2GB
Gradients: 1B params × 2 bytes = 2GB
Optimizer state (FP32 copy): 1B params × 8 bytes = 8GB  # Still FP32!
Activations: 1GB (batch size 32, FP16)

Total: 2 + 2 + 8 + 1 = 13GB (28% savings)
```

**Larger batch size**:
```python
# FP32: Max batch size 32 (18GB GPU memory)
# FP16: Max batch size 64 (18GB GPU memory)

# Larger batch sizes → better convergence
# Training time: 100 epochs @ batch 32 → 60 epochs @ batch 64
# Result: Faster convergence + faster compute = 3× total speedup
```

---

## When NOT to Use Mixed Precision

**Cases where FP32 is better**:

1. **Small models (<100M parameters)**:
   ```
   FP32 training time: 10 minutes
   FP16 training time: 8 minutes (20% faster)

   Not worth the complexity (minimal savings)
   ```

2. **CPU training**:
   ```
   CPUs don't have Tensor Cores
   → No speedup from FP16 (may even be slower!)
   ```

3. **Certain loss functions**:
   ```python
   # Some losses numerically unstable in FP16:
   - Sigmoid + BCE loss (use BCEWithLogitsLoss instead)
   - Softmax + NLL loss (use CrossEntropyLoss instead)

   # Always use fused variants for mixed precision
   ```

4. **Already memory-efficient models**:
   ```
   MobileNet on V100 GPU:
   - Model size: 20MB
   - GPU memory: 16GB
   - Bottleneck: Compute, not memory

   → FP16 gives compute speedup but no memory benefit
   ```

---

## Best Practices

### 1. Use Automatic Mixed Precision (Don't Implement Manually)

```python
# ❌ BAD: Manual conversion
model = model.half()  # Convert everything to FP16 (unstable!)

# ✅ GOOD: Use autocast
with autocast():
    outputs = model(inputs)  # Auto-converts where safe
```

### 2. Keep Batch Normalization in FP32

```python
# PyTorch autocast does this automatically
# But if manually implementing:

class MyModel(nn.Module):
    def __init__(self):
        self.conv = nn.Conv2d(...).half()  # FP16
        self.bn = nn.BatchNorm2d(...).float()  # FP32 (keep moving averages precise)
```

### 3. Use GradScaler Even with BF16

```python
# BF16 doesn't need scaling, but GradScaler handles it gracefully
scaler = GradScaler()

# Works for both FP16 and BF16 (no-op for BF16)
with autocast(dtype=torch.bfloat16):
    loss = model(inputs)

scaler.scale(loss).backward()
scaler.step(optimizer)
scaler.update()
```

### 4. Monitor for Numerical Issues

```python
# Check for NaN/Inf during training
def check_numerical_health(model):
    for name, param in model.named_parameters():
        if param.grad is not None:
            if torch.isnan(param.grad).any():
                print(f"NaN gradient in {name}")
            if torch.isinf(param.grad).any():
                print(f"Inf gradient in {name}")

# Call after each backward pass
check_numerical_health(model)
```

---

## Company X Case Study: Training 10B Parameter Model

**Setup**:
```
Model: 10B parameters (GPT-style transformer)
Hardware: 64 NVIDIA A100 GPUs (40GB each)
Data: 1TB training data
Target: Train in <1 week
```

**FP32 baseline**:
```
Memory per GPU:
- Model: 40GB (10B params × 4 bytes)
- Doesn't fit in 40GB GPU! Need model parallelism

Solution: Split model across 2 GPUs (20GB each)
- Requires 128 GPUs total (64 → 128)
- Training time: 14 days
- Cost: 128 GPUs × 14 days × $3/GPU/hour = $129K
```

**BF16 mixed precision**:
```
Memory per GPU:
- Model: 20GB (10B params × 2 bytes, FP16 weights)
- Optimizer: 40GB (FP32 copy for Adam)
- Activations: 10GB
- Total: 70GB → Fits in 40GB with activation checkpointing!

Training time:
- BF16 compute: 2.5× faster (Tensor Cores)
- Larger batch size: 1.2× faster convergence
- Total: 14 days / (2.5 × 1.2) = 5 days

Cost: 64 GPUs × 5 days × $3/GPU/hour = $23K

Savings: $129K - $23K = $106K (82% cost reduction!)
```

**Key enablers**:
1. BF16 → 2× memory savings → fits on single GPU
2. Tensor Cores → 2.5× compute speedup
3. Larger batch size → 1.2× convergence speedup

---

## Principal-Level Perspective

At organizational scale, mixed precision becomes a standardization problem. Do teams learn AMP individually (duplicate effort) or mandate AMP for all training?

**Real example - Company X (30 ML teams, 200 training jobs/month)**:

**Before standardization**:
- 20% teams use FP16 (know about AMP)
- 80% teams use FP32 (slower, more expensive)
- Training cost: 200 jobs × 100 GPU-hours × $1/hour = $20K/month
- Training time: Avg 3 days per job

**After AMP standardization**:
- Training templates with AMP enabled by default
- Documentation + training (2-day workshop)
- 95% adoption within 6 months
- Training cost: 200 jobs × 40 GPU-hours × $1/hour = $8K/month (60% reduction)
- Training time: Avg 1.2 days per job (2.5× faster)

**ROI**: $20K - $8K = $12K/month savings = $144K/year
- Plus: Faster iteration (1.2 days vs 3 days) → 2.5× more experiments

**When to standardize**: >10 ML teams. Standardization provides:
1. Training templates with AMP enabled
2. Documentation (when to use FP16 vs BF16)
3. Troubleshooting guide (NaN detection, numerical instability)
4. Default GradScaler configuration

**Key insight**: AMP is zero-effort, high-reward (2-3× speedup). Lack of adoption is awareness problem, not technical. Standardization via default templates achieves 95% adoption vs 20% organic.

---

## Related Notes

1. [[model-compression-techniques|Model Compression]] - Quantization is related (INT8)
2. [[hyperparameter-tuning-scale|Hyperparameter Tuning]] - Run tuning with FP16 for speed
3. [[../06-serving/inference-runtime-optimization|Inference Optimization]] - FP16 for serving too
4. [[../09-benchmarking/load-testing|Load Testing]] - Test with same precision as training
5. [[distributed-training-strategies|Distributed Training]] - Combine AMP with multi-GPU

---

## Key Takeaways

1. **Automatic Mixed Precision (AMP) is default**: 2-3× training speedup, 2× memory savings, zero accuracy loss
2. **Use BF16 on A100/H100, FP16 on V100**: BF16 has same range as FP32 (no overflow)
3. **GradScaler prevents FP16 underflow**: Scales loss up → gradients representable in FP16
4. **Memory savings enable 2× larger batches**: Better convergence → faster training
5. **Works for models >1B parameters**: Essential for large language models (GPT, LLaMA)

**Staff principle**: Mixed precision training (FP16/BF16) reduces training time 2-3× and memory usage 2× via Tensor Cores acceleration + smaller data types. Automatic Mixed Precision (AMP) handles precision selection automatically—FP16 for matmuls/convs (fast), FP32 for loss/softmax/batchnorm (stable). GradScaler prevents FP16 underflow by scaling loss up before backward pass. Use BF16 on modern GPUs (A100, H100)—same range as FP32, no overflow risk. Memory savings (2×) enable 2× larger batch sizes → faster convergence. Essential for models >1B parameters (fits 10B model on single 40GB GPU vs 2 GPUs with FP32).

**Principal principle**: At scale (>10 teams), AMP standardization via default training templates achieves 95% adoption (vs 20% organic), saving $144K/year in compute costs (60% reduction). AMP is zero-effort, high-reward (2-3× speedup with one line of code)—low adoption is awareness problem, not technical. Standardization provides: (1) Templates with AMP enabled by default, (2) Documentation (FP16 vs BF16 decision), (3) Troubleshooting (NaN detection, numerical stability). ROI: $12K/month savings + 2.5× faster iteration enables more experiments per quarter.

---

← [[../04-training/README|Back to Training]]
