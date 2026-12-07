# Python Snippet — 2026-12-07

## Retry a flaky function with a tiny decorator

No library needed — a small decorator with exponential backoff:

```python
import time
from functools import wraps

def retry(times=3, delay=1.0, backoff=2.0):
    def deco(fn):
        @wraps(fn)
        def wrapper(*args, **kwargs):
            wait = delay
            for attempt in range(times):
                try:
                    return fn(*args, **kwargs)
                except Exception:
                    if attempt == times - 1:
                        raise
                    time.sleep(wait)
                    wait *= backoff
        return wrapper
    return deco

@retry(times=3, delay=1.0)
def fetch(url):
    ...  # raises on transient failure
```

Useful for network calls and flaky APIs; keep `times` small so a real
failure still surfaces quickly instead of hanging forever.
