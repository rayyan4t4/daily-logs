# Python: count things with Counter

```python
from collections import Counter

words = "the quick brown fox jumps over the lazy dog".split()
print(Counter(words).most_common(2))
# [('the', 2), ('quick', 1)]
```

`Counter.most_common(n)` is the quickest way to rank frequencies —
no manual dict bookkeeping, and it works on any iterable.
