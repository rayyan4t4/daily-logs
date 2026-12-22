# Python snippet — flatten a nested list, one line

```python
nested = [[1, 2], [3, 4], [5]]

flat = [x for group in nested for x in group]
print(flat)  # [1, 2, 3, 4, 5]
```

For deeper nesting, a tiny recursive helper beats a comprehension:

```python
def flatten(items):
    for item in items:
        if isinstance(item, list):
            yield from flatten(item)
        else:
            yield item

print(list(flatten([[1, [2, [3]]], 4]])))  # [1, 2, 3, 4]
```
