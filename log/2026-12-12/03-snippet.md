# Python snippet: chunk a list

```python
def chunked(items, size):
    for i in range(0, len(items), size):
        yield items[i:i + size]

for batch in chunked(range(10), 3):
    print(list(batch))
# [0, 1, 2] [3, 4, 5] [6, 7, 8] [9]
```

Handy for batching API calls without pulling in a library.
