# Loops in Python

## for

```python
for i in range(5):
    print(i)

for ch in "abc":
    print(ch)

items = [1, 2, 3]
for x in items:
    print(x)
```

## while

```python
n = 3
while n > 0:
    print(n)
    n -= 1
```

## `break`, `continue`, `else` on loop

```python
for x in range(10):
    if x == 3:
        continue
    if x == 7:
        break
else:
    # runs if loop did not break
    print("completed without break")
```

## `enumerate` and `zip`

```python
for i, v in enumerate(["a", "b", "c"]):
    print(i, v)

for a, b in zip([1, 2], [3, 4]):
    print(a, b)
```

---
**<-** [Previous: Conditionals](01-conditionals.md) | [Index](../README.md) | [Next: Functions ->](../03-functions/01-functions.md)
