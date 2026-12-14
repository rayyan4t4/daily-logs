# Python snippet: flatten a list of lists

```python
nested = [[1, 2], [3, 4], [5]]

flat = [x for group in nested for x in group]
print(flat)  # [1, 2, 3, 4, 5]
```

The double `for` reads inside-out: the outer loop runs first,
the inner loop runs for each group. No imports needed, and it
beats nested `append` loops for readability.
