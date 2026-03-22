# Iterators & Generators

## Iterator protocol

```python
it = iter([1, 2, 3])
next(it)
next(it)
```

## Generator function

```python
def countdown(n):
    while n > 0:
        yield n
        n -= 1

for x in countdown(3):
    print(x)
```

## `yield from`

```python
def gen():
    yield from range(3)
```

## Generator expression vs list comp

```python
sum(x * x for x in range(10))  # lazy
```

---
**<-** [Previous: Comprehensions](01-comprehensions.md) | [Index](../README.md) | [Next: Context Managers ->](03-context-managers.md)
