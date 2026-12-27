---
name: claude-ru-bridge
type: entity
category: tool
first_seen: 2026-12-27
last_updated: 2026-12-27
sources:
  - uniteonline-claude-ru-bridge.md
---

# claude-ru-bridge

## What it is

claude-ru-bridge is a zero-dependency local proxy and Claude Code plugin designed to translate Russian prompts and responses to and from English for Claude AI. Its primary goal is to reduce token costs associated with using Russian language prompts and responses, which can be significantly higher with Claude's models, while also preserving the effectiveness of prompt caching.

## How it works

The tool functions as a local proxy that intercepts requests to the Claude API. It translates Russian input into English before sending it to the upstream Claude API. This translation is designed to be intelligent, preserving code blocks, tool usage calls, and other structured data to avoid corruption. For responses, it translates them back into Russian. A key feature is its ability to maintain a high hit rate for Anthropic's prompt caching mechanism, ensuring that previously processed prompts are recognized and reused, which is crucial for cost savings and performance.

The proxy achieves prompt caching preservation by using SHA-256 hashing for forward and reverse caching of translated turns. This ensures that byte-identical turns are recognized, maintaining the cache hit rate. It also handles streaming Server-Sent Events (SSE) for responses, passing through specific elements like thinking indicators, tool use calls, and code blocks without translation to preserve their integrity.

## TWSC experience

Not yet tested by TWSC.
## Related

- [cloudflare-workers](../entities/cloudflare-workers.md)


## Sources

- [https://github.com/uniteonline/claude-ru-bridge](https://github.com/uniteonline/claude-ru-bridge)
