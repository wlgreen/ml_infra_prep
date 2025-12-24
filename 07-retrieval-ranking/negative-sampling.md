# Negative Sampling & Training Data
## Handling Imbalanced Training Data 🔥

**The problem**: User clicks on 1 item out of 1000 shown. Training data is 1 positive : 999 negatives. Naive training fails.

**Why this is hard**: Models trained on all negatives learn to predict "no click" for everything (99.9% accuracy but useless).

**Staff-level insight**: Negative sampling strategy determines model quality. Random negatives are easy (model learns nothing), hard negatives are informative (model learns to distinguish similar items).

---

## The Imbalance Problem

**Typical click data**:
```
User sees 20 items
User clicks 1 item
Positive examples: 1
Negative examples: 19 (shown but not clicked) + millions (not shown, not clicked)

Imbalance ratio: 1:19 (shown negatives) or 1:1000000 (all possible negatives)
```

**Naive approach** (use all negatives):
```
Model learns: P(click) ≈ 0 for everything
Accuracy: 99.9% (predicts no click always)
Utility: Zero (doesn't rank anything)
```

**Solution**: Sample negatives strategically

---

## Negative Sampling Strategies

### 1. Random Sampling

**Method**: Randomly sample items user didn't interact with

**Pros**:
- Simple, fast
- Unbiased (represents true distribution)

**Cons**:
- Most random negatives are easy (very different from positive)
- Model learns nothing from easy negatives
- Slow convergence

**When to use**: Baseline, early experimentation

**Example**:
```python
def random_negative_sampling(user, positive_item, all_items, k=10):
    """Sample k random negatives"""
    negatives = []
    while len(negatives) < k:
        item = random.choice(all_items)
        if item != positive_item:
            negatives.append(item)
    return negatives
```

### 2. Hard Negative Mining

**Method**: Sample negatives that are similar to positive (hard to distinguish)

**Pros**:
- Informative (model learns fine-grained distinctions)
- Fast convergence
- Better ranking quality

**Cons**:
- Expensive (requires computing similarity to all items)
- Risk of false negatives (similar items user might actually like)

**When to use**: When ranking quality is critical

**Example**:
```python
def hard_negative_mining(user, positive_item, candidate_items, k=10):
    """
    Sample negatives similar to positive but not clicked
    """
    # Compute similarity between positive and all candidates
    similarities = compute_similarity(positive_item, candidate_items)
    
    # Sort by similarity (most similar first)
    sorted_candidates = sorted(
        zip(candidate_items, similarities),
        key=lambda x: x[1],
        reverse=True
    )
    
    # Take top-k similar items as hard negatives
    hard_negatives = [item for item, sim in sorted_candidates[:k]]
    return hard_negatives
```

### 3. In-Batch Negatives

**Method**: Use positive items from other users in the batch as negatives

**Pros**:
- Free (no extra sampling needed)
- Efficient (reuses batch items)
- Moderately hard (items are relevant to someone)

**Cons**:
- Batch size determines negative count
- False negatives possible (user A's positive might be relevant to user B)

**When to use**: Two-tower retrieval models (standard practice)

**Example**:
```python
def in_batch_negative_loss(user_embeddings, item_embeddings, batch_size):
    """
    user_embeddings: [batch_size, embed_dim]
    item_embeddings: [batch_size, embed_dim] (positives for each user)
    
    For each user, use other users' positives as negatives
    """
    # Compute all user-item similarity scores
    scores = torch.matmul(user_embeddings, item_embeddings.T)
    # scores[i, j] = similarity between user i and item j
    
    # Positive scores are on diagonal
    # Negative scores are off-diagonal
    
    # Cross-entropy loss: maximize diagonal, minimize off-diagonal
    labels = torch.arange(batch_size)  # [0, 1, 2, ..., batch_size-1]
    loss = cross_entropy(scores, labels)
    return loss
```

### 4. Stratified Sampling

**Method**: Mix easy, medium, and hard negatives

**Pros**:
- Balanced (model learns from both easy and hard examples)
- Robust (doesn't overfit to hard negatives)

**Cons**:
- Requires defining "easy" vs "hard"
- More complex implementation

**When to use**: Production systems (best practice)

**Example**:
```python
def stratified_negative_sampling(user, positive_item, k=10):
    """
    Sample k negatives:
      - 30% random (easy)
      - 40% moderately similar (medium)
      - 30% very similar (hard)
    """
    k_easy = int(0.3 * k)
    k_medium = int(0.4 * k)
    k_hard = k - k_easy - k_medium
    
    easy = random_negatives(user, positive_item, k_easy)
    medium = similarity_based_negatives(user, positive_item, k_medium, threshold=0.5)
    hard = hard_negative_mining(user, positive_item, k_hard)
    
    return easy + medium + hard
```

---

## Negative Sampling for Different Stages

### Retrieval Model Training

**Goal**: Learn embeddings that separate clicked from not-clicked

**Negative sampling**: In-batch negatives (cheap, sufficient)

**Ratio**: 1 positive : 50-200 negatives (large batch size)

**Why this works**: Retrieval optimizes for recall, doesn't need perfect precision

### Ranking Model Training

**Goal**: Learn to rank items correctly within a small set

**Negative sampling**: Hard negatives from retrieval output (realistic)

**Ratio**: 1 positive : 10-50 negatives (shown but not clicked)

**Why this matters**: Ranking sees items from retrieval, should train on similar distribution

**Example**:
```
For each clicked item:
  Negatives = other items shown to user but not clicked (realistic hard negatives)
  
This matches production: ranking model ranks items from retrieval
```

---

## Bias from Negative Sampling

### Problem: Position Bias

**Observation**: Users more likely to click items at top of list

**Issue**: Items at position 10 might be clicked if shown at position 1

**Risk**: Model learns position bias ("items at position 1 are better") instead of true relevance

**Solution**: Position-aware sampling
```python
def position_debiased_negatives(shown_items, clicked_item, positions):
    """
    Weight negatives by position bias
    Items at lower positions are "softer" negatives (might be relevant but not seen)
    """
    negatives = []
    for item, position in zip(shown_items, positions):
        if item != clicked_item:
            # Lower position = higher probability of being false negative
            weight = 1.0 / (1 + math.log(position + 1))
            negatives.append((item, weight))
    return negatives
```

### Problem: Popularity Bias

**Observation**: Popular items shown more often, appear in negatives more often

**Issue**: Model learns "popular items are bad" (because they're negatives 99% of the time)

**Solution**: Inverse popularity weighting
```python
def popularity_debiased_negatives(negatives, item_popularity):
    """
    Downweight popular items in negative sampling
    """
    weighted_negatives = []
    for item in negatives:
        weight = 1.0 / math.sqrt(item_popularity[item])
        weighted_negatives.append((item, weight))
    return weighted_negatives
```

---

## Interview Deep-Dive

**Q: "You're training a ranking model for recommendations. How do you sample negative examples?"**

**Strong answer**:
> "I'd use stratified sampling with negatives from retrieval output:
>
> **Negative sources**:
> 1. **Shown negatives (60%)**: Items shown to user but not clicked. These are realistic hard negatives—similar enough to be retrieved but not clicked.
> 2. **Hard negatives (30%)**: Items similar to clicked items (via embedding similarity) but not shown. Helps model learn fine-grained distinctions.
> 3. **Random negatives (10%)**: Random items user didn't interact with. Ensures model can distinguish obviously irrelevant items.
>
> **Ratio**: 1 positive : 20 negatives (avoids overwhelming model with negatives)
>
> **Debiasing**:
> - Position debiasing: Weight shown negatives by position (items at position 10 might be false negatives)
> - Popularity debiasing: Downweight popular items (avoid learning 'popular = bad')
>
> **Why this works**: Matches production distribution (ranking runs on retrieval output), provides mix of easy/hard negatives, handles position/popularity bias.
>
> I'd monitor: positive/negative class balance, hard negative mining quality (similarity distribution), model calibration (are predicted probabilities accurate?)."

---

## Key Takeaways

1. **Don't use all negatives**: Random sampling of all negatives is too easy, model learns nothing
2. **Hard negatives matter**: Sample negatives similar to positives (informative)
3. **In-batch negatives for retrieval**: Free, efficient, sufficient for recall optimization
4. **Stratified sampling for ranking**: Mix easy, medium, hard negatives
5. **Debias negatives**: Account for position bias, popularity bias, false negatives

**Staff-level principle**: Negative sampling strategy is as important as model architecture. Poor negative sampling → model learns to distinguish easy cases but fails on hard cases production cares about.
