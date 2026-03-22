# Functions & data structures (Q&A)

1. **What is a first-class function?**  
   Functions can be passed, returned, and stored like any object.

2. **What is a closure?**  
   A nested function that captures variables from an enclosing scope.

3. **What is a decorator?**  
   A callable that takes a function/class and returns a wrapped version.

4. **Why use keyword-only parameters?**  
   To force clarity at call sites and avoid argument order mistakes.

5. **When is a list comprehension preferred over a for-loop?**  
   When building a list in one expression improves clarity; avoid overly complex comprehensions.

6. **Why might `set` lose order in older Python?**  
   Before 3.7, dict/set iteration order was not insertion-ordered for dicts; sets remain unordered conceptually (implementation may vary).

7. **What makes an object hashable?**  
   Immutable hashable types implement `__hash__` consistently with `__eq__`.

---
**<-** [Previous: CQ Fundamentals](02-fundamentals-scope-questions.md) | [Index](../README.md) | [Next: CQ OOP Modules ->](04-oop-modules-errors-questions.md)
