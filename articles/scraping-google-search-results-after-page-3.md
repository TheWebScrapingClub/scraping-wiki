---
type: article_summary
title: Scraping Google Search Results After the Sign-In Wall
slug: scraping-google-search-results-after-page-3
canonical_url: https://www.scraping.club/p/scraping-google-search-results-after-page-3
publish_date: '2026-12-20'
visibility: free
topics:
- serp-scraping
- anti-detect-browsers
- scraping-infra
- legal-ethics
description: Google now shows signed-out users only three pages of results. How the sign-in wall looks to a scraper and two ways we tested to read past position 30.
source_hash: 371b8eea25dfe585
---

# Scraping Google Search Results After the Sign-In Wall

> Summary of an article published on [The Web Scraping Club](https://www.scraping.club/?utm_source=wiki&utm_medium=referral&utm_campaign=article_summary) on 2026-12-20 (free to read). **[Read the full article](https://www.scraping.club/p/scraping-google-search-results-after-page-3?utm_source=wiki&utm_medium=referral&utm_campaign=article_summary)**

Since December 16, Google shows signed-out desktop users only the first three pages of results. Ask for page 4 and you get a sign-in page. For anyone selling or buying SERP data, the data now stops at position 30. It is the fourth move against SERP scraping in two years, after the JavaScript requirement, the end of num=100 and the goto URLs. None of them blocks scraping, but each makes a result more expensive to collect.

On December 19 I ran tests with a single query, always signed out. I first checked how the sign-in page is served to a desktop browser and what it does to a pipeline that trusts a plain HTTP 200. Then I looked for ways to read past position 30. I used RayoBrowse with an Android profile for the first, and Camoufox on desktop for the second, based on a commit in serpmaven. I also collected what Google and the SERP vendors said, and compared desktop and mobile rankings.

## What's inside

- How the sign-in page is served to a scraper, and why a success check on /search can store "no results after position 30" as a fact.
- Whether the mobile loader request, sent from a desktop session, continues the desktop ranking or the mobile one, and what that means for rank tracking.
- Two caveats on anything read after position 30: the links come as goto URLs that still need resolving, and some results repeat those of pages 1 to 3.
- The statements of Google, SerpApi, AccuRanker, Keyword.com, Ahrefs, DataForSEO and Semrush, the dismissed SerpApi lawsuit, and the questions I would put to a SERP data vendor this week.

**In the full article:** The test results for the mobile and desktop approaches, the request parameters behind the loader, the desktop versus mobile overlap figures and the detailed vendor statements are only in the full article.

[Read the full article on The Web Scraping Club](https://www.scraping.club/p/scraping-google-search-results-after-page-3?utm_source=wiki&utm_medium=referral&utm_campaign=article_summary)
