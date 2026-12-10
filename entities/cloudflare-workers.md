---
name: cloudflare-workers
type: entity
category: tool
first_seen: 2026-12-10
last_updated: 2026-12-10
sources:
  - blog-cloudflare-workers-waf-bypass.md
---

# Cloudflare Workers

## What it is

Cloudflare Workers is a serverless platform that allows users to deploy scripts on Cloudflare's global network. These scripts can intercept and modify requests and responses, enabling a wide range of functionalities, including edge computing, custom routing, and security enhancements.

## How it works

Cloudflare Workers execute JavaScript code on Cloudflare's edge network, close to the end-user. This allows for low-latency processing of requests before they reach the origin server. Workers can be configured to run on incoming requests, allowing them to inspect, modify, or even block traffic.

The platform can be leveraged to bypass origin server security measures. By deploying a Worker that forwards traffic to an origin server, an attacker can make requests appear to originate from Cloudflare's IP ranges. If the origin server's security group is configured to only allow connections from Cloudflare's published IP addresses, these requests will be accepted, bypassing the intended security checks like WAF, bot management, and rate limiting.

## TWSC experience

Not yet tested by TWSC.

## Known limitations

Workers can only fetch URLs, not raw IP addresses.

## Related

* [Cloudflare](../entities/cloudflare.md)


## Sources

- [https://profero.io/blog/cloudflare-workers-waf-bypass](https://profero.io/blog/cloudflare-workers-waf-bypass)
