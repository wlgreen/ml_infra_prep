# Why Microbenchmarks Mislead
## System Effects Matter 🔥

**The trap**: "I benchmarked the model inference in isolation and it's 5ms. Ship it!"

**Production**: 60ms actual latency. What went wrong?

**Missing in microbenchmark**:
- Feature fetching (20ms)
- Preprocessing (5ms)
- Serialization (3ms)
- Network overhead (10ms)
- Queueing under load (15ms)
- Cold start (first request)

---

## What Microbenchmarks Miss

### 1. I/O Overhead
**Microbenchmark**: Model loaded in memory
**Production**: Model loaded from disk (2s first time), features from database (20ms)

### 2. Serialization Cost
**Microbenchmark**: Python objects
**Production**: JSON encode/decode (5ms), protobuf (2ms)

### 3. Caching Effects
**Microbenchmark**: Warm cache (everything in memory)
**Production**: Cold cache on first request (10× slower)

**Example**:
```python
# Microbenchmark (warm cache)
for i in range(1000):
    predict(input)  # 5ms average

# Production (cold cache first request)
predict(input)  # 50ms (cache miss)
predict(input)  # 5ms (cache hit)
predict(input)  # 5ms (cache hit)
```

### 4. Batch Size Sensitivity
**Microbenchmark**: Batch size = 1
**Production**: Batch size = 32 (for GPU efficiency)

**Latency impact**:
- Batch 1: 5ms inference, 0ms wait = 5ms total
- Batch 32: 10ms inference, 15ms batching wait = 25ms total latency per request

### 5. Concurrent Load
**Microbenchmark**: Single request, no contention
**Production**: 100 concurrent requests, resource contention, queueing

---

## Benchmark Gaming

**Problem**: Optimizing for the benchmark, not the real workload

**Example 1: Input distribution**
```python
# Benchmark uses uniform random inputs
benchmark_data = np.random.rand(1000, 100)
# Model runs fast (no outliers)

# Production has skewed distribution
# 5% of inputs are 10× larger (long text, many features)
# These dominate p99 latency
```

**Example 2: Overfitting to test set**
```python
# Benchmark always uses same inputs
# Model caches results
# Appears fast but doesn't generalize
```

---

## How to Avoid Microbenchmark Traps

### 1. Benchmark End-to-End
```python
def benchmark_production_path(request):
    # Simulate full request path
    features = fetch_from_db(request.user_id)  # I/O
    preprocessed = preprocess(features)         # CPU
    prediction = model.predict(preprocessed)    # GPU/CPU
    response = jsonify(prediction)              # Serialization
    return response
```

### 2. Test With Production Distribution
```python
# Use production request logs
test_requests = sample_from_production_logs(n=10000)
latencies = [benchmark(req) for req in test_requests]
print(f"p50: {p50(latencies)}, p99: {p99(latencies)}")
```

### 3. Include Cold Start
```python
# Clear caches between runs
def benchmark_with_cold_start():
    clear_model_cache()
    clear_feature_cache()
    first_request_latency = measure_request()  # Expect 10× slower
    warm_request_latency = measure_request()   # Normal latency
```

### 4. Load Test
```python
# Test under realistic concurrency
run_load_test(qps=100, duration=60s)
# Measure latency under load (includes queueing)
```

---

## Key Takeaways

1. **Microbenchmarks are lower bounds**: Production is always slower
2. **Measure end-to-end**: Include all system components, not just model
3. **Use production data**: Distribution matters (outliers dominate p99)
4. **Test cold start**: First request is often 10× slower
5. **Load test**: Single-request latency ≠ latency under concurrent load

**Staff-level principle**: Microbenchmarks are useful for understanding component performance, but don't predict system performance. Always validate with end-to-end load tests using production-like traffic.
