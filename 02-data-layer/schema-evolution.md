# Schema Evolution & Backwards Compatibility
## Changing Data Without Breaking Everything

**The problem**: You need to add a new field to your data schema. 50 downstream consumers depend on the current schema. How do you migrate without breaking them all?

---

## Backward-Compatible Changes

### Safe Changes (No Breaking)

**1. Add optional field with default**
```python
# Old schema
{
    "user_id": "123",
    "age": 25
}

# New schema (backward compatible)
{
    "user_id": "123",
    "age": 25,
    "country": "US"  # New field, optional, has default
}

# Old readers still work (ignore new field)
```

**2. Add new table/collection**
- Don't modify existing tables
- Create new table with new schema
- Migrate consumers gradually

**3. Deprecate field (but keep it)**
```python
# Mark deprecated but keep for 6 months
{
    "user_id": "123",
    "age": 25,  # Deprecated, use date_of_birth instead
    "date_of_birth": "1999-01-01"  # New field
}
```

---

## Breaking Changes (Require Migration)

### Unsafe Changes

**1. Remove field**
- Breaks readers expecting that field
- Need migration: remove from readers first, then from schema

**2. Rename field**
- Same as remove + add
- Need dual-write period

**3. Change field type**
```python
# Old: age is int
{"age": 25}

# New: age is string (BREAKING)
{"age": "25"}

# Readers expecting int will crash
```

---

## Migration Strategies

### Strategy 1: Dual-Write Period

**Timeline**:
1. Add new field (old field still exists)
2. Update writers to populate both fields
3. Update readers to use new field
4. Remove old field after all readers migrated

**Duration**: 2-4 weeks

### Strategy 2: Schema Versioning

**Pattern**: Include schema version in data
```python
# V1
{
    "schema_version": 1,
    "user_id": "123",
    "age": 25
}

# V2
{
    "schema_version": 2,
    "user_id": "123",
    "date_of_birth": "1999-01-01"
}

# Reader handles both
def read_age(data):
    if data["schema_version"] == 1:
        return data["age"]
    elif data["schema_version"] == 2:
        return calculate_age(data["date_of_birth"])
```

---

## Key Takeaways

1. **Additive changes are safe**: Adding optional fields doesn't break readers
2. **Removals are dangerous**: Always deprecate before removing
3. **Dual-write for migrations**: Support both old and new for transition period
4. **Schema versioning**: Explicit versions help readers handle multiple formats
5. **Communicate changes**: Notify downstream consumers weeks in advance

**Staff-level principle**: Schema changes are organizational changes. The technical part is easy; coordinating 10 teams to migrate is hard.
