# OOP, modules & errors (Q&A)

1. **What is the MRO?**  
   Method Resolution Order: the linearization used to find methods in inheritance hierarchies.

2. **What are dunder methods?**  
   Special methods like `__init__`, `__len__`, `__eq__` that hook into language features.

3. **What is a package vs a module?**  
   A module is a file; a package is a directory with `__init__.py` (namespace packages may omit it in some layouts).

4. **What is an import path?**  
   The dotted name resolved via `sys.path` to load modules.

5. **What is exception chaining?**  
   Raising a new exception while preserving context (`raise ... from ...`).

6. **When create custom exception classes?**  
   To distinguish domain errors and attach structured metadata.

---
**<-** [Previous: CQ Functions Data](03-functions-data-questions.md) | [Index](../README.md) | [Next: CQ Advanced Async ->](05-advanced-async-questions.md)
