# Offline vs Online Paths
#mental-models #feature-engineering #training-serving-skew

← [[README|Mental Models]] | [[00-index|Index]]

---

## Why ML Systems Have Dual Paths

**Core insight**: Training and serving have fundamentally incompatible requirements, forcing a dual-pipeline architecture.

**The dichotomy**:
- **Training** needs: billions of historical examples, batch processing, reproducibility, GPU compute
- **Serving** needs: single real-time request, low latency, fresh data, always-on availability

**The challenge**: Features must be computed **identically** in both paths, but using **different infrastructure**.

**Staff-level marker**: Understanding that most ML production bugs come from **offline/online divergence**, not model quality.

---

## The Fundamental Asymmetry

| Dimension | Offline Path (Training) | Online Path (Serving) | Why They Differ |
|-----------|------------------------|----------------------|-----------------|
| **Latency** | Hours to days | 10-200ms p99 | Training can wait; users can't |
| **Throughput** | Billions of examples | 1 request at a time | Training processes full dataset; serving handles individual users |
| **Data freshness** | Historical (days/weeks old) | Real-time (seconds old) | Training needs stable datasets; serving needs current context |
| **Compute** | Batch (Spark, GPUs for hours) | Always-on (CPU/GPU per request) | Training can schedule; serving must be responsive 24/7 |
| **Failure tolerance** | Can retry, rerun | Must respond (degrade gracefully) | Training failures don't impact users; serving failures do |
| **Cost model** | Burstable (pay for hours) | Fixed (pay for capacity) | Training is periodic; serving is continuous |
| **Reproducibility** | Critical (must recreate) | Not required | Training must be debuggable; serving just needs to work |
| **Versioning** | Every run versioned | Latest only | Training builds artifacts; serving consumes them |

**Implication**: Can't use the same code/infrastructure for both paths → risk of divergence.

---

## Offline Path: Training Pipeline

### Data Flow

```
Raw Data Sources → Time-Windowed Extraction → Feature Computation → Training
       ↓                    ↓                        ↓                ↓
[Logs, DB dumps,     [Spark: Filter         [Feature Store:    [PyTorch/TF:
 Event streams,       events from           Batch compute      Distributed GPU
 S3 snapshots]        last 30 days]         all features]      training]
       ↓                    ↓                        ↓                ↓
  Immutable           Point-in-time          Offline feature   Model binary
  archives            dataset                table (parquet)   + metadata
```

### Key Characteristics

**1. Point-in-Time Correctness** ⚡

Training on data from 2024-01-15 must use feature values **as they existed on 2024-01-15**, not current values.

**Example**:
```sql
-- WRONG: Uses current values (data leakage)
SELECT user_id, current_click_count, label
FROM training_data
WHERE date = '2024-01-15'

-- CORRECT: Uses historical values (point-in-time)
SELECT user_id, click_count_as_of_date, label
FROM training_data
WHERE date = '2024-01-15'
  AND click_count_as_of_date = (
    SELECT COUNT(*) FROM clicks
    WHERE user_id = training_data.user_id
      AND click_timestamp <= '2024-01-15'  -- Historical cutoff
  )
```

**Why this matters**: Using current values → model sees future information → overestimates performance → fails in production.

**2. Batch Processing at Scale**

Processes billions of examples efficiently:

```python
# Offline: Process entire dataset in parallel
def compute_offline_features(date_range):
    # Read entire event history
    events = spark.read.parquet("s3://events/").filter(
        (col("timestamp") >= date_range.start) &
        (col("timestamp") <= date_range.end)
    )

    # Aggregate per user (distributed across 1000s of machines)
    features = events.groupBy("user_id").agg(
        count("*").alias("event_count"),
        countDistinct("item_id").alias("unique_items"),
        avg("price").alias("avg_price"),
        # 100+ more features...
    )

    # Write to feature store
    features.write.parquet(f"s3://features/{date_range}/")
    # Takes 2-4 hours for 10B events → acceptable for training
```

**3. Reproducibility and Versioning**

Every training run must be reproducible:

```python
training_metadata = {
    "model_id": "model_v123",
    "training_data": {
        "events_table": "s3://events/2024-01-01-to-2024-01-30/",
        "features_table": "s3://features/v2/2024-01-01-to-2024-01-30/",
        "labels_table": "s3://labels/2024-01-01-to-2024-01-30/",
        "date_range": ["2024-01-01", "2024-01-30"],
    },
    "feature_version": "v2.3.1",
    "code_commit": "abc123def",
    "hyperparameters": {...},
}
```

Given this metadata → can recreate exact training run months later.

**4. Historical Data Access**

Training needs full history for patterns:

- Seasonality (weekly, monthly patterns)
- Long-term user behavior
- Rare events (need many months to see enough examples)
- Negative examples (items user didn't click)

**Example**: Training a recommendation model:
- Need 30-90 days of data (10B+ events)
- Can't train on just today's data (too sparse, not representative)

---

## Online Path: Serving Pipeline

### Data Flow

```
User Request → Feature Fetch → Model Inference → Response
      ↓             ↓                ↓              ↓
[API call,    [Feature Store:  [Model Server:  [JSON response
 user_id,      Online lookup    Loaded model    < 100ms p99]
 context]      from cache/DB]   GPU/CPU batch]
      ↓             ↓                ↓              ↓
  Realtime     Fresh features   Prediction      Logged for
  context      (< 50ms)         (< 80ms)        feedback loop
```

### Key Characteristics

**1. Latency-Critical Feature Computation** ⚡

Must compute features in milliseconds, not hours:

```python
# Online: Compute features for single user in real-time
def compute_online_features(user_id, request_context):
    # Precomputed features (from cache)
    user_profile = redis.get(f"user:{user_id}:profile")  # 5ms
    # Contains: lifetime_clicks, signup_date, last_active, etc.
    # Computed offline, synced to Redis hourly

    # Real-time features (from request context)
    current_time = request_context.timestamp
    time_since_last_active = current_time - user_profile.last_active

    # Aggregated features (from fast lookup)
    clicks_last_7d = redis.get(f"user:{user_id}:clicks_7d")  # 5ms
    # Updated by streaming pipeline (Flink) on every click event

    return {
        "lifetime_clicks": user_profile.lifetime_clicks,  # Offline computed
        "time_since_last_active": time_since_last_active,  # Online computed
        "clicks_last_7d": clicks_last_7d,  # Streaming computed
    }
    # Total latency: ~15ms (vs 2 hours offline)
```

**2. Fresh Data Access**

Serving needs latest user actions:

- User just clicked item A → should influence next recommendation
- User just added to cart → need fresh cart state
- Current time of day, day of week → changes every request

**Example**:
```python
# User clicked "running shoes" 10 seconds ago
# Offline feature: clicks_last_7d = 42 (computed 3 hours ago, stale)
# Online feature: clicks_last_7d = 43 (includes the recent click)
```

**Tradeoff**: Freshness vs consistency
- Fresh features → better UX
- But if training used stale features → training-serving skew

**3. Always-On Availability**

Serving infrastructure runs 24/7:

- Can't schedule downtime for maintenance
- Must handle traffic spikes (10x at peak)
- Graceful degradation if dependencies fail

**Example failure handling**:
```python
def serve_request(user_id):
    try:
        features = feature_store.get(user_id)  # 50ms
    except FeatureStoreTimeout:
        # Fallback: Use default features (stale but available)
        features = get_default_features(user_id)
        log.warn(f"Feature store timeout, using defaults for {user_id}")

    try:
        prediction = model.predict(features)  # 80ms
    except ModelInferenceError:
        # Fallback: Use heuristic (e.g., popularity-based)
        prediction = fallback_recommender(user_id)
        log.error(f"Model inference failed, using fallback for {user_id}")

    return prediction
```

**4. Single-Request Processing**

Unlike training (batch of 10M), serving handles one user:

- Can't amortize costs across users
- Each request pays full latency cost
- Can't use batch-optimized operations (e.g., full table scans)

---

## The Central Challenge: Maintaining Parity

### Training-Serving Skew 🔥

**Definition**: When feature computation differs between offline (training) and online (serving), causing model performance degradation.

**Why it happens**:
1. Different code for offline vs online feature computation
2. Different data sources (batch tables vs realtime streams)
3. Different timing (point-in-time vs fresh)
4. Different infrastructure (Spark vs Redis)

**Example: Classic skew bug**:

**Offline (training)**:
```sql
-- Computes clicks_last_7d from batch table
SELECT user_id,
       COUNT(*) as clicks_last_7d
FROM click_events
WHERE timestamp >= CURRENT_DATE - INTERVAL 7 DAY
  AND timestamp < CURRENT_DATE  -- Exactly 7 days
GROUP BY user_id
```

**Online (serving)**:
```python
# Computes clicks_last_7d from streaming counter
def get_clicks_last_7d(user_id):
    return redis.get(f"user:{user_id}:clicks_7d")
    # Updated by Flink: Increments on click, decrements after 7 days
```

**The skew**:
- Offline: Counts clicks where `timestamp < CURRENT_DATE` (excludes today)
- Online: Counts clicks in rolling 7-day window (includes today)
- Result: Online sees ~14% higher values (extra day) → model underperforms

**Impact**:
- Offline AUC: 0.75 (good)
- Online CTR: -5% (bad!)
- Root cause: Model trained on 7-day window, but served 8-day window

**How to prevent** (see [[../03-features/point-in-time-correctness|detailed note]]):
1. **Shared code**: Same feature computation logic offline and online
2. **Feature store**: Ensures parity by design
3. **Shadow evaluation**: Compare offline vs online feature values
4. **Automated testing**: Assert feature parity in CI/CD

---

## Hybrid Patterns: Nearline Processing

**Problem**: Some features are too expensive to compute online, but need to be fresher than daily batch.

**Solution**: Nearline (streaming) pipelines that update features continuously.

### Example: Click count features

**Bad (too slow for online)**:
```python
# Online path: Query entire click history per request
def get_clicks_last_7d(user_id):
    return db.query(
        "SELECT COUNT(*) FROM clicks WHERE user_id = ? AND timestamp > NOW() - INTERVAL 7 DAY",
        user_id
    )
    # Takes 200ms (too slow for serving!)
```

**Bad (too stale for online)**:
```python
# Offline path: Compute daily in batch
# Airflow runs daily at 2am, computes from yesterday's data
clicks_last_7d = spark.sql("""
    SELECT user_id, COUNT(*) FROM clicks
    WHERE date = CURRENT_DATE - 1
    GROUP BY user_id
""")
# Result: Up to 26 hours stale (computed yesterday, used all day today)
```

**Good (nearline streaming)** ✅:
```python
# Flink: Update click counters in realtime
def process_click_event(event):
    user_id = event.user_id

    # Increment counter
    redis.incr(f"user:{user_id}:clicks_7d")

    # Schedule decrement after 7 days (using TTL or delayed message)
    redis.expire(f"user:{user_id}:click:{event.click_id}", 7 * 86400)

# Online serving: Fast lookup
def get_clicks_last_7d(user_id):
    return redis.get(f"user:{user_id}:clicks_7d")  # 5ms

# Offline training: Snapshot streaming state
clicks_last_7d_offline = spark.read.parquet("s3://streaming_snapshots/clicks_7d/")
```

**Tradeoffs**:
- **Pro**: Fresh (seconds of latency), fast to serve (5ms)
- **Pro**: Parity by design (both offline and online read same state)
- **Con**: Complex streaming infrastructure (Flink, Kafka)
- **Con**: Harder to debug than batch (stateful streaming is tricky)

**When to use**: Features that need:
- Freshness < 1 hour (can't wait for daily batch)
- Low latency at serving (can't compute from raw data)
- Examples: real-time counters, recent interactions, streaming aggregates

---

## Feature Computation Strategies

### Strategy 1: Offline-Only (Batch)

**When**: Feature is expensive, doesn't need freshness

**Example**: User's lifetime_click_count (doesn't change much day-to-day)

```python
# Computed offline (daily)
lifetime_clicks = spark.sql("SELECT user_id, COUNT(*) FROM all_clicks GROUP BY user_id")

# Served online (from cache)
def get_lifetime_clicks(user_id):
    return redis.get(f"user:{user_id}:lifetime_clicks")  # Populated by batch job
```

**Parity risk**: Low (same computation, just cached)
**Freshness**: Up to 24 hours stale

### Strategy 2: Online-Only (Request-Time)

**When**: Feature depends on request context, can't be precomputed

**Example**: time_since_last_click (depends on current_time)

```python
# Computed online
def get_time_since_last_click(user_id, current_time):
    last_click_time = redis.get(f"user:{user_id}:last_click_time")
    return current_time - last_click_time
```

**Parity risk**: Medium (training must replicate this logic)
**Freshness**: Real-time

**How to maintain parity**:
```python
# Shared function used by both offline and online
def compute_time_since_last_click(last_click_time, current_time):
    return current_time - last_click_time

# Offline training
training_data = spark.sql("""
    SELECT user_id,
           last_click_time,
           label_time as current_time  -- Point-in-time: label timestamp
    FROM training_labels
""").withColumn(
    "time_since_last_click",
    compute_time_since_last_click(col("last_click_time"), col("current_time"))
)

# Online serving
def serve(user_id, request_time):
    last_click_time = redis.get(f"user:{user_id}:last_click_time")
    time_since_last_click = compute_time_since_last_click(last_click_time, request_time)
    # Same function → parity guaranteed
```

### Strategy 3: Hybrid (Precomputed + Real-Time Adjustment)

**When**: Feature has both slow-changing and fast-changing components

**Example**: clicks_in_category (slow: historical counts, fast: today's clicks)

```python
# Offline: Precompute historical counts (up to yesterday)
historical_clicks = spark.sql("""
    SELECT user_id, category, COUNT(*) as click_count
    FROM clicks
    WHERE date < CURRENT_DATE
    GROUP BY user_id, category
""")
# Updated daily

# Streaming: Maintain today's counts
def process_click(event):
    redis.incr(f"user:{event.user_id}:category:{event.category}:today")

# Online: Combine historical + today
def get_clicks_in_category(user_id, category):
    historical = redis.get(f"user:{user_id}:category:{category}:historical")  # From batch
    today = redis.get(f"user:{user_id}:category:{category}:today")  # From stream
    return historical + today
```

**Parity**: Offline must use historical_only (point-in-time), online uses historical + today
**Handled by**: Training uses features as of yesterday (doesn't include today)

---

## Debugging Offline/Online Divergence

### Symptom: Offline metrics good, online metrics bad 🔥

**Offline eval**: AUC = 0.78, Precision@10 = 0.65
**Online A/B test**: CTR -3%, Revenue -5%

**Possible causes**:

1. **Feature skew**: Offline and online compute features differently
2. **Data distribution shift**: Training data not representative of live traffic
3. **Label leakage**: Training used future information
4. **Latency degradation**: Model too slow → users leave → selection bias

### Debugging Process

**Step 1: Shadow evaluation**

Run new model in shadow mode (don't serve, just log predictions):

```python
def serve(user_id):
    # Serve with old model (production)
    old_features = compute_features_online(user_id)
    old_prediction = old_model.predict(old_features)

    # Shadow: Evaluate new model (don't serve)
    new_prediction = new_model.predict(old_features)

    # Log both for offline analysis
    log_event({
        "user_id": user_id,
        "old_prediction": old_prediction,
        "new_prediction": new_prediction,
        "features": old_features,  # Log online features
    })

    return old_prediction  # Serve old model
```

**Analyze**:
- Compute offline metrics on shadow logged data
- Compare to offline eval metrics
- If shadow metrics match offline eval → model is fine, issue is elsewhere
- If shadow metrics differ → feature skew or data shift

**Step 2: Feature value comparison**

Compare offline vs online feature values:

```python
# For same (user_id, timestamp) in training data:
offline_features = training_data.filter(
    (col("user_id") == user_id) &
    (col("timestamp") == timestamp)
).select("features")

online_features = shadow_logs.filter(
    (col("user_id") == user_id) &
    (col("timestamp") == timestamp)
).select("features")

# Diff
feature_diff = offline_features.join(online_features, on=["user_id", "timestamp"])
for feature in feature_diff.columns:
    if feature_diff[f"{feature}_offline"] != feature_diff[f"{feature}_online"]:
        print(f"SKEW: {feature} differs by {pct_diff}%")
```

**Common findings**:
- `clicks_last_7d`: Offline uses 7 days, online uses 8 days (off-by-one)
- `time_of_day`: Offline uses UTC, online uses local time
- `is_weekend`: Offline uses event time, online uses request time

**Step 3: Fix and re-eval**

Fix feature computation, retrain, re-run shadow eval.

---

## Interview Application

### Question: "How do you prevent training-serving skew?"

#### Weak Answer (Senior-level)
"We'll use the same feature computation code for training and serving."

**What's missing**: No acknowledgment of offline/online constraints, no concrete strategy

#### Strong Answer (Staff-level)
"Training-serving skew comes from offline and online paths computing features differently, despite having different constraints:

**Offline (training)**:
- Needs point-in-time correctness (historical values)
- Can use batch processing (Spark, hours of compute)
- Processes billions of examples

**Online (serving)**:
- Needs fresh features (real-time values)
- Must be low latency (< 50ms)
- Processes one request at a time

**Strategy to maintain parity**:

1. **Feature store with dual computation**:
   - Shared feature definitions (single source of truth)
   - Offline path: Batch compute from historical data → Feature table
   - Online path: Streaming updates → Feature cache (Redis)
   - Both paths implement same logic, validated by feature store

2. **Hybrid approach**:
   - Precomputed features: Batch daily, cached for serving (e.g., lifetime_clicks)
   - Streaming features: Nearline Flink pipeline (e.g., clicks_last_7d)
   - Request-time features: Computed online (e.g., time_since_last_click)

3. **Validation**:
   - Shadow evaluation: Compare online vs offline feature values
   - Automated tests: Assert feature parity in CI/CD
   - Monitoring: Alert on feature distribution drift

4. **Point-in-time correctness**:
   - Offline uses features as of label time (not current time)
   - Online uses current features (but training expects this)

This ensures offline training and online serving use consistent feature values despite different infrastructure."

**Why this is Staff-level**:
- Acknowledges offline/online constraints explicitly
- Proposes concrete architecture (feature store, streaming, caching)
- Discusses validation and monitoring
- Shows understanding of point-in-time correctness

---

## Summary: Key Takeaways

1. **Dual paths are necessary**: Training and serving have incompatible requirements (batch vs realtime, historical vs fresh, reproducible vs always-on)
2. **Training-serving skew is the #1 production ML bug**: Features computed differently offline vs online → model fails
3. **Feature stores enforce parity**: Shared definitions, dual computation paths, validation
4. **Hybrid strategies**: Precomputed (batch), streaming (nearline), request-time (online)
5. **Point-in-time correctness**: Training must use historical feature values, not current values
6. **Validation is critical**: Shadow eval, automated tests, monitoring for drift

**Interview relevance**: Understanding offline/online paths is **essential** for Staff-level ML roles. Shows you've built production ML systems and dealt with training-serving skew.

---

**Related Notes**:
- [[../03-features/README|Feature Engineering]] - Deep dive on feature stores and parity
- [[../03-features/point-in-time-correctness|Point-in-Time Correctness]] - Preventing label leakage
- [[end-to-end-system|End-to-End System]] - Where offline/online paths fit
- [[../04-training/training-data-generation|Training Data Generation]] - Offline pipeline details
- [[../06-serving/feature-serving|Feature Serving]] - Online pipeline details

← [[README|Mental Models]] | [[00-index|Index]]
