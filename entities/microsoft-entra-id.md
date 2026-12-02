---
name: microsoft-entra-id
type: entity
category: anti-bot
first_seen: 2026-12-02
last_updated: 2026-12-02
sources:
  - news-microsoft-microsoft-entra-id-gets-mfa-anti-bot-checks-to-block-automated-fr.md
---

# Microsoft Entra ID

## What it is

Microsoft Entra ID is Microsoft's identity and access management service that is implementing new defenses against automated fraud. It is used by Microsoft 365 customers for multifactor authentication (MFA).

## How it works

Microsoft Entra ID is rolling out risk-based CAPTCHA verification for SMS and voice MFA to prevent automated fraud. Users who employ these methods may be prompted to complete an anti-bot verification step before a verification code is sent or a call is initiated. This measure is triggered for MFA attempts flagged as potential automated fraud.

Restrictive firewalls, proxies, or web filtering settings may interfere with the completion of these verification challenges. To ensure proper functionality, administrators need to allow outbound HTTPS traffic on TCP port 443 to specific `arkoselabs.com` endpoints.

## TWSC experience

Not yet tested by TWSC.

## Known limitations

Restrictive firewalls, proxies, or web filtering settings may prevent SMS or voice MFA if the verification experience cannot load.

## Related

- [reCAPTCHA](../entities/recaptcha.md)


## Sources

- [https://www.bleepingcomputer.com/news/microsoft/microsoft-entra-id-gets-mfa-anti-bot-checks-to-block-automated-fraud/](https://www.bleepingcomputer.com/news/microsoft/microsoft-entra-id-gets-mfa-anti-bot-checks-to-block-automated-fraud/)
