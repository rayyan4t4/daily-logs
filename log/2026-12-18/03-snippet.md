# Snippet — flatten a nested list in Python

A one-liner that flattens one level of nesting:

```python
nested = [[1, 2], [3, 4], [5]]
flat = [x for group in nested for x in group]
print(flat)  # [1, 2, 3, 4, 5]
```

For arbitrary depth, a tiny recursive helper does it:

```python
def flatten(items):
    for item in items:
        if isinstance(item, list):
            yield from flatten(item)
        else:
            yield item

print(list(flatten([1, [2, [3, 4]], 5]])))  # [1, 2, 3, 4, 5]
```
