---
name: bot-telemetry-2026
type: entity
category: tool
first_seen: 2026-12-13
last_updated: 2026-12-13
sources:
  - nobotspls-research-bot-telemetry-2026-blob-main-NOTESmd.md
---

# bot-telemetry-2026

## What it is

This is a research project that analyzes telemetry from headless browser sessions to understand bot detection mechanisms. The project's goal is to gather data on how bots interact with websites and how these interactions are detected, based on observations from over 5,000 headless browser sessions.

## How it works

The project collected telemetry from headless browser sessions, specifically focusing on full-probe events. These sessions were analyzed in isolation and then as cohorts to identify structural anomalies. The data collected included standard browser disguises such as `navigator.webdriver` status, CDP runtime checks, WebGL renderer strings, timezone information, and BoringSSL ClientHello lengths.

The analysis also involved comparing headless browser traffic with a baseline of verified human sessions. This baseline consisted of sessions that cleared interactive verification or browsed normally across multiple pages, exhibiting real pointer/touch kinematics, as opposed to the zero kinematics often seen in headless sessions.

## TWSC experience

Not yet tested by TWSC.
## Related

* [Cloudflare](../entities/cloudflare.md)
* [ML-Based Bot Detection](../concepts/ml-bot-detection.md)
* [Bot Detection](../concepts/bot-detection.md)


## Sources

- [https://github.com/nobotspls-research/bot-telemetry-2026/blob/main/NOTES.md](https://github.com/nobotspls-research/bot-telemetry-2026/blob/main/NOTES.md)
