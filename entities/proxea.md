---
name: proxea
type: entity
category: tool
first_seen: 2026-12-03
last_updated: 2026-12-03
sources:
  - proxea-proxea.md
---

# proxea

## What it is

Proxea is a self-hosted defensive edge proxy designed to be untraceable by attackers. It aims to conceal its presence by responding to malicious requests with byte-identical 404 pages from a stock Nginx installation, rather than identifiable block pages or headers. The system includes a Web Application Firewall (WAF), a behavior scoring engine, and layer-4 self-banning capabilities.

## How it works

Proxea operates by sitting between the internet and an application, acting as a defensive layer. When it detects malicious activity, it can respond in several ways: by serving a byte-exact Nginx 404 page, a decoy "Welcome to nginx!" page, or by closing the connection entirely (a "dark" profile). This approach prevents attackers from identifying the security measures in place.

The system incorporates an adaptive scoring engine that tracks behavior per IP address. This includes monitoring interactions with honeypot paths, canary URLs, credential stuffing attempts, and WAF hits. IPs that exceed a certain threshold are banned at layer 4 using nftables, effectively dropping their traffic at the firewall level. Proxea also includes features like active deception through honeypot paths and canary URLs, and a proof-of-work anti-bot challenge.

## TWSC experience

Not yet tested by TWSC.
## Related

The source document mentions "Coraza" and "WAF", which are related to the concept of [Bot Detection](../concepts/bot-detection.md). It also mentions "nginx" and "reverse-proxy", which are related to [proxy-fundamentals](../concepts/proxy-fundamentals.md).


## Sources

- [https://github.com/proxea/proxea](https://github.com/proxea/proxea)
