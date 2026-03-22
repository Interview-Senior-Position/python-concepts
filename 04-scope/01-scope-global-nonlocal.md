# Scope: LEGB, `global`, `nonlocal`

Python resolves names using **LEGB**: Local, Enclosing, Global, Built-in.

## Reading vs assigning

```python
x = 1

def f():
    print(x)  # reads global x

def g():
    global x
    x = 2     # assigns global x
```

## `nonlocal` (enclosing scope)

```python
def outer():
    count = 0
    def inner():
        nonlocal count
        count += 1
        return count
    return inner
```

## Avoid mutating globals when possible

Prefer passing values in and returning results, or using classes/context.

---
**<-** [Previous: Decorators](../03-functions/03-decorators.md) | [Index](../README.md) | [Next: Lists and Tuples ->](../05-data-structures/01-lists-tuples.md)
