# Time Semantics: Event Time vs Processing Time
#data #streaming #correctness #time-semantics

← [[README|Data Layer]] | [[../00-index|Index]]

---

## Why Time Semantics Are Critical

**Core problem**: Events are generated at one time (event time) but processed at a different time (processing time). Using the wrong time causes:
- Label leakage (training on future information)
- Feature skew (training vs serving use different time windows)
- Non-reproducible results (reprocessing gives different outputs)
- Incorrect aggregations (counting events in wrong time windows)

**Staff-level insight**: Time semantics is the #1 source of subtle correctness bugs in ML data pipelines. Senior engineers often get this wrong initially.

**Interview signal**: Understanding event time vs processing time demonstrates production ML experience.

---

## The Fundamental Difference

### Event Time
**Definition**: When the event **actually occurred** in the real world

**Examples**:
- User clicked ad at 10:00 AM → event_time = 10:00 AM
- Temperature sensor read 72°F at 3:15 PM → event_time = 3:15 PM
- Purchase completed at 2024-01-15 14:30:00 → event_time = 2024-01-15 14:30:00

**Properties**:
- Embedded in the event data itself
- Immutable (doesn't change during processing)
- Can be arbitrarily old (event from yesterday processed today)
- May arrive out of order (event from 10:00 arrives after event from 10:05)

### Processing Time
**Definition**: When the event **was processed** by the system

**Examples**:
- Event generated at 10:00 AM, arrives at Kafka at 10:05 AM → processing_time = 10:05 AM
- Event arrives at 10:05 AM, Flink processes at 10:07 AM → processing_time = 10:07 AM
- Backfill processes historical data from 2024-01-01 on 2024-02-01 → processing_time = 2024-02-01

**Properties**:
- Assigned when system receives/processes the event
- Changes if you reprocess (backfill has different processing time)
- Always increasing (can't process event before current time)
- Deterministic within a session (but not across reruns)

---

## Why Using Processing Time Is Wrong (Usually) 🔥

### Example 1: Mobile App Events

**Scenario**: User uses mobile app offline, generates events, goes online later

```
User clicks 5 items at:
  10:00 AM (event_time)
  10:05 AM
  10:10 AM
  10:15 AM
  10:20 AM

Phone goes online at 10:30 AM
All events arrive at backend at 10:30 AM (processing_time)
```

**Wrong (processing time)**:
```sql
-- Count clicks in last hour
SELECT COUNT(*)
FROM events
WHERE processing_time >= NOW() - INTERVAL 1 HOUR
```
Result at 11:00 AM: **5 clicks in last hour** (all processed at 10:30 AM)

**Correct (event time)**:
```sql
-- Count clicks in last hour
SELECT COUNT(*)
FROM events
WHERE event_time >= NOW() - INTERVAL 1 HOUR
```
Result at 11:00 AM: **2 clicks in last hour** (only 10:05 and 10:10 fell in window)

**Impact**: Feature computation differs between training and serving → training-serving skew.

### Example 2: Label Leakage from Processing Time

**Scenario**: Training a click-through-rate prediction model

```
Ad impression at 10:00 AM (event_time)
User clicks ad at 10:05 AM (event_time)
Click event arrives at pipeline at 10:10 AM (processing_time)
```

**Wrong (processing time)**:
```sql
-- Generate training data (processing time)
SELECT impression_id,
       features,
       CASE WHEN click_time IS NOT NULL THEN 1 ELSE 0 END as label
FROM impressions
LEFT JOIN clicks ON impressions.id = clicks.impression_id
WHERE impressions.processing_time < '2024-01-15'
  AND clicks.processing_time < '2024-01-15'
```

**Problem**: Click at 10:05 AM (event_time) but processed at 10:10 AM (processing_time). If we cut off training data at 10:08 AM processing_time:
- Impression (processed at 10:00 AM) is included
- Click (processed at 10:10 AM) is excluded
- **Label = 0 (negative), but should be 1 (positive)**

**Correct (event time)**:
```sql
-- Generate training data (event time)
SELECT impression_id,
       features,
       CASE WHEN click_time IS NOT NULL THEN 1 ELSE 0 END as label
FROM impressions
LEFT JOIN clicks ON impressions.id = clicks.impression_id
WHERE impressions.event_time < '2024-01-15'
  AND clicks.event_time < '2024-01-15 + label_delay'  -- Allow time for clicks to arrive
```

Now if we cut off at 10:08 AM event_time:
- Impression (event time 10:00 AM) is included
- Click (event time 10:05 AM) is included
- **Label = 1 (correct)**

---

## Out-of-Order Events and Late Arrivals

**Reality**: Events don't arrive in event_time order

```
Event A: event_time = 10:00, processing_time = 10:05
Event B: event_time = 10:02, processing_time = 10:04  (arrives before A!)
Event C: event_time = 10:01, processing_time = 10:15  (very late!)
```

**Challenge**: When computing "events in 10:00-10:10 window", when do we stop waiting for late arrivals?

### Naive Approach (Broken) 🔥

```python
# Process events as they arrive (processing time)
def process_event(event):
    window = get_window(event.processing_time)  # WRONG
    window.add(event)

# At 10:10 processing time, output window
# Problem: Event C (event_time 10:01) arrives at 10:15 → missed!
```

**Result**: Non-deterministic (depends on network delays, system load)

### Correct Approach: Watermarks ✅

**Watermark**: A threshold that says "we've seen all events up to time T (probably)"

**Example**:
```
Watermark = max(event_time) - 5 minutes
```

Meaning: "We assume all events with event_time < watermark have arrived"

**Implementation**:
```python
class EventTimeWindow:
    def __init__(self, window_start, window_end, watermark_delay=300):
        self.window_start = window_start
        self.window_end = window_end
        self.watermark_delay = watermark_delay  # 5 minutes in seconds
        self.events = []
        self.closed = False

    def add_event(self, event):
        if self.closed:
            # Too late, send to late data handler
            handle_late_event(event)
            return

        if self.window_start <= event.event_time < self.window_end:
            self.events.append(event)

    def check_watermark(self, current_max_event_time):
        watermark = current_max_event_time - self.watermark_delay

        if watermark >= self.window_end and not self.closed:
            # Watermark passed window end → close window
            self.output_results()
            self.closed = True
```

**Timeline**:
```
10:00: Window [10:00, 10:10) opens
10:05: Events with event_time 10:00-10:04 arrive
10:10: Events with event_time 10:08 arrive
10:15: Watermark reaches 10:10 (max event_time 10:15 - 5 min delay)
10:15: Window [10:00, 10:10) closes and outputs results
```

**Tradeoff**: Watermark delay
- Small delay (1 min): Fast results, but may miss late events
- Large delay (10 min): Catch more late events, but slow results
- **Staff insight**: Tune based on latency distribution of your data source

---

## Handling Late Data

**What to do with Event C that arrives after watermark?**

### Strategy 1: Drop Late Data (Simplest)

```python
def process_event(event):
    if event.event_time < current_watermark:
        log.warning(f"Dropping late event: {event}")
        metrics.increment("late_events_dropped")
        return
    # Process normally
```

**Pros**: Simple, deterministic
**Cons**: Data loss

**When to use**: Low late-arrival rate (<0.1%), strict latency requirements

### Strategy 2: Update Windows (Most Common) ✅

```python
def process_event(event):
    window = get_window(event.event_time)

    if window.closed:
        # Reopen window, update results
        window.reopen()
        window.add_event(event)
        window.output_updated_results()
        metrics.increment("late_events_processed")
    else:
        window.add_event(event)
```

**Pros**: No data loss, eventually correct
**Cons**: Downstream must handle updates (not just appends)

**When to use**: Most ML use cases (training data can be updated)

**Implementation detail**: Training data tables must support upserts:
```sql
-- Initial output at 10:15 (watermark)
INSERT INTO training_data (date, user_id, clicks)
VALUES ('2024-01-15', 'user123', 5)

-- Late event arrives at 10:20
UPDATE training_data
SET clicks = 6  -- Updated from 5 to 6
WHERE date = '2024-01-15' AND user_id = 'user123'
```

### Strategy 3: Dual Windows (Best for Accuracy)

```python
# Two aggregations:
# 1. "Final" (after watermark, mostly accurate)
# 2. "Late corrections" (updates from late data)

def process_event(event):
    if event.event_time < watermark:
        # Late event
        late_corrections.add(event)
    else:
        # On-time event
        main_window.add(event)

# Output:
# final_value = main_window.aggregate()
# correction = late_corrections.aggregate()
# true_value = final_value + correction
```

**Pros**: Can compute % late arrivals, decide how to handle
**Cons**: More complex

**When to use**: When you need to measure impact of late data

---

## Window Semantics

### Tumbling Windows (Non-overlapping)

```
[00:00 - 01:00)  [01:00 - 02:00)  [02:00 - 03:00)
```

**Use case**: Daily batch jobs, hourly aggregations

**Example**:
```sql
SELECT DATE_TRUNC('hour', event_time) as hour,
       COUNT(*) as event_count
FROM events
GROUP BY DATE_TRUNC('hour', event_time)
```

### Sliding Windows (Overlapping)

```
[00:00 - 01:00)
  [00:30 - 01:30)
    [01:00 - 02:00)
```

**Use case**: "Clicks in last hour" (computed every 30 min)

**Example**:
```python
# Flink sliding window
stream.keyBy(event.user_id)
      .window(SlidingEventTimeWindows.of(
          Time.hours(1),  # Window size
          Time.minutes(30)  # Slide interval
      ))
      .aggregate(CountAggregator())
```

### Session Windows (Activity-based)

```
Events:  |  |  |           |  |        |
Windows: [-----]           [---]      [-]
         (session 1)     (session 2) (session 3)

Gap of 15+ min → new session
```

**Use case**: User sessions (group events with <15min gap)

**Example**:
```python
stream.keyBy(event.user_id)
      .window(EventTimeSessionWindows.withGap(
          Time.minutes(15)  # Session gap
      ))
      .aggregate(SessionAggregator())
```

---

## Reproducibility: Event Time vs Processing Time

**Critical property**: Reprocessing should give same results

### With Processing Time (Non-Reproducible) 🔥

```sql
-- Run 1: Process on 2024-01-15
SELECT COUNT(*) FROM events
WHERE processing_time >= '2024-01-15'
  AND processing_time < '2024-01-16'
Result: 1000 events

-- Run 2: Backfill on 2024-02-01 (reprocess same data)
SELECT COUNT(*) FROM events
WHERE processing_time >= '2024-02-01'  -- Different processing time!
  AND processing_time < '2024-02-02'
Result: 0 events (processing_time is 2024-02-01, not 2024-01-15)
```

**Problem**: Reprocessing gives different results!

### With Event Time (Reproducible) ✅

```sql
-- Run 1: Process on 2024-01-15
SELECT COUNT(*) FROM events
WHERE event_time >= '2024-01-15'
  AND event_time < '2024-01-16'
Result: 1000 events

-- Run 2: Backfill on 2024-02-01 (reprocess same data)
SELECT COUNT(*) FROM events
WHERE event_time >= '2024-01-15'  -- Same event time
  AND event_time < '2024-01-16'
Result: 1000 events (same result!)
```

**Property**: Deterministic, reproducible

---

## Real-World Example: Click Count Feature

**Requirement**: Compute `clicks_last_24h` for each user

### Wrong Implementation (Processing Time) 🔥

```python
# Streaming pipeline
def compute_clicks_last_24h(user_id):
    # Uses processing time
    clicks = db.query("""
        SELECT COUNT(*) FROM clicks
        WHERE user_id = ?
          AND processing_time >= NOW() - INTERVAL 24 HOUR
    """, user_id)
    return clicks
```

**Problem**:
- User clicks at 10:00 AM event_time, event arrives at 11:00 AM processing_time
- At 10:30 AM: `clicks_last_24h` = 0 (click not processed yet)
- At 11:30 AM: `clicks_last_24h` = 1 (click now processed)
- **Feature value changes based on when we query, not when user actually clicked**

### Correct Implementation (Event Time) ✅

```python
# Streaming pipeline (Flink)
stream.keyBy(event.user_id)
      .window(SlidingEventTimeWindows.of(
          Time.hours(24),
          Time.minutes(5)  # Update every 5 min
      ))
      .aggregate(new ClickCountAggregator())
      .addSink(redis)  # Write to Redis for serving

# Serving
def compute_clicks_last_24h(user_id, current_time):
    # Read from Redis (precomputed from event time)
    return redis.get(f"user:{user_id}:clicks_24h")
```

**Benefits**:
- Feature value based on event_time (when click happened)
- Reproducible (reprocessing gives same values)
- Training and serving use same logic

---

## Interview Application

### Question: "How do you handle late-arriving data in a streaming ML pipeline?"

#### Weak Answer (Senior-level)
"We use Kafka and Flink. Flink has built-in watermarks that handle late data."

**What's missing**: No explanation of event time vs processing time, why watermarks exist, tradeoffs

#### Strong Answer (Staff-level)
"Late-arriving data is when an event's processing time significantly lags its event time. For example, a mobile user generates a click at 10:00 AM (event time) but their phone is offline until 10:30 AM, so the event arrives at our pipeline at 10:30 AM (processing time).

**Why this matters for ML**:
- If we use processing time, the click would be counted in the wrong time window
- This causes training-serving skew (training uses processing time, serving uses event time)
- Makes results non-reproducible (reprocessing has different processing time)

**How we handle it**:

1. **Event time processing**: All window computations use event_time, not processing_time
   - Clicks in last 24h → based on when user clicked, not when we processed

2. **Watermarks**: Threshold that says "we've seen all events up to time T"
   - Example: Watermark = max(event_time) - 5 minutes
   - When watermark passes window end, we close window and output results

3. **Late data strategy**: Events arriving after watermark
   - Option A: Drop (simple, 0.1% data loss acceptable for some use cases)
   - Option B: Update window (recompute, downstream must handle updates)
   - We use Option B for training data (can tolerate updates), Option A for real-time metrics

4. **Tuning watermark delay**:
   - Measure p99 latency of events (event_time to processing_time)
   - Set watermark delay > p99 to catch 99% of events
   - Example: If p99 latency = 3 min, use 5 min watermark

**Tradeoff**: Larger watermark delay → fewer late events but slower results. We tune based on late arrival distribution.

**Validation**: Monitor % late arrivals and impact on metrics. Alert if >1% of events arrive late."

**Why this is Staff-level**:
- Explains event time vs processing time clearly
- Discusses why it matters (training-serving skew, reproducibility)
- Proposes concrete strategy (watermarks, late data handling)
- Quantifies tradeoffs (watermark delay)
- Shows operational awareness (monitoring, tuning)

---

## Summary: Key Takeaways

1. **Event time = when event occurred; Processing time = when processed**
2. **Use event time for correctness** (reproducibility, no skew)
3. **Watermarks handle out-of-order events** (threshold for closing windows)
4. **Late data strategies**: Drop, update, or dual windows (choose based on use case)
5. **Processing time causes**: Label leakage, training-serving skew, non-reproducible results
6. **Window semantics**: Tumbling (batch), sliding (moving window), session (activity-based)

**Interview relevance**: Time semantics questions are **very high-frequency** for Staff ML roles. Demonstrates understanding of production data pipeline correctness.

---

**Related Notes**:
- [[../01-mental-models/offline-vs-online-paths|Offline vs Online Paths]] - How time semantics differ
- [[../03-features/point-in-time-correctness|Point-in-Time Correctness]] - Event time in feature engineering
- [[../04-training/training-data-generation|Training Data Generation]] - Event time for reproducibility
- [[backfills-reprocessing|Backfills & Reprocessing]] - Reproducibility with event time

← [[README|Data Layer]] | [[../00-index|Index]]
