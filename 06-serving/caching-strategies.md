# Caching Layers & Invalidation

**The insight**: Many requests are identical or similar. Cache predictions instead of recomputing.

**Caching layers**:

**1. Prediction cache** (exact match):
```python
cache_key = hash((user_id, item_id, timestamp_rounded_to_minute))
prediction = cache.get(cache_key)

if prediction is None:
    prediction = model.predict(user_id, item_id)
    cache.set(cache_key, prediction, ttl=60)  # 1-minute TTL
```

**Hit rate**: 30-60% for recommendation systems

**2. Feature cache** (intermediate layer):
```python
features = feature_cache.get(user_id)

if features is None:
    features = fetch_and_compute_features(user_id)
    feature_cache.set(user_id, features, ttl=300)  # 5-minute TTL
```

**Benefit**: Faster than fetching from database

**3. Embedding cache** (pre-computed embeddings):
```python
user_embedding = embedding_cache.get(user_id)  # Precomputed offline

# Only compute item embedding on-demand
item_embedding = model.encode_item(item_id)
```

**Invalidation strategies**:

**1. TTL (Time-to-live)**:
- Cache expires after N seconds
- Pros: Simple
- Cons: Might serve stale data or invalidate unnecessarily

**2. Event-based**:
- Invalidate when underlying data changes
```python
# User updates profile → invalidate user features
on_user_update(user_id):
    feature_cache.delete(user_id)
```

**3. Versioning**:
- Include version in cache key
```python
cache_key = f"{user_id}:{feature_version}"
```
- Deploy new version → automatically uses new cache keys

**Cache stampede prevention**:
```python
def get_with_lock(key):
    value = cache.get(key)
    if value is None:
        lock = acquire_lock(key, timeout=1s)
        if lock:
            value = expensive_computation(key)
            cache.set(key, value)
            release_lock(key)
        else:
            wait_for_lock_release()
            value = cache.get(key)  # Another thread computed it
    return value
```

**Staff-level principle**: Caching is the cheapest optimization. Always cache before optimizing model/hardware. Invalidation is hard—use TTL for simplicity.
