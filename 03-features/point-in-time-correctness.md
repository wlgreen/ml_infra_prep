# Point-in-Time Correctness
#features #correctness #label-leakage #time-travel

← [[README|Feature Engineering]] | [[../00-index|Index]]

---

## What Point-in-Time Correctness Means

**Definition**: Features must use data available **at the time of prediction**, not data from the future.

**Concretely**:
- Training on data from 2024-01-15 → features must use values **as of 2024-01-15**
- NOT current values (as of today)
- NOT future values (after 2024-01-15)

**Why it matters**:
- Using future data = **label leakage**
- Label leakage → model overfits → offline metrics look great → online performance fails
- This is the **most common production ML bug**

**Staff-level insight**: Point-in-time correctness is conceptually simple but implementation is tricky. Many teams get this wrong initially.

---

## The Fundamental Problem: Time Travel

**Scenario**: Training a model to predict whether a user will click an ad

```
Timeline:
2024-01-15 10:00: User sees ad (prediction time)
2024-01-15 10:05: User clicks ad (label = 1)
2024-01-15 10:10: Click event processed by system

Features we want:
- user_lifetime_clicks
- user_clicks_last_7d
- user_last_active_time
```

**Wrong approach** (using current values) 🔥:
```sql
-- Generate training data (WRONG!)
SELECT
    user_id,
    ad_id,
    (SELECT COUNT(*) FROM clicks WHERE user_id = impressions.user_id) as user_lifetime_clicks,
    -- Uses ALL clicks (including future clicks after impression!)
    clicked as label
FROM impressions
WHERE date = '2024-01-15'
```

**Problem**: For impression at 10:00, this counts clicks at 10:05, 11:00, 12:00, etc. (future clicks!)

**Result**:
- Training: `user_lifetime_clicks = 1000` (includes future)
- Serving (at 10:00): `user_lifetime_clicks = 950` (only past)
- **Feature value differs by 50 → model performs poorly**

**Correct approach** (point-in-time) ✅:
```sql
-- Generate training data (CORRECT)
SELECT
    user_id,
    ad_id,
    (SELECT COUNT(*) FROM clicks
     WHERE user_id = impressions.user_id
       AND click_time < impression_time  -- Only past clicks!
    ) as user_lifetime_clicks,
    clicked as label
FROM impressions
WHERE date = '2024-01-15'
```

**Result**:
- Training: `user_lifetime_clicks = 950` (as of 10:00)
- Serving (at 10:00): `user_lifetime_clicks = 950` (as of 10:00)
- **Feature values match → model performs as expected**

---

## Types of Label Leakage from Time Violations

### Type 1: Future Aggregates

**Leakage**: Using aggregates that include future events

**Example**:
```sql
-- WRONG: Counts all clicks (including future)
SELECT user_id,
       COUNT(*) as total_clicks
FROM clicks
GROUP BY user_id

-- RIGHT: Counts only clicks before impression
SELECT impression.user_id,
       COUNT(click.click_id) as total_clicks
FROM impressions
LEFT JOIN clicks ON clicks.user_id = impressions.user_id
                 AND clicks.click_time < impressions.impression_time
GROUP BY impression.user_id
```

### Type 2: Latest Values Instead of Historical

**Leakage**: Using current snapshot instead of historical snapshot

**Example (user profile)**:
```python
# WRONG: Uses current profile (may have changed since 2024-01-15)
user_profile = db.query("SELECT * FROM user_profiles WHERE user_id = ?", user_id)
# Profile today: {"age": 30, "country": "US", "premium": True}
# Profile on 2024-01-15: {"age": 30, "country": "CA", "premium": False}
# Country and premium status changed!

# RIGHT: Uses profile as of impression time
user_profile = db.query(
    "SELECT * FROM user_profiles_history WHERE user_id = ? AND valid_from <= ? AND valid_to > ?",
    user_id, impression_time, impression_time
)
```

### Type 3: Slowly-Changing Dimensions (SCD)

**Leakage**: Not handling dimension changes over time

**Example (product category)**:
```
Product ID 123:
- 2024-01-10: category = "Electronics"
- 2024-01-20: category = "Home & Garden" (recategorized)

Training on impressions from 2024-01-15:
- WRONG: Use current category ("Home & Garden")
- RIGHT: Use category as of 2024-01-15 ("Electronics")
```

**Implementation (SCD Type 2)**:
```sql
-- Product dimension table with history
CREATE TABLE product_dim (
    product_id INT,
    category VARCHAR(100),
    valid_from DATE,
    valid_to DATE,  -- NULL for current version
    PRIMARY KEY (product_id, valid_from)
)

-- Point-in-time join
SELECT
    impression.product_id,
    product.category
FROM impressions
LEFT JOIN product_dim product
    ON product.product_id = impression.product_id
   AND product.valid_from <= impression.impression_time
   AND (product.valid_to IS NULL OR product.valid_to > impression.impression_time)
```

### Type 4: Label-Derived Features

**Leakage**: Features that are directly derived from the label

**Example**:
```python
# WRONG: Using "user clicked in last 24h" to predict click
# If label = clicked, then this feature is always 1!

# Also wrong: "user_purchase_count" to predict purchase
# If user purchases, count goes up → feature perfectly predicts label

# RIGHT: Use features from BEFORE the prediction event
# "user_clicks_before_impression", not "user_clicks_including_impression"
```

---

## How to Implement Point-in-Time Correctness

### Strategy 1: Time-Travel Queries (SQL)

**Approach**: Join on historical snapshots with time constraints

```sql
-- Generate training data with point-in-time features
WITH user_features_as_of_impression AS (
    SELECT
        impression.impression_id,
        impression.user_id,
        impression.impression_time,

        -- Count clicks BEFORE impression
        (SELECT COUNT(*)
         FROM clicks
         WHERE clicks.user_id = impression.user_id
           AND clicks.click_time < impression.impression_time
        ) as user_lifetime_clicks,

        -- Last active time BEFORE impression
        (SELECT MAX(event_time)
         FROM events
         WHERE events.user_id = impression.user_id
           AND events.event_time < impression.impression_time
        ) as user_last_active_time,

        -- Clicks in last 7 days BEFORE impression
        (SELECT COUNT(*)
         FROM clicks
         WHERE clicks.user_id = impression.user_id
           AND clicks.click_time < impression.impression_time
           AND clicks.click_time >= impression.impression_time - INTERVAL 7 DAY
        ) as user_clicks_last_7d

    FROM impressions
    WHERE impression.date = '2024-01-15'
)

SELECT
    impression_id,
    user_id,
    user_lifetime_clicks,
    user_last_active_time,
    user_clicks_last_7d,
    label
FROM user_features_as_of_impression
LEFT JOIN labels ON labels.impression_id = user_features_as_of_impression.impression_id
```

**Tradeoff**:
- **Pro**: Conceptually clear, SQL-based
- **Con**: Expensive (many subqueries, slow for large data)

### Strategy 2: Pre-Aggregated Snapshots

**Approach**: Precompute feature snapshots daily, join on date

```sql
-- Step 1: Precompute user features daily
CREATE TABLE user_features_daily AS
SELECT
    date,
    user_id,
    COUNT(click_id) as lifetime_clicks,
    MAX(event_time) as last_active_time
FROM clicks
WHERE click_time <= date  -- Cumulative as of date
GROUP BY date, user_id

-- Step 2: Join training data with snapshot from same date
SELECT
    impression.impression_id,
    impression.user_id,
    features.lifetime_clicks,
    features.last_active_time,
    labels.label
FROM impressions
LEFT JOIN user_features_daily features
    ON features.user_id = impression.user_id
   AND features.date = impression.date  -- Point-in-time join
LEFT JOIN labels
    ON labels.impression_id = impression.impression_id
WHERE impression.date = '2024-01-15'
```

**Tradeoff**:
- **Pro**: Fast (no subqueries), scalable
- **Con**: Daily granularity only (not exact timestamp), storage overhead

### Strategy 3: Feature Store with Time-Travel

**Approach**: Feature store tracks feature values over time, provides point-in-time API

```python
# Feature store API
feature_store = FeatureStore()

# Get features as of specific timestamp
features = feature_store.get_features(
    entity_id="user_123",
    feature_names=["lifetime_clicks", "last_active_time", "clicks_last_7d"],
    as_of_time="2024-01-15T10:00:00Z"  # Point-in-time
)

# Returns:
# {
#   "lifetime_clicks": 950,  # Value as of 2024-01-15 10:00
#   "last_active_time": "2024-01-14T15:30:00Z",
#   "clicks_last_7d": 12
# }
```

**Implementation** (simplified):
```python
class FeatureStore:
    def get_features(self, entity_id, feature_names, as_of_time):
        features = {}

        for feature_name in feature_names:
            # Query feature history table
            feature_value = db.query("""
                SELECT value
                FROM feature_history
                WHERE entity_id = ?
                  AND feature_name = ?
                  AND timestamp <= ?
                ORDER BY timestamp DESC
                LIMIT 1
            """, entity_id, feature_name, as_of_time)

            features[feature_name] = feature_value

        return features
```

**Tradeoff**:
- **Pro**: Clean API, handles complexity, scales well
- **Con**: Requires feature store infrastructure

---

## Handling Different Feature Types

### Static Features (Unchanging)

**Example**: User signup date, account creation source

**Point-in-time handling**: Trivial (never changes)

```sql
SELECT user_id, signup_date
FROM users
WHERE user_id = ?
-- No time constraint needed (static)
```

### Slowly-Changing Features (Occasional updates)

**Example**: User demographics (age, country, subscription tier)

**Point-in-time handling**: Use SCD (slowly-changing dimension) with valid_from/valid_to

```sql
SELECT user_id, age, country, subscription_tier
FROM user_profiles_history
WHERE user_id = ?
  AND valid_from <= ?  -- Impression time
  AND (valid_to IS NULL OR valid_to > ?)
```

### Fast-Changing Features (Frequent updates)

**Example**: Click counts, recent activity

**Point-in-time handling**: Aggregate from event stream with time cutoff

```sql
SELECT user_id,
       COUNT(*) as clicks_last_7d
FROM clicks
WHERE user_id = ?
  AND click_time < ?  -- Impression time
  AND click_time >= ? - INTERVAL 7 DAY
GROUP BY user_id
```

### Derived Features (Computed from other features)

**Example**: `time_since_last_click = current_time - last_click_time`

**Point-in-time handling**: Use historical values for inputs

```python
# WRONG: Uses current time
time_since_last_click = current_time - last_click_time

# RIGHT: Uses impression time as "current time"
time_since_last_click = impression_time - last_click_time
# At serving: current_time - last_click_time (correctly mimics training)
```

---

## Testing Point-in-Time Correctness

### Test 1: Time-Travel Consistency Test

**Idea**: Features computed today for historical date should match features computed on that date

```python
def test_time_travel_consistency():
    # Compute features for 2024-01-15 using today's data (time travel)
    features_via_time_travel = compute_features(
        user_id="user_123",
        as_of_date="2024-01-15"
    )

    # Load features that were computed on 2024-01-15 (archived)
    features_archived = load_archived_features(
        user_id="user_123",
        date="2024-01-15"
    )

    # Should match exactly
    assert features_via_time_travel == features_archived, \
        f"Time travel mismatch: {features_via_time_travel} vs {features_archived}"
```

**If fails**: Point-in-time logic is broken (using current data instead of historical)

### Test 2: Future Data Leakage Test

**Idea**: Adding future data should NOT change historical features

```python
def test_no_future_leakage():
    # Compute features for 2024-01-15
    features_before = compute_features(
        user_id="user_123",
        as_of_date="2024-01-15"
    )

    # Add new data from 2024-01-16 (future relative to 2024-01-15)
    add_events(user_id="user_123", events=future_events)

    # Recompute features for 2024-01-15
    features_after = compute_features(
        user_id="user_123",
        as_of_date="2024-01-15"
    )

    # Should be unchanged (future data doesn't affect past)
    assert features_before == features_after, \
        "Future data leaked into historical features!"
```

**If fails**: Using current values instead of historical (label leakage!)

### Test 3: Training-Serving Feature Parity Test

**Idea**: Features computed offline (training) should match features computed online (serving) for same timestamp

```python
def test_training_serving_parity():
    # Offline features (for training)
    offline_features = compute_offline_features(
        user_id="user_123",
        timestamp="2024-01-15T10:00:00Z"
    )

    # Online features (for serving)
    # Simulate serving at same timestamp
    online_features = compute_online_features(
        user_id="user_123",
        current_time="2024-01-15T10:00:00Z"
    )

    # Should match (accounting for streaming lag)
    for feature_name in offline_features:
        offline_val = offline_features[feature_name]
        online_val = online_features[feature_name]

        # Allow small tolerance for streaming features
        tolerance = 0.05 if is_streaming_feature(feature_name) else 0.001

        assert abs(offline_val - online_val) / offline_val < tolerance, \
            f"Parity violation: {feature_name} offline={offline_val} online={online_val}"
```

**If fails**: Training-serving skew (different computation logic or data sources)

---

## Common Mistakes and How to Fix

### Mistake 1: Using `CURRENT_DATE` Instead of Event Date 🔥

**Wrong**:
```sql
SELECT user_id,
       COUNT(*) as clicks_last_7d
FROM clicks
WHERE click_time >= CURRENT_DATE - INTERVAL 7 DAY  -- WRONG!
GROUP BY user_id
```

**Problem**: For training data from 2024-01-15, this counts clicks from today's date - 7 days (e.g., 2024-02-01 - 7 days = 2024-01-25), NOT 2024-01-15 - 7 days!

**Fix**:
```sql
SELECT impression.user_id,
       COUNT(*) as clicks_last_7d
FROM impressions
LEFT JOIN clicks
    ON clicks.user_id = impressions.user_id
   AND clicks.click_time < impressions.impression_time
   AND clicks.click_time >= impressions.impression_time - INTERVAL 7 DAY
WHERE impressions.date = '2024-01-15'
GROUP BY impression.user_id
```

### Mistake 2: Joining Latest Snapshot Instead of Historical 🔥

**Wrong**:
```sql
-- Uses latest user profile (current)
SELECT impression.user_id, users.country, users.subscription_tier
FROM impressions
LEFT JOIN users ON users.user_id = impressions.user_id  -- Latest only!
WHERE impressions.date = '2024-01-15'
```

**Problem**: `users` table has current state (maybe user changed country on 2024-01-20), not state as of 2024-01-15

**Fix**:
```sql
-- Uses historical user profile
SELECT impression.user_id, user_history.country, user_history.subscription_tier
FROM impressions
LEFT JOIN user_profiles_history user_history
    ON user_history.user_id = impressions.user_id
   AND user_history.valid_from <= impressions.impression_time
   AND (user_history.valid_to IS NULL OR user_history.valid_to > impressions.impression_time)
WHERE impressions.date = '2024-01-15'
```

### Mistake 3: Not Handling Label Delay 🔥

**Wrong**:
```sql
-- Generate training data for 2024-01-15
SELECT impression_id, features, label
FROM impressions
LEFT JOIN clicks ON clicks.impression_id = impressions.impression_id
WHERE impressions.date = '2024-01-15'
  AND clicks.click_time < '2024-01-15 23:59:59'  -- Same day only
```

**Problem**: Users may click days after seeing ad. If we only wait until end of day, we miss late clicks → biased labels (false negatives)

**Fix**:
```sql
-- Wait for label delay (e.g., 7 days)
SELECT impression_id, features,
       CASE WHEN click_time IS NOT NULL THEN 1 ELSE 0 END as label
FROM impressions
LEFT JOIN clicks ON clicks.impression_id = impressions.impression_id
WHERE impressions.date = '2024-01-15'
  AND (clicks.click_time IS NULL OR clicks.click_time < '2024-01-15' + INTERVAL 7 DAY)
  AND CURRENT_DATE >= '2024-01-15' + INTERVAL 7 DAY  -- Only generate after delay
```

---

## Interview Application

### Question: "What is point-in-time correctness and why does it matter?"

#### Weak Answer (Senior-level)
"Point-in-time correctness means using historical data for training. It's important to avoid data leakage."

**What's missing**: Concrete examples, why leakage happens, how to implement

#### Strong Answer (Staff-level)
"Point-in-time correctness means that features must use data available at the time of prediction, not future data. This prevents label leakage.

**Why it matters**:

When training a model on historical data from 2024-01-15, we must use feature values **as they existed on 2024-01-15**, not current values. If we use current values, the model sees information from the future that it won't have at serving time.

**Concrete example**:

Predicting user click on ad shown at 10:00 AM on 2024-01-15.

Wrong approach: `user_lifetime_clicks = COUNT(*) FROM clicks WHERE user_id = ?`
- This counts ALL clicks, including clicks at 11:00 AM, 12:00 PM, tomorrow, etc.
- Model sees future clicks → overfits → offline AUC = 0.85 (looks great)
- At serving (10:00 AM), model has access to clicks before 10:00 AM only
- Model performs worse → online CTR = -10% (bad!)

Correct approach: `user_lifetime_clicks = COUNT(*) FROM clicks WHERE user_id = ? AND click_time < impression_time`
- Only counts clicks before impression time
- Model sees same data at training and serving
- Offline AUC = 0.75, online CTR matches expectations

**How to implement**:

1. **Time-travel queries**: Join events with `event_time < prediction_time` constraint
2. **Daily snapshots**: Precompute features daily, join training data with snapshot from same day
3. **Feature store**: Time-travel API that returns features as of specific timestamp

**Common mistakes**:
- Using `CURRENT_DATE` instead of event date
- Joining latest snapshot instead of historical snapshot
- Not handling slowly-changing dimensions (SCD Type 2)

**Validation**:
- Time-travel consistency test: Features computed today for 2024-01-15 should match features archived on 2024-01-15
- Future leakage test: Adding future data shouldn't change historical features

This is the #1 source of label leakage in production ML systems. Getting this right requires careful SQL and infrastructure design."

**Why this is Staff-level**:
- Concrete example with numbers (demonstrates real impact)
- Explains multiple implementation strategies (tradeoffs)
- Lists common mistakes (operational experience)
- Provides validation approach (testability)
- Shows understanding of why this is hard (not just what it is)

---

## Summary: Key Takeaways

1. **Point-in-time correctness = use historical values, not current values**
2. **Label leakage from time violations is the #1 production ML bug**
3. **Three strategies**: Time-travel queries, daily snapshots, feature store
4. **Common mistakes**: Using `CURRENT_DATE`, joining latest snapshot, not handling SCD
5. **Validation**: Time-travel consistency test, future leakage test, training-serving parity test
6. **Staff insight**: Conceptually simple but implementation is tricky; requires careful SQL and infrastructure

**Interview relevance**: Point-in-time correctness questions are **extremely high-frequency** for Staff ML roles. Must-know concept.

---

**Related Notes**:
- [[../02-data-layer/time-semantics|Time Semantics]] - Event time vs processing time (foundation)
- [[training-serving-skew|Training-Serving Skew]] - Related correctness issue
- [[../04-training/training-data-generation|Training Data Generation]] - Applying point-in-time correctness
- [[../01-mental-models/offline-vs-online-paths|Offline vs Online Paths]] - Why time matters differently

← [[README|Feature Engineering]] | [[../00-index|Index]]
