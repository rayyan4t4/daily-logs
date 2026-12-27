# Code snippet — merging dicts in Python

The `|` operator (Python 3.9+) merges two dicts into a new one.
Right-hand keys win on conflicts, and neither input is mutated.

```python
defaults = {"lr": 0.01, "epochs": 10, "batch": 32}
override = {"epochs": 25}

config = defaults | override
# {"lr": 0.01, "epochs": 25, "batch": 32}

# In-place version:
defaults |= override
```

Handy for config dicts: keep a base config and layer overrides on top
without touching the original.
