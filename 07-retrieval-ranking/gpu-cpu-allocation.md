# GPU vs CPU Allocation Across Stages
## Optimizing Compute for Retrieval/Ranking 🎯

**The trade-off**: GPUs are 10-100× faster but also 10× more expensive than CPUs. Where do you use them?

**Staff-level insight**: Use GPUs where they provide 10× speedup (retrieval ANN, embedding generation). Use CPUs where speedup is <3× (ranking with small models, business logic).

---

## GPU vs CPU Characteristics

| Characteristic | GPU | CPU |
|---|---|---|
| Throughput | 10-100× higher (parallel) | Lower (sequential) |
| Latency (single request) | Similar or worse | Better (no batching delay) |
| Cost per query (batched) | Lower | Higher |
| Cost per query (unbatched) | Much higher | Lower |
| Memory | Limited (16-80GB) | Abundant (100s of GB) |
| Best for | Batched inference, matrix ops | Single-request, logic-heavy |

---

## Stage-by-Stage Allocation

### Stage 1: Retrieval (Candidate Generation)

**GPU use case**: Batched ANN search

**Why GPU helps**:
- ANN search is matrix multiplication-heavy
- Can batch 50-100 queries → 10× throughput improvement
- Latency: 5ms per batch (vs 50ms per query on CPU)

**When to use GPU for retrieval**:
- High query volume (>1000 QPS)
- Can batch queries (requires small batching delay, e.g., 10ms)
- Latency critical (<20ms p99)

**When to use CPU for retrieval**:
- Low query volume (<100 QPS)
- Cannot batch (real-time individual requests)
- Memory-constrained (large indexes don't fit on GPU)

**Example**:
```
Scenario: Search with 5000 QPS, 20ms latency budget

CPU HNSW:
  - Latency: 15ms per query
  - Requires: 100 CPU cores to handle 5000 QPS
  - Cost: $500/month

GPU HNSW (batched):
  - Latency: 5ms per batch of 50 queries
  - Requires: 2 GPUs (each handles 2500 QPS)
  - Cost: $800/month

Decision: GPU worth it (only 60% more cost for 3× latency improvement)
```

### Stage 2: Ranking

**GPU use case**: Deep neural network inference (transformers, large MLPs)

**CPU use case**: Shallow models (gradient boosting, small neural nets)

**Decision framework**:

| Model Size | Parameters | GPU Speedup | Recommendation |
|---|---|---|---|
| Small | <10M | 2-3× | Use CPU |
| Medium | 10M-100M | 5-10× | Use GPU if QPS high |
| Large | >100M | 10-50× | Use GPU |

**Example**:
```
Ranking 1000 candidates with transformer (100M params):
  - CPU: 200ms per query
  - GPU (batched 32): 30ms per batch = 1ms per query

GPU provides 200× speedup → Use GPU
```

**Example 2**:
```
Ranking 1000 candidates with GBDT (1M params):
  - CPU: 20ms per query
  - GPU: 8ms per query

GPU provides 2.5× speedup → Not worth GPU cost, use CPU
```

### Stage 3: Re-ranking / Business Logic

**Always use CPU**:
- Business logic (diversity, filtering) is not parallelizable
- Small compute (milliseconds)
- GPU overhead not worth it

---

## Batching Strategies

**Problem**: GPUs need batching for efficiency, but batching adds latency

**Trade-off**:
```
Batch size 1: 
  - No batching delay (0ms)
  - Low GPU utilization (10%)
  - High latency (50ms per request)

Batch size 32:
  - Batching delay (10ms to accumulate 32 requests)
  - High GPU utilization (80%)
  - Low per-request latency (5ms per request after batching)

Total latency: 10ms (batching) + 5ms (inference) = 15ms
```

**Dynamic batching**:
- Wait up to 10ms or until batch size 32, whichever comes first
- Handles variable QPS gracefully

**Example**:
```python
class DynamicBatcher:
    def __init__(self, max_batch_size=32, max_wait_ms=10):
        self.max_batch_size = max_batch_size
        self.max_wait_ms = max_wait_ms
        self.queue = []
    
    async def add_request(self, request):
        self.queue.append(request)
        
        # Trigger batch if full or timeout
        if len(self.queue) >= self.max_batch_size:
            return await self.process_batch()
        
        await asyncio.sleep(self.max_wait_ms / 1000)
        if self.queue:
            return await self.process_batch()
    
    async def process_batch(self):
        batch = self.queue[:self.max_batch_size]
        self.queue = self.queue[self.max_batch_size:]
        return gpu_inference(batch)
```

---

## Cost Analysis

**Example: Recommendation system, 10K QPS**

| Stage | Compute | Cost/month | Latency | Notes |
|---|---|---|---|---|
| Retrieval | 4× GPU (A10) | $2000 | 5ms | Batched ANN, worth it |
| Ranking | 20× CPU (32 vCPU) | $3000 | 30ms | GBDT model, GPU not worth it |
| Re-ranking | Same CPUs | $0 | 5ms | Shared with ranking |
| **Total** | **$5000** | **40ms** | Cost-effective |

**Alternative (all GPU)**:

| Stage | Compute | Cost/month | Latency | Notes |
|---|---|---|---|---|
| Retrieval | 4× GPU (A10) | $2000 | 5ms | Same as above |
| Ranking | 4× GPU (A10) | $2000 | 10ms | Faster but not needed |
| Re-ranking | 2× CPU | $300 | 5ms | Can't GPU accelerate |
| **Total** | **$4300** | **20ms** | 20ms improvement not worth complexity |

---

## Hybrid Architectures

**Pattern**: GPU for batch-heavy stages, CPU for single-request stages

**Example: Two-tier serving**

```
High-priority requests (latency-sensitive):
  → CPU-only pipeline (15ms, no batching delay)

Normal requests (throughput-optimized):
  → GPU pipeline (5ms + 10ms batching delay = 15ms)

Result: Same total latency, but GPU handles 10× more throughput for normal requests
```

---

## Key Takeaways

1. **GPU for retrieval if high QPS**: ANN benefits greatly from GPU acceleration
2. **GPU for ranking if large models**: Transformers need GPUs, GBDT doesn't
3. **CPU for business logic**: Re-ranking is not GPU-friendly
4. **Batching is essential**: GPUs are inefficient without batching
5. **Cost-performance analysis**: GPU is 10× faster but also 10× more expensive—only worth it if speedup justifies cost

**Staff-level principle**: GPU allocation is a cost-performance optimization problem. Use GPUs where they provide 10× speedup (e.g., retrieval, large model ranking). Use CPUs elsewhere (small models, business logic). Always measure actual speedup, not theoretical.
