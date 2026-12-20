---
name: chicane
type: entity
category: tool
first_seen: 2026-12-20
last_updated: 2026-12-20
sources:
  - manifold-security-chicane.md
---

# Chicane

## What it is

Chicane is an open-source deception reverse proxy designed to divert AI attack agents and automated scanners. It redirects these malicious actors to decoy files, fake credentials, and simulated write operations, while allowing legitimate users to access the application without interruption.

## How it works

Chicane functions by intercepting incoming requests and applying a set of defined policies. For requests that match decoy patterns, such as probing for sensitive files like `.env` or attempting to access fake API endpoints, Chicane serves synthetic responses. These responses are crafted to appear legitimate, providing the attacker with seemingly valuable information or successful transaction confirmations, without ever reaching the actual application.

For requests that appear to be write operations from flagged sessions or lack proper rendering proof, Chicane simulates the write operation in memory, returning a confirmation to the client while leaving the application's data untouched. This approach aims to waste the attacker's resources, gather intelligence on their methods, and prevent actual data compromise or modification.

## TWSC experience

Not yet tested by TWSC.

## Known limitations

Chicane is an additional layer of security and not a complete replacement for other security measures. Attackers who exclusively use legitimate application paths may not interact with any decoys. Sophisticated agents might recognize synthetic responses. There is also a risk that poorly placed decoys could inadvertently affect legitimate clients, emphasizing the need to deploy traps only on paths that real users do not access. Interacting with a decoy does not definitively prove that a client is an AI agent.

## Related

- [envoy](../entities/envoy.md)


## Sources

- [https://github.com/manifold-security/chicane](https://github.com/manifold-security/chicane)
