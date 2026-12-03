---
name: caelix
type: entity
category: tool
first_seen: 2026-12-03
last_updated: 2026-12-03
sources:
  - caelix-tech.md
---

# Caelix

## What it is

Caelix is an API that generates social media cards deterministically. It offers an alternative to using memory-heavy headless browser clusters for this task, allowing users to create cards by simply calling a URL or sending a JSON payload.

## How it works

Caelix allows users to compose social media cards by combining different layouts, design styles, and platform-specific aspect ratios through URL parameters. It supports 13 distinct layouts, including those for GitHub repositories, podcasts, articles, products, and event passes, along with 10 design styles and 5 platform variants for aspect ratios.

The service renders these cards deterministically, supporting various output formats and caching mechanisms. It offers different pricing tiers based on the number of unique renders per month, with cached views and hits on CDN, RAM, and disk not counting towards the quota.

## TWSC experience

Not yet tested by TWSC.

## Sources

- [https://caelix.tech](https://caelix.tech)
