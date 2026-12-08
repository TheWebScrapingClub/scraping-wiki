---
name: fiber-gateway
type: entity
category: tool
first_seen: 2026-12-08
last_updated: 2026-12-08
sources:
  - fiber-net-gateway-fiber-gateway-cpp.md
---

# Fiber Gateway

## What it is

Fiber Gateway is a C++23 framework designed for building high-performance gateways, reverse proxies, and asynchronous network services. It leverages coroutines and supports a wide range of protocols including HTTP/1.1-3, QUIC, TLS, and WebSockets.

## How it works

The framework implements its entire data plane in-tree, starting from Linux `epoll` and C++23 coroutines. It integrates TLS 1.2/1.3, QUIC v1/v2, HTTP/1.1–3, a regex engine, and a scripting VM. It uses BoringSSL's `crypto` as its sole core cryptographic dependency.

Fiber Gateway emphasizes a zero-exception C++23 runtime with features like lazy coroutines, explicit error handling via `std::expected`, zero-copy buffer chains, and coroutine-aware synchronization primitives. It also includes a purpose-built scripting VM that supports dynamic routing and traffic policies.

## TWSC experience

Not yet tested by TWSC.
## Related

The source mentions HTTP/1.1, HTTP/2, and HTTP/3, which are core concepts in web communication and scraping. It also discusses TLS, which is relevant to secure connections. However, none of the provided wiki pages directly relate to these specific protocols in a way that warrants a link based on the source content alone. The framework's nature as a gateway and reverse proxy might relate to concepts like [proxy-fundamentals](../concepts/proxy-fundamentals.md), but the source does not explicitly discuss or use this concept.


## Sources

- [https://github.com/fiber-net-gateway/fiber-gateway-cpp](https://github.com/fiber-net-gateway/fiber-gateway-cpp)
