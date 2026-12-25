# Python snippet: flatten a nested list

A tiny recursive flattener — handy when an API returns lists inside lists:

```python
def flatten(items):
    for item in items:
        if isinstance(item, list):
            yield from flatten(item)
        else:
            yield item

nested = [1, [2, [3, 4], 5], 6, [7]]
print(list(flatten(nested)))
# [1, 2, 3, 4, 5, 6, 7]
```

It works because `yield from` delegates to the recursive call, so the
generator stays lazy — nothing is built in memory until you consume it.
