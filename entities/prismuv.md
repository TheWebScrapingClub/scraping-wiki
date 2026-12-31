---
name: prismuv
type: entity
category: tool
first_seen: 2026-12-31
last_updated: 2026-12-31
sources:
  - derek518-prismuv.md
---

# PrismUV

## What it is

PrismUV is a privacy-focused, self-hosted, and cloud-based web analytics tool that uses a lightweight JavaScript script (around 4KB gzipped) to categorize incoming website traffic. It aims to differentiate between "Clean Humans," "Verified AI Search Crawlers," "Suspect Proxies," and "Confirmed Bots."

## How it works

PrismUV employs an "optical traffic separation" engine that analyzes various signals from incoming requests. A key aspect of its approach is its sophisticated method for identifying proxy traffic, which goes beyond simple ASN blocklists. It evaluates organization patterns within IP address assignments, recognizing that hosting and proxy services often operate within shared consumer ISP or transit ASNs. This allows PrismUV to more accurately classify traffic, distinguishing between genuine residential users and those using VPNs or proxy services.

The system applies scoring rules to categorize traffic. For instance, identifying a request as originating from a datacenter adds a penalty, routing non-interactive proxy traffic to a "suspect" category and headerless or headless clients to "bot." Interactive human sessions behind consumer VPNs or services like Cloudflare WARP may receive an exemption if no other anomaly flags are triggered, preventing them from being misclassified.

## TWSC experience

Not yet tested by TWSC.

## Related

- [Cloudflare](../entities/cloudflare.md)
- [AI Web API Fingerprinting](../concepts/ai-web-api-fingerprinting.md)
- [Bot Detection](../concepts/bot-detection.md)


## Sources

- [https://github.com/derek518/prismuv](https://github.com/derek518/prismuv)
