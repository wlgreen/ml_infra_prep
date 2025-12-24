# Feature Versioning & Lineage
## Tracking Feature Evolution

**The problem**: You change user_age calculation from floor(days/365) to exact years. Old models expect old calculation. How do you deploy without breaking them?

**Solution**: Feature versioning.

---

## Why Versioning Matters

**Scenario**: Change feature definition
```python
# V1: Age as integer years
user_age_v1 = floor((today - birth_date).days / 365)

# V2: Age as float (more precise)
user_age_v2 = (today - birth_date).days / 365.25
```

**Problem**:
- Model A trained on V1 (expects int)
- Model B trained on V2 (expects float)
- Changing feature globally breaks one of them

---

## Versioning Strategies

### Strategy 1: Version in Name

**Pattern**: Include version in feature name

```python
features = [
    "user_age_v1",  # Old models use this
    "user_age_v2"   # New models use this
]

# Both versions coexist
# Deprecate v1 after all models migrate
```

**Pros**: Simple, explicit
**Cons**: Feature namespace pollution

### Strategy 2: Schema Versioning

**Pattern**: Feature store tracks schema versions

```python
# Request features with version
features = feature_store.get_features(
    user_id=123,
    features=["user_age"],
    version="v2"  # Specify which version
)

# Feature store serves correct version
```

**Pros**: Clean namespace
**Cons**: Requires feature store support

---

## Feature Lineage

**What it tracks**: How was this feature computed?

**Metadata**:
- Source data (which tables/events)
- Computation logic (code version)
- Dependencies (other features used)
- Timestamp (when computed)

**Example**:
```python
feature_metadata = {
    "name": "user_avg_purchase_value",
    "version": "v2",
    "source_tables": ["purchases", "users"],
    "dependencies": ["user_total_spent", "user_purchase_count"],
    "computation": "total_spent / purchase_count",
    "code_version": "commit:abc123",
    "computed_at": "2024-01-15T10:00:00Z"
}
```

**Use cases**:
- Debugging: Why did feature value change?
- Impact analysis: Which models use this feature?
- Compliance: Audit trail for regulatory requirements

---

## Migration Workflow

**Timeline for feature changes**:

**Week 1**: Add feature V2, keep V1
- Both versions running
- New models use V2
- Old models still use V1

**Week 4**: Retrain old models on V2
- Validate performance
- Deploy updated models

**Week 6**: Deprecate V1
- Mark V1 as deprecated
- Remove V1 after grace period

**Total**: 6-8 weeks for safe migration

---

## Feature Deprecation

**Process**:
1. **Mark deprecated**: Add warning logs when V1 accessed
2. **Monitor usage**: Track which models still use V1
3. **Notify owners**: Email teams using V1 to migrate
4. **Grace period**: 4-6 weeks
5. **Remove**: Delete deprecated version

**Automated checks**:
```python
def get_feature(name, version):
    if version in DEPRECATED_VERSIONS:
        log_warning(f"{name}:{version} is deprecated, migrate to v{LATEST_VERSION}")
        metrics.increment("deprecated_feature_access")
    
    return compute_feature(name, version)
```

---

## Key Takeaways

1. **Version features**: Changes break models, version to allow gradual migration
2. **Lineage tracking**: Know how features were computed, for debugging and compliance
3. **Deprecation process**: Mark deprecated → notify → grace period → remove
4. **6-8 week migration**: Don't rush, validate each model on new version
5. **Coexistence period**: Run old and new versions in parallel during migration

**Staff-level principle**: Feature changes are breaking changes. Version features, maintain lineage, and plan multi-week migrations to avoid breaking production models.
