# Modules & Packages

## Import styles

```python
import math
from math import sqrt
import package.submodule as sub
```

## `if __name__ == "__main__"`

```python
def main():
    print("run")

if __name__ == "__main__":
    main()
```

## Packages

```
mypkg/
  __init__.py
  mod.py
```

```python
from mypkg import mod
```

## `__all__` (public API hint)

```python
__all__ = ["foo", "bar"]
```

## Virtual environments (tooling)

```bash
python -m venv .venv
# Windows: .venv/Scripts/activate
# Unix: source .venv/bin/activate
pip install -r requirements.txt
```

---
**<-** [Previous: Inheritance](../06-oop/02-inheritance.md) | [Index](../README.md) | [Next: Exceptions ->](../08-errors/01-exceptions.md)
