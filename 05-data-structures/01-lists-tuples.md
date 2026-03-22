# Lists & Tuples

## Lists (mutable)

```python
nums = [1, 2, 3]
nums.append(4)
nums.extend([5, 6])
nums.pop()
nums.insert(0, 0)
nums.sort()
sorted(nums)  # returns new list
```

## List slicing

```python
lst = [0, 1, 2, 3, 4]
lst[1:4]
lst[:3]
lst[::-1]
```

## Tuples (immutable sequence)

```python
t = (1, 2, 3)
single = (1,)   # note comma
a, b = (1, 2)   # unpacking
```

## Copying lists

```python
import copy
shallow = lst.copy()       # or lst[:]
deep = copy.deepcopy(nested)
```

---
**<-** [Previous: Scope](../04-scope/01-scope-global-nonlocal.md) | [Index](../README.md) | [Next: Dicts and Sets ->](02-dicts-sets.md)
