---
name: mistral
type: entity
category: tool
first_seen: 2026-12-30
last_updated: 2026-12-30
sources:
  - blog-detect-proxy-builds-with-mistral.md
---

# Mistral

## What it is

Mistral is a language model used by Eurobase to analyze application code and determine if it functions as a proxy. It helps in classifying container deployments as "proxy," "not proxy," or "unsure" by assessing who controls the destination of outbound connections.

## How it works

Mistral analyzes application code to identify if the client, rather than the operator, chooses the destination for outbound connections, a characteristic of proxy software. This analysis is performed in the background, without delaying the deployment process. The model is prompted with code excerpts, and its responses are verified against the source code. It is designed to never receive sensitive information like visitor IP addresses or traffic content.

The review process involves static checks for known proxy software before deployment. If these checks pass, the container is not delayed. For applications that are not immediately classified, Mistral performs a first review of the code. If the application is still flagged as a potential proxy or "unsure," a second review is conducted, which includes the code and any recorded traffic data, but still excludes sensitive visitor information.

## TWSC experience

Not yet tested by TWSC.

## Known limitations

The source document mentions several limitations:
- The test set used for evaluation was small and partially used to refine the prompt, meaning results on new code might vary. Three ambiguous cases were excluded from the test set.
- The reported "time to detection" is an estimate, based on proxies identified by the review system, and does not account for proxies that might have been missed.
- Code analysis alone is not always sufficient to definitively classify an application, necessitating separate checks on the application's runtime behavior.

## Related

- [proxy-server](../entities/proxy-server.md)
- [JavaScript Proxy tracing](../concepts/javascript-proxy-tracing.md)
- [Web Unblockers](../concepts/web-unblockers.md)


## Sources

- [https://eurobase.dev/blog/detect-proxy-builds-with-mistral](https://eurobase.dev/blog/detect-proxy-builds-with-mistral)
