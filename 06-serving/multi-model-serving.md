# Multi-Model Serving & Multi-Tenancy

**The problem**: Serving 50 models on shared infrastructure. How to isolate, allocate resources, and prevent one model from affecting others?

**Deployment patterns**:

**1. Single model per instance**:
- Each model gets dedicated server/container
- Pros: Full isolation
- Cons: Low utilization (many idle servers)

**2. Multi-model single instance**:
- One server serves multiple models
- Models loaded/unloaded dynamically
- Pros: High utilization
- Cons: Models compete for memory/CPU

**3. Model router + model servers**:
```
Request → Router → Model A server (4 replicas)
                 → Model B server (2 replicas)
                 → Model C server (1 replica)
```
- Router sends request to appropriate model server
- Each model has separate resource pool
- Pros: Balance isolation and utilization

**Resource allocation**:

**CPU/memory quotas**:
```yaml
model_a:
  cpu: 4 cores
  memory: 8GB
  max_requests_per_second: 100

model_b:
  cpu: 2 cores
  memory: 4GB
  max_requests_per_second: 50
```

**GPU sharing**:
- MPS (Multi-Process Service): Share GPU across models
- Cons: Performance interference (hard to predict)

**Model loading strategies**:

**1. Preload all models**:
- All models in memory at startup
- Pros: Fast inference
- Cons: High memory usage

**2. Lazy loading**:
- Load model on first request
- Pros: Low memory
- Cons: First request slow (load time)

**3. LRU eviction**:
- Keep N most recently used models in memory
- Evict least recently used when memory full
- Pros: Balance memory and performance

**Traffic isolation**:

**Rate limiting per model**:
```python
if request_rate(model_id) > rate_limit(model_id):
    return 429  # Too Many Requests
```

**Priority queues**:
- Production models get priority over dev models
- High-value customers get priority

**Staff-level principle**: Multi-model serving requires resource isolation, dynamic loading, and rate limiting. Don't let one model DOS all others.
