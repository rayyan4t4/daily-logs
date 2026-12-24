# Snippet: a tiny retry helper in Python

APIs flake. A small retry loop beats copy-pasting `try/except` everywhere:

```python
import time

def retry(fn, tries=3, delay=1.0):
    last_err = None
    for attempt in range(tries):
        try:
            return fn()
        except Exception as e:
            last_err = e
            time.sleep(delay * (attempt + 1))
    raise last_err

# usage
result = retry(lambda: requests.get(url, timeout=10))
```

Backoff grows with each attempt (1s, 2s, 3s), and the original error is re-raised after the last try so failures stay visible instead of silent.
