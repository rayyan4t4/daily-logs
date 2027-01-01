# Snippet: Group a List into Chunks

A one-liner for batching work, e.g. sending API calls in groups of 10:

```python
def chunks(items, size):
    for i in range(0, len(items), size):
        yield items[i:i + size]

for batch in chunks(range(25), 10):
    print(list(batch))  # [0..9], [10..19], [20..24]
```

No imports, no dependencies, works on any sequence.
