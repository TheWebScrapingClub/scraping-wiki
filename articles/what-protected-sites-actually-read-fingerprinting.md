---
type: article_summary
title: 'What Protected Sites Actually Read: IP Is One Signal Out of Dozens'
slug: what-protected-sites-actually-read-fingerprinting
canonical_url: https://www.scraping.club/p/what-protected-sites-actually-read-fingerprinting
publish_date: '2026-12-22'
visibility: free
topics:
- cloudflare
- tls-fingerprinting
- browser-automation
- antibot
description: 'Why a 403 survives better proxies: what TLS, HTTP/2, headers and JavaScript checks read on Cloudflare, Akamai, DataDome, PerimeterX and Kasada.'
source_hash: cf11cc5acf73739b
---

# What Protected Sites Actually Read: IP Is One Signal Out of Dozens

> Summary of an article published on [The Web Scraping Club](https://www.scraping.club/?utm_source=wiki&utm_medium=referral&utm_campaign=article_summary) on 2026-12-22 (free to read). **[Read the full article](https://www.scraping.club/p/what-protected-sites-actually-read-fingerprinting?utm_source=wiki&utm_medium=referral&utm_campaign=article_summary)**

A scraper gets a 403, so the usual fix is better proxies: datacenter, then residential, then mobile. The 403 stays. Before a protected site serves anything, it has already seen how the TCP connection opened, how the TLS handshake was ordered, how the HTTP/2 client set up the connection, which headers arrived and in what order. If JavaScript runs, it also reads dozens of browser and machine properties. The IP is one line in that file.

We ran two experiments. In the first, six clients that differed only in fingerprint requested pages from 22 protected sites through the same residential IP. In the second, we hooked about 100 browser APIs in a real Chrome driven by Playwright and logged what Cloudflare, Akamai, DataDome, PerimeterX and Kasada read on 40 homepages. We lay out the six layers a request passes and a checklist for debugging a block in order.

## What's inside

- What counts as "got the real page": a status below 400 and no challenge in the body, because some sites answer HTTP 200 with a challenge page.
- How we checked that the IP's standing did not change during a trial: control clients opening and closing each run, and the exit IP verified before and after.
- Each API read in the audit is credited to the script that made it, so vendor scripts can be told apart from ad, analytics and session replay scripts.
- The limits: few trials per cell, one proxy provider, homepages only, one Chrome version, and no way to test the TCP layer through a proxy.

**In the full article:** The per-site results grid for the six clients, the table of TLS and HTTP/2 fingerprints, the per-vendor audit charts, the full list of hooked APIs and the layer-by-layer consistency checklist are only in the full article.

[Read the full article on The Web Scraping Club](https://www.scraping.club/p/what-protected-sites-actually-read-fingerprinting?utm_source=wiki&utm_medium=referral&utm_campaign=article_summary)
