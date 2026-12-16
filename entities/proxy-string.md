---
name: proxy-string
type: entity
category: library
first_seen: 2026-12-16
last_updated: 2026-12-16
sources:
  - sergey-scat-proxy-string.md
---

# proxy-string

## What it is

Proxy-string is a lightweight, type-safe Python library designed for parsing, validating, and converting proxy server connection data. It supports various protocols and offers flexible methods for ingesting proxy information.

## How it works

The library leverages the WHATWG URL standard for parsing, with optional high-speed C++ backends for enhanced performance. It supports common proxy protocols like HTTP, HTTPS, SOCKS4, and SOCKS5, including variations for remote DNS resolution. The library is designed to handle IPv4, IPv6, UTF-8 credentials, and IDN domain names.

Proxy-string offers multiple ways to ingest proxy data, including URLs, various string formats (auto-detected), dictionaries, JSON, and file inputs (both synchronous and asynchronous). It also provides flexible export options through predefined formats, custom string templates, or standard Python formatting. The library emphasizes type safety, using immutable objects and integrating with Pydantic v2 for validation and serialization without requiring Pydantic as a runtime dependency.

## TWSC experience

Not yet tested by TWSC.
## Related

* [aiohttp](../entities/aiohttp.md)
* [curl-cffi](../entities/curl-cffi.md)
* [playwright](../entities/playwright.md)


## Sources

- [https://github.com/sergey-scat/proxy-string](https://github.com/sergey-scat/proxy-string)
