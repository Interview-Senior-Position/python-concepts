# Asyncio (intro)

Async I/O uses an event loop; `async def` defines coroutine functions.

## Basic coroutine

```python
import asyncio

async def main():
    await asyncio.sleep(0.1)
    print("done")

asyncio.run(main())
```

## Gathering concurrent tasks

```python
async def fetch(x):
    await asyncio.sleep(0.01)
    return x

async def main():
    results = await asyncio.gather(fetch(1), fetch(2))
    print(results)

asyncio.run(main())
```

## Note

Use async for I/O-bound work; CPU-bound work often belongs in processes (`multiprocessing`) or native extensions.

---
**<-** [Previous: Context Managers](../09-advanced/03-context-managers.md) | [Index](../README.md) | [Next: File IO ->](../11-other/01-file-io-pathlib.md)
