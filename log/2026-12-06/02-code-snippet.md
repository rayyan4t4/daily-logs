# Code snippet — 2026-12-06

## Flatten a list of lists in Python

```python
nested = [[1, 2], [3, 4], [5]]

# one level deep, keeps order
flat = [x for row in nested for x in row]
print(flat)  # [1, 2, 3, 4, 5]
```

For arbitrary depth, a tiny recursive generator does it:

```python
def flatten(items):
    for item in items:
        if isinstance(item, list):
            yield from flatten(item)
        else:
            yield item

print(list(flatten([1, [2, [3, 4]], 5])))  # [1, 2, 3, 4, 5]
```

`yield from` keeps the recursion readable — no manual stack needed.
