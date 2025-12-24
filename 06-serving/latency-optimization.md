# Latency Optimization & Breakdown
#serving #latency #performance #optimization

← [[README|Model Serving]] | [[../00-index|Index]]

---

## Why Latency Matters

**User experience impact**:
- 100ms latency increase → 1% conversion drop (Amazon study)
- 500ms latency increase → 20% traffic drop (Google study)
- Users perceive >100ms as "slow"

**Business impact**:
- E-commerce: 100ms = millions in lost revenue
- Ads: Slow serving → lower fill rate → lost impressions
- Recommendations: Slow → users leave → engagement drop

**Staff-level insight**: Latency optimization is not premature optimization. It's **core product quality**.

---

## The Fundamental Rule: p99 Latency > Average Latency

**Why p99 matters more than p50**:
- 1% of users is millions of users (at scale)
- p99 is 5-10x higher than p50 (tail latency dominates UX)
- SLAs are measured in p99, not average

**Example**:
```
Latency distribution for model serving:
p50 = 30ms (half of requests)
p90 = 80ms (90th percentile)
p99 = 250ms (99th percentile) ← This is what users complain about!
p999 = 1000ms (worst 0.1%)

Average = 45ms (misleading! Hides tail latency)
```

**Interview red flag**: Discussing average latency without mentioning p99.

---

## End-to-End Latency Breakdown

### Recommendation System Example

**Total p99 latency budget: 150ms**

```
Request flow:
1. Client → Load Balancer → API Server
2. API Server → Feature Store (fetch user + item features)
3. API Server → Model Server (inference)
4. Model Server → Response
5. API Server → Client

Latency breakdown:
┌─────────────────────────────────────────────────────────────┐
│ Network (client → server): 10ms                             │
├─────────────────────────────────────────────────────────────┤
│ Feature Fetch: 50ms (BOTTLENECK!)                          │
│   ├─ User features (Redis): 20ms                           │
│   ├─ Item features (DynamoDB): 25ms                        │
│   └─ Request-time features (compute): 5ms                  │
├─────────────────────────────────────────────────────────────┤
│ Model Inference: 40ms                                       │
│   ├─ Batching wait: 10ms                                   │
│   ├─ GPU compute: 25ms                                     │
│   └─ Post-processing (ranking, filtering): 5ms             │
├─────────────────────────────────────────────────────────────┤
│ Candidate Retrieval (ANN search): 30ms                     │
├─────────────────────────────────────────────────────────────┤
│ Response serialization: 10ms                                │
├─────────────────────────────────────────────────────────────┤
│ Network (server → client): 10ms                             │
└─────────────────────────────────────────────────────────────┘
Total: 150ms (at p99)
```

**Key insight**: Feature fetch (50ms) is bigger bottleneck than model inference (40ms)!

**Where to optimize first?**
1. Feature fetch (50ms → biggest opportunity)
2. Model inference (40ms → second priority)
3. Candidate retrieval (30ms → third priority)

**Staff principle**: Always profile first, optimize the bottleneck, not what's easiest.

---

## Optimization Strategy 1: Reduce Feature Fetch Latency

### Problem: Slow Feature Lookups

**Before optimization**:
```python
def get_features(user_id, item_ids):
    # Sequential lookups (SLOW!)
    user_features = db.query("SELECT * FROM user_features WHERE user_id = ?", user_id)  # 25ms
    item_features = [
        db.query("SELECT * FROM item_features WHERE item_id = ?", item_id)  # 25ms each!
        for item_id in item_ids  # 10 items
    ]
    # Total: 25ms + 10 × 25ms = 275ms (WAY TOO SLOW!)
```

### Fix 1: Parallelize Lookups ✅

```python
import asyncio

async def get_features(user_id, item_ids):
    # Parallel lookups
    user_task = asyncio.create_task(db.async_query("SELECT * FROM user_features WHERE user_id = ?", user_id))
    item_tasks = [
        asyncio.create_task(db.async_query("SELECT * FROM item_features WHERE item_id = ?", item_id))
        for item_id in item_ids
    ]

    # Wait for all
    user_features = await user_task
    item_features = await asyncio.gather(*item_tasks)

    # Total: max(25ms user, 25ms items) = 25ms (10x faster!)
    return user_features, item_features
```

**Impact**: 275ms → 25ms (10x reduction)

### Fix 2: Batch Database Queries ✅

```python
def get_features(user_id, item_ids):
    # Single batched query for items
    item_features = db.query(
        "SELECT * FROM item_features WHERE item_id IN (?)",
        item_ids  # Batch: 10 items in one query
    )
    # Total: 25ms user + 25ms items (batched) = 50ms

    return user_features, item_features
```

**Impact**: 275ms → 50ms (5x reduction, simpler than async)

### Fix 3: Cache Hot Features ✅

```python
def get_features(user_id, item_ids):
    # Try cache first
    user_features = redis.get(f"user:{user_id}:features")  # 5ms (cache hit)
    if not user_features:
        user_features = db.query("...")  # 25ms (cache miss)
        redis.set(f"user:{user_id}:features", user_features, ttl=3600)  # Cache for 1 hour

    # Same for items
    item_features = []
    for item_id in item_ids:
        features = redis.get(f"item:{item_id}:features")  # 5ms
        if not features:
            features = db.query("...")  # 25ms
            redis.set(f"item:{item_id}:features", features, ttl=3600)
        item_features.append(features)

    # Total (cache hit): 5ms user + 10 × 5ms items = 55ms
    # Total (cache miss): 25ms user + 10 × 25ms items = 275ms
    # With 90% cache hit rate: 0.9 × 55 + 0.1 × 275 = 77ms

    return user_features, item_features
```

**Impact**:
- Cache hit (90%): 55ms
- Cache miss (10%): 275ms
- Average: 77ms (3.5x reduction)

### Fix 4: Precompute and Cache Everything ✅

```python
# Background job (runs every 5 minutes)
def precompute_user_features():
    for user in active_users():  # Only active users
        features = compute_user_features(user.id)
        redis.set(f"user:{user.id}:features", features, ttl=600)  # 10 min TTL

# Serving (always cache hit for active users)
def get_features(user_id, item_ids):
    user_features = redis.get(f"user:{user_id}:features")  # 5ms (always hit!)
    item_features = redis.mget([f"item:{item_id}:features" for item_id in item_ids])  # 5ms batch

    # Total: 5ms (50x faster than original!)
    return user_features, item_features
```

**Impact**: 275ms → 5ms (50x reduction!)

**Tradeoff**: Precomputation cost (background job) vs serving latency

---

## Optimization Strategy 2: Reduce Model Inference Latency

### Technique 1: Model Quantization

**Concept**: Reduce precision (FP32 → INT8) for faster inference

```python
# Before: FP32 model (32-bit floats)
model = torch.load("model.pth")
latency = 40ms, model_size = 400MB

# After: INT8 quantization (8-bit integers)
model_int8 = torch.quantization.quantize_dynamic(
    model,
    {torch.nn.Linear},  # Quantize linear layers
    dtype=torch.qint8
)
latency = 15ms, model_size = 100MB

# Impact: 2.7x faster, 4x smaller, <1% accuracy loss
```

**Tradeoffs**:
- Pros: 2-4x speedup, smaller model
- Cons: 0.5-2% accuracy loss (usually acceptable)

### Technique 2: Model Pruning

**Concept**: Remove unnecessary weights (set to zero)

```python
# Prune 50% of weights (lowest magnitude)
import torch.nn.utils.prune as prune

for name, module in model.named_modules():
    if isinstance(module, torch.nn.Linear):
        prune.l1_unstructured(module, name='weight', amount=0.5)

# Impact: 1.5-2x faster, 50% smaller, 1-3% accuracy loss
```

### Technique 3: Knowledge Distillation

**Concept**: Train smaller "student" model to mimic larger "teacher" model

```python
# Teacher: Large model (1B parameters, 40ms latency, 0.80 AUC)
# Student: Small model (100M parameters, 10ms latency, 0.78 AUC)

# Train student to match teacher's predictions
loss = KLDivergence(student_logits, teacher_logits)

# Impact: 4x faster, 2% accuracy loss
```

**When to use**: When latency is critical and small accuracy drop is acceptable

### Technique 4: GPU Serving (vs CPU)

```python
# CPU serving: 100ms per inference
prediction = model(features)  # On CPU

# GPU serving: 25ms per inference (4x faster)
prediction = model.cuda()(features.cuda())  # On GPU

# But: GPU is 4x more expensive ($200/month vs $50/month)
# Use GPU when: QPS > 1000 or latency SLA < 50ms
```

---

## Optimization Strategy 3: Batching

### Problem: GPU Underutilization with Single Requests

```python
# No batching (batch_size = 1)
for request in requests:
    prediction = model(request)  # GPU utilization: 10%

# Latency: 25ms
# Throughput: 40 QPS
# GPU utilization: 10% (wasted!)
```

### Solution: Dynamic Batching ✅

```python
class DynamicBatcher:
    def __init__(self, max_batch_size=32, timeout_ms=10):
        self.max_batch_size = max_batch_size
        self.timeout_ms = timeout_ms
        self.queue = []

    async def predict(self, request):
        # Add to queue
        future = asyncio.Future()
        self.queue.append((request, future))

        # Wait for batch or timeout
        await asyncio.sleep(self.timeout_ms / 1000)

        # Process batch
        batch = self.queue[:self.max_batch_size]
        self.queue = self.queue[self.max_batch_size:]

        requests = [req for req, _ in batch]
        predictions = model(torch.stack(requests))  # Batched inference

        # Return results
        for (_, future), pred in zip(batch, predictions):
            future.set_result(pred)

        return await future

# Batched inference (batch_size = 32)
# Latency: 30ms (+20% due to batching wait)
# Throughput: 1000 QPS (25x higher!)
# GPU utilization: 70% (much better!)
```

**Tradeoff**: Latency vs throughput
- +20% latency (batching wait time)
- 25x throughput (batch processing)
- 7x GPU utilization (10% → 70%)

**Tuning parameters**:
- `max_batch_size`: Larger → higher throughput, higher latency
- `timeout_ms`: Longer → larger batches, higher latency

**Staff insight**: Batching is **mandatory** for GPU serving. Without it, you waste 90% of GPU.

---

## Optimization Strategy 4: Reduce Network Latency

### Technique 1: Co-Location

```python
# Before: Cross-region call (50ms network latency)
features = feature_store.get(user_id)  # Feature store in us-west-2, serving in us-east-1

# After: Same-region call (2ms network latency)
features = feature_store.get(user_id)  # Both in us-east-1

# Impact: 48ms reduction
```

### Technique 2: Connection Pooling

```python
# Before: New connection per request (50ms TCP handshake)
def get_features(user_id):
    conn = create_connection()  # 50ms
    features = conn.query("...")  # 20ms
    conn.close()
    return features
# Total: 70ms

# After: Reuse connections (0ms handshake)
connection_pool = ConnectionPool(size=10)

def get_features(user_id):
    conn = connection_pool.get()  # 0ms (reused)
    features = conn.query("...")  # 20ms
    connection_pool.return(conn)
    return features
# Total: 20ms (3.5x faster!)
```

### Technique 3: Faster Serialization

```python
# Before: JSON serialization (10ms for 1MB response)
response = json.dumps(predictions)  # 10ms

# After: Protobuf serialization (2ms for 1MB response)
response = predictions.SerializeToString()  # 2ms (5x faster)

# Impact: 8ms reduction
```

---

## Tail Latency Deep Dive

### Why Tail Latency Is High

**Sources of tail latency**:

1. **Queueing delays** (most common):
```
Normal load (100 QPS): Queue empty, latency = 30ms
Burst (500 QPS spike): Queue builds up, latency = 200ms

Solution: Over-provision capacity (2x headroom) or auto-scale
```

2. **Garbage collection pauses**:
```
Python/Java GC: 50-200ms pause every few seconds

Solution: Tune GC, use languages with predictable GC (Go, Rust)
```

3. **Cache misses**:
```
Cache hit: 5ms
Cache miss: 50ms (10x slower!)

p99 latency = p99 cache miss rate × miss_latency
If 1% cache miss: p99 ≥ 50ms

Solution: Increase cache hit rate (larger cache, precompute hot keys)
```

4. **Straggler instances**:
```
10 serving instances:
- 9 instances: 30ms latency
- 1 instance: 200ms latency (disk slow, network congested, etc.)

If requests go to random instance: p90 latency = 200ms!

Solution: Load balancing (avoid slow instances), hedging
```

### Hedged Requests (Advanced)

**Concept**: Send duplicate request to multiple replicas, use first response

```python
async def hedged_request(request):
    # Send to 2 replicas
    response = await asyncio.wait(
        [replica1.predict(request), replica2.predict(request)],
        return_when=asyncio.FIRST_COMPLETED
    )
    return response

# Impact:
# Without hedging: p99 = 200ms
# With hedging (2 replicas): p99 = 100ms (50% reduction!)
# Cost: 2x requests (doubles backend load)
```

**When to use**: When tail latency is critical and cost is acceptable (premium tier)

---

## Profiling and Debugging Latency

### Step 1: Add Latency Instrumentation

```python
import time

def serve_request(user_id, item_ids):
    start = time.time()

    # Feature fetch
    t0 = time.time()
    user_features = get_user_features(user_id)
    t1 = time.time()
    log_metric("latency.feature_fetch.user", (t1 - t0) * 1000)

    item_features = get_item_features(item_ids)
    t2 = time.time()
    log_metric("latency.feature_fetch.items", (t2 - t1) * 1000)

    # Model inference
    predictions = model.predict(user_features, item_features)
    t3 = time.time()
    log_metric("latency.model_inference", (t3 - t2) * 1000)

    # Post-processing
    results = post_process(predictions)
    t4 = time.time()
    log_metric("latency.post_processing", (t4 - t3) * 1000)

    log_metric("latency.total", (t4 - start) * 1000)

    return results
```

### Step 2: Analyze Latency Distribution

```python
# Query metrics (example: Prometheus)
# p50, p90, p99 for each component

latency_breakdown = {
    "feature_fetch.user": {"p50": 10, "p90": 20, "p99": 50},
    "feature_fetch.items": {"p50": 15, "p90": 30, "p99": 80},  # ← Bottleneck!
    "model_inference": {"p50": 20, "p90": 35, "p99": 60},
    "post_processing": {"p50": 5, "p90": 8, "p99": 15},
}

# Identify bottleneck: feature_fetch.items has highest p99
```

### Step 3: Drill Down into Bottleneck

```python
# Add more detailed instrumentation
def get_item_features(item_ids):
    t0 = time.time()

    # Try cache
    cached = redis.mget([f"item:{id}" for id in item_ids])
    t1 = time.time()
    log_metric("latency.item_cache_lookup", (t1 - t0) * 1000)

    # Fetch missing from DB
    missing_ids = [id for id, val in zip(item_ids, cached) if val is None]
    if missing_ids:
        db_features = db.query("SELECT * FROM items WHERE id IN (?)", missing_ids)
        t2 = time.time()
        log_metric("latency.item_db_query", (t2 - t1) * 1000)
        log_metric("item_cache_miss_rate", len(missing_ids) / len(item_ids))

    return merge(cached, db_features)

# Findings:
# - item_cache_miss_rate = 15% (high!)
# - item_db_query p99 = 100ms (slow!)
# Solution: Increase cache size, precompute popular items
```

---

## Interview Application

### Question: "Your model serving p99 latency is 500ms. How do you reduce it to 100ms?"

#### Weak Answer (Senior-level)
"We'll optimize the model and use caching."

**What's missing**: No latency breakdown, no systematic approach, no tradeoff analysis

#### Strong Answer (Staff-level)
"I'd approach this systematically:

**Step 1: Profile and break down latency** (measure, don't guess)

Add instrumentation to measure:
- Network latency (client → server, server → client)
- Feature fetch latency (user features, item features)
- Model inference latency (batching wait, GPU compute, post-processing)
- Any other dependencies (DB queries, external APIs)

**Example breakdown** (hypothetical):
```
Total p99: 500ms
├─ Network: 20ms
├─ Feature fetch: 300ms (60% of latency! ← BOTTLENECK)
│   ├─ User features: 50ms
│   └─ Item features: 250ms (main bottleneck)
├─ Model inference: 150ms
└─ Post-processing: 30ms
```

**Step 2: Optimize the bottleneck** (feature fetch)

Item features taking 250ms → investigate why:
- Are we doing sequential lookups? → Parallelize or batch
- Cache miss rate? → If >10%, increase cache or precompute
- Database slow? → Add index, use faster storage (Redis instead of Postgres)

**Concrete optimizations**:
1. **Batch DB queries**: 10 sequential queries (25ms each) → 1 batched query (25ms total) = 225ms savings
2. **Precompute hot items**: Background job caches popular items → cache hit 90% → 250ms → 25ms average
3. **Result**: Feature fetch 300ms → 50ms (250ms savings)

**Step 3: Optimize remaining components** (if needed)

Model inference (150ms):
- Quantization (FP32 → INT8): 150ms → 60ms (2.5x speedup, <1% accuracy loss)
- GPU serving (if not already): 4x speedup
- Dynamic batching: Improves throughput, +10% latency (acceptable)

**Projected total**:
```
Before: 500ms p99
After:
  - Network: 20ms (unchanged)
  - Feature fetch: 50ms (was 300ms, optimized)
  - Model inference: 60ms (was 150ms, quantized)
  - Post-processing: 30ms (unchanged)
Total: 160ms → Still above 100ms target
```

**Step 4: Additional optimizations** (to reach 100ms)

- Use hedged requests for tail latency: 160ms → 100ms p99 (cost: 2x backend load)
- Or: Serve from cache when possible (bypass model entirely)
- Or: Deadline-based fallback (if >80ms elapsed, return cached/heuristic)

**Tradeoffs**:
- Hedged requests: 50% cost increase for 40% latency reduction
- Quantization: <1% accuracy loss for 2.5x speedup
- Caching: Staleness (5min TTL) for 50x latency reduction

This is a data-driven, systematic approach prioritizing the biggest bottleneck first."

**Why this is Staff-level**:
- Systematic profiling approach (measure, don't guess)
- Quantifies each component (breakdown with numbers)
- Optimizes bottleneck first (Pareto principle)
- Discusses tradeoffs explicitly (cost, accuracy, staleness)
- Shows multiple techniques (batching, caching, quantization, hedging)
- Connects to business impact (latency → UX → metrics)

---

## Summary: Latency Optimization Checklist

**1. Measure first** (don't optimize blindly):
- Instrument all components
- Measure p50, p90, p99 (not just average)
- Identify bottleneck

**2. Optimize bottleneck** (biggest impact):
- Feature fetch → parallelize, batch, cache, precompute
- Model inference → quantization, GPU, batching
- Network → co-location, connection pooling, faster serialization

**3. Reduce tail latency** (p99):
- Over-provision capacity (avoid queueing)
- Hedged requests (duplicate to multiple replicas)
- Adaptive timeouts and fallbacks

**4. Monitor continuously**:
- Track p99 latency (not average)
- Alert on SLO violations
- Correlate latency with QPS, cache hit rate, etc.

**Key insight**: Feature fetch is usually the bottleneck, not model inference!

---

**Related Notes**:
- [[cpu-vs-gpu-serving|CPU vs GPU Serving]] - When GPU is worth the latency reduction
- [[batching-strategies|Batching Strategies]] - Latency vs throughput tradeoff
- [[caching-strategies|Caching]] - Dramatic latency reduction
- [[../09-benchmarking/model-benchmarking|Benchmarking]] - How to measure latency correctly

← [[README|Model Serving]] | [[../00-index|Index]]
