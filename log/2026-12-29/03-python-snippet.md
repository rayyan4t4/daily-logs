# Python snippet — flatten a nested list, the readable way

```python
from itertools import chain

nested = [[1, 2], [3], [4, 5, 6]]
flat = list(chain.from_iterable(nested))
print(flat)  # [1, 2, 3, 4, 5, 6]
```

`chain.from_iterable` beats a nested comprehension here: it reads
left to right, works on any iterable (not just lists), and stays lazy
until you call `list()` on it. For one level of nesting it is the
tool to reach for first.
