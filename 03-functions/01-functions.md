# Functions in Python

## Definition and return

```python
def add(a, b):
    return a + b

def noop():
    pass  # implicitly returns None
```

## Docstrings

```python
def greet(name: str) -> str:
    """Return a greeting string."""
    return f"Hello, {name}"
```

## Default arguments (mutable default pitfall)

```python
def append_item(item, target=None):
    if target is None:
        target = []
    target.append(item)
    return target
```

## Inner functions

```python
def outer():
    def inner():
        return 1
    return inner()
```

---
**<-** [Previous: Loops](../02-control-flow/02-loops.md) | [Index](../README.md) | [Next: Args Kwargs Lambda ->](02-args-kwargs-lambda.md)
