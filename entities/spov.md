---
name: spov
type: entity
category: tool
first_seen: 2026-11-29
last_updated: 2026-11-29
sources:
  - jimutt-spov.md
---

# spov

## What it is

spov is a tool designed to run OpenCode agents within disposable, remote Modal sandboxes. It connects your terminal to these agents, allowing their work to be brought back to your local checkout.

## How it works

spov initiates an OpenCode agent in a fresh Modal sandbox, configured with only the specified repositories. It establishes a connection between your terminal and the agent. Upon completion, the agent's work is transferred back to your local code repository. Alternatively, you can assign a task to the agent, and it will work autonomously until a pull request is opened or a report is generated.

The tool ensures that your credentials, such as Git tokens and model API keys, are kept separate from the agent. A proxy handles these credentials, applying them only to the relevant requests, while the agent receives placeholders. Each sandbox is temporary and is terminated once its use is complete, idled out when not in use, or has a set time limit.

## TWSC experience

Not yet tested by TWSC.

## Known limitations

spov currently supports OpenCode 2 and requires OpenCode 2 on the user's machine for the terminal UI. Plugins written exclusively for OpenCode 1 are not supported. The project is described as being in its early stages, with potential for interface changes between releases.

## Related

- [playwright](../entities/playwright.md)
- [puppeteer](../entities/puppeteer.md)
- [scrapy](../entities/scrapy.md)


## Sources

- [https://github.com/jimutt/spov/](https://github.com/jimutt/spov/)
