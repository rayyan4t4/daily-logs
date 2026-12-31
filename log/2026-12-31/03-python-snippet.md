# Python snippet — flatten a list of lists

A one-liner that comes up all the time when cleaning data:

```python
nested = [[1, 2], [3], [4, 5, 6]]

flat = [x for group in nested for x in group]
print(flat)  # [1, 2, 3, 4, 5, 6]
```

For deeply nested structures, `itertools.chain` only goes one
level deep too — reach for a small recursive helper instead.
