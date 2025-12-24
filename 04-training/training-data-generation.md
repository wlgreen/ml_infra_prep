# Training Data Generation & Anti-Leak

**The problem**: Training data contains future information → model learns to "cheat" → fails in production.

**Data leakage examples**:

**1. Temporal leakage**
```python
# BAD: Uses future data
train_df = df[df['date'] < '2024-01-01']
train_df['user_avg_rating'] = df.groupby('user_id')['rating'].mean()  # Uses ALL data including future

# GOOD: Only past data
train_df['user_avg_rating'] = (
    df[df['date'] < '2024-01-01']
    .groupby('user_id')['rating'].mean()
)
```

**2. Label leakage**
```python
# BAD: Feature derived from label
features['price_deviation_from_sold_price'] = features['price'] - label['sold_price']

# Leak: Feature uses label information
```

**3. Test set leakage**
```python
# BAD: Normalize using all data
scaler.fit(all_data)  # Includes test set
train_scaled = scaler.transform(train_data)

# GOOD: Normalize using train only
scaler.fit(train_data)
train_scaled = scaler.transform(train_data)
test_scaled = scaler.transform(test_data)
```

**Anti-leak checks**:
- Features only use data from before prediction time
- No label information in features
- Train/test split before any preprocessing

**Point-in-time correctness**: For each training example at time T, features use only data from before T.

**Staff-level principle**: Data leakage is the #1 reason for offline-online performance gaps. Always validate point-in-time correctness.
