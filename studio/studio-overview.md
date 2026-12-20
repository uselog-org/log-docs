---
description: >-
  LOG Studio and LOG Market take a token from idea to bonding-curve launch to a
  live LOG Swap pool. Planned for V2.
icon: wand-magic-sparkles
---

# LOG Studio & Market Overview

{% hint style="warning" %}
**Status: Planned (V2 roadmap).** LOG Studio and LOG Market are not live on mainnet yet. Design details may change before launch; see the [Legal Disclaimer](../legal-disclaimer.md).
{% endhint %}

**LOG Studio & Market** transforms LOG Chain from a passive smart-contract ledger into a complete **creator and builder launch factory**. Modeled on the speed of modern consumer launchpads (like Solana token markets) and combined with Sui-grade DeFi UX and EVM composability, Studio + Market connects creation, price discovery, DEX liquidity, and application templates in a single pipeline.

***

## 1. Two Connected Surfaces

| Surface        | Role                                                                                                                                                                                                                       | Target Users                                   |
| -------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------- |
| **LOG Studio** | Creation & deployment workbench: Mint ERC-20 tokens, configure metadata + logos in the Central Registry, or deploy ready-made decentralized applications (Staking pools, Farms, Vaults, NFT drops).                        | Founders, Developers, Creators, Communities    |
| **LOG Market** | Public discovery & fair-launch bonding-curve marketplace where anyone can discover newly launched coins, trade early along deterministic bonding curves, and track live progress toward automatic **LOG Swap graduation**. | Traders, Early Supporters, Liquidity Providers |

***

## 2. End-to-End Lifecycle: Idea -> Market -> Live DEX

```mermaid
flowchart LR
    S["1. LOG Studio<br/>Deploy token, upload logo & URL to the Asset API"] --> M["2. LOG Market<br/>Fair-launch bonding curve<br/>(zero rug-pull)"] --> D["3. LOG Swap DEX<br/>Graduation threshold hit:<br/>auto-seed LP, burn / lock initial LP"]
    S --> R["Central Asset Registry & Blockscout<br/>instant verified metadata & chart"]
    D --> R
    classDef planned fill:#92400e,stroke:#fbbf24,color:#ffffff
    classDef live fill:#0f766e,stroke:#2dd4bf,color:#ffffff
    class S,M planned
    class D,R live
```

Amber steps are on the V2 roadmap. Green steps are live on mainnet.

### Why Traditional Launches Fail vs. LOG Studio

* **Zero Hardcoded Icons or Broken Metadata:** When a creator deploys a token in LOG Studio, metadata (name, symbol, description, X/Telegram/Discord links, and verified logo artwork) registers straight into `swap.uselog.xyz/api/assets`, ensuring immediate display across LOG Swap charts and Blockscout.
* **Standardized Security:** Tokens deployed via the Studio Factory have immutable total supplies, zero hidden mint backdoors, and verifiable source code templates pre-matched on `scan.uselog.xyz`.
* **Two Launch Modes Supported:**
  1. **Bonding Curve Launch (`LOG Market`):** Fair-launch curve requiring zero upfront LP capital; graduates automatically into a permanent `LOG Swap` pool once target reserves accumulate.
  2. **Instant Fixed-LP Launch (`Direct to Pool`):** Founders with existing capital (`LOG` or `USDC`) can mint an ERC-20 and initialize a live `UniswapV2` pool inside a single guided transaction sequence.
