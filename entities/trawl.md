---
name: trawl
type: entity
category: tool
first_seen: 2026-12-23
last_updated: 2026-12-23
sources:
  - germondai-trawl.md
---

# trawl

## What it is

Trawl is a self-hosted web scraping engine designed for applications and AI agents. It offers a command-line interface (CLI), a TypeScript Software Development Kit (SDK), and support for Docker. Trawl aims to handle various browser challenges and CAPTCHAs, providing content through an API or its Message Queue Protocol (MCP). It is available as desktop applications for macOS, Windows, and Linux, as well as an Android app.

## How it works

Trawl operates in tiers, starting with HTTP requests. If a website presents challenges, it can attempt to resolve supported ones like ALTCHA and Friendly Captcha v1 locally. For more complex challenges, Trawl can leverage a browser, specifically using Camoufox, to obtain a verified clearance. It supports reusing these browser sessions for repeat requests to avoid the overhead of a full solve, especially when the website accepts the saved session.

When a browser is necessary, Trawl maintains isolated browser sessions to preserve cookies, localStorage, sessionStorage, and browser identity. This allows for scraping within a session, keeping a page open for JavaScript evaluation, and reading cookies. Trawl also offers an API, including a FlareSolverr-compatible endpoint, and a challenge-aware HTTP/HTTPS forward proxy with support for WebSockets and Range requests.

## TWSC experience

Not yet tested by TWSC.

## Known limitations

The documentation mentions "Coverage and limits" for supported challenges, indicating that not all challenges are supported or may have specific constraints.

## Related

- [cloudflare](../entities/cloudflare.md)
- [cloudflare-bot-management](../entities/cloudflare-bot-management.md)
- [camoufox](../entities/camoufox.md)


## Sources

- [https://github.com/germondai/trawl](https://github.com/germondai/trawl)
