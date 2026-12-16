# Tiny Python retry helper

A small decorator for flaky calls — retries a few times with a growing pause:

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
```

Keep retries for transient errors only — never retry a call that already succeeded.

— 2026-12-16
