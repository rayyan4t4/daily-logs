# Python snippet: retry a flaky function

A tiny retry helper — no libraries needed. Useful for network calls
that fail once and work on the second try.

```python
import time
from functools import wraps

def retry(times=3, delay=1):
    def decorator(fn):
        @wraps(fn)
        def wrapper(*args, **kwargs):
            for attempt in range(times):
                try:
                    return fn(*args, **kwargs)
                except Exception as e:
                    if attempt == times - 1:
                        raise
                    print(f"attempt {attempt + 1} failed: {e}, retrying...")
                    time.sleep(delay)
        return wrapper
    return decorator

@retry(times=3, delay=2)
def fetch_data():
    ...  # your flaky call here
```

Keep the retry count small — retrying forever just hides a real problem.
