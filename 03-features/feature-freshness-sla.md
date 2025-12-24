# Feature Freshness & SLAs
## How Stale Is Too Stale?

**The question**: User just clicked 5 items. Recommendation model uses user_recent_clicks feature. How fresh must it be?

**Answer**: Depends on use case. Real-time recommendation: <1 minute. Daily email: <24 hours.

---

## Freshness Requirements by Use Case

| Use Case | Freshness SLA | Rationale |
|---|---|---|
| Real-time recommendations | <30 seconds | User context changes fast |
| Fraud detection | <10 seconds | Must catch fraud in real-time |
| Ad targeting | <5 minutes | Acceptable lag |
| Daily email digest | <24 hours | Batch is fine |
| Model training | <1 week | Historical patterns stable |

---

## Measuring Freshness

**Feature timestamp**: When feature was computed
**Request timestamp**: When model makes prediction
**Staleness**: Request time - Feature time

**Example**:
```python
# Feature computed at 14:05:00
feature_timestamp = "2024-01-15T14:05:00"

# Prediction requested at 14:08:30
request_timestamp = "2024-01-15T14:08:30"

# Staleness: 3.5 minutes
staleness = request_timestamp - feature_timestamp
```

**Alert if**: staleness > SLA (e.g., >5 minutes)

---

## Freshness Strategies

### Strategy 1: Pre-Compute + Cache

**Pattern**: Batch job updates features periodically

**Freshness**: Job frequency (1 hour, 1 day)

**Pros**: Simple, cheap
**Cons**: Bounded by batch frequency

### Strategy 2: Streaming Pipeline

**Pattern**: Kafka/Flink updates features on every event

**Freshness**: Event latency + processing lag (seconds to minutes)

**Pros**: Fresh (seconds)
**Cons**: Complex, expensive

### Strategy 3: Request-Time Computation

**Pattern**: Compute feature when prediction requested

**Freshness**: Real-time (milliseconds)

**Pros**: Perfectly fresh
**Cons**: Adds latency, limited to simple features

---

## Monitoring Freshness

**Metrics to track**:
1. **p50/p99 staleness**: Distribution of feature age
2. **SLA violation rate**: % of requests with stale features
3. **Pipeline lag**: Time from event to feature update

**Example dashboard**:
```
Feature: user_recent_clicks
  p50 staleness: 2 minutes
  p99 staleness: 8 minutes ⚠️ (SLA: 5 minutes)
  SLA violation rate: 5%

Action: Investigate p99 lag, scale up streaming pipeline
```

---

## Handling Stale Features

**When features are stale**:
1. **Serve stale**: Better than no prediction
2. **Fallback to defaults**: Use average or prior value
3. **Skip prediction**: If staleness unacceptable (fraud detection)

**Example**:
```python
def get_features(user_id):
    features = feature_store.get(user_id)
    
    staleness = now() - features.timestamp
    
    if staleness > SLA:
        log_warning(f"Stale features: {staleness}s")
        
        if staleness > CRITICAL_THRESHOLD:
            # Too stale, use defaults
            return DEFAULT_FEATURES
    
    return features
```

---

## Key Takeaways

1. **SLA by use case**: Real-time = seconds, batch = hours
2. **Measure staleness**: Track p99, not just average
3. **Monitor violations**: Alert if >5% requests have stale features
4. **Graceful degradation**: Serve stale features rather than failing
5. **Cost-freshness trade-off**: Real-time pipelines are expensive

**Staff-level principle**: Freshness requirements drive architecture. Real-time SLA needs streaming pipeline; daily SLA can use batch. Don't over-engineer.
