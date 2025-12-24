# Training-Serving Skew: Prevention & Detection
## The Silent Model Killer 🔥⚡

**The problem**: Model has 90% accuracy in training, 70% in production. Same model, different features.

**Root cause**: Features computed differently in training vs serving.

**Example**:
```python
# Training (batch)
user_avg_rating = df.groupby('user_id')['rating'].mean()  # Uses all historical data

# Serving (online)
user_avg_rating = sum(recent_ratings) / len(recent_ratings)  # Uses only cached recent ratings

# Skew: Training sees full history, serving sees last 10 ratings
```

---

## Common Skew Sources

### 1. Different Code Paths
**Training**: Pandas/Spark (Python)
**Serving**: Custom C++/Java service

**Fix**: Shared feature computation library

### 2. Different Data Sources
**Training**: Data warehouse (complete, historical)
**Serving**: Redis cache (partial, recent)

**Fix**: Online/offline feature store

### 3. Time Leakage
**Training**: Feature uses future data
**Serving**: Feature only has past data

**Example**:
```python
# Training (WRONG - uses future)
user_clicks_next_week = df[df['date'] == user_date + 7days]['clicks'].sum()

# Leaks future into past → inflated offline metrics
```

---

## Prevention Strategies

**1. Shared Computation**
- Single feature definition for training and serving
- Compile to different backends (Spark for batch, C++ for online)

**2. Feature Store**
- Centralized feature computation
- Guarantees training-serving parity

**3. Point-in-Time Correctness**
- Features computed with only data available at prediction time
- No future leakage

---

## Detection Methods

**1. Shadow Mode**
- Run training feature computation on live traffic
- Compare with serving features
- Alert if >1% mismatch

**2. Feature Distribution Monitoring**
- Track feature distributions in training vs production
- Alert if distributions diverge

**3. Model Performance Monitoring**
- Offline metrics: 90% accuracy
- Online metrics: 70% accuracy
- Large gap signals skew

---

## Key Takeaways

1. **Different code = skew risk**: Training and serving must use same feature logic
2. **Feature store helps**: Centralizes computation, ensures parity
3. **Point-in-time correctness**: Features only use data available at prediction time
4. **Monitor for skew**: Compare feature distributions training vs serving
5. **Shadow mode catches it**: Run training logic on live traffic, detect mismatches

**Staff-level principle**: Training-serving skew is the #1 cause of offline-online metric divergence. Prevent with shared computation; detect with shadow mode.
