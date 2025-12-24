# Data Layer
#data #infrastructure #batch-processing #streaming

← [[../00-index|Index]]

---

## Why the Data Layer Matters

**Core insight**: The data layer is the foundation of ML systems. Poor data quality, incorrect time semantics, or brittle ingestion pipelines cascade into training and serving failures.

**Staff-level perspective**: Most ML failures trace back to data issues, not model issues:
- Training-serving skew → feature values computed from wrong data
- Label leakage → training data includes future information
- Data quality issues → garbage in, garbage out
- Backfill bugs → historical data inconsistent with production

**Principal-level perspective**: Data layer decisions ripple across the organization for years. Choosing between Snowflake ($2M/year) and building on S3 + Spark ($500K/year infra + $1.6M/year for 8 engineers = $2.1M/year) isn't just a cost decision—it affects hiring (need Spark experts?), vendor lock-in risk, and whether you can attract top data engineers (they want to work on infrastructure, not vendor wrappers). At Principal level, you're deciding data strategy that enables or constrains 100+ engineers for 3-5 years. Most companies should buy managed data platforms (Snowflake, BigQuery) and focus data engineers on business logic, not infrastructure. Only build custom if: (1) >100 data engineers, (2) Data infrastructure is competitive advantage, (3) Cost at scale >$5M/year for vendors.

**What interviewers test**:
- Understanding of time semantics (event time vs processing time)
- Schema evolution strategies
- Data quality validation approaches
- Exactly-once vs at-least-once semantics
- Backfill and reprocessing correctness

**Interview anti-pattern**: Treating data layer as "just store it in S3" without discussing correctness, semantics, or failure modes.

---

## Core Topics

### 1. [[data-ingestion-patterns|Data Ingestion Patterns]] 📊
**What it covers**: Batch, streaming, and hybrid data ingestion architectures

**Key concepts**:
- Batch ingestion (daily snapshots, full dumps, incremental loads)
- Streaming ingestion (Kafka, Kinesis, Pub/Sub)
- Hybrid (lambda architecture, kappa architecture)
- When to use each pattern
- Cost and complexity tradeoffs

**Why it matters**: Ingestion pattern determines data freshness, cost, and failure recovery.

**Common mistakes**:
- Using batch when need real-time (high latency)
- Using streaming for everything (high cost, complexity)
- Not handling late-arriving data
- No dead-letter queue for failures

---

### 2. [[time-semantics|Time Semantics: Event Time vs Processing Time]] 🔥
**What it covers**: How to handle time in data pipelines

**Key concepts**:
- **Event time**: When the event actually occurred
- **Processing time**: When the event was processed
- Watermarks (when to stop waiting for late data)
- Out-of-order events and late arrivals
- Window semantics (tumbling, sliding, session)

**Why it matters**: Using processing time instead of event time → incorrect features, label leakage, non-reproducible training data.

**Real-world example**:
```
User clicks ad at 10:00 AM (event time)
Event arrives at pipeline at 10:05 AM (processing time, 5 min delay)
"Clicks in last hour" should count from 10:00 AM, not 10:05 AM
```

**Staff-level insight**: Most teams get this wrong initially, causing training-serving skew.

---

### 3. [[schema-evolution|Schema Evolution & Backwards Compatibility]] 🎯
**What it covers**: How to change data schemas without breaking existing pipelines

**Key concepts**:
- Schema versioning strategies
- Forward compatibility (new code reads old data)
- Backward compatibility (old code reads new data)
- Schema registry (Confluent, AWS Glue)
- Default values and nullable fields
- Breaking vs non-breaking changes

**Why it matters**: Schema changes break training/serving if not handled carefully.

**Common breaking changes**:
- Renaming fields (old code can't find field)
- Removing fields (old code expects field)
- Changing types (int → string breaks parsing)

**Safe changes**:
- Adding optional fields with defaults
- Adding new enum values
- Deprecating (but not removing) fields

---

### 4. [[data-quality-validation|Data Quality & Validation]] 🔥
**What it covers**: How to detect and prevent bad data

**Key concepts**:
- Schema validation (type checking, required fields)
- Statistical validation (distribution shifts, outliers)
- Completeness checks (missing data, nulls)
- Freshness checks (data arrived on time?)
- Cross-field validation (logical constraints)
- Automated quarantine and alerting

**Why it matters**: Bad data → bad models → production incidents.

**Real-world failure modes**:
- Missing data: Feature computation returns null → model crashes
- Outliers: Corrupted sensor data (temperature = 999999) → model overfits
- Distribution shift: Traffic source changed → model performs poorly
- Duplicates: Same event ingested twice → inflated features

**Staff-level approach**: Multi-layer validation (schema → stats → business logic).

---

### 5. [[backfills-reprocessing|Backfills & Reprocessing]] 🎯
**What it covers**: How to recompute historical data correctly

**Key concepts**:
- When backfills are needed (bug fixes, new features, schema changes)
- Idempotency (reprocessing produces same result)
- Partitioning strategies (date-based, key-based)
- Incremental vs full backfills
- Testing backfill correctness
- Impact on downstream systems

**Why it matters**: Backfills are high-risk operations (can corrupt historical data).

**Common bugs**:
- Non-idempotent logic (reprocessing gives different results)
- Overwriting production data accidentally
- Not preserving point-in-time correctness
- Partial backfills (some partitions missing)

**Best practices**:
- Write to new location first, validate, then swap
- Use idempotent transformations
- Test on small date range before full backfill
- Monitor data consistency before/after

---

### 6. [[exactly-once-semantics|Exactly-Once vs At-Least-Once Semantics]] ⚡
**What it covers**: Data delivery guarantees and their implications

**Key concepts**:
- **At-most-once**: Send and forget (data loss possible)
- **At-least-once**: Retry until ack (duplicates possible)
- **Exactly-once**: Each message processed exactly once (hardest to implement)
- Deduplication strategies (idempotent operations, unique keys)
- When exactness matters vs doesn't

**Why it matters**: Incorrect semantics → duplicate features, incorrect counts, training data quality issues.

**Tradeoffs**:

| Semantics | Guarantee | Performance | Complexity | When to Use |
|-----------|-----------|-------------|------------|-------------|
| At-most-once | No duplicates or loss | Fast | Simple | Metrics (approximation OK) |
| At-least-once | No loss, may duplicate | Medium | Medium | Most ML use cases + dedup |
| Exactly-once | No loss, no duplicates | Slow | Complex | Financial, critical counts |

**Staff insight**: Most ML systems use at-least-once + deduplication (cheaper than exactly-once).

---

### 7. [[data-failure-modes|Common Data Failure Modes]] 🔥
**What it covers**: How data pipelines break in production

**Failure modes**:
1. **Silent data corruption**: Bad data passes validation, corrupts features
2. **Partial writes**: Job crashes mid-write, leaves incomplete data
3. **Schema drift**: Upstream changes schema without notice
4. **Late-arriving data**: Events arrive after window closes
5. **Duplicate events**: Same event ingested multiple times
6. **Data quality regression**: New data source has different quality
7. **Cascade failures**: Upstream failure propagates downstream

**Detection strategies**:
- Data quality metrics (row counts, null rates, value distributions)
- Freshness monitoring (last update timestamp)
- Consistency checks (compare upstream vs downstream counts)
- Anomaly detection (distribution shifts, outliers)

**Mitigation strategies**:
- Dead-letter queues for failures
- Data quarantine (isolate bad data)
- Automated rollback (revert to last known good)
- Circuit breakers (stop processing if quality degrades)

---

## How the Data Layer Connects to Other Components

### Data Layer → [[../03-features/README|Features]]
**Connection**: Feature engineering depends on correct data; event time semantics enable point-in-time correctness

**Key dependency**: Feature quality directly reflects data quality; feature backfills require data reprocessing

**Example**: At Company X, using processing time instead of event time caused 15% feature value errors, leading to training-serving skew. Fixing required 3 months of feature backfills ($500K in compute + engineering).

### Data Layer → [[../04-training/README|Training]]
**Connection**: Training data generation requires correct time windows and no label leakage

**Key dependency**: Reproducible datasets (versioned, immutable) enable model debugging and compliance

**Example**: Data quality regression (missing 20% of events for 3 days) went undetected, trained model on incomplete data. Model performance degraded 8% in production, took 2 weeks to identify root cause.

### Data Layer → [[../10-reliability/README|Reliability]]
**Connection**: Data quality monitoring is critical for system reliability; bad data cascades to model failures

**Key dependency**: Distribution shifts, volume changes, schema breaks all require automated detection and alerting

**Example**: Upstream schema change broke feature pipeline silently. Models served with null features for 6 hours, 10% error rate, $200K in lost revenue before detection.

---

## Interview Preparation

### High-Frequency Questions

1. **"How do you handle late-arriving data in a streaming pipeline?"**
   - See: [[time-semantics|Time Semantics]]
   - Key: Watermarks, event time processing, late data handling

2. **"How do you ensure data quality in a large-scale ML system?"**
   - See: [[data-quality-validation|Data Quality Validation]]
   - Key: Multi-layer validation, automated quarantine, monitoring

3. **"How do you backfill features when you add a new feature?"**
   - See: [[backfills-reprocessing|Backfills & Reprocessing]]
   - Key: Idempotency, validation, incremental approach

4. **"What's the difference between event time and processing time?"**
   - See: [[time-semantics|Time Semantics]]
   - Key: Correctness implications, watermarks, late arrivals

5. **"How do you handle schema evolution in a data pipeline?"**
   - See: [[schema-evolution|Schema Evolution]]
   - Key: Versioning, forward/backward compatibility, safe changes

### What Makes a Staff-Level Answer

**Senior (L5)** - Component thinking:
- "We use Kafka for streaming ingestion"
- "We validate schemas with Avro"
- "We handle late data with Flink watermarks"
- Focuses on: tool selection, basic implementation

**Staff (L6)** - Systems thinking:
- Discusses **why**: "Event time vs processing time: using processing time causes label leakage (features include future data). Event time ensures point-in-time correctness."
- Identifies **failure modes**: "Schema validation catches 80% of bad data. Remaining 20%: statistical validation (distribution shifts, outliers). Failed validation → dead-letter queue → manual review."
- Quantifies **tradeoffs**: "Exactly-once costs 3× vs at-least-once (slower throughput, complex). For ML features: at-least-once + deduplication sufficient (idempotent). Exactly-once only for financial transactions."
- Shows **operational awareness**: "Monitor data freshness (alert if >2h old), row counts (alert if >20% deviation), null rates (alert if >5%). Automated rollback to last known good on quality degradation."
- Connects to **downstream impact**: "Bad data cascades: corrupt data → wrong features → training skew → production model failure. Example: missing 20% of events caused 8% model degradation."

**Principal (L7)** - Organizational thinking:
- **Build vs buy**: "Data platform options: (1) Snowflake: $2M/year, zero ops, self-service. (2) S3 + Spark: $500K/year infra + $1.6M/year (8 eng) = $2.1M/year, full control. For most companies: buy Snowflake unless >100 data engineers or data infrastructure is competitive advantage."
- **Organizational structure**: "Data platform team: 10 eng ($2.5M/year) serves 60 data engineers. Alternative: no platform, each team owns pipelines (60 eng spend 30% on infrastructure = $4.5M/year). Break-even at 30 data engineers—below that, no platform makes sense."
- **Vendor lock-in vs talent**: "Snowflake lock-in risk vs Spark talent scarcity. In 2024, Spark engineers hard to hire outside SF ($400K+ comp). Snowflake enables hiring generalist data engineers ($200K comp), faster onboarding. Strategic choice: focus talent on business logic, not infrastructure."
- **When NOT to build**: "Custom data platforms make sense for Google/Meta with 1000s of data engineers and petabyte-scale. Typical company with 20-50 data engineers should use Snowflake/BigQuery. Building costs $2M year 1 + $1.5M/year maintenance = $9.5M/5yr. Snowflake costs $2M/year = $10M/5yr, comparable cost but zero ops burden."
- **Multi-year evolution**: "Year 0-1: Use managed platform (Snowflake) for <50 data engineers. Year 1-2: Evaluate custom if >100 engineers and clear cost savings. Year 2+: Build in-house only if strategic differentiation. Mistake: Company Y built custom Spark platform at 15 engineers, 50% idle capacity, $3M wasted."

---

## Common Anti-Patterns

### Interview Anti-Pattern Examples

❌ **Signals Junior/Mid-level thinking**:
- "We use Kafka for streaming" (without discussing event time, late data, delivery semantics)
- "We validate data with schemas" (without statistical validation, monitoring, failure handling)
- "We do backfills when needed" (without idempotency, testing, risk mitigation)

✅ **Signals Staff-level thinking (L6)**:
- "Event time for correctness: partition data by event_timestamp, not processing_timestamp. Watermarks allow 1-hour late data, drop after that. Late data rate: 0.1% (acceptable for ML use case)."
- "Multi-layer validation: (1) Schema (Avro), (2) Stats (null rate <5%, outliers >3 sigma), (3) Business logic (age 0-120, revenue >$0). Failures → dead-letter queue + alert. Quarantine bad data, don't drop."
- "Backfills: idempotent logic (same input → same output). Test on 1 day before full backfill. Write to staging, validate counts/distributions, then promote to production. Rollback plan: swap partition pointers."

✅ **Signals Principal-level thinking (L7)**:
- "Data platform build vs buy: Snowflake $2M/year vs custom $2.1M/year (similar cost). Decision factors: (1) Hiring (Snowflake easier), (2) Velocity (self-service vs platform team), (3) Lock-in (switching cost $5M if needed). For typical company: buy Snowflake, focus data engineers on business value."
- "Data platform ROI: Costs $2.5M/year (10 eng team). Serves 60 data engineers. Saves $2M/year vs decentralized (each team builds own pipelines). Break-even at 30 data engineers. Below that, shared libraries + best practices doc sufficient."
- "Organizational structure: Centralized data platform (10 eng) vs federated (each team owns data pipelines, 60 eng spend 30% time = 18 FTE). Centralized when: standardization benefits outweigh coordination overhead. Typically 30+ data engineers across org."
- "When NOT to build: Custom data platforms for Google/Meta scale (petabytes, 1000s engineers). Typical company (20-50 data eng, <100TB data) should use managed platforms. Building wastes $5-10M over 5 years with no competitive advantage."

---

## Common Anti-Patterns

### ❌ No Time Semantics Consideration

**Bad**: "We ingest data to S3 daily"
**Missing**: Event time vs processing time, late arrivals, backfill correctness

**Fix**: Use event time for partitioning, handle late data explicitly

### ❌ No Data Quality Validation

**Bad**: "We trust upstream data"
**Missing**: Schema validation, statistical checks, anomaly detection

**Fix**: Multi-layer validation with automated quarantine

### ❌ Brittle Schema Coupling

**Bad**: "We break if upstream changes schema"
**Missing**: Forward/backward compatibility, schema registry

**Fix**: Schema versioning, safe evolution patterns, defaults for new fields

### ❌ Non-Idempotent Backfills

**Bad**: "Reprocessing gives different results"
**Missing**: Deterministic logic, deduplication, immutable inputs

**Fix**: Idempotent transformations, test backfills, version data

---

## Key Takeaways

1. **Time semantics matter**: Event time vs processing time determines correctness
2. **Data quality is not optional**: Multi-layer validation prevents downstream failures
3. **Schema evolution requires planning**: Forward/backward compatibility avoids breaking changes
4. **Backfills are high-risk**: Idempotency and validation are critical
5. **Exactly-once is expensive**: At-least-once + dedup is usually sufficient
6. **Data failures cascade**: Bad data → bad features → bad models → production incidents

**Staff-level principle**: The data layer is the foundation—most ML failures trace to data issues, not model issues. Event time semantics prevent label leakage. Multi-layer validation (schema → stats → business logic) catches bad data before it corrupts models. Backfills are high-risk operations requiring idempotency and validation.

**Principal-level principle**: Most companies should buy managed data platforms (Snowflake, BigQuery) and focus data engineers on business logic, not infrastructure. Build custom only if: >100 data engineers, petabyte scale, or data infrastructure is competitive advantage. Strategic choice: Snowflake enables hiring generalist data engineers ($200K) vs Spark requires specialists ($400K+). Data platform break-even: 30+ data engineers. Below that, shared libraries sufficient.

---

**Study Path**:
1. Start with [[time-semantics|Time Semantics]] (foundation for correctness)
2. Read [[data-quality-validation|Data Quality]] (critical for production)
3. Study [[backfills-reprocessing|Backfills]] (common interview topic)
4. Review [[schema-evolution|Schema Evolution]] (practical concern)
5. Understand [[exactly-once-semantics|Delivery Semantics]] (tradeoffs)

← [[../00-index|Index]]
