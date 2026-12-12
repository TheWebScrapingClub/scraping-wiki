---
name: aizen
type: entity
category: tool
first_seen: 2026-12-12
last_updated: 2026-12-12
sources:
  - aizen-rs-aizen.md
---

# aizen

## What it is

Aizen is a Rust-based infrastructure designed for deploying and measuring post-quantum TLS (Transport Layer Security) on existing systems. It includes reusable libraries and command-line interface (CLI) tools for scanning and operating a gateway.

## How it works

Aizen utilizes `rustls` with AWS-LC for its cryptographic operations. The `aizen-core` component handles TLS policy and evidence recording. The system can operate as a CLI tool for scanning targets, or as a gateway that terminates client TLS connections and establishes separate connections to upstream services.

The gateway supports hybrid-capable TLS, allowing it to negotiate connections that can fall back to classical TLS if needed. It can connect to upstream services via plain HTTP or verified classical HTTPS. The scanned evidence includes negotiated TLS parameters, such as protocol version, named group, and cipher suite, along with certificate metadata.

## TWSC experience

Not yet tested by TWSC.
## Related

The source document mentions TLS and scanning, which are related to the following concepts:
- [tls-fingerprinting](../concepts/tls-fingerprinting.md)
- [Bot Detection](../concepts/bot-detection.md)


## Sources

- [https://github.com/aizen-rs/aizen](https://github.com/aizen-rs/aizen)
