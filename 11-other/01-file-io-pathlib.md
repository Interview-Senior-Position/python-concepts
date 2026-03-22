# File I/O & `pathlib`

## Reading and writing text

```python
with open("out.txt", "w", encoding="utf-8") as f:
    f.write("hello\n")

with open("out.txt", encoding="utf-8") as f:
    text = f.read()
```

## `pathlib` (3.4+)

```python
from pathlib import Path

p = Path("data") / "file.txt"
p.parent
p.suffix
p.read_text(encoding="utf-8")
p.write_text("hello", encoding="utf-8")
```

## Binary mode

```python
with open("img.bin", "rb") as f:
    data = f.read()
```

---
**<-** [Previous: Asyncio](../10-async/01-asyncio-intro.md) | [Index](../README.md) | [Next: Type Hints ->](02-type-hints.md)
