---
name: blood-browser
type: entity
category: browser
first_seen: 2026-12-28
last_updated: 2026-12-28
sources:
  - context-dot-dev-blood-browser.md
---

# Blood Browser

## What it is

Blood Browser is a headless browser developed from scratch using the Blood programming language. It is designed for web scraping and automation tasks, aiming to provide a self-contained solution that does not rely on external browser installations like Chromium.

## How it works

Blood Browser executes a page's JavaScript, rendering the final HTML, and can then extract various data formats such as plain text, links, or JSON. It also supports taking screenshots and generating PDFs of web pages.

The tool is designed for efficiency, with claims of low memory usage and fast rendering times. It includes a built-in MCP (Multi-Channel Protocol) server, enabling integration with AI agents for browsing capabilities.

## TWSC experience

Not yet tested by TWSC.

## Known limitations

The released binary for Linux and macOS requires AVX2 support for x64 architectures and Armv8.2 dot-product instructions for Arm64 architectures, with glibc 2.28 or newer. Armv8.0 and Armv8.1 Arm64 machines, including Raspberry Pi 4, are not supported by the released binary.

## Related

- [playwright](../entities/playwright.md)
- [puppeteer](../entities/puppeteer.md)
- [selenium](../entities/selenium.md)


## Sources

- [https://github.com/context-dot-dev/blood-browser](https://github.com/context-dot-dev/blood-browser)
