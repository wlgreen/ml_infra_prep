# Multi-Stage Funnel Architecture
## Progressive Filtering for Scale ⚡

**Core insight**: You can't run a 1B parameter transformer on 10B items in 100ms. Solution: Filter progressively with increasingly expensive models.

---

## The Funnel Pattern

**Typical 3-stage funnel for recommendations**:

```
Stage 1: RETRIEVAL (Candidate Generation)
  Input: User query/context
  Candidates considered: 10 billion items
  Method: ANN search on embeddings
  Complexity: O(log n) per query
  Output: 1000-10000 candidates
  Latency: 10-20ms
  Cost: $0.0001 per query

Stage 2: RANKING (Scoring)
  Input: 1000 candidates from Stage 1
  Method: Neural network (100M params, cross-features)
  Complexity: O(k) where k=1000
  Output: Scores for all candidates
  Latency: 30-50ms
  Cost: $0.001 per query

Stage 3: RE-RANKING (Business Logic)
  Input: Top 100 from Stage 2
  Method: Business rules (diversity, freshness, safety)
  Complexity: O(k) where k=100
  Output: Final 10-20 items to show user
  Latency: 5-10ms
  Cost: negligible
```

**Total latency**: 45-80ms (within typical 100ms SLA)
**Total cost**: ~$0.0011 per query

---

## Latency Budgets

**Example: Search system with 100ms p99 SLA**

| Stage | Budget | Actual p50 | Actual p99 | Headroom |
|---|---|---|---|---|
| Feature fetch | 20ms | 10ms | 25ms | -5ms ⚠️ |
| Retrieval (ANN) | 25ms | 15ms | 30ms | -5ms ⚠️ |
| Ranking | 40ms | 25ms | 50ms | -10ms ⚠️ |
| Re-ranking | 10ms | 3ms | 8ms | +2ms ✓ |
| Response assembly | 5ms | 2ms | 5ms | 0ms ✓ |
| **Total** | **100ms** | **55ms** | **118ms** | **-18ms ⚠️** |

**Problem**: p99 is 118ms, exceeds 100ms SLA

**Solutions**:
1. Optimize retrieval (reduce index size, use GPU)
2. Reduce ranking candidates (1000 → 500)
3. Parallelize feature fetch + retrieval
4. Add caching layer

---

## Recall vs Precision Trade-offs

### Stage 1: Maximize Recall

**Goal**: Don't miss relevant items (retrieval failures can't be fixed downstream)

**Metric**: Recall@k = (relevant items in top k) / (total relevant items)

**Example**:
```
True relevant items for query: 50
Retrieval returns 1000 candidates, contains 40 relevant items

Recall@1000 = 40/50 = 80%
```

**Why recall matters**: If retrieval recall is 80%, ranking precision can never exceed 80%

**Typical targets**:
- Recall@1000: 85-95% (catch most relevant items)
- Recall@100: 50-70% (acceptable to miss some)

### Stage 2: Maximize Precision

**Goal**: Rank the retrieved candidates correctly

**Metric**: NDCG@k, Precision@k, MRR

**Example**:
```
Ranking input: 1000 candidates (40 relevant from retrieval)
Ranking output: Top 10 items, 8 are relevant

Precision@10 = 8/10 = 80%
```

---

## When to Add Stages

### 2-Stage Funnel
**When**: Small corpus (<10M items), simple ranking

```
Stage 1: Retrieval (10M → 1K candidates)
Stage 2: Ranking (1K → top 10)
```

**Pros**: Simpler, lower latency
**Cons**: Ranking stage must be fast (can't use complex model)

### 3-Stage Funnel (Most Common)
**When**: Medium-large corpus (10M-10B items), complex ranking

```
Stage 1: Retrieval (10B → 10K candidates)
Stage 2: Ranking (10K → 100)
Stage 3: Re-ranking (100 → 10)
```

**Pros**: Can use expensive model in Stage 2 (only runs on 10K items)
**Cons**: More complexity, additional latency

### 4-Stage Funnel
**When**: Massive corpus (>10B items), very complex ranking

```
Stage 1: Coarse retrieval (100B → 100K)
Stage 2: Fine retrieval (100K → 5K)
Stage 3: Ranking (5K → 50)
Stage 4: Re-ranking (50 → 10)
```

**Pros**: Can handle billions of items with complex models
**Cons**: Latency accumulation, more failure points

---

## Interview Deep-Dive

**Q: "Design a recommendation system for a video platform with 100M videos. Users should see 20 recommendations in <100ms."**

**Strong answer**:
> "I'd use a 3-stage funnel:
>
> **Stage 1: Candidate Retrieval (100M → 2K candidates, 20ms budget)**
> - Use 3-4 retrieval sources in parallel:
>   - User history-based (collaborative filtering): retrieve 500 similar videos
>   - Content-based (ANN on video embeddings): retrieve 500 similar to recently watched
>   - Trending/popular: retrieve top 500 in user's categories
>   - Social signals: retrieve 500 from followed creators
> - Total: ~2000 candidates (with deduplication)
> - Method: HNSW indexes on GPU, pre-computed user vectors
> - Latency: 15-20ms per retrieval source (run in parallel)
>
> **Stage 2: Neural Ranking (2K → 100 candidates, 50ms budget)**
> - Two-tower model: user tower (user features) + video tower (video features)
> - Compute relevance scores for all 2K candidates
> - Features: watch history, engagement patterns, video metadata, freshness
> - Output: Top 100 scored candidates
> - Infrastructure: CPU-based inference with batching (batch size 32)
> - Latency: 40-50ms
>
> **Stage 3: Re-ranking & Filtering (100 → 20 final, 15ms budget)**
> - Business logic:
>   - Diversity (no more than 2 from same creator)
>   - Freshness (bias toward recent uploads for active users)
>   - Safety (filter out flagged content)
>   - Exploitation-exploration (10% randomization)
> - Output: Final 20 videos
> - Latency: 10-15ms
>
> **Total latency**: 20 + 50 + 15 = 85ms (within 100ms SLA)
>
> **Monitoring**:
> - Stage 1 recall@2000 (are we retrieving relevant videos?)
> - Stage 2 NDCG@100 (is ranker ordering correctly?)
> - Stage 3 diversity metrics, CTR, watch time
> - End-to-end latency p50/p99"

---

## Key Takeaways

1. **Progressive filtering**: Each stage filters aggressively to reduce next stage's work
2. **Latency budgets**: Allocate latency per stage, monitor p99 not just p50
3. **Recall in retrieval**: Retrieval failures propagate; can't rank items you didn't retrieve
4. **Precision in ranking**: Ranking optimizes order, not coverage
5. **3 stages is typical**: Retrieval (fast, simple) → Ranking (slower, complex) → Re-ranking (business logic)

**Staff-level principle**: The number of stages and the latency budget per stage emerge from: corpus size, latency SLA, and model complexity. It's an optimization problem, not a recipe.
