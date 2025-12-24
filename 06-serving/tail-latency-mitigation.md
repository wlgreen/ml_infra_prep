# Tail Latency Mitigation

**The problem**: p50 latency is 20ms. p99 latency is 200ms. 1% of users have terrible experience.

**Why p99 matters**: At 100 QPS, 1% of requests = 100 requests/sec with bad latency → user-facing issue.

**Causes of tail latency**:

**1. Queueing**: Requests pile up under load
**2. Garbage collection**: Pause all threads (JVM, Python GC)
**3. Cold cache**: First request to a model (cache miss)
**4. Stragglers**: One slow backend call delays entire request
**5. Resource contention**: CPU/memory spikes from other processes

**Mitigation strategies**:

**1. Hedged requests**:
```python
# Send request to 2 servers in parallel
# Use whichever responds first
response = await asyncio.first([
    server1.predict(request),
    server2.predict(request)
])
```

**Downside**: 2× compute cost

**2. Request deadlines**:
```python
try:
    return model.predict(request, timeout=100ms)
except Timeout:
    return fallback_prediction  # Simple heuristic
```

**Benefit**: Fail fast instead of waiting forever

**3. Load shedding**:
```python
if queue_depth > THRESHOLD:
    return 503  # Service Unavailable (reject new requests)
```

**Benefit**: Protect system from overload

**4. Adaptive timeouts**:
```python
# Timeout = p99 latency from last 1000 requests
timeout = percentile(recent_latencies, 99) * 1.5
```

**5. Request prioritization**:
```python
# High-priority requests skip queue
if request.priority == HIGH:
    queue.prepend(request)
else:
    queue.append(request)
```

**6. Reduce GC pauses**:
- Use smaller heap sizes
- Tune GC (G1GC, ZGC for low-pause)
- Avoid memory allocations in hot path

**Monitoring p99**:
```python
latencies = [10, 15, 20, ..., 180, 200, 250]  # Last 1000 requests

p50 = percentile(latencies, 50)  # 20ms
p99 = percentile(latencies, 99)  # 200ms

if p99 > SLA:
    alert("p99 latency exceeds SLA")
```

**Staff-level principle**: p99 latency determines user experience, not average. Monitor and optimize p99, not p50. Use hedged requests and timeouts to contain tail latency.
