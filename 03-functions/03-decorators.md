# Decorators in Python

Decorators are syntactic sugar for wrapping functions (or classes).

## Simple decorator

```python
def log_calls(fn):
    def wrapper(*args, **kwargs):
        print("calling", fn.__name__)
        return fn(*args, **kwargs)
    return wrapper

@log_calls
def add(a, b):
    return a + b
```

## Preserving metadata with `functools.wraps`

```python
from functools import wraps

def log_calls(fn):
    @wraps(fn)
    def wrapper(*args, **kwargs):
        return fn(*args, **kwargs)
    return wrapper
```

## Decorator with parameters

```python
def retry(times):
    def decorator(fn):
        def wrapper(*args, **kwargs):
            for _ in range(times):
                try:
                    return fn(*args, **kwargs)
                except Exception:
                    pass
            raise
        return wrapper
    return decorator
```

---
**<-** [Previous: Args Kwargs Lambda](02-args-kwargs-lambda.md) | [Index](../README.md) | [Next: Scope ->](../04-scope/01-scope-global-nonlocal.md)
