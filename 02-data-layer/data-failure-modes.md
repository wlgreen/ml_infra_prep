# Common Data Failure Modes
## What Breaks in Production 🔥

**Reality**: Data pipelines fail. Upstream API changes, schema drifts, data quality drops. Staff engineers design for graceful degradation, not perfection.

---

## Failure Mode 1: Upstream Data Unavailable

**Scenario**: Feature depends on external API. API goes down.

**Impact**: Features missing → model can't predict

**Mitigation**:
1. **Caching**: Serve stale data (5 minutes old) instead of failing
2. **Fallback**: Use default values or simplified features
3. **Circuit breaker**: Stop calling failed API, auto-retry after cooldown

**Example**:
```python
def get_user_features(user_id):
    try:
        return api.get_features(user_id, timeout=100ms)
    except Timeout:
        # Fallback to cached features
        return cache.get(user_id, default=DEFAULT_FEATURES)
```

---

## Failure Mode 2: Data Quality Degradation

**Scenario**: Upstream data becomes 90% nulls (logging bug)

**Impact**: Features computed on bad data → model degrades

**Mitigation**:
1. **Validation checks**: Alert if >10% nulls
2. **Quarantine bad data**: Don't write to feature store
3. **Rollback**: Use previous day's features

**Example**:
```python
def validate_data_quality(data):
    null_rate = data.isnull().mean()
    if null_rate > 0.10:
        alert("Data quality issue: {:.1%} nulls".format(null_rate))
        raise DataQualityError("Too many nulls")
    return data
```

---

## Failure Mode 3: Schema Drift

**Scenario**: Upstream changes field type (int → string)

**Impact**: Pipeline crashes, no features written

**Mitigation**:
1. **Schema validation**: Check expected types before processing
2. **Graceful degradation**: Skip invalid records, log warnings
3. **Alerts**: Notify when schema mismatches

---

## Failure Mode 4: Data Delay

**Scenario**: Upstream batch job delayed 3 hours

**Impact**: Features are stale, model uses old data

**Mitigation**:
1. **Staleness monitoring**: Alert if data >1 hour old
2. **Fallback**: Use previous successful run
3. **SLA with upstream**: Contractual latency guarantees

---

## Failure Mode 5: Duplicate Data

**Scenario**: Streaming pipeline reprocesses events (crash + restart)

**Impact**: Features double-counted (e.g., user clicked 5 items → counted as 10)

**Mitigation**:
1. **Deduplication**: Track event IDs, skip duplicates
2. **Idempotent processing**: Reprocessing same event → same result
3. **Windowed aggregation**: Deduplicate within time window

---

## Graceful Degradation Principles

**1. Fail gracefully, not catastrophically**
- Missing feature → use default, don't crash

**2. Degrade quality, not availability**
- Stale features better than no features

**3. Monitor and alert**
- Detect degradation early
- Alert if fallback used >5% of requests

**4. Automatic recovery**
- Circuit breakers auto-retry
- Pipelines auto-resume after transient failures

---

## Key Takeaways

1. **Assume upstream fails**: Cache, fallback, circuit breakers
2. **Validate data quality**: Check nulls, schema, distributions
3. **Monitor staleness**: Alert if data too old
4. **Deduplicate**: Track event IDs in streaming pipelines
5. **Degrade gracefully**: Serve stale/default features rather than failing

**Staff-level principle**: Production data pipelines fail regularly. Design for graceful degradation and automatic recovery, not perfection.
