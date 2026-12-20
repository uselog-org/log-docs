---
description: >-
  How to responsibly report vulnerabilities in LOG Chain: scope, severity levels
  and the private reporting process.
keywords:
  - report vulnerability
  - responsible disclosure
  - security
  - severity
  - bounty
icon: bug
---

# Bug Bounty & Responsible Disclosure

Security is foundational to **LOG Chain (`logchain-1` / `76401`)**, its Cosmos EVM consensus layer, verified DEX contracts, Central Asset & Market Data Service, and upcoming **LOG Studio**, **xLOG**, and **Bridge** modules.

We welcome security researchers, auditors, and white-hat developers to responsibly disclose potential vulnerabilities.

***

## Scope

{% columns %}
{% column %}
### In-Scope Systems

1. **Protocol & Node Software (`uselog-org/log-chain`):**
   * Consensus-breaking bugs, chain-halt vectors, double-spend / state-corruption issues, EVM/Cosmos state-transition discrepancies, gas metering bypasses, and `x/erc20` / IBC asset conversion bugs.
2. **Smart Contracts (Live Mainnet & Upcoming V2 Modules):**
   * Verified DEX Router / Factory (`0x670C9835D44cF26365406cE0E3667984e9e4ed3F`, `0x9a5979ECB335e8CDdA610ED13814D34926F2Ffa7`), `WLOG`, and upcoming Token Studio / Bonding Curve / Fee Collector / Farming / Bridge contracts.
3. **Public Infrastructure & Market Data APIs:**
   * Severe authentication bypasses, stored XSS in asset/NFT metadata ingestion, SVG sanitization escapes, or arbitrary oracle manipulation in `swap.uselog.xyz/api/*`.
{% endcolumn %}

{% column %}
### Out-of-Scope

* Volumetric DDoS / flooding attacks against public RPC or frontend endpoints.
* Social engineering, phishing, or third-party infrastructure outside `uselog.xyz`.
* Findings requiring already-compromised validator private keys or admin credentials.
* Theoretical issues in unverified third-party tokens deployed by external users.
{% endcolumn %}
{% endcolumns %}

***

## Severity Classification

| Severity                | Examples                                                                                                                                   |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| **Critical**            | Direct theft of user/LP funds, unauthorized minting of native `LOG` or `IBC USDC`, network-wide chain halt, private-key/signing compromise |
| **High**                | Temporary freezing of user funds, bypassing verification or metadata overwrite protection, significant oracle price manipulation           |
| **Medium**              | Griefing vectors, broken invariant without direct fund loss, non-trivial API/RPC denial-of-service                                         |
| **Low / Informational** | Best-practice improvements, edge-case UI inaccuracies, non-exploitable informational disclosures                                           |

***

## How to Report Responsibly

{% hint style="danger" %}
Please **do not** disclose unpatched vulnerabilities publicly on GitHub Issues, Discord, Telegram, or X/Twitter, and **never** test exploits against Mainnet funds belonging to users.
{% endhint %}

{% stepper %}
{% step %}
### Reproduce safely

Reproduce locally or against an isolated devnet whenever possible.
{% endstep %}

{% step %}
### Prepare a concise report

Include:

* Affected component / contract / endpoint.
* Step-by-step reproduction or minimal Proof-of-Concept (PoC).
* Impact assessment and suggested remediation.
{% endstep %}

{% step %}
### Submit privately

Submit privately via **GitHub Security Advisories** on the relevant repository under [https://github.com/uselog-org](https://github.com/uselog-org) or contact the core engineering team directly via [join.uselog.xyz/developers](https://join.uselog.xyz/developers) (indicate **"SECURITY DISCLOSURE"**).
{% endstep %}
{% endstepper %}

Responsible disclosures verified as valid and previously unknown are prioritized immediately for remediation and eligible for ecosystem security recognition and bounty rewards calibrated to severity and impact.

```mermaid
flowchart LR
    A["Find a potential vulnerability"] --> B["Reproduce locally or on an isolated devnet<br/>never test on user funds"]
    B --> C["Prepare the report<br/>component · PoC · impact · suggested fix"]
    C --> D["Submit privately<br/>GitHub Security Advisory or join.uselog.xyz/developers"]
    D --> E["Verified as valid and previously unknown<br/>prioritized for remediation"]
    E --> F["Security recognition and bounty<br/>calibrated to severity"]
```
