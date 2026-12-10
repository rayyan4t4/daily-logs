# Python snippet — 2026-12-10

## Retry with backoff, in ten lines

A tiny helper for flaky network calls — no extra dependencies.

```python
import time

def retry(fn, tries=3, delay=1.0):
    for attempt in range(tries):
        try:
            return fn()
        except Exception as e:
            if attempt == tries - 1:
                raise
            print(f"attempt {attempt + 1} failed: {e}")
            time.sleep(delay * (2 ** attempt))
```

Usage: `retry(lambda: requests.get(url, timeout=10))`.

Doubling the delay each time keeps you polite to the server
and patient with your own connection.
