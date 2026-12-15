---
name: cctoolify
type: entity
category: tool
first_seen: 2026-12-15
last_updated: 2026-12-15
sources:
  - cctoolify-com.md
---

# CCToolify

## What it is

CCToolify is a macOS menu bar application designed for developers. It integrates four key functionalities into a single tool: disk cleaning, port management, network monitoring, and a local proxy for recording API traffic. The application aims to help developers manage their system resources and streamline API testing by finding and cleaning developer-specific caches and build leftovers, monitoring network connections, managing open ports, and capturing API flows for export to tools like Postman and JMeter.

## How it works

CCToolify operates as a menu bar application on macOS, providing a centralized interface for its four main tools: Disk, Network, Ports, and Local Proxy. The Disk tool scans for developer-related caches and build artifacts from applications like Xcode, Android Studio, CocoaPods, and Homebrew, allowing users to review and delete them. The Network tool monitors outgoing connections per app, offering features to block specific apps or domains and an "Ask mode" for new connections. The Ports tool displays processes listening on local ports and their associated applications, enabling users to identify and free up ports. The Local Proxy feature captures HTTP and HTTPS API calls from selected applications, allowing users to decrypt traffic for specified hosts and export recorded API flows as Postman collections or JMeter test plans.

## TWSC experience

Not yet tested by TWSC.

## Related

- [mitmproxy](../entities/mitmproxy.md)


## Sources

- [https://cctoolify.com](https://cctoolify.com)
