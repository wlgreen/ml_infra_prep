# CPU vs GPU Serving Trade-offs

**The decision**: GPU is 10× faster but also 10× more expensive. When is it worth it?

**Cost analysis example**:

| Config | Latency | Cost/hour | Max QPS | Cost per 1M queries |
|---|---|---|---|---|
| CPU (32 cores) | 50ms | $20 | 640 | $8.70 |
| GPU (T4) | 10ms | $50 | 4000 | $3.47 |
| GPU (A100) | 5ms | $200 | 8000 | $6.94 |

**When GPU wins**:
- High QPS (>500) → amortize GPU cost over many queries
- Large models (>100M params) → CPU too slow
- Latency critical (<20ms SLA) → GPU required

**When CPU wins**:
- Low QPS (<100) → GPU idle most of time
- Small models (<10M params) → CPU fast enough
- Cost critical → CPU 2-3× cheaper per query at low QPS

**Break-even point**: ~500 QPS for typical models

**Hybrid approach**:
- CPU for low-priority requests
- GPU for latency-sensitive requests
- Route based on SLA requirements

**Staff-level principle**: GPU optimization is a cost-performance trade-off. Always compute cost per query at expected QPS, not cost per hour.
