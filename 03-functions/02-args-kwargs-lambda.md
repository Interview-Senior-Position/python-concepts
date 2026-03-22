# Args, Kwargs & Lambda

## `*args` and `**kwargs`

```python
def f(a, b, *args, **kwargs):
    print(a, b, args, kwargs)

f(1, 2, 3, 4, x=5, y=6)
```

## Unpacking at call site

```python
def add(a, b):
    return a + b

t = (1, 2)
add(*t)

d = {"a": 1, "b": 2}
# add(**d)  # if parameter names match keys
```

## Keyword-only and positional-only (3.8+)

```python
def pos_only(a, b, /, c):
    return a + b + c

def kw_only(*, a, b):
    return a + b
```

## Lambda

```python
square = lambda x: x * x
sorted(items, key=lambda x: x[1])
```

---
**<-** [Previous: Functions](01-functions.md) | [Index](../README.md) | [Next: Decorators ->](03-decorators.md)
