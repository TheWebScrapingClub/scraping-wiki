---
type: article_summary
title: 'ScrapingBee Review: Features, Pricing, and Hands-On API Tests'
slug: scrapingbee-review-features-pricing
canonical_url: https://www.scraping.club/p/scrapingbee-review-features-pricing
publish_date: '2026-12-08'
visibility: free
topics:
- proxies
- nlp-ml
- browser-automation
- platform-specific
description: 'A hands-on review of ScrapingBee: its HTML, Google, LLM and ecommerce APIs, the credit-based pricing, and three tests with Python.'
source_hash: 9c82ed3de401a400
---

# ScrapingBee Review: Features, Pricing, and Hands-On API Tests

> Summary of an article published on [The Web Scraping Club](https://www.scraping.club/?utm_source=wiki&utm_medium=referral&utm_campaign=article_summary) on 2026-12-08 (free to read). **[Read the full article](https://www.scraping.club/p/scrapingbee-review-features-pricing?utm_source=wiki&utm_medium=referral&utm_campaign=article_summary)**

ScrapingBee is a managed scraping API. You send a URL and get the page back, while proxy rotation, headless Chrome rendering and output extraction run on its side. Besides the HTML API, it sells dedicated endpoints for Google, Amazon, Walmart, ChatGPT and Gemini, plus integrations like an MCP server, n8n, Make and a CLI. What matters in practice is the billing: you pay in credits, and every feature you switch on changes what a request costs.

We went through the architecture, the four API families and the main parameters of the HTML API, then the pricing plans and the credit cost of each option. After that we ran three tests with the Python SDK: an HTML API call with and without JavaScript rendering on a demo site, a Walmart search for "iPhone" through the dedicated scraper, and a prompt sent through the Gemini API. For each one we checked the response and the credits spent in the Logs & Analytics tab.

## What's inside

- How the proxy, headless Chrome and extraction layers work together, and which request parameters control them.
- Which requests ScrapingBee bills, how mode=auto picks a configuration, and how max_cost caps the spend.
- Plan limits: what only starts at the Business tier, how Enterprise credit packs are sized, and that credits don't roll over.
- Why we looked at Gemini responses and citations: tracking how an LLM answers the same prompt over time and how your brand is cited.

**In the full article:** The Python code for the three tests, the setup steps, the output of each call, the Logs & Analytics screenshots with credits spent, the pricing table and the parameter reference.

[Read the full article on The Web Scraping Club](https://www.scraping.club/p/scrapingbee-review-features-pricing?utm_source=wiki&utm_medium=referral&utm_campaign=article_summary)
