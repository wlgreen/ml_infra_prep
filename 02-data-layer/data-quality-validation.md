# Data Quality & Validation
#data #quality #validation #monitoring

← [[README|Data Layer]] | [[../00-index|Index]]

---

## Why Data Quality Matters

**Core insight**: Bad data → bad models → production incidents. Most ML failures trace back to data quality issues, not model issues.

**Reality check**:
- 80% of ML engineering time is data cleaning/validation (not modeling)
- Silent data corruption is worse than obvious failures (goes undetected)
- Data quality issues compound: bad data → bad features → bad training → bad serving

**Staff-level perspective**: Data validation is not a "nice-to-have" - it's **critical infrastructure** that prevents production incidents.

**What interviewers test**:
- Multi-layer validation strategy (schema, stats, business logic)
- Automated detection and quarantine
- Balancing strictness (catching bugs) vs brittleness (false alarms)
- Failure recovery and rollback

---

## The Three Layers of Data Validation

### Layer 1: Schema Validation (Syntax)
**What**: Type checking, required fields, format validation
**When**: First line of defense (earliest in pipeline)
**Catch**: Malformed data, missing fields, type errors

### Layer 2: Statistical Validation (Semantics)
**What**: Distribution checks, outliers, value ranges
**When**: After schema validation (before feature computation)
**Catch**: Anomalies, distribution shifts, data corruption

### Layer 3: Business Logic Validation (Correctness)
**What**: Cross-field constraints, temporal consistency, domain rules
**When**: Final check (before writing to storage)
**Catch**: Logically impossible data, workflow violations

**Staff insight**: Senior engineers validate once (schema). Staff engineers validate at all three layers.

---

## Layer 1: Schema Validation

### What to Validate

**Type checking**:
```python
# Schema definition
schema = {
    "user_id": "string",
    "event_time": "timestamp",
    "event_type": "enum[click, purchase, view]",
    "item_id": "string",
    "price": "float",
    "quantity": "int"
}

# Validation
def validate_schema(event, schema):
    for field, expected_type in schema.items():
        if field not in event:
            raise ValidationError(f"Missing field: {field}")

        if not isinstance(event[field], expected_type):
            raise ValidationError(
                f"Type mismatch: {field} expected {expected_type}, got {type(event[field])}"
            )
```

**Required fields**:
```python
required_fields = ["user_id", "event_time", "event_type"]

for field in required_fields:
    if field not in event or event[field] is None:
        raise ValidationError(f"Required field missing or null: {field}")
```

**Format validation**:
```python
# Regex patterns
patterns = {
    "user_id": r"^user_[0-9a-f]{32}$",  # user_abc123...
    "email": r"^[a-zA-Z0-9_.+-]+@[a-zA-Z0-9-]+\.[a-zA-Z0-9-.]+$",
    "iso_date": r"^\d{4}-\d{2}-\d{2}T\d{2}:\d{2}:\d{2}Z$"
}

if not re.match(patterns["user_id"], event["user_id"]):
    raise ValidationError(f"Invalid user_id format: {event['user_id']}")
```

### Implementation: Apache Avro Schema

```json
{
  "type": "record",
  "name": "UserEvent",
  "fields": [
    {"name": "user_id", "type": "string"},
    {"name": "event_time", "type": {"type": "long", "logicalType": "timestamp-millis"}},
    {"name": "event_type", "type": {"type": "enum", "symbols": ["click", "purchase", "view"]}},
    {"name": "item_id", "type": "string"},
    {"name": "price", "type": ["null", "float"], "default": null},
    {"name": "quantity", "type": "int", "default": 1}
  ]
}
```

**Benefits**:
- Automatic type checking
- Schema evolution (forward/backward compatibility)
- Serialization efficiency (binary format)

**Failure mode**: Invalid events rejected at ingestion (before entering pipeline)

---

## Layer 2: Statistical Validation

### What to Validate

**1. Distribution Checks**

Compare current batch to historical baseline:

```python
# Historical baseline (last 30 days)
baseline = {
    "price_mean": 29.99,
    "price_std": 15.5,
    "price_min": 0.99,
    "price_max": 999.99,
}

# Current batch
current = compute_stats(current_batch)

# Validate: Mean within 3 std devs
if abs(current["price_mean"] - baseline["price_mean"]) > 3 * baseline["price_std"]:
    raise ValidationError(
        f"Price distribution shift: current mean {current['price_mean']} "
        f"vs baseline {baseline['price_mean']} ± {3 * baseline['price_std']}"
    )

# Validate: Min/max within reasonable range
if current["price_min"] < 0:
    raise ValidationError(f"Negative price detected: {current['price_min']}")

if current["price_max"] > baseline["price_max"] * 2:
    raise ValidationError(
        f"Suspicious max price: {current['price_max']} "
        f"(baseline max: {baseline['price_max']})"
    )
```

**2. Outlier Detection**

```python
from scipy import stats

# Z-score method
def detect_outliers(values, threshold=3):
    z_scores = np.abs(stats.zscore(values))
    outliers = values[z_scores > threshold]
    return outliers

# IQR method (more robust)
def detect_outliers_iqr(values, k=1.5):
    q1, q3 = np.percentile(values, [25, 75])
    iqr = q3 - q1
    lower = q1 - k * iqr
    upper = q3 + k * iqr
    outliers = values[(values < lower) | (values > upper)]
    return outliers

# Validate
outliers = detect_outliers_iqr(current_batch["price"])
outlier_rate = len(outliers) / len(current_batch)

if outlier_rate > 0.01:  # >1% outliers → likely data issue
    raise ValidationError(
        f"High outlier rate: {outlier_rate:.2%} (threshold: 1%)\n"
        f"Sample outliers: {outliers[:5]}"
    )
```

**3. Null/Missing Rate**

```python
# Track null rate per field
null_rates = {}
for field in schema:
    null_count = sum(1 for event in current_batch if event.get(field) is None)
    null_rates[field] = null_count / len(current_batch)

# Validate
for field, rate in null_rates.items():
    if rate > 0.05:  # >5% null → suspicious
        raise ValidationError(
            f"High null rate for {field}: {rate:.2%} (threshold: 5%)"
        )
```

**4. Cardinality Checks**

```python
# Unique value count
unique_users = len(set(event["user_id"] for event in current_batch))
unique_items = len(set(event["item_id"] for event in current_batch))

# Validate: Should see many users, not just one
if unique_users < 100:
    raise ValidationError(
        f"Low user cardinality: {unique_users} (expected >100, possible duplicate data)"
    )

# Validate: Sudden drop in cardinality
if unique_items < baseline["unique_items"] * 0.5:
    raise ValidationError(
        f"Cardinality drop: {unique_items} unique items "
        f"(baseline: {baseline['unique_items']})"
    )
```

**5. Volume Checks**

```python
# Expected row count (from historical baseline)
expected_rows = baseline["daily_row_count"]
actual_rows = len(current_batch)

# Validate: Within 50% of expected (adjust threshold based on variance)
if actual_rows < expected_rows * 0.5 or actual_rows > expected_rows * 1.5:
    raise ValidationError(
        f"Row count anomaly: {actual_rows} rows "
        f"(expected: {expected_rows} ± 50%)"
    )
```

---

## Layer 3: Business Logic Validation

### What to Validate

**1. Cross-Field Constraints**

```python
# Price and quantity must be positive
if event["price"] <= 0:
    raise ValidationError(f"Invalid price: {event['price']} (must be positive)")

if event["quantity"] <= 0:
    raise ValidationError(f"Invalid quantity: {event['quantity']} (must be positive)")

# Purchase events must have price
if event["event_type"] == "purchase" and event["price"] is None:
    raise ValidationError("Purchase event missing price")

# Total value must match
expected_total = event["price"] * event["quantity"]
actual_total = event.get("total_value")
if actual_total and abs(actual_total - expected_total) > 0.01:
    raise ValidationError(
        f"Total value mismatch: {actual_total} "
        f"(expected: {expected_total} = {event['price']} * {event['quantity']})"
    )
```

**2. Temporal Consistency**

```python
# Event time must be in reasonable range
now = datetime.utcnow()
event_time = event["event_time"]

# Not too far in past (>1 year old likely corrupted)
if event_time < now - timedelta(days=365):
    raise ValidationError(
        f"Event too old: {event_time} (>1 year ago, likely corrupted timestamp)"
    )

# Not in future (clock skew / corrupted)
if event_time > now + timedelta(minutes=5):  # Allow 5min clock skew
    raise ValidationError(
        f"Event in future: {event_time} (current time: {now})"
    )
```

**3. State Machine Validation**

```python
# User journey: view → click → purchase
# Can't purchase without clicking first

user_state = get_user_state(event["user_id"])

if event["event_type"] == "purchase":
    if user_state.get("last_click_time") is None:
        raise ValidationError(
            f"Purchase without prior click (user: {event['user_id']})"
        )

    # Purchase must be within 1 hour of click
    time_since_click = event["event_time"] - user_state["last_click_time"]
    if time_since_click > timedelta(hours=1):
        raise ValidationError(
            f"Purchase {time_since_click} after click (suspicious)"
        )
```

**4. Domain-Specific Rules**

```python
# E-commerce: Can't buy more than inventory
available_inventory = get_inventory(event["item_id"])
if event["quantity"] > available_inventory:
    raise ValidationError(
        f"Quantity ({event['quantity']}) exceeds inventory ({available_inventory})"
    )

# Finance: Transaction amount limits
if event["transaction_amount"] > 10000:
    # Flag for manual review (not rejection)
    flag_for_review(event, reason="High-value transaction")
```

---

## Automated Quarantine and Recovery

### Quarantine Strategy

**Don't drop bad data immediately - quarantine for review**:

```python
def process_batch(batch):
    clean_events = []
    quarantined_events = []

    for event in batch:
        try:
            # Layer 1: Schema validation
            validate_schema(event)

            # Layer 2: Statistical validation
            validate_statistics(event)

            # Layer 3: Business logic validation
            validate_business_logic(event)

            clean_events.append(event)

        except ValidationError as e:
            # Quarantine bad data
            quarantined_events.append({
                "event": event,
                "error": str(e),
                "timestamp": datetime.utcnow(),
                "validation_layer": e.layer
            })
            metrics.increment(f"quarantine.{e.layer}")

    # Write clean data to main storage
    write_to_storage(clean_events)

    # Write quarantined data to separate location
    write_to_quarantine(quarantined_events)

    # Alert if high quarantine rate
    quarantine_rate = len(quarantined_events) / len(batch)
    if quarantine_rate > 0.05:  # >5% bad data
        send_alert(
            severity="high",
            message=f"High quarantine rate: {quarantine_rate:.2%}",
            sample_errors=quarantined_events[:10]
        )
```

### Recovery Process

**1. Review quarantined data**:
```sql
-- Check quarantined data
SELECT error, COUNT(*) as count
FROM quarantined_data
WHERE timestamp >= NOW() - INTERVAL 1 DAY
GROUP BY error
ORDER BY count DESC
```

**2. Categorize**:
- **Actual bad data**: Corrupt, malformed → ignore or fix at source
- **Validation bug**: Too strict validation → fix validation logic, reprocess
- **Schema change**: Upstream changed schema → update schema, reprocess

**3. Reprocess if validation bug**:
```python
# Fix validation logic
def validate_price(price):
    # OLD (too strict): price must be > 0
    # NEW (fixed): price can be 0 for free items
    if price < 0:  # Only negative is invalid
        raise ValidationError(f"Negative price: {price}")

# Reprocess quarantined data
quarantined_batch = read_from_quarantine(date="2024-01-15")
reprocessed = []

for item in quarantined_batch:
    try:
        validate_schema(item["event"])
        validate_statistics(item["event"])
        validate_business_logic(item["event"])  # Uses new logic
        reprocessed.append(item["event"])
    except ValidationError:
        # Still invalid → ignore
        pass

# Write reprocessed data to main storage
write_to_storage(reprocessed)
```

---

## Monitoring Data Quality

### Key Metrics

**1. Quarantine rate**:
```python
quarantine_rate = quarantined_events / total_events
# Alert if >5%
```

**2. Null rate per field**:
```python
null_rate["price"] = null_price_count / total_events
# Alert if >10% for critical fields
```

**3. Distribution drift**:
```python
# KL divergence between current and baseline
drift = kl_divergence(current_distribution, baseline_distribution)
# Alert if drift > threshold
```

**4. Validation latency**:
```python
# Time to validate batch
validation_duration = end_time - start_time
# Alert if >1 hour (slowing pipeline)
```

### Alerting Strategy

**Tiered alerts**:

```python
# Severity: Low → Medium → High → Critical

if quarantine_rate > 0.05:
    severity = "medium"  # 5-10%: Worth investigating
if quarantine_rate > 0.10:
    severity = "high"    # 10-20%: Likely data issue
if quarantine_rate > 0.20:
    severity = "critical"  # >20%: Stop pipeline, investigate immediately

send_alert(
    severity=severity,
    message=f"Quarantine rate: {quarantine_rate:.2%}",
    details={
        "total_events": len(batch),
        "quarantined": len(quarantined_events),
        "top_errors": get_top_errors(quarantined_events),
    }
)
```

---

## Common Data Quality Issues (Real-World) 🔥

### Issue 1: Duplicate Events

**Symptom**: Same event ingested multiple times
**Cause**: At-least-once delivery semantics, retries
**Impact**: Inflated feature values (clicks_last_24h = 10 instead of 5)

**Detection**:
```python
# Check for duplicate event IDs
event_ids = [event["event_id"] for event in batch]
unique_ids = set(event_ids)

if len(event_ids) != len(unique_ids):
    duplicates = len(event_ids) - len(unique_ids)
    raise ValidationError(f"Duplicate events detected: {duplicates}")
```

**Fix**: Deduplication
```python
def deduplicate(batch):
    seen = set()
    deduped = []

    for event in batch:
        event_id = event["event_id"]
        if event_id not in seen:
            seen.add(event_id)
            deduped.append(event)
        else:
            metrics.increment("duplicates_dropped")

    return deduped
```

### Issue 2: Distribution Shift

**Symptom**: Feature distribution changes suddenly
**Cause**: Traffic source changed, A/B test started, seasonality
**Impact**: Model performance degrades (trained on old distribution)

**Detection**:
```python
from scipy.stats import ks_2samp

# Kolmogorov-Smirnov test
statistic, p_value = ks_2samp(baseline["price"], current["price"])

if p_value < 0.01:  # Significant distribution difference
    raise ValidationError(
        f"Distribution shift detected (p={p_value:.4f})"
    )
```

**Fix**: Retrain model on new distribution, or adjust features

### Issue 3: Silent Data Corruption

**Symptom**: Data looks valid (passes schema), but values are wrong
**Cause**: Upstream bug, encoding issues, precision loss
**Impact**: Worst case - goes undetected until model performance drops

**Example**:
```python
# Upstream bug: Prices multiplied by 100 (dollars → cents)
# 29.99 → 2999 (looks valid, passes schema, but wrong semantics)
```

**Detection**: Statistical validation
```python
# Current batch mean price: $2,999 (was $29.99)
# 100x spike → alert!
```

**Fix**: Root cause upstream, reprocess data

### Issue 4: Missing Data

**Symptom**: Entire batches or partitions missing
**Cause**: Upstream job failed, network issue, permission issue
**Impact**: Feature freshness degraded, training data incomplete

**Detection**:
```python
# Check for missing partitions
expected_partitions = generate_partitions(start_date, end_date)
actual_partitions = list_partitions_in_storage(path)

missing = expected_partitions - actual_partitions

if missing:
    raise ValidationError(
        f"Missing partitions: {missing}"
    )
```

**Fix**: Rerun upstream job, backfill missing partitions

---

## Interview Application

### Question: "How do you ensure data quality in a large-scale ML system?"

#### Weak Answer (Senior-level)
"We validate data using schemas and check for nulls."

**What's missing**: Multi-layer validation, automated quarantine, monitoring, failure recovery

#### Strong Answer (Staff-level)
"Data quality is critical - most ML failures trace back to data issues, not model issues. I implement **multi-layer validation**:

**Layer 1: Schema validation** (earliest check)
- Type checking, required fields, format validation
- Using Avro or Protobuf for automatic enforcement
- Catches: Malformed data, missing fields, type errors

**Layer 2: Statistical validation** (semantics)
- Distribution checks (compare to baseline)
- Outlier detection (Z-score, IQR)
- Null rate, cardinality, volume checks
- Catches: Anomalies, distribution shifts, silent corruption

**Layer 3: Business logic validation** (correctness)
- Cross-field constraints (price > 0, total = price * quantity)
- Temporal consistency (event time in valid range)
- Domain rules (can't purchase without clicking first)
- Catches: Logically impossible data

**Quarantine strategy**:
- Don't drop bad data immediately - quarantine for review
- Write to separate location with error details
- Alert if >5% quarantine rate (likely systemic issue)
- Manual review to categorize: actual bad data vs validation bug

**Monitoring**:
- Quarantine rate per validation layer
- Null rates per field
- Distribution drift (KL divergence)
- Alert tiering (5% → medium, 10% → high, 20% → critical)

**Recovery**:
- If validation bug, fix and reprocess quarantined data
- If schema change, update schema and reprocess
- If actual bad data, investigate upstream and fix at source

**Common issues handled**:
- Duplicates (deduplication by event ID)
- Distribution shift (retrain or flag for review)
- Silent corruption (statistical checks catch 100x price spikes)
- Missing data (partition completeness checks)

**Tradeoff**: Strict validation → fewer bugs but more false positives. We tune thresholds based on historical data."

**Why this is Staff-level**:
- Multi-layer validation strategy (comprehensive)
- Automated quarantine and recovery (operational maturity)
- Monitoring and alerting (production-ready)
- Real-world failure modes (experience)
- Tradeoff discussion (balancing strictness vs brittleness)

---

## Summary: Key Takeaways

1. **Three-layer validation**: Schema (syntax) → Statistics (semantics) → Business logic (correctness)
2. **Quarantine, don't drop**: Bad data should be reviewed, not immediately deleted
3. **Monitor everything**: Quarantine rate, null rate, distribution drift, volume
4. **Common issues**: Duplicates, distribution shift, silent corruption, missing data
5. **Tradeoff**: Strict validation catches bugs but increases false alarms
6. **Staff insight**: Data quality is infrastructure, not afterthought

**Interview relevance**: Data quality questions test **operational maturity** and **production experience**. Common topic for Staff ML roles.

---

**Related Notes**:
- [[time-semantics|Time Semantics]] - Event time validation prevents temporal bugs
- [[schema-evolution|Schema Evolution]] - Forward/backward compatibility in validation
- [[../10-reliability/data-quality-monitoring|Data Quality Monitoring]] - Production monitoring strategies
- [[../04-training/training-data-generation|Training Data Generation]] - Data quality for training

← [[README|Data Layer]] | [[../00-index|Index]]
