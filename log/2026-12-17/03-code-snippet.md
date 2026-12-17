# Code snippet: retry with backoff (Python)

## 2026-12-17

A tiny helper for flaky network calls — wait longer after each failure:

```python
import time

def call_with_backoff(fn, tries=3, delay=1.0):
    for attempt in range(tries):
        try:
            return fn()
        except Exception:
            if attempt == tries - 1:
                raise
            time.sleep(delay)
            delay *= 2
```

Use it around API calls, not around bugs — retrying a real error just
wastes time twice as fast.
