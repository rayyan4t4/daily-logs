# Code Snippet — 2026-12-05

## Flatten a list of lists in one line (Python)

```python
nested = [[1, 2], [3, 4], [5]]

flat = [x for group in nested for x in group]
print(flat)  # [1, 2, 3, 4, 5]
```

The double `for` reads inside-out: the outer loop picks each group,
the inner loop picks each item. No imports, no `itertools` needed
for the simple case — save `itertools.chain` for when the nesting
is deeper or the input is a generator.
