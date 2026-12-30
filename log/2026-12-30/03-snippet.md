# Code snippet — 2026-12-30

## Flatten a nested list in one line (Python)

```python
nested = [[1, 2], [3, 4], [5]]
flat = [x for group in nested for x in group]
print(flat)  # [1, 2, 3, 4, 5]
```

And the same idea for a dict of lists, keeping the key attached:

```python
data = {"a": [1, 2], "b": [3]}
pairs = [(k, v) for k, vs in data.items() for v in vs]
print(pairs)  # [("a", 1), ("a", 2), ("b", 3)]
```

Read the comprehension right to left: the outer loop comes first,
then the inner loop — same order as nested `for` statements.
