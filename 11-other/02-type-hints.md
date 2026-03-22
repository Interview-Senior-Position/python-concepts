# Type Hints (intro)

Optional static typing via annotations (checked by tools like mypy/pyright).

## Basic annotations

```python
def add(a: int, b: int) -> int:
    return a + b

name: str = "Ada"
```

## `typing` module

```python
from typing import List, Dict, Optional, Union, Callable

def first(items: List[int]) -> Optional[int]:
    return items[0] if items else None

def parse(x: Union[int, str]) -> str:
    return str(x)
```

## `TypedDict`, `Protocol` (common in larger codebases)

```python
from typing import TypedDict

class User(TypedDict):
    id: int
    name: str
```

Annotations do not change runtime behavior by default (unless inspected).

---
**<-** [Previous: File IO](01-file-io-pathlib.md) | [Index](../README.md) | [Next: Conceptual Index ->](../13-conceptual-questions/README.md)
