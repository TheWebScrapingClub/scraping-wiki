---
name: nginr
type: entity
category: tool
first_seen: 2026-12-23
last_updated: 2026-12-23
sources:
  - svviitzerland-nginr.md
---

# nginr

## What it is

nginr is a web server, reverse proxy, and load balancer written in Rust. It aims to combine the speed and efficiency of nginx with the ease of use of Caddy, while prioritizing security through its Rust foundation.

## How it works

nginr employs a worker model similar to nginx, where each CPU core has its own dedicated worker. These workers manage their own sockets, caches, and upstream pools, ensuring that no resources are shared between cores, which contributes to its performance. For ease of use, nginr offers automatic HTTPS certificate management and a simple configuration file format.

The project leverages Rust for memory safety, aiming to eliminate a common class of web server vulnerabilities found in C-based software. Security features are built-in by default, including modern TLS configurations, protection against path traversal and IP spoofing, and rate limiting.

## TWSC experience

Not yet tested by TWSC.
## Related

The source document mentions nginx and Caddy as inspirations and benchmarks. It also highlights its use of Rust and its security focus, which aligns with the principles of memory safety in web servers. However, none of the provided wiki pages directly relate to these specific mentions or technologies in a way that warrants a link according to the inclusion criteria.


## Sources

- [https://github.com/svviitzerland/nginr](https://github.com/svviitzerland/nginr)
