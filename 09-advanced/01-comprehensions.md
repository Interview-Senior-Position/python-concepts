# Comprehensions

## List comprehension

```python
squares = [x * x for x in range(10)]
evens = [x for x in range(10) if x % 2 == 0]
```

## Set and dict comprehensions

```python
unique_lengths = {len(s) for s in ["a", "bb", "ccc"]}
mapping = {x: x * x for x in range(5)}
```

## Generator expression

```python
gen = (x * x for x in range(10))
sum(gen)
```

## Nested comprehensions (readability)

Prefer small loops or helper functions when nesting gets deep.

---
**<-** [Previous: Exceptions](../08-errors/01-exceptions.md) | [Index](../README.md) | [Next: Iterators Generators ->](02-iterators-generators.md)
