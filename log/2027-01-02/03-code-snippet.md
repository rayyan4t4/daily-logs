# Snippet: retry with backoff in Python

A tiny helper for flaky network calls — wait a little longer after
each failure instead of hammering the server:

```python
import time

def retry(fn, tries=3, delay=1.0):
    for attempt in range(tries):
        try:
            return fn()
        except Exception as e:
            if attempt == tries - 1:
                raise
            print(f"attempt {attempt + 1} failed ({e}), retrying...")
            time.sleep(delay * (2 ** attempt))

# usage: retry(lambda: requests.get("https://example.com", timeout=5))
```

Why backoff matters: if the service is briefly overloaded, every
client retrying instantly at once makes it worse. Doubling the wait
gives it room to recover.
