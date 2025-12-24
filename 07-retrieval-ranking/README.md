# Retrieval & Ranking
## Multi-Stage Funnel Architecture

**Why this matters for Staff+ interviews**: Retrieval and ranking systems power search, recommendations, ads—the highest-value ML systems at most companies. Staff engineers understand the multi-stage funnel trade-off: retrieve 1000 candidates quickly (high recall, simple model), then rank top 100 precisely (high precision, complex model).

**Staff-level perspective**: Retrieval/ranking is about designing multi-stage funnels that balance recall, precision, latency, and cost. Stage 1 (retrieval) focuses on recall with simple models. Stage 2 (ranking) focuses on precision with complex models. Stage 3 (re-ranking) adds business logic, diversity, safety.

**Principal-level perspective**: At organizational scale, candidate generation becomes a shared platform problem. Do we build centralized candidate generation service (5-person team, $1M/year, serves 10 product teams) or let each team own retrieval (30 engineers duplicating work, $7M/year)? At Company X, shared candidate generation service saved $4M/year by amortizing ANN index costs across teams. Key decision: when retrieval patterns are similar across use cases (search, recommendations, ads all need user→item similarity), build shared service. When patterns diverge, let teams own their retrieval.

**What interviewers test**: Can you design a system that retrieves candidates from billions of items in <50ms, then ranks them accurately?

---

## Core Mental Model: The Funnel

```
Candidate Pool (billions)
    ↓
Stage 1: Retrieval (recall-focused, simple, fast)
    → 1000-10000 candidates in ~20ms
    ↓
Stage 2: Ranking (precision-focused, complex, slower)
    → Top 100 ranked in ~50ms
    ↓
Stage 3: Re-ranking (business logic, diversity, safety)
    → Final 10-20 shown to user in ~10ms
```

**Why multiple stages**:
- Can't run complex model on billions of items (too slow)
- Can't use simple model for final ranking (too inaccurate)
- Solution: Progressively filter and refine

---

## Core Topics

### 1. [[multi-stage-funnel|Multi-Stage Funnel Architecture]] 🔥
**Why critical**: Single-stage systems don't scale; need staged retrieval+ranking
- Recall vs precision trade-offs across stages
- Latency budgets per stage
- When to add more stages (3-stage vs 4-stage funnels)
- Candidate generation strategies

### 2. [[ann-search|ANN Search Systems]] 🔥
**Why critical**: Exact nearest neighbor search is O(n); need approximate methods
- HNSW, IVF, Product Quantization, ScaNN
- Recall-latency trade-offs
- Index building and updating
- GPU vs CPU for ANN

### 3. [[candidate-generation-vs-ranking|Candidate Generation vs Ranking]] ⚡
**Why critical**: Retrieval failures can't be fixed by better ranking
- Retrieval: maximize recall (don't miss relevant items)
- Ranking: maximize precision (order correctly)
- Coverage analysis (are you retrieving the right candidates?)
- Two-tower models vs cross-attention models

### 4. [[gpu-cpu-allocation|GPU vs CPU Allocation Across Stages]] 🎯
**Why critical**: GPUs are expensive; use them where they matter
- Which stages benefit from GPU acceleration
- Batching strategies for GPU utilization
- Cost-latency trade-offs
- Hybrid architectures

### 5. [[negative-sampling|Negative Sampling & Training Data]] ⚡
**Why critical**: Training data for ranking is highly imbalanced
- Positive vs negative examples (1:1000 ratio)
- Hard negative mining
- In-batch negatives
- Bias from sampling strategy

---

## Interview Anti-Patterns

❌ **Signals junior/mid-level thinking**:
- "Build a single model that ranks all candidates"
- "Use collaborative filtering for recommendations"
- "Compute embeddings for all items at query time"
- "Return top-k results sorted by score"

✅ **Signals Staff+ thinking**:
- "Multi-stage funnel: ANN retrieval (1000 candidates, 20ms) → neural ranker (top 100, 50ms) → business logic (final 10, 5ms)"
- "Retrieval uses HNSW on GPU for <20ms p99, index rebuilt daily"
- "Ranking uses cross-attention transformer on CPU (batching 32 requests)"
- "Monitor retrieval recall@1000 separately from ranking NDCG@10"

---

## Common Failure Modes 🔥

1. **Retrieval bottleneck**: Ranker is amazing but retrieval misses relevant items (recall@1000 = 60%)
2. **Latency explosion**: Complex ranker takes 500ms, destroys user experience
3. **Index staleness**: New items take 24 hours to appear in search (poor freshness)
4. **Cold start**: New users/items have no embeddings, fall back to random results
5. **Popularity bias**: Retrieval only surfaces popular items, long-tail items invisible

---

## What Distinguishes Levels

**Senior (L5)**:
- Knows standard retrieval methods (TF-IDF, collaborative filtering, embedding similarity)
- Can implement k-nearest neighbors search
- Understands ranking metrics (NDCG, MRR, precision@k)

**Staff (L6)**:
- Designs multi-stage funnels with latency budgets per stage
- Chooses appropriate ANN algorithms (HNSW vs IVF) based on scale/latency
- Allocates compute (GPU vs CPU) based on cost-performance analysis
- Monitors retrieval recall independently from ranking precision
- Handles cold start and long-tail coverage

**Principal (L7)**:
- Designs retrieval/ranking platform serving multiple use cases (search, recommendations, ads)
- Decides: centralized candidate generation vs decentralized (shared ANN index vs per-team)
- Optimizes index update frequency vs freshness vs cost (real-time index $500K/year vs daily $50K/year)
- Sets standards for negative sampling and training data quality across teams
- **Example**: "At Company X with 10 product teams (search, recommendations, ads), all needed user→item retrieval. Built shared candidate generation service (5 eng, $1M/year): centralized ANN index, common embedding space. Saved $4M/year vs each team building own retrieval. Tradeoff: teams lost flexibility (must use common embeddings), gained velocity (no infra burden)."

---

## How Retrieval & Ranking Connects to Other Components

### Retrieval & Ranking → [[../06-serving/README|Serving]]
**Connection**: Multi-stage funnel maps to serving infrastructure with different latency budgets per stage

**Example**: Stage 1 (ANN) on GPU: 20ms budget. Stage 2 (ranking) on CPU with batching: 50ms budget. Total: 70ms within 100ms SLA.

### Retrieval & Ranking → [[../04-training/README|Training]]
**Connection**: Training data quality (negative sampling strategy) determines ranker effectiveness

**Example**: Hard negative mining improved ranking NDCG from 0.65 to 0.72, but required 2× more training data and 3× training time.

### Retrieval & Ranking → [[../03-features/README|Features]]
**Connection**: Feature freshness affects retrieval quality; stale user embeddings degrade recall

**Example**: User embedding staleness (24h vs 1h) reduced retrieval recall@1000 from 0.85 to 0.75.

---

## Key Takeaways

1. **Multi-stage funnel**: Retrieve fast (high recall), rank slow (high precision)
2. **ANN is critical**: Can't do exact search at scale; HNSW and IVF are workhorses
3. **Retrieval recall matters**: If retrieval misses relevant items, ranking can't fix it
4. **GPU allocation**: Use GPUs for retrieval (batch ANN) or early-stage ranking, not final ranking
5. **Negative sampling**: Training data quality determines ranker effectiveness

**Staff-level principle**: Retrieval/ranking is an optimization problem with constraints (latency SLA, compute budget, recall/precision targets). The architecture emerges from these constraints, not from picking the fanciest ML model.

**Principal-level principle**: At scale, candidate generation becomes a platform decision. Centralized candidate generation service makes sense when retrieval patterns are similar across use cases (search, recommendations, ads all need similarity search). Saves millions by sharing ANN index costs. Decentralize when patterns diverge or teams need flexibility. Balance: cost savings (shared infrastructure) vs velocity (team autonomy).
