# Batching Strategies

**The problem**: Model inference is 10× faster on batch of 32 vs single request. But batching adds latency (must wait to accumulate batch).

**Trade-off**: Throughput vs latency

**Static batching**:
```python
batch = []
while len(batch) < 32:
    batch.append(queue.get())  # Wait for 32 requests

predictions = model.predict(batch)  # Fast (batched)
```

**Downside**: First request waits for 31 others → high latency

**Dynamic batching**:
```python
batch = []
deadline = time() + MAX_WAIT_MS

while len(batch) < MAX_BATCH_SIZE and time() < deadline:
    batch.append(queue.get_nowait())  # Non-blocking

predictions = model.predict(batch if batch else [queue.get()])
```

**Parameters**:
- `MAX_BATCH_SIZE`: 32-128 (GPU efficiency)
- `MAX_WAIT_MS`: 10-50ms (latency budget)

**Effect**:
- Low traffic: Small batches, low wait time
- High traffic: Large batches, short wait time (requests arrive fast)

**Batching patterns**:

**1. Server-side batching** (in model server):
- TensorFlow Serving, TorchServe, Triton
- Automatic batching with configurable params

**2. Client-side batching** (application batches):
- Application accumulates requests
- Sends batch to model server
- Good for async workloads (batch jobs)

**Latency impact**:
```
Single request: 50ms inference
Batched (32):   5ms per request inference + 15ms batching wait = 20ms total

Result: 2.5× faster despite batching overhead
```

**Staff-level principle**: Batching is essential for GPU efficiency. Use dynamic batching to balance throughput and latency.
