# Exceptions in Python

## try / except / else / finally

```python
try:
    x = 1 / 0
except ZeroDivisionError as e:
    print("zero", e)
else:
    print("no error")
finally:
    print("always")
```

## Raising

```python
raise ValueError("bad value")
```

## Custom exceptions

```python
class AppError(Exception):
    pass

class NotFoundError(AppError):
    pass
```

## Bare `except` (avoid)

Catch specific exceptions; use `except Exception` only when you must log and re-raise or wrap.

## Context: `else` runs if no exception in `try` block

```python
try:
    f = open("file.txt")
except OSError:
    pass
else:
    data = f.read()
    f.close()
```

---
**<-** [Previous: Modules](../07-modules/01-modules-packages.md) | [Index](../README.md) | [Next: Comprehensions ->](../09-advanced/01-comprehensions.md)
