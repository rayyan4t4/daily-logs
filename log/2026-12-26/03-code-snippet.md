# Snippet: retry a flaky function (Python)

A tiny decorator for calls that fail sometimes — network fetches, model downloads, flaky APIs:

```python
import time, functools

def retry(times=3, delay=2):
    def deco(fn):
        @functools.wraps(fn)
        def wrapper(*a, **kw):
            for i in range(times):
                try:
                    return fn(*a, **kw)
                except Exception:
                    if i == times - 1:
                        raise
                    time.sleep(delay)
        return wrapper
    return deco

@retry(times=3, delay=2)
def fetch(url):
    ...
```

Keep `times` small and the delay short — a retry loop that never gives up is worse than the original failure.
