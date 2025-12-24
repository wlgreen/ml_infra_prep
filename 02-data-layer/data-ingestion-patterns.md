# Data Ingestion Patterns & Time Semantics
## When Data Arrives Matters

**Core insight**: ML systems depend on *when* data is available, not just *what* data exists. A feature computed at 2pm with data up to 1pm is different from the same feature computed at 2pm with data up to 2pm.

---

## Ingestion Patterns

### 1. Batch Ingestion
**Pattern**: Periodic bulk loads (hourly, daily)
**Use case**: Historical data, data warehouse dumps
**Latency**: Hours to days
**Pros**: Simple, cheap, high throughput
**Cons**: Stale data, can't handle real-time

### 2. Streaming Ingestion
**Pattern**: Continuous event stream (Kafka, Kinesis)
**Use case**: Real-time features, user events
**Latency**: Seconds to minutes
**Pros**: Fresh data, low latency
**Cons**: Complex, expensive, harder to debug

### 3. Hybrid (Lambda Architecture)
**Pattern**: Batch for historical, streaming for recent
**Use case**: Features need both historical aggregates and real-time updates
**Example**: User purchase history (batch) + current session clicks (streaming)

---

## Time Semantics

### Event Time vs Processing Time

**Event time**: When event actually occurred
**Processing time**: When system processes event

**Example**:
```
User clicks ad at 2:00pm (event time)
Click logged to Kafka at 2:01pm (ingestion time)
Feature pipeline processes at 2:05pm (processing time)
```

**Problem**: 5-minute lag means features are stale

---

## Key Takeaways

1. **Time semantics matter**: Event time ≠ processing time
2. **Batch for history, streaming for real-time**: Hybrid architecture common
3. **Latency budget**: Know your SLA (seconds, minutes, hours)
4. **Monitor lag**: Track processing time - event time
5. **Watermarks**: Handle out-of-order events in streaming

**Staff-level principle**: Choose ingestion pattern based on latency SLA and data volume, not what's trendy. Batch is fine if you don't need real-time.
