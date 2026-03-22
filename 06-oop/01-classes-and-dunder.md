# Classes & Dunder Methods

## Basic class

```python
class Point:
    def __init__(self, x, y):
        self.x = x
        self.y = y

    def __repr__(self):
        return f"Point({self.x}, {self.y})"
```

## Class vs instance attributes

```python
class Counter:
    species = "counter"  # class attribute

    def __init__(self):
        self.n = 0       # instance attribute
```

## Common dunder methods

```python
class Box:
    def __init__(self, w):
        self.w = w
    def __len__(self):
        return self.w
    def __eq__(self, other):
        return isinstance(other, Box) and self.w == other.w
```

## Properties

```python
class C:
    @property
    def x(self):
        return self._x
    @x.setter
    def x(self, v):
        self._x = v
```

---
**<-** [Previous: Dicts and Sets](../05-data-structures/02-dicts-sets.md) | [Index](../README.md) | [Next: Inheritance ->](02-inheritance.md)
