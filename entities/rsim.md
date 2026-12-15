---
name: rsim
type: entity
category: tool
first_seen: 2026-12-15
last_updated: 2026-12-15
sources:
  - runtypelabs-rsim.md
---

# rsim

## What it is

rsim is a command-line interface (CLI) tool designed for context-window testing and simulation of AI agents. It allows users to capture, replay, and analyze interactions with Large Language Model (LLM) providers, facilitating the testing of changes to agent prompts, tool definitions, skills, guardrails, memory blocks, and model choices.

## How it works

rsim functions by acting as a Man-in-the-Middle (MITM) proxy, intercepting and managing interactions between an AI agent and LLM providers like OpenAI and Anthropic. It can record live traffic, import historical traces from sources such as OpenTelemetry (OTLP) or Runtype JSON, or fake these interactions to simulate agent behavior. This enables users to replay past conversations or test new configurations against saved agent states.

The tool offers various commands for different testing and analysis needs. These include running simulations based on defined specifications, comparing different simulation runs, re-scoring saved runs with updated checks, and forking existing simulations to test modifications. rsim also provides capabilities for diagnosing token usage, analyzing prompt caching, and verifying tool guard rules. Output formats are designed for integration into CI pipelines and analysis, including plain JSON, JSONL, and HTML reports.

## TWSC experience

Not yet tested by TWSC.
## Related

The source material mentions interacting with LLM providers and simulating agent behavior. While no specific wiki pages are directly referenced in the provided text, the general functionality of capturing and replaying network traffic and simulating agent interactions could potentially relate to concepts like [proxy-fundamentals](../concepts/proxy-fundamentals.md) or tools used for network interception. However, without explicit mentions, no direct links can be made from the provided text.


## Sources

- [https://github.com/runtypelabs/rsim](https://github.com/runtypelabs/rsim)
