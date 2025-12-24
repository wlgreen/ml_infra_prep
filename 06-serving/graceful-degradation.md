# Graceful Degradation & Fallbacks

**The principle**: When ML system fails, degrade gracefully. Serve simple fallback rather than error.

**Degradation hierarchy** (best to worst):

**1. Full ML prediction** (ideal):
- Latest model, fresh features
- Best quality

**2. Cached prediction**:
- Stale prediction from cache (5 min old)
- Slightly worse quality, but acceptable

**3. Simpler model**:
- Lightweight fallback model (GBDT instead of transformer)
- Faster, lower quality, but better than nothing

**4. Heuristic**:
- Rule-based fallback (recommend popular items)
- No ML, but reasonable baseline

**5. Default**:
- Static default (return empty results)
- Last resort

**Example: Recommendation system**:
```python
def get_recommendations(user_id):
    try:
        # Try full ML model (100ms)
        return ml_model.predict(user_id, timeout=100ms)
    except Timeout:
        # Fallback to cache
        cached = cache.get(user_id)
        if cached:
            return cached
        
        # Fallback to simple model
        try:
            return simple_model.predict(user_id, timeout=50ms)
        except:
            # Fallback to popular items
            return get_popular_items(user_id.category)
```

**Feature degradation**:
```python
def get_features(user_id):
    features = {}
    
    # Try real-time features
    try:
        features['recent_clicks'] = realtime_store.get(user_id, timeout=20ms)
    except Timeout:
        features['recent_clicks'] = 0  # Default

    # Try cached features
    features['user_history'] = cache.get(user_id, default=DEFAULT_HISTORY)
    
    return features
```

**Circuit breaker pattern**:
```python
class CircuitBreaker:
    def __init__(self, failure_threshold=5, timeout=60):
        self.failures = 0
        self.state = 'CLOSED'  # CLOSED = normal, OPEN = failing

    def call(self, func):
        if self.state == 'OPEN':
            raise CircuitBreakerOpen("Service is down, using fallback")
        
        try:
            result = func()
            self.failures = 0  # Reset on success
            return result
        except Exception:
            self.failures += 1
            if self.failures >= self.failure_threshold:
                self.state = 'OPEN'  # Stop calling failing service
            raise

# Usage
breaker = CircuitBreaker()

def get_prediction(user_id):
    try:
        return breaker.call(lambda: ml_service.predict(user_id))
    except CircuitBreakerOpen:
        return fallback_prediction(user_id)
```

**Monitoring degradation**:
```python
metrics.increment('predictions.full_ml')       # 95% of requests
metrics.increment('predictions.cached')         # 3% of requests
metrics.increment('predictions.fallback')       # 2% of requests

if fallback_rate > 5%:
    alert("High fallback rate, ML system degraded")
```

**Staff-level principle**: Never return errors when ML fails. Always have fallback (cache, simple model, heuristic). Monitor fallback rate to detect degradation.
