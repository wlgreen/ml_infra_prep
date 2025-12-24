# Model Serving & Inference Infrastructure
#serving #inference #latency #gpu-serving

← [[../00-index|Index]]

---

## Why Serving Infrastructure Matters

**Core insight**: Serving determines **user experience** (latency) and **operational cost** (infrastructure spend). Poor serving → slow predictions → bad UX → lost revenue.

**Reality**:
- Serving latency directly impacts metrics (100ms increase → 1% CTR drop)
- Serving cost can exceed training cost (always-on vs periodic)
- p99 latency matters more than average (tail latency determines UX)
- GPU serving is 4-5x faster but 4x more expensive than CPU

**Staff-level perspective**: Serving is where **ML meets production systems** at scale. Understanding latency budgets, resource optimization, and failure handling is critical. Staff engineers design serving systems that meet latency SLAs, optimize cost-performance tradeoffs, and handle failures gracefully.

**Principal-level perspective**: Serving at organizational scale is a multi-tenancy and resource allocation problem with $5-10M/year implications. A Staff engineer optimizes a single model's latency. A Principal engineer decides: Do we build centralized serving platform (15-person team, $3.5M/year, serves all 40 ML teams) or let each team own their serving (60 engineers on serving across teams, $14M/year, faster iteration)? At Company X with 50 production models, centralized platform saved $9.5M/year but became bottleneck—teams waited 2 weeks for serving changes. Solution: hybrid model with self-service deployment + embedded platform engineers. Key decision: when to build vs buy (AWS SageMaker, Seldon, KServe)—for most companies, managed serving sufficient until 100+ models.

**What interviewers test**:
- CPU vs GPU serving tradeoffs
- Batching strategies (dynamic batching, micro-batching)
- Caching and latency optimization
- Multi-model serving and multi-tenancy
- Tail latency mitigation
- Graceful degradation and failure handling

**Interview anti-pattern**: Only discussing model inference without addressing latency budgets, resource efficiency, caching, or failure modes.

---

## Core Topics

### 1. [[cpu-vs-gpu-serving|CPU vs GPU Serving]] 📊
**What it covers**: When to use CPU vs GPU for model serving

**Tradeoff analysis**:

| Dimension | CPU Serving | GPU Serving |
|-----------|-------------|-------------|
| **Latency (single)** | 100-300ms | 10-50ms |
| **Throughput** | 100 QPS/instance | 1000+ QPS/instance (with batching) |
| **Cost** | $50-100/month | $200-400/month |
| **Cost per inference** | Higher (low throughput) | Lower (high throughput) |
| **When to use** | Small models, low QPS | Large models, high QPS, latency-critical |

**Decision matrix**:
- **QPS < 100**: CPU (GPU underutilized)
- **QPS > 1000**: GPU (amortize cost)
- **Latency SLA < 50ms**: GPU (CPU too slow)
- **Model size > 1GB**: GPU (faster for large models)

**Staff insight**: Most teams over-invest in GPU serving. CPU is sufficient for 70% of models.

---

### 2. [[batching-strategies|Batching Strategies]] 🔥
**What it covers**: How to batch requests for efficient inference

**Why batching matters**:
- Single inference: GPU utilization ~5-10% (underutilized!)
- Batched inference (batch=32): GPU utilization ~60-70%
- Batched inference (batch=128): GPU utilization ~80-90%

**Three batching approaches**:

**1. Static batching**:
- Wait for N requests, then run inference
- Tradeoff: High throughput, high latency (waiting time)

**2. Dynamic batching**:
- Wait up to T milliseconds for requests to accumulate
- Batch whatever arrived within window
- Tradeoff: Balanced latency and throughput

**3. Continuous batching (for auto-regressive models)**:
- Add new requests to in-flight batch between token generations
- Reduces latency for generative models
- Example: vLLM, TensorRT-LLM

**Latency impact**:
```
No batching: p50 = 20ms, p99 = 30ms, throughput = 50 QPS
Dynamic batching (max_batch=32, timeout=10ms):
  p50 = 25ms (+25%), p99 = 40ms (+33%), throughput = 800 QPS (16x!)
```

**Staff insight**: Batching is the #1 optimization for GPU serving. Without it, you're wasting 90% of GPU capacity.

---

### 3. [[latency-optimization|Latency Optimization & Breakdown]] 🔥
**What it covers**: How to analyze and optimize end-to-end latency

**Latency breakdown** (typical recommendation system):

```
Total p99 latency: 150ms
├─ Network (client → server): 10ms
├─ Feature fetch: 50ms
│   ├─ Redis lookup (user features): 20ms
│   ├─ DynamoDB lookup (item features): 25ms
│   └─ Request-time computation: 5ms
├─ Model inference: 40ms
│   ├─ Batching wait time: 10ms
│   ├─ GPU compute: 25ms
│   └─ Post-processing: 5ms
├─ Response serialization: 5ms
└─ Network (server → client): 10ms
```

**Key insight**: **Feature fetch is often the bottleneck** (not model inference!)

**Optimization strategies**:

**1. Reduce feature fetch latency** (biggest impact):
- Cache hot features (user profiles, popular items)
- Precompute features in background
- Use faster storage (Redis instead of DB)
- Parallelize lookups (fetch user + item features concurrently)

**2. Reduce inference latency**:
- Model optimization (quantization, pruning, distillation)
- GPU serving (4-5x faster than CPU)
- Batching (amortize per-request overhead)

**3. Reduce network latency**:
- Co-locate serving with feature store (same AZ)
- Use faster serialization (Protobuf instead of JSON)
- Response compression

---

### 4. [[caching-strategies|Caching Strategies]] ⚡
**What it covers**: How and what to cache in serving pipelines

**Three caching layers**:

**1. Feature cache** (Redis):
- Cache precomputed features (user profiles, item embeddings)
- TTL: Minutes to hours (depending on freshness needs)
- Hit rate: 80-95% (high for popular users/items)
- Latency: 1-5ms (vs 20-50ms database query)

**2. Prediction cache**:
- Cache predictions for (user, context) pairs
- Example: Homepage recommendations for logged-in user
- TTL: Minutes (predictions go stale quickly)
- Hit rate: 30-60% (varies by traffic pattern)
- Latency: 1-5ms (bypass inference entirely)

**3. Model artifact cache** (local disk):
- Cache model weights on serving instance
- Loaded at startup, kept in memory
- No network fetch per request
- Latency: 0ms (in-memory)

**Invalidation strategies**:
- **TTL-based**: Expire after N seconds (simple, may serve stale)
- **Event-driven**: Invalidate on data update (complex, ensures freshness)
- **Versioned**: Include version in cache key (safe, higher miss rate)

**Staff insight**: Caching is critical for latency, but cache invalidation is hard. Start with TTL-based, add event-driven for critical features.

---

### 5. [[multi-model-serving|Multi-Model Serving & Multi-Tenancy]] 🎯
**What it covers**: How to serve many models efficiently on shared infrastructure

**Challenges**:
- 100+ models in production
- Different model sizes, latencies, QPS
- Teams want isolation (one model's load shouldn't affect others)
- But shared infrastructure is more efficient (better utilization)

**Architecture patterns**:

**Pattern 1: Dedicated instances per model**
- Each model gets own serving instances
- Pros: Full isolation, simple
- Cons: Low utilization (many models have low QPS), expensive

**Pattern 2: Multi-model serving (shared instances)**
- One serving cluster serves all models
- Models loaded on demand, LRU eviction
- Pros: High utilization, cost-efficient
- Cons: Resource contention, cold start latency

**Pattern 3: Tiered serving**
- Critical models: Dedicated high-performance instances
- Standard models: Shared instances
- Experimental models: Best-effort instances
- Pros: Balance isolation and efficiency
- Cons: Operational complexity

**Resource isolation mechanisms**:
- **CPU quotas**: Limit CPU usage per model
- **GPU MPS** (Multi-Process Service): Share GPU across models
- **Request queueing**: Per-model queues with fairness
- **SLO enforcement**: Auto-scale or shed load if SLO violated

---

### 6. [[tail-latency-mitigation|Tail Latency Mitigation]] 🎯
**What it covers**: How to improve p99/p999 latency (not just average)

**Why tail latency matters**:
- Users experience tail latency (1% of requests = millions of users)
- Tail latency often 5-10x higher than median
- Example: p50 = 30ms, p99 = 200ms (7x higher!)

**Sources of tail latency**:
1. **Queueing delays**: Burst traffic → requests wait in queue
2. **Garbage collection**: JVM/Python GC pauses (50-200ms)
3. **Resource contention**: Multiple models competing for GPU
4. **Cold cache**: Cache miss → slow database query
5. **Network variability**: Cross-AZ latency spikes
6. **Batching delays**: Waiting for batch to fill

**Mitigation strategies**:

**1. Hedged requests** (duplicate and race):
```python
# Send request to 2 replicas, use first response
response = await asyncio.wait(
    [replica1.predict(request), replica2.predict(request)],
    return_when=asyncio.FIRST_COMPLETED
)
```
- Pros: Cuts tail latency in half (p99 → p99.5)
- Cons: 2x cost (sending duplicate requests)

**2. Adaptive timeouts**:
```python
# Cancel slow request, fallback to simpler model
try:
    response = await asyncio.wait_for(
        model.predict(request),
        timeout=p95_latency * 1.5  # 1.5x p95
    )
except asyncio.TimeoutError:
    response = fallback_model.predict(request)  # Faster, less accurate
```

**3. Separate queues for latency-sensitive requests**:
- Priority queue: p99 SLA < 100ms (premium users)
- Standard queue: p99 SLA < 500ms (regular users)

**4. Proactive garbage collection**:
- GC between requests (not during request)
- Use generational GC tuning

---

### 7. [[graceful-degradation|Graceful Degradation & Fallbacks]] 🔥
**What it covers**: How to handle failures without returning errors

**Failure modes in serving**:
1. Model server down/overloaded
2. Feature store timeout
3. Model inference timeout (slow batch)
4. Dependency service failure (user DB, item catalog)

**Degradation strategies**:

**Level 1: Cached predictions**
```python
try:
    features = feature_store.get(user_id)
    prediction = model.predict(features)
except Exception:
    # Fallback: Serve cached prediction (stale but available)
    prediction = cache.get(f"pred:{user_id}")
```

**Level 2: Simpler model**
```python
try:
    prediction = complex_model.predict(features)  # 100ms, 0.80 AUC
except Exception:
    # Fallback: Simple model (logistic regression, 10ms, 0.70 AUC)
    prediction = simple_model.predict(features)
```

**Level 3: Heuristic (non-ML)**
```python
try:
    prediction = model.predict(features)
except Exception:
    # Fallback: Popularity-based ranking (no ML)
    prediction = popularity_ranker.rank(items)
```

**Level 4: Static content**
```python
try:
    prediction = model.predict(features)
except Exception:
    # Last resort: Return editorial picks (curated list)
    prediction = editorial_recommendations
```

**Staff insight**: Cascading fallbacks ensure high availability. Each level trades accuracy for reliability.

---

## How Serving Connects to Other Components

### Serving ↔ [[../03-features/README|Features]]
**Connection**: Online feature computation must be fast (<50ms) to meet serving latency SLAs; feature fetch often the bottleneck

**Key dependency**: Feature caching critical for latency; feature freshness affects prediction quality

**Example**: At Company X, feature fetch took 60ms (60% of total latency). Added Redis caching with 5min TTL, reduced to 5ms. Total latency dropped from 100ms to 45ms, improving user engagement 2%.

### Serving ↔ [[../04-training/README|Training]]
**Connection**: Serving deploys models produced by training; serving SLAs constrain model complexity

**Key dependency**: Model versioning and deployment orchestration; model size affects serving cost and latency

**Example**: Training team produced 500MB model. Serving couldn't deploy within 100ms latency SLA. Model compression to 50MB enabled deployment, acceptable accuracy tradeoff (98% → 97%).

### Serving → [[../08-experimentation/README|Experimentation]]
**Connection**: A/B tests route traffic to different model versions at serving time

**Key dependency**: Assignment must be consistent and low-latency (<1ms); logging for metric computation

**Example**: Serving layer routes 10% traffic to model v2, 90% to model v1. Assignment based on user_id hash for consistency. Adds <1ms latency overhead.

### Serving → [[../10-reliability/README|Reliability]]
**Connection**: Serving SLOs (latency, availability, error rate) define system reliability

**Key dependency**: Monitoring, alerting, incident response for production serving

**Example**: Serving SLO: p99 latency <100ms, 99.9% availability. Automated alerting on SLO violations. When feature store degraded, graceful fallback to cached predictions maintained 99.95% availability.

---

## Interview Preparation

### High-Frequency Questions

1. **"How do you decide whether to use CPU or GPU for model serving?"**
   - See: [[cpu-vs-gpu-serving|CPU vs GPU Serving]]
   - Key: QPS, latency SLA, model size, cost analysis

2. **"Your model serving p99 latency is 500ms. How do you reduce it to 100ms?"**
   - See: [[latency-optimization|Latency Optimization]]
   - Key: Latency breakdown, identify bottleneck (feature fetch vs inference)

3. **"How does batching work in model serving, and what are the tradeoffs?"**
   - See: [[batching-strategies|Batching Strategies]]
   - Key: Dynamic batching, latency vs throughput, timeout tuning

4. **"How do you handle a model server failure without returning errors to users?"**
   - See: [[graceful-degradation|Graceful Degradation]]
   - Key: Cascading fallbacks (cached → simpler model → heuristic)

5. **"How do you serve 100 models efficiently on shared infrastructure?"**
   - See: [[multi-model-serving|Multi-Model Serving]]
   - Key: Multi-tenancy, resource isolation, tiered serving

### What Makes a Staff-Level Answer

**Senior (L5)** - Component thinking:
- "We use TensorFlow Serving with GPUs"
- "We cache predictions in Redis"
- "We batch requests for efficiency"
- Focuses on: tool selection, basic optimization

**Staff (L6)** - Systems thinking:
- **Quantifies tradeoffs**: "CPU $50/mo vs GPU $200/mo. GPU is 4x faster (25ms vs 100ms) and 10x throughput (1000 QPS vs 100 QPS). Break-even at 500 QPS. Below that, CPU cheaper per inference."
- **Breaks down latency**: "Total p99: 150ms. Breakdown: feature fetch 60ms (bottleneck), inference 40ms, network 25ms. Optimized feature fetch with Redis caching (60ms → 5ms), dropped total to 95ms."
- **Discusses failure modes**: "Feature store timeout (happens 0.1% of requests): fallback to cached features (5min stale). Model server down: fallback to simpler logistic regression (10ms, 0.70 AUC vs 40ms, 0.80 AUC). Ensures 99.9% availability."
- **Shows cost awareness**: "GPU serving: 10K QPS, 4 GPU instances @ $200/mo = $800/mo. CPU serving would need 40 instances @ $50/mo = $2000/mo. GPU is 60% cheaper at this QPS."
- **Connects to UX**: "100ms latency increase → 1% CTR drop at Company X. Revenue impact: 1% of $10M/month = $100K/month lost. Worth investing $20K/month to optimize latency."

**Principal (L7)** - Organizational thinking:
- **Centralized vs decentralized serving**: "40 ML teams. Option A: Each team owns serving (40 teams × 1.5 eng = 60 eng, $14M/year). Option B: Centralized platform (15 eng, $3.5M/year) serving all teams. Savings: $10.5M/year. Tradeoff: platform becomes bottleneck (2-week lead time for changes vs instant). Solution at Company X: hybrid model with self-service deployment + 5 embedded platform engineers ($5M/year, 1-day lead time)."
- **Build vs buy**: "Need serving platform for 50 models. Options: (1) Build in-house: $2M year 1 (15 eng) + $1.5M/year maintenance = $9.5M/5yr. (2) AWS SageMaker: $1M/year = $5M/5yr. (3) Seldon/KServe on K8s: $500K setup + $800K/year = $4.5M/5yr. For most companies: use SageMaker until 100+ models or need deep customization (latency <10ms, specialized hardware)."
- **Organizational structure**: "Serving platform team: 10 core eng ($2.5M/yr) + 3 SRE ($750K/yr) + 5 embedded eng ($1.25M/yr) = $4.5M/yr. Serves 40 product teams. ROI: saves $10M/yr in duplicate work. Only worthwhile at 20+ teams—below that, let teams own their serving with shared libraries."
- **When NOT to build**: "Most companies don't need custom serving platforms. Managed solutions (SageMaker, Vertex AI, Modal) cost $500K-$1M/year and handle 90% of use cases. Build custom only if: (1) >100 models in production, (2) Latency requirements <10ms (managed platforms 20-50ms), (3) Need specialized hardware (custom ASICs). Otherwise: use managed, focus ML engineers on models not infrastructure."
- **Multi-year evolution**: "Year 0-1: Use cloud managed serving (<20 models). Year 1-2: Build lightweight platform when patterns emerge (20-50 models, 5 eng). Year 2-5: Full platform with multi-tenancy, self-service (50-200 models, 15 eng). Mistake: Company Y built platform at 5 models, unused for 18 months, $3M wasted. Should have used managed until 20+ models."

---

## Common Anti-Patterns

### Interview Anti-Pattern Examples

❌ **Signals Junior/Mid-level thinking**:
- "We'll use GPU serving for better performance" (without QPS/cost analysis)
- "Cache predictions to reduce latency" (without discussing invalidation, TTL, hit rate)
- "Batch requests for efficiency" (without latency-throughput tradeoff analysis)

✅ **Signals Staff-level thinking (L6)**:
- "CPU vs GPU: Break-even at 500 QPS. We're at 200 QPS, so CPU is 60% cheaper ($50/mo vs $200/mo). If we hit 1K QPS, GPU becomes cost-effective and provides 4x lower latency (25ms vs 100ms)."
- "Feature fetch is 60ms bottleneck (60% of total latency). Added Redis caching: 90% hit rate, 5ms cached vs 60ms uncached. Total latency dropped from 100ms to 45ms. TTL 5min balances freshness vs hit rate."
- "Dynamic batching: wait 10ms for batch to accumulate. Trade 10ms added latency (p50: 20ms → 30ms) for 16× throughput (50 QPS → 800 QPS). GPU utilization: 10% → 70%."

✅ **Signals Principal-level thinking (L7)**:
- "Before building serving platform: 50 models across 20 teams. Options: (1) Each team owns serving: $14M/year (60 eng). (2) Centralized platform: $3.5M/year (15 eng). Saves $10.5M/year but 2-week lead time kills velocity. Hybrid: self-service + embedded eng for $5M/year, 1-day lead time. Best of both."
- "Build vs buy: AWS SageMaker costs $1M/year for 50 models. Building in-house costs $9.5M/5yr (15 eng platform team). Use SageMaker unless >100 models or need <10ms latency (SageMaker is 20-50ms). Most companies should buy."
- "Serving platform ROI: Costs $4.5M/year (15 eng). Serves 40 teams. Saves $10M/year vs decentralized. Break-even at 20 teams. Below 20 teams, platform costs more than it saves—use shared libraries instead."
- "When NOT to build: Managed serving (SageMaker, Vertex AI) handles 90% of companies. Build custom only if: >100 models, <10ms latency requirements, or specialized hardware. Otherwise waste $5-10M building commodity infrastructure."

---

### ❌ GPU Serving for Low-QPS Models

**Bad**: Using GPU for model with 10 QPS
**Impact**: 95% GPU idle, wasting $150/month

**Fix**: Use CPU serving (<100 QPS), GPU for high-QPS models

### ❌ No Batching on GPU

**Bad**: Running inference on single request (batch=1)
**Impact**: 90% GPU underutilized

**Fix**: Dynamic batching (10-50ms timeout, batch up to 32-128)

### ❌ Ignoring Feature Fetch Latency

**Bad**: Optimizing model from 40ms to 35ms, ignoring 60ms feature fetch
**Impact**: 5ms improvement (12% of total), missing bigger opportunity

**Fix**: Profile end-to-end, optimize bottleneck (often feature fetch)

### ❌ No Graceful Degradation

**Bad**: Returning errors when model server is down
**Impact**: 100% error rate during outage

**Fix**: Cascading fallbacks (cached → simpler model → heuristic)

---

## Key Takeaways

1. **p99 latency matters more than average**: Tail latency determines UX
2. **Feature fetch is often the bottleneck**: Not model inference!
3. **Batching is critical for GPU utilization**: 90% waste without batching
4. **CPU vs GPU depends on QPS and latency SLA**: CPU sufficient for <100 QPS
5. **Caching reduces latency dramatically**: 50ms → 5ms for cached features
6. **Graceful degradation ensures high availability**: Cascading fallbacks prevent errors

**Staff-level principle**: Serving is where ML meets production at scale. Optimize the whole system, not just model inference—feature fetch is usually the bottleneck. p99 latency matters more than average because tail latency determines user experience. Graceful degradation (cached → simpler model → heuristic) ensures reliability beats perfect accuracy.

**Principal-level principle**: Most companies should NOT build custom serving platforms. Use managed solutions (SageMaker, Vertex AI, Modal) until you have 100+ models or extreme requirements (<10ms latency, custom hardware). The best serving platform is the one you don't build. At organizational scale, serving is a resource allocation problem: centralized platform (lower cost, slower iteration) vs decentralized (higher cost, faster iteration). For growth-stage companies, velocity beats cost optimization. Break-even for building platform: 20+ teams. Below that, platforms cost more than they save.

---

**Study Path**:
1. Start with [[latency-optimization|Latency Optimization]] (foundational skill)
2. Study [[cpu-vs-gpu-serving|CPU vs GPU]] (common decision, high-frequency)
3. Read [[batching-strategies|Batching]] (critical for GPU efficiency)
4. Review [[caching-strategies|Caching]] (latency reduction)
5. Understand [[graceful-degradation|Graceful Degradation]] (reliability)

← [[../00-index|Index]]
