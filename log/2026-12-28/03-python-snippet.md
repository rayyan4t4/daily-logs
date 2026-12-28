# Python snippet — 2026-12-28

## Flatten a list of lists, the readable way

```python
from itertools import chain

batches = [[1, 2], [3], [4, 5, 6]]
flat = list(chain.from_iterable(batches))
print(flat)  # [1, 2, 3, 4, 5, 6]
```

`chain.from_iterable` beats a nested list comprehension here:
it says exactly what it does, and it stays lazy — wrap it in
`list()` only when you actually need the whole thing in memory.
