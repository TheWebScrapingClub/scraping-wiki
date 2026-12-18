---
name: zoxy
type: entity
category: tool
first_seen: 2026-12-18
last_updated: 2026-12-18
sources:
  - zoxy-io.md
---

# zoxy

## What it is

zoxy is a zero-allocation reverse proxy and load balancer written in Zig, designed for high performance and efficient resource utilization. It operates on a single event loop and reserves all its memory buffers and pools at startup, shedding new work when capacity is reached rather than growing dynamically.

## How it works

zoxy utilizes a single thread per process, managing all I/O operations and buffers on a single io\_uring instance. This design eliminates the need for locks, atomics, and cache-line contention, as there is only one writer. To handle load, zoxy employs an "accept gate" that only admits a request if a slot is available. If no slot is free, incoming requests are rejected with an RST or a 503 error, while admitted requests continue processing.

The proxy includes health checks for its origins, using TCP or HTTP probes. An endpoint is removed from rotation after three consecutive failures and is reinstated after two successful checks. zoxy also features a deterministic simulator that injects faults into the serving code to test its resilience against various failure scenarios, such as connection resets or partial data transfers.

## TWSC experience

Not yet tested by TWSC.
## Related

The provided source document does not explicitly mention or directly interact with any of the entities or concepts in the allowed wiki page list.


## Sources

- [https://zoxy.io/](https://zoxy.io/)
