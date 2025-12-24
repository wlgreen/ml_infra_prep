# Control Plane vs Data Plane
#mental-models #reliability #architecture

← [[README|Mental Models]] | [[00-index|Index]]

---

## What This Separation Means

**Definition**:
- **Control Plane**: Configuration, orchestration, versioning, metadata management (slow, infrequent)
- **Data Plane**: Actual data processing, feature computation, model inference (fast, continuous)

**Why it exists**: Mixing configuration with hot path processing causes:
- Cascading failures (config service down → serving stops)
- Deployment coupling (can't change config without redeploying serving)
- Performance degradation (fetching config per request adds latency)
- Difficult testing (can't test serving without control plane)

**Staff-level insight**: This separation is **the foundation of reliable ML systems**. Senior engineers might build it accidentally; Staff engineers design it intentionally from the start.

---

## The Fundamental Principle

```
╔══════════════════════════════════════╗
║         CONTROL PLANE                ║
║  (Configuration, Orchestration)      ║
║                                      ║
║  • Model Registry                    ║
║  • Feature Definitions               ║
║  • Experiment Config                 ║
║  • Routing Rules                     ║
║  • Deployment Orchestration          ║
║                                      ║
║  Characteristics:                    ║
║  - Low frequency (updates per hour)  ║
║  - Can tolerate higher latency       ║
║  - Strong consistency needed         ║
║  - Small data volume                 ║
╚══════════════════════════════════════╝
            ↓ (versioned, cached)
╔══════════════════════════════════════╗
║          DATA PLANE                  ║
║  (Processing, Inference)             ║
║                                      ║
║  • Feature Computation               ║
║  • Model Inference                   ║
║  • Logging                           ║
║  • Caching                           ║
║                                      ║
║  Characteristics:                    ║
║  - High frequency (1000s QPS)        ║
║  - Low latency critical (<100ms)     ║
║  - Eventual consistency acceptable   ║
║  - Large data volume                 ║
╚══════════════════════════════════════╝
```

**Golden rule**: Data plane must function (possibly degraded) when control plane is unavailable.

---

## Concrete Examples in ML Systems

### Example 1: Model Serving Architecture

#### Control Plane Components

**Model Registry**:
- Stores model binaries, metadata, lineage
- Answers: "What's the latest model version?"
- Updated: Every few hours (new training run completes)
- Failure impact: Can't deploy new models, but serving continues

**Experiment Configuration Service**:
- Stores A/B test assignments (user_id → model_version)
- Answers: "Which model should this user see?"
- Updated: When experiments start/stop (few times per day)
- Failure impact: Fall back to default model for all users

**Feature Definition Registry**:
- Stores feature schemas, computation logic, versions
- Answers: "What features does model v123 expect?"
- Updated: When new features are added (few times per week)
- Failure impact: Can't deploy models with new features, but serving continues

#### Data Plane Components

**Feature Serving Service**:
- Computes/fetches features for inference
- Queries: 1000s per second
- Latency: 20-50ms p99
- **Uses cached feature definitions** from control plane (refreshed every 5 min)

**Model Inference Service**:
- Runs models to generate predictions
- Queries: 1000s per second
- Latency: 30-80ms p99
- **Uses cached model binaries** loaded at startup (refreshed on deployment signal)

**Logging Service**:
- Records predictions, features, outcomes
- Writes: 1000s per second
- **Uses cached schema** for event structure

#### Interface: How Data Plane Queries Control Plane

**Bad (naive) approach** 🔥:
```python
def serve_request(user_id):
    # Queries control plane synchronously in hot path
    model_version = experiment_service.get_model_version(user_id)  # 10ms!
    model = model_registry.load_model(model_version)  # 500ms!
    feature_schema = feature_registry.get_schema(model_version)  # 10ms!

    features = compute_features(user_id, feature_schema)
    return model.predict(features)
```

**Problems**:
- Added 520ms to serving latency
- Control plane failure → serving fails
- Control plane becomes bottleneck (must handle serving QPS)

**Good (Staff-level) approach** ✅:
```python
# Data plane: Caches control plane state
class ServingService:
    def __init__(self):
        # Load model at startup, not per request
        self.model_cache = ModelCache()
        self.experiment_config_cache = ExperimentConfigCache(refresh_interval=60)
        self.feature_schema_cache = FeatureSchemaCache(refresh_interval=300)

        # Start background threads to refresh caches
        self.model_cache.start_background_refresh()
        self.experiment_config_cache.start_background_refresh()

    def serve_request(self, user_id):
        # All control plane queries served from cache (< 1ms)
        model_version = self.experiment_config_cache.get_model_version(user_id)
        model = self.model_cache.get_model(model_version)  # Already loaded
        feature_schema = self.feature_schema_cache.get_schema(model_version)

        features = compute_features(user_id, feature_schema)
        return model.predict(features)
```

**Improvements**:
- Control plane queries happen in background (not in critical path)
- Serving continues if control plane is down (uses last cached state)
- Control plane handles low QPS (just cache refreshes, not serving traffic)
- Latency: ~0.5ms overhead instead of 520ms

---

### Example 2: Feature Store Architecture

#### Control Plane: Feature Definitions

```python
# Control plane: Feature definition metadata
feature_definition = {
    "name": "user_click_count_7d",
    "version": "v2",
    "type": "int64",
    "computation": {
        "offline": "SELECT user_id, COUNT(*) FROM clicks WHERE timestamp > NOW() - INTERVAL 7 DAY",
        "online": "redis.get(f'user:{user_id}:clicks_7d')",
    },
    "freshness_sla": "5 minutes",
    "dependencies": ["click_events_stream"],
}
```

Updated: When feature logic changes (rare, maybe weekly)
Stored: In feature registry (control plane)
Consumed by: Both offline and online feature computation pipelines

#### Data Plane: Feature Computation

**Offline computation** (batch):
```python
# Runs daily, reads feature definitions from registry
def compute_offline_features(date):
    feature_defs = feature_registry.get_all_features()  # Control plane query (once per job)

    for feature_def in feature_defs:
        # Execute SQL from definition
        df = spark.sql(feature_def['computation']['offline'])
        df.write.parquet(f"s3://features/{feature_def['name']}/{date}/")
```

**Online computation** (streaming):
```python
# Runs continuously, refreshes definitions every 5 min
class OnlineFeatureComputer:
    def __init__(self):
        self.feature_defs = feature_registry.get_all_features()  # Cache
        self.refresh_task = schedule_refresh(interval=300)  # 5 min

    def process_event(self, event):
        # Use cached definitions, don't query control plane
        for feature_def in self.feature_defs:
            if event.type in feature_def['dependencies']:
                compute_and_store(event, feature_def)  # Update Redis
```

**Separation benefit**: Online computation continues even if feature registry is down (uses cached definitions).

---

## Why This Separation Matters: Failure Scenarios

### Scenario 1: Control Plane Outage

**Without separation** 🔥:
- Feature service can't fetch feature definitions
- Model serving can't query experiment config
- **Serving stops completely** → 100% error rate

**With separation** ✅:
- Data plane uses cached state
- Serving continues with last-known configuration
- **Graceful degradation**: Can't deploy new models, but existing traffic unaffected

### Scenario 2: Model Deployment

**Without separation** 🔥:
```
1. Upload new model to registry
2. Model service must restart to load new model
3. During restart: 30-60s downtime
4. All users see errors during deployment
```

**With separation** ✅:
```
1. Upload new model to registry (control plane)
2. Control plane signals data plane: "new model available"
3. Data plane loads new model in background (multi-versioning)
4. Once loaded, switch traffic (< 1ms)
5. Zero downtime deployment
```

### Scenario 3: Experiment Configuration Change

**Requirement**: Increase canary from 5% → 10% traffic

**Without separation** 🔥:
- Update config in control plane
- Model service queries control plane per request
- Config change propagates immediately but adds latency
- If control plane is slow → serving latency spikes

**With separation** ✅:
- Update config in control plane
- Data plane refreshes cache in background (next refresh cycle, ~1 min)
- No latency impact on serving
- Gradual rollout (different servers refresh at different times)

---

## Design Patterns for Control/Data Plane Interface

### Pattern 1: Background Polling with TTL Cache

**When to use**: Control plane state changes infrequently

```python
class ConfigCache:
    def __init__(self, control_plane_client, refresh_interval=60, ttl=300):
        self.client = control_plane_client
        self.cache = {}
        self.last_refresh = 0
        self.refresh_interval = refresh_interval
        self.ttl = ttl

        # Start background refresh thread
        threading.Thread(target=self._refresh_loop, daemon=True).start()

    def get(self, key):
        # Serve from cache (fast, never blocks)
        if key in self.cache and time.time() - self.cache[key]['timestamp'] < self.ttl:
            return self.cache[key]['value']

        # If cache miss/expired, return None but don't block on control plane
        return None

    def _refresh_loop(self):
        while True:
            try:
                # Query control plane in background
                new_config = self.client.fetch_config()
                self.cache.update(new_config)
                self.last_refresh = time.time()
            except Exception as e:
                log.error(f"Control plane refresh failed: {e}")
                # Continue serving with stale cache

            time.sleep(self.refresh_interval)
```

**Tradeoff**:
- **Pro**: Control plane failure doesn't impact serving latency
- **Con**: Data plane might serve stale config (up to `ttl` seconds old)

**When acceptable**: Config changes don't need immediate propagation (most ML use cases)

### Pattern 2: Push-Based Updates with Event Stream

**When to use**: Control plane changes must propagate quickly

```python
class ConfigCache:
    def __init__(self, event_stream):
        self.cache = {}

        # Subscribe to control plane events
        event_stream.subscribe(topic="config_updates", callback=self._on_update)

    def _on_update(self, event):
        # Control plane pushes updates to data plane
        self.cache[event.key] = event.value
        log.info(f"Config updated: {event.key} -> {event.value}")

    def get(self, key):
        return self.cache.get(key)
```

**Tradeoff**:
- **Pro**: Fast propagation (seconds instead of minutes)
- **Con**: Requires event infrastructure (Kafka, Pub/Sub)
- **Con**: Still need fallback for event stream failures

**When necessary**: Experiment assignments that must be consistent across requests

### Pattern 3: Versioned State with Atomic Swaps

**When to use**: Need atomic updates to complex state (e.g., model + feature schema)

```python
class VersionedModelCache:
    def __init__(self):
        self.current_version = "v1"
        self.models = {"v1": load_model("v1")}  # Preload

        threading.Thread(target=self._check_for_updates, daemon=True).start()

    def _check_for_updates(self):
        while True:
            latest_version = model_registry.get_latest_version()

            if latest_version != self.current_version:
                # Load new model in background
                new_model = load_model(latest_version)

                # Atomic swap
                self.models[latest_version] = new_model
                self.current_version = latest_version

                # Cleanup old versions
                old_versions = [v for v in self.models if v != latest_version]
                for v in old_versions:
                    del self.models[v]

            time.sleep(60)

    def predict(self, features):
        # Always use current version (atomic read)
        model = self.models[self.current_version]
        return model.predict(features)
```

**Tradeoff**:
- **Pro**: Zero-downtime deployments
- **Pro**: Instant rollback (just swap back)
- **Con**: Higher memory usage (multi-versioning)

---

## Common Mistakes and How to Fix Them

### Mistake 1: Querying Control Plane in Request Path 🔥

**Symptom**:
- Serving latency correlated with control plane latency
- Control plane outage causes serving failures

**Example**:
```python
# BAD: Queries control plane synchronously
def serve(user_id):
    experiment_config = config_service.get_experiment(user_id)  # 10ms
    model_version = experiment_config['model_version']
    model = model_service.load_model(model_version)  # 500ms
    return model.predict(features)
```

**Fix**:
- Cache control plane state in data plane
- Refresh cache in background
- Serve from cache in request path (< 1ms)

### Mistake 2: No Fallback When Control Plane Fails 🔥

**Symptom**:
- Control plane outage → serving returns errors

**Example**:
```python
# BAD: No fallback
def serve(user_id):
    try:
        experiment_config = config_cache.get(user_id)
    except CacheMissError:
        raise Exception("Config not available")  # Serving fails
```

**Fix**:
```python
# GOOD: Fallback to default
def serve(user_id):
    experiment_config = config_cache.get(user_id)

    if experiment_config is None:
        # Fallback: Use default model
        log.warn(f"Config cache miss for {user_id}, using default")
        experiment_config = DEFAULT_CONFIG

    model = model_cache.get(experiment_config['model_version'])
    return model.predict(features)
```

### Mistake 3: Tight Coupling Between Control and Data Plane 🔥

**Symptom**:
- Can't deploy control plane without redeploying data plane
- Can't test data plane without running control plane

**Example**:
- Control plane and data plane in same codebase
- Shared database with tight schema coupling
- No versioning of interface contracts

**Fix**:
- Define clear API contracts (protobuf, OpenAPI)
- Version all interfaces
- Use feature flags to decouple deployments
- Integration tests with mocked control plane

---

## Interview Application

### Question: "Design a model serving system that handles 10K QPS"

#### Weak Answer (Senior-level)
"We'll deploy models using TensorFlow Serving. We'll store model versions in a model registry. When a request comes in, we'll query the registry to get the latest version, load it, and run inference."

**Red flags**:
- No mention of control/data plane separation
- Querying registry per request (latency + reliability issue)
- No discussion of failure modes

#### Strong Answer (Staff-level)
"I'll design this with clear control/data plane separation:

**Control Plane**:
- Model Registry: Stores model binaries, metadata, versions
- Deployment Service: Orchestrates canary/shadow/production rollouts
- Updated infrequently (every few hours when new models are trained)

**Data Plane**:
- Model Serving: Loads models in memory, runs inference
- Handles 10K QPS with p99 latency < 100ms
- Caches control plane state (model versions, routing rules)

**Interface**:
- Data plane polls control plane every 60s for new model versions
- When new version detected, loads in background (30s load time)
- Atomic swap to new version (zero downtime)
- If control plane fails, continues serving with last-loaded model

This separation ensures:
1. Control plane failure doesn't impact serving (reliability)
2. No control plane queries in hot path (latency)
3. Can deploy new models without restarting serving (zero downtime)
4. Can test serving independently (testability)

Let me now drill into the data plane architecture for 10K QPS..."

**Why this is Staff-level**:
- Proactively applies control/data plane mental model
- Discusses interface contract (polling, caching)
- Identifies failure modes and mitigations
- Shows operational awareness (zero downtime, testability)

---

## Advanced: Control Plane Consistency Models

### Strong Consistency (When Needed)

**Use case**: Experiment assignment consistency
- User must see same model variant across sessions
- Can't have user switch variants mid-experiment

**Implementation**:
- Control plane: Consistent assignment store (e.g., MySQL with transactions)
- Data plane: Cache assignments with long TTL (1 hour+)
- Trade latency for correctness (acceptable for assignments)

### Eventual Consistency (Often Sufficient)

**Use case**: Feature definitions, model versions
- Changes propagate within minutes (not seconds)
- Temporary inconsistency is acceptable

**Implementation**:
- Control plane: Eventually consistent store (e.g., S3, DynamoDB)
- Data plane: Background polling with TTL cache
- Fast and cheap, sufficient for most ML use cases

**Staff insight**: Don't use strong consistency unless required. Eventual consistency is cheaper, faster, and more reliable.

---

## Summary: Key Takeaways

1. **Control plane = configuration, orchestration** (slow, infrequent, small data)
2. **Data plane = processing, inference** (fast, continuous, large data)
3. **Data plane must function when control plane fails** (graceful degradation)
4. **Cache control plane state in data plane** (background refresh, not synchronous queries)
5. **Separation enables**:
   - Reliability (failures don't cascade)
   - Performance (no control plane queries in hot path)
   - Agility (deploy control/data plane independently)
   - Testability (test data plane without control plane)

**Interview relevance**: Showing control/data plane separation is a **strong Staff-level signal**.

---

**Related Notes**:
- [[end-to-end-system|End-to-End System]] - Where control/data plane fit in overall architecture
- [[../06-serving/model-serving-architecture|Model Serving]] - Control/data plane in serving systems
- [[../10-reliability/failure-modes|Failure Modes]] - How control/data plane failures propagate
- [[../08-experimentation/assignment-consistency|Assignment Consistency]] - Control plane for experiments

← [[README|Mental Models]] | [[00-index|Index]]
