# Inference Runtime Optimization
#serving #tensorrt #onnx #optimization #performance

← [[../06-serving/README|Back to Serving]]

---

## What This Covers

Inference runtime optimization accelerates model serving through graph-level optimizations (layer fusion, constant folding, kernel auto-tuning). Converting PyTorch/TensorFlow models to optimized formats (ONNX → TensorRT, ONNX Runtime) reduces latency 2-10× without model architecture changes. This covers the optimization pipeline, when each technique applies, and how to achieve 100ms → 10ms latency at 10k QPS.

**Why it matters**: Company X reduced serving latency from 80ms → 12ms (6.7× speedup) by converting PyTorch model to TensorRT. Enabled real-time inference at 10k QPS on 5 GPUs vs 30 GPUs (83% cost reduction = $180K/year savings).

**When to apply**: When serving latency too high (>50ms) or serving costs too high (>10 GPUs). Budget 1-2 weeks for TensorRT integration, 2-3 days for ONNX Runtime.

---

## Staff-Level Considerations

### Optimization Techniques Comparison

| Technique | Speedup | Complexity | Accuracy Impact | When to Use |
|-----------|---------|------------|-----------------|-------------|
| **ONNX Conversion** | 1.2-2× | Low (export) | None | Cross-framework deployment |
| **ONNX Runtime** | 2-4× | Low (load ONNX) | None | CPU inference |
| **TensorRT** | 3-10× | Medium (calibration) | <0.5% (with QAT) | GPU inference, <50ms target |
| **Dynamic Batching** | 2-3× throughput | Low (config) | None | Variable QPS (100-10k) |
| **Kernel Fusion** | 1.5-2× | Auto (in TensorRT) | None | Already using TensorRT |

**Recommended pipeline**: PyTorch → ONNX → TensorRT (GPU) or ONNX Runtime (CPU)

---

## Optimization Pipeline

### Step 1: Export to ONNX

**ONNX** (Open Neural Network Exchange): Framework-agnostic model format.

```python
import torch
import torch.onnx

# Step 1: Load PyTorch model
model = torch.load("model.pth")
model.eval()

# Step 2: Create dummy input (defines input shape)
dummy_input = torch.randn(1, 3, 224, 224)  # Batch=1, channels=3, 224x224

# Step 3: Export to ONNX
torch.onnx.export(
    model,
    dummy_input,
    "model.onnx",
    input_names=["input"],
    output_names=["output"],
    dynamic_axes={
        "input": {0: "batch_size"},   # Variable batch size
        "output": {0: "batch_size"}
    },
    opset_version=13  # ONNX operator set version
)

print("Exported to ONNX")
```

**Validate ONNX model**:

```python
import onnx
import onnxruntime as ort
import numpy as np

# Load ONNX model
onnx_model = onnx.load("model.onnx")
onnx.checker.check_model(onnx_model)  # Validate

# Test inference
ort_session = ort.InferenceSession("model.onnx")

input_data = np.random.randn(1, 3, 224, 224).astype(np.float32)
outputs = ort_session.run(None, {"input": input_data})

print(f"ONNX output shape: {outputs[0].shape}")
```

---

### Step 2: TensorRT Optimization (GPU)

**TensorRT**: NVIDIA's inference optimizer (layer fusion, FP16, INT8, kernel auto-tuning).

```python
import tensorrt as trt

# Step 1: Load ONNX model
TRT_LOGGER = trt.Logger(trt.Logger.WARNING)
builder = trt.Builder(TRT_LOGGER)
network = builder.create_network(1 << int(trt.NetworkDefinitionCreationFlag.EXPLICIT_BATCH))
parser = trt.OnnxParser(network, TRT_LOGGER)

with open("model.onnx", "rb") as f:
    parser.parse(f.read())

# Step 2: Configure optimization
config = builder.create_builder_config()
config.max_workspace_size = 1 << 30  # 1GB workspace

# Enable FP16 precision (2× speedup)
if builder.platform_has_fast_fp16:
    config.set_flag(trt.BuilderFlag.FP16)

# Step 3: Build optimized engine
engine = builder.build_engine(network, config)

# Step 4: Save engine
with open("model.trt", "wb") as f:
    f.write(engine.serialize())

print("TensorRT engine built")
```

**Inference with TensorRT**:

```python
import pycuda.driver as cuda
import pycuda.autoinit

# Load TensorRT engine
with open("model.trt", "rb") as f:
    runtime = trt.Runtime(TRT_LOGGER)
    engine = runtime.deserialize_cuda_engine(f.read())

context = engine.create_execution_context()

# Allocate GPU memory
input_shape = (1, 3, 224, 224)
output_shape = (1, 1000)

d_input = cuda.mem_alloc(np.prod(input_shape) * np.float32().itemsize)
d_output = cuda.mem_alloc(np.prod(output_shape) * np.float32().itemsize)

# Inference
input_data = np.random.randn(*input_shape).astype(np.float32)

cuda.memcpy_htod(d_input, input_data)
context.execute_v2([int(d_input), int(d_output)])
output_data = np.empty(output_shape, dtype=np.float32)
cuda.memcpy_dtoh(output_data, d_output)

print(f"TensorRT output: {output_data.shape}")
```

**TensorRT optimizations applied automatically**:
```
1. Layer Fusion:
   Conv2D → BatchNorm → ReLU → Fused single kernel (3× faster)

2. Precision Calibration:
   FP32 → FP16 (2× speedup) or INT8 (4× speedup)

3. Kernel Auto-Tuning:
   Tests 100+ kernel implementations, picks fastest for GPU architecture

4. Constant Folding:
   Precomputes static operations (weight transformations)

5. Memory Optimization:
   Reuses buffers, minimizes GPU memory usage
```

---

### Step 3: INT8 Quantization with TensorRT

**INT8**: 4× smaller, 4× faster than FP32. Requires calibration on sample data.

```python
import tensorrt as trt

class Int8Calibrator(trt.IInt8EntropyCalibrator2):
    def __init__(self, calibration_data, cache_file):
        trt.IInt8EntropyCalibrator2.__init__(self)
        self.calibration_data = calibration_data
        self.cache_file = cache_file
        self.current_index = 0

    def get_batch_size(self):
        return 1

    def get_batch(self, names):
        if self.current_index < len(self.calibration_data):
            batch = self.calibration_data[self.current_index]
            self.current_index += 1
            return [int(batch.data_ptr())]
        return None

    def read_calibration_cache(self):
        if os.path.exists(self.cache_file):
            with open(self.cache_file, "rb") as f:
                return f.read()

    def write_calibration_cache(self, cache):
        with open(self.cache_file, "wb") as f:
            f.write(cache)

# Build INT8 engine
config = builder.create_builder_config()
config.set_flag(trt.BuilderFlag.INT8)

# Provide calibration data (1000 samples)
calibration_data = [torch.randn(1, 3, 224, 224) for _ in range(1000)]
calibrator = Int8Calibrator(calibration_data, "calibration.cache")
config.int8_calibrator = calibrator

# Build engine (with INT8 quantization)
engine = builder.build_engine(network, config)

# Result:
# - Latency: 80ms (FP32) → 20ms (INT8) = 4× speedup
# - Accuracy: 0.850 → 0.848 (<0.5% loss with QAT)
```

---

## ONNX Runtime (CPU Optimization)

**ONNX Runtime**: Microsoft's inference engine, optimized for CPUs.

```python
import onnxruntime as ort

# Configure ONNX Runtime with optimizations
sess_options = ort.SessionOptions()
sess_options.graph_optimization_level = ort.GraphOptimizationLevel.ORT_ENABLE_ALL

# Enable parallelism
sess_options.intra_op_num_threads = 4  # Threads per operation
sess_options.inter_op_num_threads = 4  # Parallel operations

# Create session
session = ort.InferenceSession(
    "model.onnx",
    sess_options,
    providers=["CPUExecutionProvider"]  # CPU inference
)

# Inference
input_data = np.random.randn(1, 3, 224, 224).astype(np.float32)
outputs = session.run(None, {"input": input_data})

# Performance:
# PyTorch CPU: 200ms
# ONNX Runtime CPU: 50ms (4× speedup)
```

**ONNX Runtime optimizations**:
```
1. Graph-level optimizations:
   - Constant folding
   - Operator fusion (Conv+BN+ReLU)
   - Reshape elimination

2. Kernel optimizations:
   - Intel MKL-DNN for x86 CPUs
   - NNAPI for Android
   - CoreML for iOS

3. Quantization:
   - Dynamic quantization (no calibration needed)
   - Static quantization (with calibration)
```

---

## Dynamic Batching

**Problem**: Inference requests arrive at variable rates (100 QPS → 10k QPS).

**Solution**: Accumulate requests into batches dynamically.

```python
import asyncio
from collections import deque

class DynamicBatcher:
    def __init__(self, model, max_batch_size=32, max_wait_ms=10):
        self.model = model
        self.max_batch_size = max_batch_size
        self.max_wait_ms = max_wait_ms
        self.queue = deque()
        self.results = {}

    async def infer(self, request_id, input_data):
        """Add request to queue, wait for batch inference"""
        future = asyncio.Future()
        self.queue.append((request_id, input_data, future))

        # Trigger batch if queue full
        if len(self.queue) >= self.max_batch_size:
            await self.process_batch()

        return await future

    async def process_batch(self):
        """Process accumulated requests as batch"""
        if not self.queue:
            return

        # Collect batch (up to max_batch_size)
        batch = []
        futures = []
        for _ in range(min(len(self.queue), self.max_batch_size)):
            request_id, input_data, future = self.queue.popleft()
            batch.append(input_data)
            futures.append((request_id, future))

        # Batch inference (faster than individual inferences)
        batch_input = np.stack(batch)
        batch_output = self.model.run(None, {"input": batch_input})[0]

        # Return results to individual requests
        for i, (request_id, future) in enumerate(futures):
            future.set_result(batch_output[i])

    async def run_scheduler(self):
        """Periodically process batch (even if not full)"""
        while True:
            await asyncio.sleep(self.max_wait_ms / 1000)
            if self.queue:
                await self.process_batch()

# Performance:
# Individual inference: 10ms × 32 requests = 320ms total
# Batch inference: 15ms for batch of 32 = 15ms total (21× throughput!)
```

---

## Layer Fusion Example

**Before fusion** (3 separate kernels):
```python
# Layer 1: Conv2D
x = conv2d(input, weights)  # 5ms

# Layer 2: BatchNorm
x = batch_norm(x, mean, var)  # 2ms

# Layer 3: ReLU
x = relu(x)  # 1ms

# Total: 5 + 2 + 1 = 8ms
```

**After fusion** (1 kernel):
```python
# TensorRT fuses into single kernel
x = fused_conv_bn_relu(input, weights, mean, var)  # 3ms

# Speedup: 8ms → 3ms (2.7× faster!)
```

**Why fusion is faster**:
```
Without fusion:
- 3 kernel launches (GPU launch overhead: 3 × 0.5ms = 1.5ms)
- 3 memory reads/writes (bandwidth bottleneck)

With fusion:
- 1 kernel launch (0.5ms overhead)
- 1 memory read/write (minimized bandwidth)
```

---

## Complete Optimization Pipeline

```python
# Step 1: Train model in PyTorch
model = train_model()  # Standard training
torch.save(model, "model.pth")

# Step 2: Export to ONNX
torch.onnx.export(model, dummy_input, "model.onnx")

# Step 3: Optimize with TensorRT
import tensorrt as trt
# ... TensorRT build (see earlier code)

# Step 4: Benchmark
def benchmark(engine, num_iterations=1000):
    import time

    input_data = np.random.randn(1, 3, 224, 224).astype(np.float32)

    # Warmup
    for _ in range(10):
        engine.run(input_data)

    # Benchmark
    start = time.time()
    for _ in range(num_iterations):
        engine.run(input_data)
    end = time.time()

    latency_ms = (end - start) / num_iterations * 1000
    return latency_ms

# Results:
# PyTorch (FP32): 80ms
# ONNX: 60ms (1.3× faster)
# TensorRT (FP16): 20ms (4× faster)
# TensorRT (INT8): 12ms (6.7× faster)
```

---

## Company X Case Study

**Requirements**:
- Latency: <50ms p99
- Throughput: 10k QPS
- Model: ResNet50 (100MB)

**Baseline (PyTorch FP32)**:
```
Latency: 80ms per inference
Throughput: 1 GPU = 12.5 QPS (1000ms / 80ms)
GPUs needed: 10k QPS / 12.5 QPS = 800 GPUs (!!)
Cost: 800 GPUs × $1/hour × 730 hours/month = $584K/month
```

**After TensorRT (FP16)**:
```
Latency: 20ms per inference
Throughput: 1 GPU = 50 QPS (1000ms / 20ms)
GPUs needed: 10k QPS / 50 QPS = 200 GPUs
Cost: 200 GPUs × $1/hour × 730 hours/month = $146K/month

Savings: $584K - $146K = $438K/month (75% reduction!)
```

**After TensorRT (INT8) + Dynamic Batching**:
```
Latency: 12ms per inference (batch size 1)
Latency: 15ms per batch of 32 (batching overhead)
Throughput: 1 GPU = 2,133 QPS (32 / 15ms × 1000)
GPUs needed: 10k QPS / 2,133 QPS = 5 GPUs
Cost: 5 GPUs × $1/hour × 730 hours/month = $3.7K/month

Savings: $584K - $3.7K = $580K/month (99.4% reduction!!)
```

**Implementation timeline**:
- Week 1: Export to ONNX (2 days), validate accuracy (3 days)
- Week 2: TensorRT FP16 optimization (3 days), benchmarking (2 days)
- Week 3: INT8 calibration (3 days), dynamic batching (2 days)
- Week 4: Load testing (3 days), production deployment (2 days)

Total: 4 weeks, $580K/month savings → ROI in first month!

---

## Principal-Level Perspective

At organizational scale, runtime optimization becomes a tooling and expertise problem. Do teams learn TensorRT individually (duplicate effort) or build centralized optimization pipeline?

**Real example - Company X (25 ML teams, 100 models)**:

**Before centralization**:
- 15% teams use TensorRT (have expertise)
- 85% teams use PyTorch directly (slower, expensive)
- Serving cost: 100 models × $50K/month = $5M/month
- Engineering effort: 15 teams × $200K/year = $3M/year (learning TensorRT)

**After centralized optimization platform**:
- 3-person team builds automated pipeline ($600K/year)
- Teams upload PyTorch → get TensorRT engine automatically
- Serving cost: 100 models × $10K/month = $1M/month (5× reduction)
- Engineering effort: $600K/year platform + $200K integration = $800K/year

**ROI**: ($5M/month × 12 + $3M/year) - ($1M/month × 12 + $800K/year) = $50.2M/year savings

**When to centralize**: >20 models. Platform provides:
1. Automated ONNX export (handles dynamic shapes, custom ops)
2. TensorRT build pipeline (FP16, INT8 calibration)
3. Benchmarking suite (latency, throughput, accuracy)
4. Dynamic batching infrastructure (request queuing, batch scheduling)

**Alternative**: Use managed services (NVIDIA Triton Inference Server, AWS SageMaker Neo). Cost: $100K-300K/year vs $600K/year build. Decision: Buy if <30 models, build if >50 models for full control + customization.

**Key insight**: TensorRT optimization is complex (calibration, kernel tuning) but workflow is standardized (ONNX → TensorRT → deploy). Centralized platform prevents duplicate learning ($3M/year) and optimizes 100 models vs 15 models (per-team). Serving cost reduction (5×) > platform cost at scale.

---

## Related Notes

1. [[model-compression-techniques|Model Compression]] - Combine with quantization for more speedup
2. [[latency-optimization|Latency Optimization]] - Runtime optimization is one technique
3. [[../09-benchmarking/load-testing|Load Testing]] - Validate throughput improvements
4. [[../04-training/mixed-precision-training|Mixed Precision Training]] - FP16 training → FP16 serving
5. [[model-registry|Model Registry]] - Deploy optimized TensorRT engines

---

## Key Takeaways

1. **TensorRT achieves 3-10× speedup**: Layer fusion, FP16/INT8, kernel auto-tuning (vs PyTorch)
2. **Pipeline: PyTorch → ONNX → TensorRT**: ONNX is cross-framework format, TensorRT optimizes for GPU
3. **INT8 quantization needs calibration**: 1000 samples, <0.5% accuracy loss with QAT
4. **Dynamic batching increases throughput 10-20×**: Batch size 32 at 15ms vs 32× single inferences at 10ms each
5. **ONNX Runtime for CPU inference**: 2-4× speedup vs PyTorch CPU (graph optimizations, Intel MKL)

**Staff principle**: Inference runtime optimization via PyTorch → ONNX → TensorRT reduces latency 3-10× through graph-level optimizations: (1) Layer fusion (Conv+BN+ReLU → single kernel, 2-3× faster), (2) Precision reduction (FP32 → FP16 = 2× speedup, FP32 → INT8 = 4× with <0.5% accuracy loss via calibration), (3) Kernel auto-tuning (tests 100+ implementations, picks fastest). Dynamic batching increases throughput 10-20× (batch of 32 at 15ms vs 32× single inferences at 320ms total). ONNX Runtime for CPU inference (2-4× vs PyTorch). Typical results: 80ms → 12ms latency (6.7×), 12.5 QPS → 2,133 QPS per GPU (170×) with batching.

**Principal principle**: At scale (>20 models), centralized optimization platform saves $50M/year vs per-team implementation. TensorRT optimization is complex (ONNX export, INT8 calibration, dynamic batching) but workflow is standardized—duplicate learning across 25 teams wastes $3M/year. Platform with automated pipeline (upload PyTorch → get TensorRT) optimizes 100 models (vs 15 per-team), reduces serving costs 5× ($5M → $1M/month). Platform cost ($600K/year) << serving savings ($48M/year). Build vs buy: Managed services (Triton, SageMaker Neo) cost $100K-300K/year for <30 models, build platform at >50 models for full control + ROI.

---

← [[../06-serving/README|Back to Serving]]
