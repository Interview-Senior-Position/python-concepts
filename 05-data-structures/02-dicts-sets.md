# Dicts & Sets

## Dict

```python
d = {"a": 1, "b": 2}
d["c"] = 3
d.get("x", 0)
"a" in d
for k, v in d.items():
    pass
```

## Dict comprehensions

```python
{x: x * x for x in range(5)}
```

## `set` and `frozenset`

```python
s = {1, 2, 3}
s.add(4)
s1 = {1, 2} & {2, 3}   # intersection
s2 = {1, 2} | {2, 3}   # union
```

## Common use: dedupe

```python
unique = list(dict.fromkeys([1, 2, 2, 3]))
```

---
**<-** [Previous: Lists and Tuples](01-lists-tuples.md) | [Index](../README.md) | [Next: Classes ->](../06-oop/01-classes-and-dunder.md)
