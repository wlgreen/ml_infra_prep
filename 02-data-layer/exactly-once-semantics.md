# Exactly-Once vs At-Least-Once Semantics
## Delivery Guarantees in Streaming

**The problem**: Your streaming pipeline processes a payment event. The pipeline crashes after processing but before checkpointing. Does the payment get processed twice?

---

## Delivery Semantics

### 1. At-Most-Once

**Guarantee**: Message delivered 0 or 1 times (might be lost)

**How**: Acknowledge before processing
```python
message = consumer.poll()
consumer.commit(message.offset)  # Ack first
process(message)  # If this crashes, message lost
```

**Use case**: Logging, metrics (loss tolerable)

---

### 2. At-Least-Once

**Guarantee**: Message delivered 1 or more times (might duplicate)

**How**: Acknowledge after processing
```python
message = consumer.poll()
process(message)  # Process first
consumer.commit(message.offset)  # If this crashes before commit, reprocess
```

**Use case**: Most ML pipelines (duplicates handled by deduplication)

---

### 3. Exactly-Once

**Guarantee**: Message delivered exactly 1 time (no loss, no duplicates)

**How**: Transactional processing (Kafka, Flink)
```python
# Atomic: process + commit in single transaction
with transaction:
    message = consumer.poll()
    process(message)
    consumer.commit(message.offset)

# Either both succeed or both fail (no partial state)
```

**Use case**: Financial transactions, billing

---

## Exactly-Once in Practice

**Challenge**: True exactly-once requires distributed transactions (expensive)

**Practical approach**: At-least-once + idempotent processing

**Idempotent processing**: Processing same message twice has same effect as once

**Example**:
```python
def process_event(event):
    # Check if already processed
    if db.exists(event.id):
        return  # Already processed, skip
    
    # Process
    features = compute_features(event)
    
    # Write with event ID (atomic)
    db.write(event.id, features)  # Duplicate writes are safe (same result)
```

---

## Deduplication Strategies

**1. Event ID tracking**
- Store processed event IDs in database
- Skip if already seen
- TTL after 7 days (old events can't arrive)

**2. Deterministic writes**
- Write to same partition key
- Overwrite with same data (upsert)
- Latest write wins

**3. Windowed deduplication**
- Deduplicate within 1-hour window
- Assume events >1 hour late are lost

---

## Key Takeaways

1. **Exactly-once is expensive**: Use at-least-once + idempotency instead
2. **Idempotent processing**: Same message processed twice → same result
3. **Deduplication via event IDs**: Track processed IDs, skip duplicates
4. **Financial = exactly-once**: Payments, billing need true exactly-once
5. **ML = at-least-once**: Features, training data can tolerate duplicates with deduplication

**Staff-level principle**: Exactly-once semantics have performance cost. For ML pipelines, at-least-once + idempotent processing is sufficient and much simpler.
