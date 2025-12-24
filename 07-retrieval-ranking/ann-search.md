# ANN Search Systems
## Approximate Nearest Neighbor at Scale ⚡🔥

**The problem**: Finding exact k-nearest neighbors in 10B vectors takes seconds. Users need results in <20ms.

**The solution**: Approximate nearest neighbor (ANN) search—trade perfect recall for speed. Get 95% recall in 10ms instead of 100% recall in 2000ms.

---

## Why Exact Search Doesn't Scale

**Brute force k-NN**:
```
For each query vector:
  For each of 10B database vectors:
    Compute distance
  Sort by distance
  Return top k

Time complexity: O(n·d) where n=10B, d=dimension
Latency: ~5 seconds for 10B vectors (512-dim)
```

**Infeasible for production** (need <50ms)

---

## ANN Algorithms

### 1. HNSW (Hierarchical Navigable Small World)

**How it works**: Multi-layer graph, navigate from coarse to fine

**Pros**:
- Excellent recall-latency trade-off
- Fast queries (<10ms for millions of vectors)
- Good for high-dimensional data (512-2048 dims)

**Cons**:
- High memory usage (stores full vectors + graph)
- Slow index building (hours for billions of vectors)
- Updates are expensive

**Use when**: Read-heavy workload, can afford memory, quality critical

### 2. IVF (Inverted File Index)

**How it works**: Cluster vectors, search only nearby clusters

**Pros**:
- Memory efficient (can use product quantization)
- Fast index building
- Supports updates

**Cons**:
- Lower recall than HNSW at same latency
- Requires tuning (number of clusters, probes)

**Use when**: Write-heavy workload, memory constrained, large scale

### 3. Product Quantization (PQ)

**How it works**: Compress vectors to reduce memory/compute

**Pros**:
- 10-100× memory reduction
- Faster distance computation
- Combine with IVF or HNSW

**Cons**:
- Accuracy loss from compression
- Requires training on representative data

**Use when**: Billions of vectors, memory is bottleneck

---

## Recall-Latency Trade-offs

**Example: HNSW on 100M vectors**

| Config | Recall@100 | p99 Latency | Memory | QPS |
|---|---|---|---|---|
| M=16, efSearch=50 | 92% | 8ms | 50GB | 500 |
| M=32, efSearch=100 | 97% | 15ms | 80GB | 300 |
| M=64, efSearch=200 | 99% | 35ms | 150GB | 150 |

**Decision framework**:
- If latency SLA is 20ms → Use M=32, efSearch=100 (97% recall)
- If recall must be >98% → Use M=64 or add more hardware

---

## GPU vs CPU for ANN

**CPU ANN**: HNSW, IVF-PQ (libraries: FAISS, ScaNN, Annoy)
- Lower cost per query
- Higher latency (10-50ms)

**GPU ANN**: Batched brute force or GPU-optimized indexes
- Higher throughput (100× more QPS)
- Lower latency for batched queries (1-5ms per batch)
- Higher cost (GPU expensive)

**When to use GPU**:
- High query volume (>1000 QPS)
- Can batch queries (50-100 per batch)
- Latency critical (<10ms p99)

---

## Index Building and Updating

**Index building**:
- HNSW: 5-10 hours for 1B vectors (single machine)
- IVF: 1-2 hours for 1B vectors

**Update strategies**:
- **Rebuild nightly**: Simplest, handles all changes
- **Incremental updates**: Add new vectors online (HNSW expensive, IVF cheap)
- **Hybrid**: Incremental updates + weekly rebuilds

**Cold start problem**: New items take 24 hours to appear in index (rebuild frequency)

**Solution**: Dual index (prod index + delta index for new items)

---

## Key Takeaways

1. **HNSW for quality**: Best recall-latency, use when accuracy matters
2. **IVF for scale**: Better for billions of vectors, memory-constrained
3. **GPU for throughput**: 100× QPS improvement, worth cost for high-traffic systems
4. **Index freshness**: Trade-off between rebuild cost and item freshness
5. **Tune for your SLA**: Recall-latency is configurable, match to business needs

**Staff-level principle**: ANN algorithm choice depends on scale (millions vs billions), latency SLA, memory budget, and update frequency. No one-size-fits-all.
