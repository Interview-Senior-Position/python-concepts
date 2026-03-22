# Data Types in Python

Everything is an object. Common built-in types:

## Numbers

```python
x = 42          # int
y = 3.14        # float
z = 3 + 4j      # complex
big = 10**100   # arbitrary precision int
```

## Boolean and `None`

```python
flag = True
empty = None
```

## Strings, bytes

```python
s = "text"
b = b"binary"
```

## Collections

```python
lst = [1, 2, 3]
tup = (1, 2)
d = {"a": 1}
st = {1, 2, 3}
frozenset({1, 2})
```

## Type checking

```python
type(42)           # <class 'int'>
isinstance(42, int)
```

## Immutability (important)

- Immutable: `int`, `float`, `str`, `tuple`, `frozenset`, `bytes`
- Mutable: `list`, `dict`, `set`, most user-defined objects

```python
t = (1, 2, [3])
t[2].append(4)  # tuple is immutable, but contained list is mutable
```

---
**<-** [Previous: Variables](01-variables.md) | [Index](../README.md) | [Next: Operators ->](03-operators.md)
