# Context Managers (`with`)

## Using `with` for files

```python
with open("file.txt", encoding="utf-8") as f:
    data = f.read()
```

## Implementing with a class

```python
class Managed:
    def __enter__(self):
        print("enter")
        return self
    def __exit__(self, exc_type, exc, tb):
        print("exit")
        return False

with Managed():
    pass
```

## `contextlib.contextmanager`

```python
from contextlib import contextmanager

@contextmanager
def managed():
    print("enter")
    try:
        yield
    finally:
        print("exit")

with managed():
    pass
```

---
**<-** [Previous: Iterators Generators](02-iterators-generators.md) | [Index](../README.md) | [Next: Asyncio ->](../10-async/01-asyncio-intro.md)
