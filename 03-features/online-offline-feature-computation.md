# Online vs Offline Feature Computation
## Real-Time vs Batch Trade-offs

**The distinction**:
- **Offline**: Batch computation (Spark, hourly/daily)
- **Online**: Real-time computation (<100ms)

---

## When to Use Each

### Offline (Batch) Features

**Characteristics**:
- Computed on schedule (hourly, daily)
- Complex aggregations (7-day avg, 30-day trends)
- High latency acceptable (hours)

**Examples**:
- user_purchases_last_30_days
- item_avg_rating_last_week
- user_category_preferences

**Pros**: Can use all historical data, complex SQL/Spark
**Cons**: Stale (hours to days old)

### Online (Real-Time) Features

**Characteristics**:
- Computed on-demand or streaming
- Simple aggregations (counts, recent values)
- Low latency required (<100ms)

**Examples**:
- user_clicks_current_session
- items_in_cart_now
- time_of_day

**Pros**: Fresh (seconds old)
**Cons**: Limited to simple computation

---

## Hybrid Pattern

**Most systems use both**:
- Offline features: Historical patterns
- Online features: Current context

**Example: Recommendation**:
```python
features = {
    # Offline (precomputed)
    "user_avg_rating_30d": 4.2,  # From daily batch job
    "user_top_categories": ["electronics", "books"],
    
    # Online (real-time)
    "current_session_clicks": 5,  # Computed on request
    "time_of_day": "evening",
    "items_in_cart": 3
}
```

---

## Computation Patterns

### Offline: Spark Aggregation
```python
# Daily job
user_features = (
    events_last_30_days
    .groupBy('user_id')
    .agg(
        avg('rating').alias('avg_rating'),
        count('*').alias('num_interactions')
    )
)

# Write to offline store (training)
# Write to online store (serving)
```

### Online: Streaming Update
```python
# Kafka consumer updates features in real-time
def process_event(event):
    user_id = event['user_id']
    
    # Increment session click count in Redis
    redis.incr(f"user:{user_id}:session_clicks")
    
    # Set TTL (expire after 1 hour)
    redis.expire(f"user:{user_id}:session_clicks", 3600)
```

---

## Latency vs Freshness Trade-off

| Feature Type | Computation Cost | Latency | Freshness | Use Case |
|---|---|---|---|---|
| Offline batch | High (Spark cluster) | Hours-Days | Stale | Historical patterns |
| Streaming | Medium (Kafka+Flink) | Seconds-Minutes | Fresh | Recent activity |
| Request-time | Low (simple logic) | Milliseconds | Real-time | Current context |

---

## Key Takeaways

1. **Offline for history**: Complex aggregations on historical data
2. **Online for now**: Current session, real-time context
3. **Hybrid is common**: Use both types in same model
4. **Latency budget**: Offline can be slow, online must be <100ms
5. **Freshness SLA**: Offline features can be hours old, online must be seconds

**Staff-level principle**: Choose computation pattern based on feature requirements, not what's trendy. Batch is simpler and cheaper if you don't need real-time.
