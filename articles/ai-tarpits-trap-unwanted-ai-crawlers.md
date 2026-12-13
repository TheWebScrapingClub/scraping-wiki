---
type: article_summary
title: 'Inside the World of AI Tarpits: How to Trap Unwanted AI Crawlers'
slug: ai-tarpits-trap-unwanted-ai-crawlers
canonical_url: https://www.scraping.club/p/ai-tarpits-trap-unwanted-ai-crawlers
publish_date: '2026-12-13'
visibility: free
topics:
- legal-ethics
- cloudflare
- antibot
- browser-fingerprinting
description: What AI tarpits are, how they differ from honeypots and anti-bot tools, seven examples from Anubis to Nepenthes, and how they can catch ordinary scrapers.
source_hash: 8038a39d0736ed6c
---

# Inside the World of AI Tarpits: How to Trap Unwanted AI Crawlers

> Summary of an article published on [The Web Scraping Club](https://www.scraping.club/?utm_source=wiki&utm_medium=referral&utm_campaign=article_summary) on 2026-12-13 (free to read). **[Read the full article](https://www.scraping.club/p/ai-tarpits-trap-unwanted-ai-crawlers?utm_source=wiki&utm_medium=referral&utm_campaign=article_summary)**

AI crawlers collect data for model training and agentic search, and robots.txt, llms.txt and ai.txt only state preferences. They enforce nothing. Fingerprinting, WAFs, CAPTCHAs and rate limits can stop bots, but they don't tell you why a crawler is visiting. If your concern is unauthorized AI training, that gap matters, and it's the reason AI tarpits exist.

I explain what an AI tarpit is, where the idea comes from (LaBrea and the Linux TARPIT target) and how it differs from a honeypot. Then I go through seven solutions: Anubis, Cloudflare AI Labyrinth, Iocaine, Nepenthes, Quixotic, Nightshade and Mantis. For each one I look at targets, type, goals, license and GitHub stars. I also cover what happens when a regular scraper ends up in one of these traps, which precautions help, and how effective tarpits really are against crawlers that adapt.

## What's inside

- How Cloudflare Radar splits AI crawler traffic into five purposes, and why training versus search matters when deciding whom to allow.
- The two goals of a tarpit, disrupting crawl efficiency and diluting collected data, plus the server-side cost of serving decoys.
- Why Mantis is different: it targets LLM-driven intrusion agents, not crawlers collecting training data.
- Five precautions for scrapers: anomaly checks, cross-checking data, limiting crawl depth, watching URL paths, respecting site directives.

**In the full article:** The comparison table of all seven tarpits, the per-tool details on license, type and stars, and my closing view on standards for AI data collection.

[Read the full article on The Web Scraping Club](https://www.scraping.club/p/ai-tarpits-trap-unwanted-ai-crawlers?utm_source=wiki&utm_medium=referral&utm_campaign=article_summary)
