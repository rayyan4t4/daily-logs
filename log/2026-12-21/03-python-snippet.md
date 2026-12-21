# Python snippet — flatten a nested list, one line

A readable one-liner for flattening one level of nesting:

```python
nested = [[1, 2], [3], [4, 5, 6]]
flat = [x for group in nested for x in group]
print(flat)  # [1, 2, 3, 4, 5, 6]
```

For arbitrarily deep nesting, reach for recursion instead —
the comprehension above only peels off one layer.

```python
def deep_flatten(items):
    for x in items:
        if isinstance(x, list):
            yield from deep_flatten(x)
        else:
            yield x
```
