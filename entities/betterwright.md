---
name: betterwright
type: entity
category: browser
first_seen: 2026-12-27
last_updated: 2026-12-27
sources:
  - BetterWright-betterwright.md
---

# BetterWright

## What it is

BetterWright is a persistent, policy-guarded browser environment built on Playwright, designed to provide AI agents with continuous access to web pages. It allows agents to maintain state across interactions without needing to restart the browser for each task. Key features include configurable network controls, an encrypted credential vault, the ability to capture proof screenshots, and integration for CAPTCHA solving.

## How it works

BetterWright operates by managing a persistent browser instance, referred to as "BetterChromium," which is controlled via Playwright. This allows AI agents to perform actions, navigate websites, and retrieve information over multiple interactions, maintaining session state such as cookies and tab history. The system supports various interaction methods, including a Command Line Interface (CLI), a Model Context Protocol (MCP) server, and a JavaScript/TypeScript SDK. For agents that require natural language understanding, an optional built-in agent can process tasks and direct the browser's actions.

The core runtime of BetterWright does not depend on AI models or API keys, but it can integrate with local AI models for enhanced functionality. This integration includes features like hardware acceleration for specific GPUs and support for various model architectures. For agents that do not directly integrate with the SDK or MCP, the CLI provides a way to execute browser commands and retrieve results, with options for interactive or scripted use.

## TWSC experience

Not yet tested by TWSC.

## Known limitations

The managed browser, BetterChromium, is currently available for macOS arm64, Linux x64, and Windows x64. Users on other platforms must provide their own browser via the provider configuration.

## Related

- [playwright](../entities/playwright.md)


## Sources

- [https://github.com/BetterWright/betterwright](https://github.com/BetterWright/betterwright)
