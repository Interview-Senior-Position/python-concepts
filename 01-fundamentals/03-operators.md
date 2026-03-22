# Operators in Python

## Arithmetic

```python
7 + 3
7 - 3
7 * 3
7 / 3    # true division -> float
7 // 3   # floor division
7 % 3    # remainder
2 ** 10  # power
```

## Comparison

```python
1 < 2 <= 3   # chained comparison
1 == 1.0     # True (value equality for numbers)
a is b       # identity (same object)
a is not b
```

## Boolean

```python
True and False
True or False
not True
```

## Bitwise

```python
5 & 3
5 | 3
5 ^ 3
~5
5 << 1
5 >> 1
```

## Walrus operator (`:=`) (3.8+)

```python
if (n := len(items)) > 10:
    print(n)
```

## Membership

```python
3 in [1, 2, 3]
"a" in "abc"
```

---
**<-** [Previous: Data Types](02-data-types.md) | [Index](../README.md) | [Next: Strings and Formatting ->](04-strings-formatting.md)
