# Inheritance & MRO

## Single inheritance

```python
class Animal:
    def speak(self):
        return "sound"

class Dog(Animal):
    def speak(self):
        return "woof"
```

## `super()` and cooperative inheritance

```python
class Base:
    def __init__(self):
        self.base = 1

class Child(Base):
    def __init__(self):
        super().__init__()
        self.child = 2
```

## MRO (Method Resolution Order)

```python
class A: pass
class B(A): pass
class C(A): pass
class D(B, C): pass

print(D.__mro__)
```

Use `super()` according to MRO for multiple inheritance patterns.

---
**<-** [Previous: Classes](01-classes-and-dunder.md) | [Index](../README.md) | [Next: Modules ->](../07-modules/01-modules-packages.md)
