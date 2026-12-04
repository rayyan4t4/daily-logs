# Code Snippet — 2026-12-04

## Flatten a nested list in one line (Python)

```python
nested = [[1, 2], [3, 4], [5]]
flat = [x for group in nested for x in group]
print(flat)  # [1, 2, 3, 4, 5]
```

The double `for` reads inside-out: the first loop picks each group,
the second picks each item. For deeper nesting, reach for
`itertools.chain.from_iterable()` instead of stacking comprehensions.
