---
name: exit-signs
type: entity
category: tool
first_seen: 2026-12-08
last_updated: 2026-12-08
sources:
  - abs-261207426.md
---

# Exit Signs

## What it is

"Exit Signs" is a research paper that investigates the backhaul infrastructure of user-installed residential proxies (RESIP). It aims to provide network operators with practical signals to detect these proxies, which are often used for malicious activities such as ad fraud, credential stuffing, and large-scale scraping.

## How it works

The study involved reverse-engineering the exit software from 17 different RESIP providers to understand how these exits connect to the backhaul infrastructure. The researchers observed various strategies employed by providers, including assigning backhaul servers on request, authenticating clients before assignment, and segmenting backhaul by region. By mimicking RESIP client behavior, the researchers were able to enumerate backhaul servers and analyze provider-specific X.509 certificates.

Over an eight-month period, the research identified 3,900 unique backhaul IP addresses. This data was used to construct a dynamic list for detecting RESIP exits from network flow data. The study found that approximately 80% of institutional customers in a large National Research and Education Network (NREN) had RESIP exits, with traffic patterns suggesting these exits were primarily on personal devices on campuses.

## TWSC experience

Not yet tested by TWSC.

## Known limitations

The paper notes that some exits were found to be bundled with third-party software or spread through synchronized browser profiles, indicating that the "user-installed" aspect of RESIP software may not always involve explicit user knowledge or consent.

## Related

- [residential-proxy](../entities/residential-proxy.md)
- [residential-proxy-networks](../entities/residential-proxy-networks.md)
- [residential-proxy-services](../entities/residential-proxy-services.md)


## Sources

- [https://arxiv.org/abs/2612.07426](https://arxiv.org/abs/2612.07426)
