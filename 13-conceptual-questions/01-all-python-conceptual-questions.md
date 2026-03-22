# Python Conceptual Questions (all-in-one)

## Fundamentals

1. **What is the difference between `is` and `==`?**  
   `==` compares value (calls `__eq__`); `is` checks object identity.

2. **What are mutable vs immutable types?**  
   Mutable objects can change in-place (e.g. `list`, `dict`); immutable cannot (e.g. `str`, `tuple`).

3. **Why avoid mutable default arguments?**  
   Default objects are created once; shared across calls.

## Functions & scope

4. **What is `*args` and `**kwargs`?**  
   `*args` collects extra positional args into a tuple; `**kwargs` collects keyword args into a dict.

5. **Explain LEGB scope.**  
   Local → Enclosing → Global → Built-in name resolution order.

6. **When do you use `nonlocal`?**  
   To assign to a variable in an enclosing (non-global) scope.

## Data structures

7. **Why are dict keys restricted to hashable types?**  
   Dicts use hashing for fast lookup; keys must be immutable/hashable.

8. **Difference between `list` and `tuple`?**  
   List is mutable; tuple is immutable (often used for fixed records/keys).

## OOP

9. **What is `self`?**  
   Convention for the instance passed explicitly to instance methods.

10. **What does `super()` do?**  
    Calls the next method in the MRO (useful in inheritance).

## Modules & errors

11. **What is `if __name__ == "__main__"` for?**  
    Code runs only when the file is executed as a script, not when imported.

12. **When use `except Exception` vs bare `except`?**  
    Prefer specific exceptions; bare `except` catches everything including `KeyboardInterrupt`.

## Advanced

13. **What is a generator?**  
    A function using `yield` that produces values lazily.

14. **What problem does `with` solve?**  
    Guaranteed setup/teardown (e.g. closing files) even if errors occur.

15. **What is asyncio used for?**  
    Cooperative concurrent I/O; not a substitute for threads for CPU-bound parallelism.

---
**<-** [Previous: CQ Advanced Async](05-advanced-async-questions.md) | [Index](../README.md) | [Next: Variables ->](../01-fundamentals/01-variables.md)
