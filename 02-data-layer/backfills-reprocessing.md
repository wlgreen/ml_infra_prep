# Backfills & Reprocessing Strategies
## Fixing Historical Data

**The scenario**: You discover a bug in feature engineering that's been live for 3 months. All features computed in that period are wrong. You need to recompute 3 months of features. How?

---

## Why Backfills Are Needed

**Common triggers**:
1. **Bug fixes**: Incorrect feature computation
2. **Schema changes**: New field added, need to populate historical data
3. **Model retraining**: Need features recomputed with new logic
4. **Data quality issues**: Source data was corrupted, now fixed

---

## Backfill Patterns

### Pattern 1: Offline Batch Backfill

**Use case**: Recompute 3 months of daily features

**Approach**:
```python
# Reprocess each day in parallel
for date in daterange(start="2024-01-01", end="2024-03-31"):
    features = compute_features_for_date(date)
    write_to_feature_store(features, partition=date)

# Run as Spark/Airflow job
# Duration: Hours to days depending on data volume
```

**Pros**: Simple, can run in parallel
**Cons**: Takes time, resource-intensive

### Pattern 2: Incremental Backfill

**Use case**: Recompute while serving live traffic

**Approach**:
```
1. Backfill oldest data first (least important)
2. Gradually move forward in time
3. Live traffic uses mix of old and new features
4. After backfill complete, all traffic on new features
```

**Pros**: Lower risk, gradual migration
**Cons**: Complex (two versions coexist)

---

## Handling Dependencies

**Problem**: Feature B depends on Feature A. If you backfill B before A, it will use old (wrong) values of A.

**Solution**: Topological sort of feature dependencies
```python
# Compute dependency graph
dependencies = {
    "feature_A": [],
    "feature_B": ["feature_A"],
    "feature_C": ["feature_A", "feature_B"]
}

# Backfill in order: A → B → C
for feature in topological_sort(dependencies):
    backfill_feature(feature, start_date, end_date)
```

---

## Resource Management

**Problem**: Backfill consumes 10× normal compute (reprocessing months of data)

**Solutions**:
1. **Off-peak hours**: Run backfill at night/weekends
2. **Separate cluster**: Don't impact production pipelines
3. **Rate limiting**: Throttle to avoid overwhelming downstream
4. **Spot instances**: Use cheaper preemptible VMs

---

## Validation

**Before shipping backfill**:
1. **Sample validation**: Compare old vs new features on 1 day
2. **Statistical checks**: Distribution of new features looks reasonable
3. **Model validation**: Retrain model on backfilled features, check offline metrics

**After backfill**:
1. **Completeness check**: All dates have data
2. **Consistency check**: No gaps or duplicates
3. **Downstream health**: Models consuming features still healthy

---

## Key Takeaways

1. **Plan for backfills**: Assume you'll need to reprocess data, design for it
2. **Dependency ordering**: Backfill features in topological order of dependencies
3. **Validate before shipping**: Sample checks, statistical validation, model validation
4. **Resource management**: Use separate compute, off-peak hours
5. **Incremental is safer**: Gradual backfill reduces risk vs big-bang

**Staff-level principle**: Backfills are routine in production ML. Design pipelines to be rerunnable with configurable date ranges from day one.
