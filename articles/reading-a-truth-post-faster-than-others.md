---
type: article_summary
title: 'Reading a Trump post on Truth Social before everyone else. '
slug: reading-a-truth-post-faster-than-others
canonical_url: https://www.scraping.club/p/reading-a-truth-post-faster-than-others
publish_date: '2026-12-24'
visibility: premium
topics:
- cloudflare
- proxies
- http-clients
- anti-detect-browsers
description: How fast a scraper can read Trump's Truth Social feed from Italy, comparing browser, HTTP polling and websocket streaming behind Cloudflare.
source_hash: 870c6b441570e7be
---

# Reading a Trump post on Truth Social before everyone else. 

> Summary of an article published on [The Web Scraping Club](https://www.scraping.club/?utm_source=wiki&utm_medium=referral&utm_campaign=article_summary) on 2026-12-24 (for paid subscribers). **[Read the full article](https://www.scraping.club/p/reading-a-truth-post-faster-than-others?utm_source=wiki&utm_medium=referral&utm_campaign=article_summary)**

What Trump writes on Truth Social can move stocks, crypto and prediction markets, and Trump Media has announced a paid service that sells early access to his feed. For a scraper, latency is not the round-trip time of one request. It is the time between a piece of data being created on a site and the moment it sits in our database. That includes the network, the proxies, the site's own reaction time and, above all, how often we go back to check.

From Italy, I tried to read @realDonaldTrump as early as possible, with Cloudflare in front of Truth Social. We defined a detection delay starting from each status's created_at timestamp and compared three techniques: a Camoufox browser, curl_cffi polling of the Mastodon-based API, and the websocket streaming API. Proxies came from DataFuel, both residential and static ISP.

## What's inside

- How Truth Social differs from stock Mastodon: the modified APIs, the account ID endpoint, and what the streaming API requires.
- A mistake in my first browser watcher: one page load fires several calls to the same endpoint, and only one of them lists new posts.
- Why polling frequency can weigh more than the latency of a single request, and how I checked the local clock before measuring.
- How I tested Cloudflare with three residential sessions in each of several countries before choosing exit IPs for the rest of the work.

**In the full article:** Code for each watcher in The Lab repository, the per-country Cloudflare results, the detection delay figures for every technique and proxy type, and the comparison between polling and websocket.

[Read the full article on The Web Scraping Club](https://www.scraping.club/p/reading-a-truth-post-faster-than-others?utm_source=wiki&utm_medium=referral&utm_campaign=article_summary)
