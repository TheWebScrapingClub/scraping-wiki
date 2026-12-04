---
type: article_summary
title: Which model should we use for deofuscating anti-bot solutions?
slug: which-model-for-deobfuscating-antibots
canonical_url: https://www.scraping.club/p/which-model-for-deobfuscating-antibots
publish_date: '2026-12-03'
visibility: premium
topics:
- datadome
- proxies
- residential-proxies
- antibot
description: Eight OpenRouter models tested on deobfuscating DataDome and Imperva scripts, compared against a Manus reference on precision, accuracy and recall.
source_hash: fb7d786f7ffcd55a
---

# Which model should we use for deofuscating anti-bot solutions?

> Summary of an article published on [The Web Scraping Club](https://www.scraping.club/?utm_source=wiki&utm_medium=referral&utm_campaign=article_summary) on 2026-12-03 (for paid subscribers). **[Read the full article](https://www.scraping.club/p/which-model-for-deobfuscating-antibots?utm_source=wiki&utm_medium=referral&utm_campaign=article_summary)**

Over the last few months I have been deobfuscating anti-bots with LLMs, on DataDome at leroymerlin.fr and Imperva at smythstoys.com. I used Manus, an agent with a fairly undetectable browser and a virtual machine in its harness, and its 29-page report held up when I checked it with other agents. I chose it partly out of habit and partly because I assumed a plain chat model would refuse to read an anti-bot script, as Claude does. I was curious about Chinese models and others less restrictive on cybersecurity topics.

We sent the same questions on the same two targets to eight OpenRouter models, four Chinese and four Western, with Manus as the reference. Each file gets a neutral prompt and a security-team framing on identical code, to see whether guardrails give way. We score precision, accuracy and recall, and check who answered at all.

## What's inside

- The Imperva inputs are the ___utmvc helper and a slice of the reese84 sensor, each asked twice, neutral and with a security-research framing.
- Some files were cut into slices to drop noise, so the test is a faithful approximation of the Manus analysis, not a replica.
- Accuracy counts claims that are true for the target but absent from the code shown, so it also measures what comes from training data.
- Every prompt ends with a grounding clause, and failures are split into provider filter, model refusal and running out of token budget.

**In the full article:** The full text of the nine prompts, the OpenRouter price table, the answer matrix per model and prompt, and the scores against the Manus reference.

[Read the full article on The Web Scraping Club](https://www.scraping.club/p/which-model-for-deobfuscating-antibots?utm_source=wiki&utm_medium=referral&utm_campaign=article_summary)
