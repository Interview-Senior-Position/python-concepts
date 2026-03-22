# Conditionals in Python

## if / elif / else

```python
score = 85
if score >= 90:
    grade = "A"
elif score >= 80:
    grade = "B"
else:
    grade = "C"
```

## Truthiness

```python
if []:        # empty list is falsy
    pass
if "text":   # non-empty str is truthy
    pass
```

Falsy: `None`, `False`, `0`, `0.0`, `""`, `[]`, `()`, `{}`, `set()`.

## Ternary expression

```python
label = "even" if n % 2 == 0 else "odd"
```

## `match` / `case` (3.10+)

```python
def http_status(code):
    match code:
        case 200:
            return "OK"
        case 404:
            return "Not Found"
        case _:
            return "Unknown"
```

---
**<-** [Previous: Strings and Formatting](../01-fundamentals/04-strings-formatting.md) | [Index](../README.md) | [Next: Loops ->](02-loops.md)
