---
name: streamable
type: entity
category: library
first_seen: 2026-12-03
last_updated: 2026-12-03
sources:
  - ebonnal-streamable.md
---

# streamable

## What it is

`streamable` is a Python library that provides a lazy, fluent interface for processing iterables concurrently. It wraps both synchronous and asynchronous iterables, enabling operations like batching, buffering, rate limiting, and error handling in a chainable manner.

## How it works

The library allows users to chain operations onto an iterable, creating a pipeline where elements are processed lazily as they are iterated over. Each operation returns a new `stream` object, maintaining the fluent interface. `streamable` supports both synchronous and asynchronous functions and iteration, adapting its behavior accordingly. For concurrent operations, it manages a limited number of in-flight elements to avoid overwhelming resources.

The iterators produced by `streamable` have a `.close()` or `.aclose()` method, facilitating structured concurrency by allowing for the eager termination of any spawned tasks or threads during iteration. This ensures that resources are managed effectively, especially in long-running or complex data processing pipelines.

## TWSC experience

Not yet tested by TWSC.
## Related

The source document mentions `httpx` for making HTTP requests, which is a common library used in web scraping. However, `httpx` is not present in the provided list of allowed wiki pages.


## Sources

- [https://github.com/ebonnal/streamable](https://github.com/ebonnal/streamable)
