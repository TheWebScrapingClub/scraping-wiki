---
name: t4xsuite
type: entity
category: tool
first_seen: 2026-12-14
last_updated: 2026-12-14
sources:
  - tausifzaman-T4xSuite.md
---

# T4xSuite

## What it is

T4xSuite is an open-source, non-root Android web security testing workbench. It functions as an HTTP/HTTPS intercepting proxy, a Repeater tool, and an AI security assistant, designed to be a mobile alternative to desktop tools like Burp Suite.

## How it works

T4xSuite operates as a dual-mode proxy. It can intercept traffic from its own isolated testing browser without requiring a VPN. For external applications and third-party browsers, it can optionally utilize a per-app local VPN to route traffic through the proxy. The tool allows for inline interception and modification of requests and responses using a "Match & Replace" feature.

The workbench includes a multi-tab Repeater tool that supports raw HTTP/1.1 requests and integrates features like decoding, comparing, and an intruder function. It also features a native AI Security Assistant that can be launched from within the app to analyze traffic and provide security insights.

## TWSC experience

Not yet tested by TWSC.
## Related

*   [mitmproxy](../entities/mitmproxy.md)


## Sources

- [https://github.com/tausifzaman/T4xSuite](https://github.com/tausifzaman/T4xSuite)
