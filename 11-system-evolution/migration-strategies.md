# Migration Strategies
## Zero-Downtime Transitions ⚡🔥

**The challenge**: Migrate from old system to new system without downtime, data loss, or breaking changes for users.

---

## Migration Patterns

### Pattern 1: Dual-Write

**Use case**: Migrating data storage (old DB → new DB)

**Steps**:
1. **Dual write**: Write to both old and new systems
2. **Backfill**: Copy historical data old → new
3. **Dual read**: Read from new, fallback to old if missing
4. **Cutover**: Read only from new
5. **Cleanup**: Stop writing to old, deprecate

**Timeline**: 2-4 weeks

**Rollback**: Stop reading from new, continue dual write

**Example**:
```python
def write_user_data(user_id, data):
    # Phase 1: Dual write
    old_db.write(user_id, data)  # Primary
    try:
        new_db.write(user_id, data)  # Shadow
    except Exception as e:
        log_error(e)  # Don't fail if new DB breaks

def read_user_data(user_id):
    # Phase 3: Dual read
    data = new_db.read(user_id)  # Primary
    if data is None:
        data = old_db.read(user_id)  # Fallback
    return data
```

---

### Pattern 2: Strangler Fig

**Use case**: Replacing large legacy system incrementally

**Steps**:
1. Build new system alongside old
2. Route new traffic to new system
3. Gradually migrate existing users new system
4. Eventually deprecate old system

**Timeline**: 6-12 months

**Example**:
```python
def route_request(user_id):
    if user_id in migrated_users:
        return new_system.handle(user_id)
    else:
        return old_system.handle(user_id)

# Gradually add users to migrated_users list
# Week 1: 1% of users
# Week 2: 5% of users
# Week 8: 50% of users
# Week 16: 100% of users
```

---

### Pattern 3: Feature Flag

**Use case**: Deploying new model alongside old

**Steps**:
1. Deploy new model (shadow mode, no traffic)
2. Enable for 1% traffic (feature flag)
3. Ramp to 10%, 50%, 100%
4. Remove old model

**Rollback**: Flip feature flag back to 0%

**Example**:
```python
def get_predictions(request):
    if feature_flag("new_model", request.user_id):
        return new_model.predict(request)
    else:
        return old_model.predict(request)
```

---

## Data Migrations

### Challenge: Schema Changes

**Problem**: Adding new field to feature store

**Bad approach**: Add field, break all readers
**Good approach**: Backward-compatible schema evolution

**Steps**:
1. Add field with default value (optional)
2. Update writers to populate new field
3. Backfill historical data
4. Update readers to use new field
5. Make field required (if needed)

**Example**:
```python
# Old schema
{
    "user_id": "123",
    "feature_a": 0.5
}

# Step 1: Add field with default
{
    "user_id": "123",
    "feature_a": 0.5,
    "feature_b": 0.0  # Default for old records
}

# Step 2-3: Writers populate, backfill runs

# Step 4: Readers use feature_b
# Step 5: Remove default, make required
```

---

## Model Migrations

### Challenge: Changing Model Architecture

**Problem**: Migrating from GBDT to neural network

**Strategy**: Shadow → Canary → Full rollout

**Timeline**:
- Shadow mode: 1 week (validate predictions, latency)
- Canary 5%: 1 week (measure metrics)
- Canary 50%: 1 week
- Full rollout: 100%

**Rollback**: Feature flag back to old model

---

## Infrastructure Migrations

### Challenge: Cloud Provider Migration

**Problem**: AWS → GCP

**Strategy**: Multi-cloud for 6 months

**Steps**:
1. Replicate data to GCP (dual write)
2. Deploy services to GCP
3. Route 10% traffic to GCP
4. Ramp to 100% over 3 months
5. Deprecate AWS after 3 months of GCP-only

**Cost**: 2× infrastructure cost during migration
**Risk mitigation**: Worth the cost for rollback capability

---

## Key Takeaways

1. **Always have rollback**: Feature flags, dual write, parallel systems
2. **Incremental is safer**: 1% → 10% → 50% → 100%, not 0% → 100%
3. **Measure at each step**: Validate metrics before proceeding
4. **Timeline: weeks to months**: Big-bang migrations always fail
5. **Cost of parallelism**: Running two systems costs 2×, worth it for de-risking

**Staff-level principle**: Migration risk is proportional to blast radius. Incremental migration with rollback reduces blast radius from "entire system" to "1% of traffic."
