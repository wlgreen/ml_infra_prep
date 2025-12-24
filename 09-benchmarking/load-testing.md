# Load Testing Strategies
## Finding Breaking Points ⚡🔥

**Why load test**: Your service works great at 10 QPS. At 100 QPS, p99 latency is 5× higher. At 200 QPS, it crashes. You need to know these thresholds before production does.

---

## Load Testing Patterns

### 1. Ramp-Up Test
**Goal**: Find when performance degrades

**Pattern**:
```
QPS:  10 → 50 → 100 → 200 → 500 → 1000
Time: 0  → 5m → 10m → 15m → 20m → 25m

Measure p50/p99 latency at each level
```

**What you learn**: System breaks at ~400 QPS (p99 > SLA)

### 2. Sustained Load Test
**Goal**: Find memory leaks, gradual degradation

**Pattern**:
```
QPS: 200 (constant)
Time: 6 hours

Measure latency, memory, CPU every minute
```

**What you learn**: Memory leak (OOM after 4 hours), or stable

### 3. Spike Test
**Goal**: Handle traffic surges (breaking news, viral content)

**Pattern**:
```
QPS: 100 → 1000 (instant) → 100
Time: 0   → 1m             → 10m

Measure recovery time, error rate during spike
```

**What you learn**: System recovers in 30s, or crashes

---

## Metrics to Track

**Latency**:
- p50, p95, p99, p999
- Why p99 matters more than average

**Throughput**:
- Successful requests per second
- Error rate (500s, timeouts)

**Resources**:
- CPU utilization
- Memory usage
- GPU utilization (if applicable)
- Network bandwidth

**Queue Depth**:
- Request queue length (queueing theory: latency = service_time + queue_wait)

---

## Finding the Breaking Point

**Capacity**: Maximum QPS before p99 exceeds SLA

**Example**:
```
SLA: p99 < 100ms

Load test results:
  100 QPS: p99 = 45ms ✓
  200 QPS: p99 = 75ms ✓
  300 QPS: p99 = 95ms ✓
  400 QPS: p99 = 150ms ✗ (exceeds SLA)

Capacity: ~350 QPS (with 20% safety margin → deploy for 280 QPS max)
```

---

## Key Takeaways

1. **Ramp-up to find capacity**: Gradually increase load until p99 exceeds SLA
2. **Sustained for stability**: Run at expected production QPS for hours to find leaks
3. **Spike for resilience**: Test recovery from 10× traffic surge
4. **Safety margin**: Deploy at 70-80% of measured capacity
5. **Monitor p99, not average**: Tail latency determines UX

**Staff-level principle**: Load testing reveals non-linear behavior (latency grows super-linearly with QPS due to queueing). Always load test before production.
