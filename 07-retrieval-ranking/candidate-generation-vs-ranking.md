# Candidate Generation vs Ranking
## Recall vs Precision Optimization 🎯

**Core distinction**:
- **Candidate generation (retrieval)**: Maximize recall—don't miss relevant items
- **Ranking**: Maximize precision—put best items at top

**Why they're different problems**: Retrieval runs on billions, ranking runs on thousands. Different scale → different algorithms → different optimization targets.

---

## Retrieval: Recall-Focused

**Goal**: Return top-k candidates that include most relevant items

**Metric**: Recall@k = relevant_items_in_top_k / total_relevant_items

**Approach**:
- Fast, simple models (embedding similarity, collaborative filtering)
- Multiple retrieval sources (content-based, collaborative, trending)
- Optimize for coverage, not order

**Example**:
```
Query: "science fiction movies"
Retrieval sources:
  - Content-based: 500 sci-fi movies (based on genre tags)
  - Collaborative: 500 movies liked by similar users
  - Trending: 500 popular movies this week
  - Merge & deduplicate: ~1200 candidates

Recall@1200: 90% (captured 90% of truly relevant movies)
```

---

## Ranking: Precision-Focused

**Goal**: Order candidates correctly, put best at top

**Metric**: NDCG@k, Precision@k, MRR

**Approach**:
- Complex models (neural networks, cross-features)
- Fine-grained scoring
- Optimize for order, not coverage

**Example**:
```
Ranking input: 1200 candidates from retrieval
Ranking model: Transformer with user-item cross-attention
Ranking output: Scored 1200 candidates, sorted by relevance

NDCG@10: 0.85 (top 10 are well-ordered)
```

---

## Model Architectures

### Retrieval: Two-Tower Models

**Architecture**:
```
User features → User tower (encoder) → User embedding (128-d)
Item features → Item tower (encoder) → Item embedding (128-d)

Similarity = dot product(user_embedding, item_embedding)
```

**Pros**:
- Can precompute item embeddings (don't recompute per query)
- Fast at query time (ANN search on precomputed embeddings)
- Scales to billions of items

**Cons**:
- No user-item interaction features (each tower is independent)
- Lower accuracy than cross-attention models

**Use for**: Retrieval stage (billions of items, need <20ms)

### Ranking: Cross-Attention Models

**Architecture**:
```
User features + Item features → Transformer encoder → Relevance score

(User-item interactions modeled explicitly via attention)
```

**Pros**:
- Models user-item interactions (higher accuracy)
- Can use fine-grained features

**Cons**:
- Can't precompute (must run per query-item pair)
- Slow (must score each of k candidates)

**Use for**: Ranking stage (thousands of items, can afford 50ms)

---

## Coverage Analysis

**Problem**: If retrieval misses relevant items, ranking can't fix it

**Example**:
```
Total relevant items for query: 100
Retrieval recall@1000: 70% (retrieved 70 relevant items)
Ranking precision@10: 90% (9 of top 10 are relevant)

Best case final result: 9 relevant items in top 10
But 30 relevant items were never considered (retrieval miss)
```

**Solution**: Monitor retrieval recall independently

```python
def evaluate_retrieval_coverage(retrieval_results, ground_truth_relevant):
    """
    Measure: Are we retrieving the right candidates?
    """
    retrieved_ids = set(retrieval_results)
    relevant_ids = set(ground_truth_relevant)
    
    recall = len(retrieved_ids & relevant_ids) / len(relevant_ids)
    return recall

# Example
recall_at_1000 = evaluate_retrieval_coverage(
    retrieval_results=retrieved_1000_items,
    ground_truth_relevant=user_clicked_items_in_test_set
)

if recall_at_1000 < 0.80:
    alert("Retrieval coverage too low, ranking can't fix this")
```

---

## Training Data Differences

### Retrieval Training

**Objective**: Learn embeddings that put similar items close together

**Loss**: Contrastive loss, triplet loss

**Training pairs**:
- Positive: (user, item user clicked)
- Negative: (user, random item)

**Sampling**: In-batch negatives, hard negative mining

### Ranking Training

**Objective**: Learn to score relevant items higher than irrelevant

**Loss**: Cross-entropy, pairwise ranking loss

**Training pairs**:
- Positive: (user, item user clicked)
- Negative: (user, item from retrieval but not clicked)

**Sampling**: Use retrieval output as negatives (more realistic)

---

## Key Takeaways

1. **Retrieval = recall**: Don't miss relevant items, use fast simple models
2. **Ranking = precision**: Order correctly, can use slow complex models
3. **Two-tower for retrieval**: Precompute item embeddings, fast ANN search
4. **Cross-attention for ranking**: Model interactions, higher accuracy
5. **Monitor retrieval recall**: Ranking can't fix retrieval failures

**Staff-level principle**: Retrieval and ranking are different optimization problems requiring different algorithms. Don't use the same model for both.
