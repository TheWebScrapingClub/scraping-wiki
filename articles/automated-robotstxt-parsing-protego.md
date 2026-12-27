---
type: article_summary
title: Automated Robots.txt Parsing With Protego
slug: automated-robotstxt-parsing-protego
canonical_url: https://www.scraping.club/p/automated-robotstxt-parsing-protego
publish_date: '2026-12-27'
visibility: free
topics:
- legal-ethics
- antibot
- http-clients
description: How Protego, a pure-Python parser, turns robots.txt into crawl decisions under RFC 9309, tested on Medium's file and compared with other parsers.
source_hash: a4071e5168882397
---

# Automated Robots.txt Parsing With Protego

> Summary of an article published on [The Web Scraping Club](https://www.scraping.club/?utm_source=wiki&utm_medium=referral&utm_campaign=article_summary) on 2026-12-27 (free to read). **[Read the full article](https://www.scraping.club/p/automated-robotstxt-parsing-protego?utm_source=wiki&utm_medium=referral&utm_campaign=article_summary)**

Any crawler that respects robots.txt has to turn plain-text rules into decisions about which URLs it can request. Site owners now set different preferences for search bots, AI crawlers and other scrapers, so the parsing has to be right. Robots.txt is guidance, not access control, and following it is mostly a matter of ethics.

I go through the rules in RFC 9309: user-agent groups, Disallow and Allow, path matching, and the non-standard extensions you meet in real files. Then I look at Protego, the pure-Python parser from the Scrapy project. We parse a sample file, then run it on Medium's live robots.txt fetched with Requests, checking GPTBot against specific URLs. I also cover how Scrapy, Scrapling and Crawlee for Python use Protego, what the library leaves to your crawler, and how it compares with parsers in other languages.

## What's inside

- How RFC 9309 resolves a URL that matches both an Allow and a Disallow rule, and why prefix matching trips people up.
- Six non-standard directives, from Sitemap and Crawl-delay to Clean-param, and which ones are widely supported.
- What Protego does not do: fetching, redirects, caching, refresh timing, and the Yandex Clean-param rule.
- How Scrapy, Scrapling and Crawlee each wire in Protego, including the Scrapling extra you need installed.

**In the full article:** The Python code for parsing a sample file and Medium's live robots.txt, the Protego method calls and their outputs, the per-library integration details, and the comparison table of alternative parsers.

[Read the full article on The Web Scraping Club](https://www.scraping.club/p/automated-robotstxt-parsing-protego?utm_source=wiki&utm_medium=referral&utm_campaign=article_summary)
