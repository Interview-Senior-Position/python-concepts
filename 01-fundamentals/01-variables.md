# Variables in Python

Names refer to objects. Assignment binds a name to an object.

## Assignment and rebinding

```python
x = 10
x = "hello"  # name now refers to a str object
a = b = []   # same list object bound to both names
```

## Naming rules

```python
user_name = "valid"
_count = 1
# 2bad = 1      # invalid: cannot start with digit
# class = 1     # invalid: reserved keyword
```

## Constants (convention)

```python
MAX_RETRIES = 3
PI = 3.14159
# Convention: UPPER_SNAKE_CASE; not enforced by the language
```

## `del` and references

```python
x = [1, 2, 3]
y = x
del x        # removes name x; list may still exist if y refers to it
```

## Multiple assignment and unpacking

```python
a, b = 1, 2
first, *rest = [1, 2, 3, 4]  # rest == [2, 3, 4]
```

---
**<-** [Index](../README.md) | [Next: Data Types ->](02-data-types.md)
