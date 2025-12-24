# Benchmarking & Performance
## Understanding Real Performance

**Why this matters for Staff+ interviews**: Benchmarks lie. A model that runs in 5ms in your test script takes 50ms in production. GPU shows 80% utilization but delivers 20% of theoretical performance. Staff engineers understand why benchmarks mislead and how to measure what actually matters.

**Staff-level perspective**: Benchmarking is about measuring production-relevant metrics (p99 latency under load, cost per query, MFU) not vanity metrics (single-request latency, GPU %, theoretical FLOPs). Staff engineers load test with realistic traffic, measure tail latency, and quantify cost-performance tradeoffs.

**Principal-level perspective**: At organizational scale, performance standards affect every team. Do we mandate p99 <100ms across all services (consistent UX, may over-invest) or let teams decide based on use case (flexibility, inconsistent UX)? At Company X with 50 services, standardized SLO framework (p99 <100ms for user-facing, <500ms for batch) enabled capacity planning and cost optimization across org. Saved $2M/year by rightsizing infrastructure. Key decision: centralized performance standards vs decentralized.

**What interviewers test**: Can you distinguish vanity metrics from actionable performance insights? Do you know why FLOPs ≠ latency, GPU utilization % ≠ efficiency, and offline benchmarks ≠ production performance?

---

## Core Topics

### 1. [[offline-vs-online-benchmarking|Offline vs Online Benchmarking]] ⚡
**Why critical**: Offline benchmarks miss real-world effects
- Synthetic workloads vs production traffic patterns
- Cold start vs warm cache effects
- Single-request vs concurrent load
- When offline benchmarks predict production

### 2. [[load-testing|Load Testing Strategies]] 🔥
**Why critical**: Performance under load ≠ single-request performance
- Ramp-up, sustained load, spike testing
- Finding system breaking points
- p50 vs p99 latency divergence under load
- Capacity planning from load tests

### 3. [[gpu-utilization-metrics|GPU Utilization Metrics]] 🎯
**Why critical**: GPU utilization % is misleading
- MFU (Model FLOPs Utilization) vs HFU (Hardware FLOPs Utilization)
- Memory bandwidth vs compute bottlenecks
- Why 80% GPU utilization might be 20% efficiency
- Measuring actual compute efficiency

### 4. [[cost-performance-tradeoffs|Cost-Performance Trade-offs]] ⚡
**Why critical**: Optimization without cost context is meaningless
- Cost per query vs latency frontiers
- Model size vs inference cost
- GPU vs CPU for different workloads
- When to optimize for cost vs latency

### 5. [[microbenchmark-pitfalls|Why Microbenchmarks Mislead]] 🔥
**Why critical**: Isolated benchmarks miss system effects
- Missing I/O, network, serialization overhead
- Caching effects (warm vs cold)
- Batch size sensitivity
- Benchmark gaming

---

## Interview Anti-Patterns

❌ **Signals junior/mid-level thinking**:
- "Our model runs in 5ms" (single request, warm cache)
- "GPU is at 90% utilization" (doesn't measure actual compute efficiency)
- "We tested with synthetic data and got great results"
- "Latency is 10ms on average" (ignores p99)

✅ **Signals Staff+ thinking**:
- "Single-request latency is 5ms, but p99 under 1000 QPS load is 45ms due to queueing"
- "GPU shows 90% utilization but MFU is 35%—we're memory bandwidth bound"
- "Offline benchmark shows 10ms but production is 50ms due to feature fetch + serialization overhead"
- "p50 latency is 10ms, p99 is 80ms, we need to investigate tail latency"

---

## Common Failure Modes 🔥

1. **Microbenchmark optimism**: Offline benchmark shows 5ms, production is 50ms (missing system overhead)
2. **Vanity GPU metrics**: 95% GPU utilization but 15% MFU (memory bound, not compute bound)
3. **Average latency focus**: p50 is 20ms but p99 is 500ms (tail latency kills UX)
4. **Single-request testing**: Works great for 1 QPS, falls apart at 100 QPS (queueing, resource contention)
5. **Synthetic workload**: Benchmarked with uniform distribution, production has skewed traffic

---

## What Distinguishes Levels

**Senior (L5)**:
- Runs benchmarks, measures latency and throughput
- Knows to check p99, not just average
- Can profile code to find bottlenecks

**Staff (L6)**:
- Distinguishes offline vs online performance
- Measures MFU/HFU, not just GPU %
- Analyzes cost-performance trade-offs quantitatively
- Load tests to find breaking points
- Understands why benchmarks mislead (system effects, caching)

**Principal (L7)**:
- Sets performance benchmarking standards across teams (consistent methodology)
- Designs capacity planning frameworks for org-wide resource allocation
- Identifies when to optimize vs when "good enough" (diminishing returns, opportunity cost)
- Connects performance to business metrics (latency → revenue, cost → margin)
- **Example**: "Standardized SLO framework across 50 services at Company X: p99 <100ms (user-facing), <500ms (batch). Enabled capacity planning, rightsizing. Saved $2M/year. Tradeoff: some teams over-invested (social feeds could tolerate 200ms), some under-invested initially (checkout needed <50ms). Revised to tiered SLOs after 6 months."

---

## How Benchmarking Connects to Other Components

### Benchmarking → [[../06-serving/README|Serving]]
**Connection**: Load testing determines serving capacity and cost

**Example**: Load test showed breaking point at 8K QPS (p99 jumped from 80ms to 500ms). Autoscaling threshold set at 6K QPS (25% safety margin).

### Benchmarking → [[../04-training/README|Training]]
**Connection**: GPU utilization metrics (MFU) guide training infrastructure optimization

**Example**: MFU improved from 35% to 60% by fixing data loading bottleneck, cutting training time from 24h to 14h, saving $50K/month in GPU costs.

### Benchmarking → [[../10-reliability/README|Reliability]]
**Connection**: Performance benchmarks inform SLO definitions

**Example**: p99 latency baseline (80ms) + 20% buffer = p99 SLO of 96ms. Alerts trigger at 90ms (early warning).

---

## Key Takeaways

1. **FLOPs ≠ latency**: Theoretical compute doesn't account for memory bandwidth, I/O, overhead
2. **GPU % ≠ efficiency**: High utilization might be memory-bound; measure MFU
3. **Offline ≠ online**: Microbenchmarks miss system effects; load test with realistic traffic
4. **Average ≠ p99**: Tail latency determines user experience
5. **Cost context matters**: 2× speedup isn't worth 10× cost increase

**Staff-level principle**: Benchmarking is about measuring what matters for production (p99 latency under load, cost per query, actual compute efficiency), not what's easy to measure (single-request latency, GPU %, FLOPs).

**Principal-level principle**: Performance standards at organizational scale require balancing consistency (standardized SLOs enable capacity planning, cost optimization) vs flexibility (different use cases have different requirements). Centralized standards work when most services have similar needs. Tiered standards (user-facing <100ms, batch <500ms) balance both. Key: connect performance metrics to business impact (latency → engagement → revenue). Optimization without business context wastes engineering time.
