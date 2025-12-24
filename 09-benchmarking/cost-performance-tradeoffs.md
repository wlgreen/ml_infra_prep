# Cost-Performance Trade-offs
## Optimizing What Actually Matters ⚡

**The question**: Is 2× faster inference worth 10× higher cost?

**The answer**: Depends on business context. If latency drives revenue (ads, recommendations), yes. If latency doesn't matter (batch jobs), no.

---

## Cost per Query Analysis

**Example: Recommendation system**

| Configuration | Latency (p99) | Cost/hour | QPS | Cost per 1M queries |
|---|---|---|---|---|
| CPU (32 cores) | 50ms | $20 | 640 | $8.70 |
| GPU (T4) | 20ms | $50 | 2000 | $6.94 |
| GPU (A100) | 10ms | $200 | 5000 | $11.11 |

**Decision framework**:
- If latency SLA is 100ms: Use CPU ($8.70 per 1M queries)
- If latency SLA is 30ms: Use GPU T4 ($6.94 per 1M queries, cheaper AND faster)
- If latency SLA is 15ms: Use GPU A100 ($11.11 per 1M queries, only option)

---

## Model Size vs Inference Cost

**Bigger model ≠ better value**

**Example: Text classification**

| Model | Params | Accuracy | Latency | Cost/1M queries |
|---|---|---|---|---|
| DistilBERT | 66M | 92% | 10ms | $5 |
| BERT-base | 110M | 94% | 18ms | $9 |
| BERT-large | 340M | 95% | 45ms | $25 |

**ROI analysis**:
- DistilBERT → BERT-base: +2% accuracy for +$4 cost (80% cost increase)
- BERT-base → BERT-large: +1% accuracy for +$16 cost (180% cost increase)

**Decision**: Diminishing returns. Use BERT-base unless +1% accuracy is worth $16/1M queries.

---

## GPU vs CPU Cost-Performance Frontiers

**When GPU wins** (batched inference, large models):
- Throughput: 10-100× higher
- Cost per query: Lower (amortized over high QPS)
- Latency: Lower (for same model)

**When CPU wins** (small models, low QPS):
- Flexibility: Easier to scale up/down
- Cost for low volume: Cheaper at <100 QPS
- Simpler operations: GPU overhead not worth it

**Break-even point**: ~500-1000 QPS (depends on model size)

---

## When to Optimize for Cost vs Latency

**Optimize for latency** (revenue-sensitive):
- Ads (every 10ms latency → 1% revenue drop)
- Recommendations (latency affects engagement)
- Real-time bidding (late bid = lost auction)

**Optimize for cost** (batch workloads):
- Offline analytics
- Model training (can run longer)
- Batch predictions (no user waiting)

**Balance both** (most production systems):
- Set latency SLA, then minimize cost subject to SLA

---

## Key Takeaways

1. **Cost per query, not cost per hour**: High QPS amortizes expensive GPUs
2. **Bigger model ≠ better value**: Diminishing returns on accuracy vs cost
3. **Context matters**: Revenue-sensitive systems tolerate higher cost for lower latency
4. **Break-even analysis**: GPU worth it at ~500+ QPS for most workloads
5. **Measure both**: Track cost per query AND latency jointly

**Staff-level principle**: Performance optimization without cost context is meaningless. Always quantify: "Is X% latency reduction worth Y% cost increase for our use case?"
