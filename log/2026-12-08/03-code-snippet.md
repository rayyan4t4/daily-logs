# Code Snippet — 2026-12-08

## Flatten a nested list in Python (one-liner)

```python
nested = [[1, 2], [3, 4], [5]]
flat = [x for group in nested for x in group]
print(flat)  # [1, 2, 3, 4, 5]
```

For arbitrarily deep nesting, a small recursive helper is cleaner
than a comprehension:

```python
def flatten(items):
    for item in items:
        if isinstance(item, list):
            yield from flatten(item)
        else:
            yield item

print(list(flatten([1, [2, [3, 4]], 5]])))  # [1, 2, 3, 4, 5]
```
