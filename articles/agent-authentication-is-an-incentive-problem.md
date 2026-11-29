---
type: article_summary
title: Agent authentication is an incentive problem
slug: agent-authentication-is-an-incentive-problem
canonical_url: https://www.scraping.club/p/agent-authentication-is-an-incentive-problem
publish_date: '2026-11-29'
visibility: free
topics:
- cloudflare
- antibot
- browser-automation
- browser-as-a-service
description: Why AI agent authentication depends on incentives more than protocol choice, seen through Meta's Muse blocked by Amazon, Web Bot Auth and payment protocols.
source_hash: af3ae22304f0511f
---

# Agent authentication is an incentive problem

> Summary of an article published on [The Web Scraping Club](https://www.scraping.club/?utm_source=wiki&utm_medium=referral&utm_campaign=article_summary) on 2026-11-29 (free to read). **[Read the full article](https://www.scraping.club/p/agent-authentication-is-an-incentive-problem?utm_source=wiki&utm_medium=referral&utm_campaign=article_summary)**

Everybody asks which protocol AI agents should use to authenticate on the web. I think that is the wrong question. The right one is what incentive the company building the agent has to use any protocol. Agent builders are paid when the agent is never blocked, because a blocked agent means the human behind it can't finish the task. Website owners want the opposite, for reasons that go from sponsor visibility to fraud.

We start from the Muse case, Meta's agent blocked by Amazon, and look at the two roads an agent can take: look like a human, or declare itself. Then we compare this with Cloudflare's Pay per Crawl, which we covered before. We also read the court case around Perplexity's Comet and then go through Web Bot Auth and the payment protocols from Visa and Mastercard. We split them into agents that read and agents that pay, and ask what each one gets from authenticating.

## What's inside

- Why the Muse setup, a real cloud Chrome browser behind a consumer VPN, looks like a professional scraping stack
- What the Web Bot Auth draft says a valid signature does and does not prove about an agent
- Why authentication pays for shopping agents but not for agents that only read content
- What the Ninth Circuit ruling on Perplexity's Comet means for a product team, and the caveat on the case still being open

**In the full article:** The comparison of the two roads, the reading of each protocol with sources, the Jefferies test figures, the diagram of the protocol families and my proposal for agent subscriptions on news sites.

[Read the full article on The Web Scraping Club](https://www.scraping.club/p/agent-authentication-is-an-incentive-problem?utm_source=wiki&utm_medium=referral&utm_campaign=article_summary)
