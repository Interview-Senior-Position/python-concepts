# Advanced & async (Q&A)

1. **What is an iterator vs an iterable?**  
   Iterable has `__iter__`; iterator implements `__next__` and is consumed.

2. **What does `yield` do?**  
   Turns a function into a generator; pauses and resumes execution.

3. **What is a context manager protocol?**  
   `__enter__`/`__exit__` used by `with` for resource management.

4. **What is the GIL?**  
   Global Interpreter Lock: limits true parallel execution of Python bytecode in one process (CPython); I/O and extensions can still overlap.

5. **When choose asyncio vs threads vs multiprocessing?**  
   Async for many I/O waits; threads for blocking I/O + mixed workloads; processes for CPU-bound parallelism (often).

6. **What is `await`?**  
   Yields control back to the event loop until the awaited awaitable completes.

---
**<-** [Previous: CQ OOP Modules](04-oop-modules-errors-questions.md) | [Index](../README.md) | [Next: CQ All-in-One ->](01-all-python-conceptual-questions.md)
