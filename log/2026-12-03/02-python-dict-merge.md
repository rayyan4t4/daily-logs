# Snippet: merging dicts in Python

The `|` operator (Python 3.9+) merges two dicts into a new one.
The right-hand dict wins on duplicate keys:

```python
defaults = {"theme": "dark", "lang": "en", "retries": 3}
overrides = {"lang": "ur", "retries": 5}

config = defaults | overrides
# {"theme": "dark", "lang": "ur", "retries": 5}
```

For an in-place update, use `|=`, the dict equivalent of `+=`:

```python
defaults |= overrides
```

Cleaner than `{**defaults, **overrides}` and it reads exactly
like what it does.
