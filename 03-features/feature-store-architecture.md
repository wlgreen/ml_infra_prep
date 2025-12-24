# Feature Store Architecture
## Solving the Feature Problem

**What it solves**:
- Training-serving skew (same features both places)
- Feature reuse (don't recompute user_age 10 times)
- Point-in-time correctness (no future leakage)

---

## Core Components

### 1. Offline Store (Training)
- **Storage**: Data warehouse (BigQuery, Snowflake, S3+Parquet)
- **Access pattern**: Batch reads (millions of rows)
- **Latency**: Seconds to minutes
- **Use**: Generate training data

### 2. Online Store (Serving)
- **Storage**: Key-value DB (Redis, DynamoDB, Cassandra)
- **Access pattern**: Point lookups by key (user_id → features)
- **Latency**: <10ms p99
- **Use**: Real-time inference

### 3. Feature Computation Pipeline
- **Batch**: Spark/Airflow for historical features
- **Streaming**: Flink/Kafka for real-time features
- **Writes to**: Both offline and online stores

---

## Data Flow

```
Raw Data (events, logs)
    ↓
Feature Computation (Spark batch + Flink streaming)
    ↓
    ├─→ Offline Store (training)
    └─→ Online Store (serving)
```

**Key property**: Same computation writes to both stores → training-serving parity

---

## Feature Retrieval

**Training**:
```python
# Point-in-time correct features
features = feature_store.get_historical_features(
    entity_df=pd.DataFrame({"user_id": [1, 2, 3], "timestamp": [...]}),
    features=["user_age", "user_avg_rating"]
)
# Returns features as they were at each timestamp
```

**Serving**:
```python
# Latest features
features = feature_store.get_online_features(
    entity_key={"user_id": 123},
    features=["user_age", "user_avg_rating"]
)
# Returns current features from Redis (<10ms)
```

---

## Key Patterns

**1. Materialize frequently-used features**
- Precompute and cache popular features
- Serve from cache instead of computing on-demand

**2. Feature versioning**
- Schema changes tracked
- Models can request specific feature version

**3. Feature freshness SLAs**
- Guarantee features are <5 minutes stale
- Monitor and alert on staleness

---

## When to Build

**Don't build if**:
- Single model
- <5 features
- Prototype stage

**Build if**:
- 5+ models sharing features
- Training-serving skew issues
- Feature reuse across teams

---

## Key Takeaways

1. **Dual storage**: Offline for training (warehouse), online for serving (key-value)
2. **Single computation**: Same pipeline writes to both stores
3. **Point-in-time retrieval**: Training gets features as of timestamp, not latest
4. **Latency SLA**: Online store must serve <10ms
5. **Build when mature**: 5+ models, not prototype

**Staff-level principle**: Feature store is infrastructure for production-scale ML. Build after patterns emerge (5+ models), not before.
