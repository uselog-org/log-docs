---
keywords:
  - report vulnerability
  - responsible disclosure
  - security
  - severity
  - bounty
description: >-
  How to responsibly report vulnerabilities in LOG Chain: scope, severity levels
  and the private reporting process.
icon: bug
---

# Bug Bounty

We welcome reports from security researchers, auditors and white-hat developers. This covers LOG Chain (`logchain-1` / `76401`), the Cosmos EVM consensus layer, the verified DEX contracts, the asset and market data service, and the planned LOG Studio, xLOG and bridge modules.

## In scope

**(1) Protocol and node software (`uselog-org/log-chain`)**

Bugs that break consensus or halt the chain, double spends and state corruption, differences between EVM and Cosmos state transitions, gas metering bypasses, and `x/erc20` or IBC conversion bugs.

**(2) Smart contracts (live and planned V2)**

The DEX router and factory (`0x670C9835D44cF26365406cE0E3667984e9e4ed3F`, `0x9a5979ECB335e8CDdA610ED13814D34926F2Ffa7`), `WLOG`, and the planned Studio, bonding curve, Fee Collector, farming and bridge contracts.

**(3) Public infrastructure and market data APIs**

Severe authentication bypasses, stored XSS in asset or NFT metadata, SVG sanitization escapes, and oracle manipulation in `swap.uselog.xyz/api/*`.

## Out of scope

* Volumetric DDoS or flooding of public RPC or frontend endpoints.
* Social engineering, phishing, and third-party infrastructure outside `uselog.xyz`.
* Findings that need already-compromised validator keys or admin credentials.
* Theoretical issues in unverified tokens deployed by other users.

## Severity

| Severity            | Examples                                                                                                                             |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| Critical            | Direct theft of user or LP funds, unauthorized minting of native `LOG` or `IBC USDC`, a network-wide halt, key or signing compromise |
| High                | Temporary freezing of user funds, bypassing verification or metadata protection, large oracle price manipulation                     |
| Medium              | Griefing, a broken invariant without direct fund loss, non-trivial API or RPC denial of service                                      |
| Low / Informational | Best-practice improvements, edge-case UI errors, informational findings that cannot be exploited                                     |

## How to report

Do not disclose an unpatched vulnerability in public (GitHub Issues, Discord, Telegram or X), and never test exploits on mainnet funds that belong to users.

1. Reproduce the issue locally or on an isolated devnet if you can.
2. Write a short report with the affected component, contract or endpoint, step-by-step reproduction or a minimal proof of concept, the impact, and a suggested fix.
3. Send it privately through GitHub Security Advisories on the relevant repository under [github.com/uselog-org](https://github.com/uselog-org), or contact the core team through [join.uselog.xyz/developers](https://join.uselog.xyz/developers) and write "SECURITY DISCLOSURE".

Valid, previously unknown reports are fixed first and are eligible for security recognition and bounty rewards based on severity and impact.
