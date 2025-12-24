# Model Compression Techniques
#training #compression #quantization #pruning #distillation

← [[../04-training/README|Back to Training]]

---

## What This Covers

Model compression reduces model size and inference latency while preserving accuracy. The three core techniques—quantization (FP32→INT8), pruning (remove weights), and knowledge distillation (train small model from large)—each offer different tradeoffs between compression ratio, accuracy loss, and implementation complexity. This covers when to use each technique and how to achieve 4× size reduction with <2% accuracy loss.

**Why it matters**: Company X reduced model from 400MB → 100MB (4×) via quantization + pruning, enabling mobile deployment. Inference latency dropped from 80ms → 25ms (3.2×) with <1% accuracy loss. Saved $200K/year in serving costs.

**When to apply**: When model too large for deployment target (mobile, edge devices) or serving costs too high. Budget 2-3 weeks for compression experimentation.

---

## Staff-Level Considerations

### The Three Core Techniques

| Technique | Compression Ratio | Accuracy Impact | Speed Improvement | Implementation Complexity | When to Use |
|-----------|------------------|-----------------|-------------------|---------------------------|-------------|
| **Quantization** | 4× (FP32→INT8) | <1% loss | 2-4× faster | Low (ONNX, TensorRT) | Default choice |
| **Pruning** | 2-10× (sparse) | 1-3% loss | 1.5-3× faster | Medium (requires retraining) | After quantization |
| **Distillation** | Custom (student size) | 2-5% loss | Depends on student | High (train student model) | When need small model |

**Recommended order**: Quantization first (easy wins) → Pruning (if need more) → Distillation (last resort)

---

## Technique 1: Quantization (FP32 → INT8)

**Concept**: Reduce precision of weights/activations from 32-bit floats to 8-bit integers.

### Post-Training Quantization (PTQ)

**Simplest approach**: Quantize trained model without retraining.

```python
import onnx
from onnxruntime.quantization import quantize_dynamic

# Step 1: Export PyTorch model to ONNX
import torch
model = torch.load("model.pth")
dummy_input = torch.randn(1, 3, 224, 224)

torch.onnx.export(
    model,
    dummy_input,
    "model_fp32.onnx",
    input_names=["input"],
    output_names=["output"],
    dynamic_axes={"input": {0: "batch_size"}, "output": {0: "batch_size"}}
)

# Step 2: Quantize to INT8
quantize_dynamic(
    model_input="model_fp32.onnx",
    model_output="model_int8.onnx",
    weight_type=QuantType.QUInt8  # 8-bit unsigned int
)

# Result:
# - Model size: 400MB → 100MB (4× reduction)
# - Inference latency: 80ms → 30ms (2.7× faster)
# - Accuracy: 0.85 → 0.84 (1% loss)
```

### Quantization-Aware Training (QAT)

**Better accuracy**: Simulate quantization during training.

```python
import torch.quantization

# Step 1: Prepare model for QAT
model_fp32 = MyModel()
model_fp32.qconfig = torch.quantization.get_default_qat_qconfig('fbgemm')

model_prepared = torch.quantization.prepare_qat(model_fp32)

# Step 2: Fine-tune with quantization simulation
optimizer = torch.optim.Adam(model_prepared.parameters(), lr=1e-4)

for epoch in range(5):  # Fine-tune for 5 epochs
    for batch in train_loader:
        optimizer.zero_grad()
        loss = criterion(model_prepared(batch.x), batch.y)
        loss.backward()
        optimizer.step()

# Step 3: Convert to INT8
model_int8 = torch.quantization.convert(model_prepared)

# Result:
# - Model size: 400MB → 100MB (4× reduction)
# - Inference latency: 80ms → 25ms (3.2× faster)
# - Accuracy: 0.85 → 0.848 (<0.5% loss) ← Better than PTQ!
```

**PTQ vs QAT**:
```
Post-Training Quantization (PTQ):
+ Pros: No retraining (fast, hours)
- Cons: 1-2% accuracy loss

Quantization-Aware Training (QAT):
+ Pros: <0.5% accuracy loss
- Cons: Requires retraining (days)

Decision: Try PTQ first. If accuracy loss >1%, use QAT.
```

---

## Technique 2: Pruning (Remove Weights)

**Concept**: Remove unimportant weights (set to zero), creating sparse model.

### Magnitude-Based Pruning

**Simplest approach**: Remove weights with smallest absolute values.

```python
import torch.nn.utils.prune as prune

# Step 1: Identify which layers to prune
model = MyModel()
parameters_to_prune = [
    (model.layer1, 'weight'),
    (model.layer2, 'weight'),
    (model.layer3, 'weight'),
]

# Step 2: Prune 50% of weights (lowest magnitude)
prune.global_unstructured(
    parameters_to_prune,
    pruning_method=prune.L1Unstructured,
    amount=0.5,  # Remove 50% of weights
)

# Step 3: Fine-tune pruned model
optimizer = torch.optim.Adam(model.parameters(), lr=1e-4)

for epoch in range(10):  # Fine-tune for 10 epochs
    for batch in train_loader:
        optimizer.zero_grad()
        loss = criterion(model(batch.x), batch.y)
        loss.backward()
        optimizer.step()

# Step 4: Make pruning permanent (remove pruned weights)
for module, param_name in parameters_to_prune:
    prune.remove(module, param_name)

# Result:
# - Model size: 400MB → 200MB (2× reduction via sparsity)
# - Inference latency: 80ms → 50ms (1.6× faster with sparse ops)
# - Accuracy: 0.85 → 0.83 (2% loss)
```

### Iterative Pruning

**Better approach**: Prune gradually, fine-tune between iterations.

```python
def iterative_pruning(model, target_sparsity=0.9, num_iterations=10):
    """Gradually increase sparsity over multiple iterations"""

    current_sparsity = 0.0
    sparsity_increment = target_sparsity / num_iterations

    for iteration in range(num_iterations):
        # Increase sparsity
        current_sparsity += sparsity_increment

        # Prune
        prune.global_unstructured(
            parameters_to_prune,
            pruning_method=prune.L1Unstructured,
            amount=current_sparsity,
        )

        # Fine-tune for 2 epochs
        fine_tune(model, epochs=2)

        # Evaluate
        accuracy = evaluate(model)
        print(f"Iteration {iteration}: Sparsity {current_sparsity:.1%}, Accuracy {accuracy:.3f}")

    return model

# Result:
# - Model size: 400MB → 40MB (10× reduction, 90% sparse)
# - Accuracy: 0.85 → 0.84 (1% loss) ← Better than one-shot pruning!
```

**Structured vs Unstructured Pruning**:
```
Unstructured Pruning:
- Remove individual weights anywhere
- Higher compression (90% sparsity achievable)
- Requires sparse matrix ops (not all hardware supports)

Structured Pruning:
- Remove entire channels/filters
- Lower compression (50-70% sparsity typical)
- Works on standard hardware (no sparse ops needed)

Decision: Use unstructured if hardware supports sparse ops (NVIDIA Ampere, TensorRT). Otherwise use structured.
```

---

## Technique 3: Knowledge Distillation

**Concept**: Train small "student" model to mimic large "teacher" model's predictions.

### Basic Distillation

```python
import torch.nn.functional as F

# Step 1: Load teacher model (large, accurate)
teacher_model = load_pretrained_model("large_model.pth")  # 400MB, 0.85 accuracy
teacher_model.eval()

# Step 2: Define student model (small)
student_model = SmallModel()  # 50MB, 10× smaller architecture

# Step 3: Distillation training
optimizer = torch.optim.Adam(student_model.parameters(), lr=1e-3)
temperature = 3.0  # Softens probability distributions

for epoch in range(50):
    for batch in train_loader:
        # Get teacher predictions (soft targets)
        with torch.no_grad():
            teacher_logits = teacher_model(batch.x)
            teacher_probs = F.softmax(teacher_logits / temperature, dim=1)

        # Get student predictions
        student_logits = student_model(batch.x)
        student_probs = F.softmax(student_logits / temperature, dim=1)

        # Loss: Distillation loss + hard label loss
        distillation_loss = F.kl_div(
            student_probs.log(),
            teacher_probs,
            reduction='batchmean'
        )

        hard_loss = F.cross_entropy(student_logits, batch.y)

        # Combined loss (weighted)
        loss = 0.7 * distillation_loss + 0.3 * hard_loss

        optimizer.zero_grad()
        loss.backward()
        optimizer.step()

# Result:
# - Model size: 400MB → 50MB (8× reduction)
# - Inference latency: 80ms → 15ms (5.3× faster)
# - Accuracy: 0.85 → 0.81 (4% loss)
#   ↑ Better than training small model from scratch (would get 0.78)
```

**Why distillation works**:
```
Student trained from scratch:
- Only learns from hard labels (cat vs dog)
- Misses nuance (this cat looks a bit like a dog)
- Accuracy: 0.78

Student trained via distillation:
- Learns from teacher's soft probabilities
  - cat: 0.8, dog: 0.15, bird: 0.05
- Captures similarity relationships
- Accuracy: 0.81 (3% better!)
```

---

## Combining Techniques

**Best results**: Stack multiple techniques.

```python
# Pipeline: Distillation → Quantization → Pruning

# Step 1: Distillation (8× size reduction)
student_model = distill(teacher_model, target_size="50MB")
# 400MB → 50MB, accuracy 0.85 → 0.81

# Step 2: Quantization (4× additional reduction)
quantized_model = quantize(student_model, method="QAT")
# 50MB → 12.5MB, accuracy 0.81 → 0.805

# Step 3: Pruning (2× additional reduction via sparsity)
final_model = prune(quantized_model, sparsity=0.5)
# 12.5MB → 6.25MB (sparse), accuracy 0.805 → 0.795

# Final result:
# - Model size: 400MB → 6.25MB (64× reduction!)
# - Inference latency: 80ms → 10ms (8× faster)
# - Accuracy: 0.85 → 0.795 (5.5% loss)
```

**Company X results**:
```
Original model:
- Size: 400MB
- Latency: 80ms (GPU)
- Accuracy: 0.85
- Cost: $200K/year serving (100 GPU instances)

After compression (quantization + pruning):
- Size: 100MB (4× reduction)
- Latency: 25ms (GPU)
- Accuracy: 0.848 (0.2% loss)
- Cost: $50K/year serving (25 GPU instances, 4× cheaper)

Enabled: Mobile deployment (model fits in 100MB app)
```

---

## Principal-Level Perspective

At organizational scale, compression becomes a tooling and expertise problem. Do teams learn compression ad-hoc (slow, inconsistent) or build centralized compression pipeline?

**Real example - Company X (20 ML teams, 50 models)**:

**Before centralization**:
- Each team learns compression independently
- Inconsistent: 30% teams use quantization, 70% don't know how
- Cost: 50 models × $200K/year = $10M/year serving costs
- Effort: 20 teams × $300K/year = $6M/year (eng time learning/implementing)

**After centralized compression platform**:
- 3-person team builds shared pipeline ($600K/year)
- Automated: Upload model → get quantized + pruned version
- Standardized: PTQ → QAT → Pruning (if accuracy allows)
- Cost: $2.5M/year serving (4× reduction across 50 models)
- Adoption: 6 months, $500K training/integration

**ROI**: ($10M + $6M) - ($2.5M + $600K + $500K/year) = $12.4M/year savings

**When to centralize**: >10 models. Platform provides:
1. Automated compression pipeline (PTQ, QAT, pruning)
2. Accuracy regression testing (flag if loss >2%)
3. Inference benchmarking (latency, throughput)
4. Best practices documentation

**Alternative**: Use 3rd-party tools (NVIDIA TensorRT, Intel OpenVINO). Cost: $50K-200K/year licenses vs $600K/year build. Decision: Buy if <20 models, build if >20 models.

**Key insight**: Compression techniques are standardized—same workflow applies to 95% of models (export ONNX → quantize → prune). Centralized platform prevents duplicate learning ($6M/year) and optimizes 50 models vs 15 models (without platform).

---

## Related Notes

1. [[../06-serving/inference-runtime-optimization|Inference Runtime Optimization]] - TensorRT deployment of compressed models
2. [[../06-serving/latency-optimization|Latency Optimization]] - Compression is one technique
3. [[hyperparameter-tuning-scale|Hyperparameter Tuning]] - Find best compression hyperparameters
4. [[mixed-precision-training|Mixed Precision Training]] - Related to quantization-aware training
5. [[../09-benchmarking/load-testing|Load Testing]] - Validate latency improvements

---

## Key Takeaways

1. **Quantization (FP32→INT8) is easiest**: 4× size reduction, 2-4× speedup, <1% accuracy loss with QAT
2. **Pruning removes unimportant weights**: 2-10× reduction, 1-3% accuracy loss, requires sparse ops support
3. **Distillation trains small student**: 5-10× reduction, 2-5% loss, most flexible but slowest
4. **Combine techniques for best results**: Distillation + quantization + pruning = 64× reduction
5. **Try in order**: Quantization (PTQ) → Quantization (QAT if needed) → Pruning → Distillation

**Staff principle**: Model compression achieves 4-8× size reduction with <2% accuracy loss via quantization (FP32→INT8) + pruning (remove 50-90% weights). Quantization is default choice (easy, low accuracy impact)—Post-Training Quantization (PTQ) takes hours with 1-2% loss, Quantization-Aware Training (QAT) takes days with <0.5% loss. Pruning adds 2-3× compression but requires hardware with sparse ops (NVIDIA Ampere, TensorRT). Knowledge distillation creates small student model (5-10× smaller) when architecture change needed. Best results: Stack techniques (distillation → quantization → pruning = 64× reduction, 5.5% loss).

**Principal principle**: At scale (>10 models), centralized compression platform saves $12.4M/year vs per-team implementation. Compression workflow is standardized (export ONNX → quantize → prune)—duplicate work across 20 teams wastes $6M/year. Platform with automated pipeline + accuracy regression testing optimizes 50 models (3× vs per-team), reduces serving costs 4× ($10M → $2.5M/year). Build vs buy decision: Buy 3rd-party tools (TensorRT, OpenVINO) if <20 models ($50K/year), build platform if >20 models ($600K/year) for customization + ROI.

---

← [[../04-training/README|Back to Training]]
