---
description: >-
  Planned ready-made dApp templates in LOG Studio: LP kits, farms, staking,
  vesting, NFT drops and DAO multisigs.
icon: cubes
---

# Ready-Made dApp Studio Hub

{% hint style="warning" %}
**Status: Planned (V2 roadmap).** These templates are not live on mainnet yet. Design details may change before launch; see the [Legal Disclaimer](../legal-disclaimer.md).
{% endhint %}

Beyond token minting, **LOG Studio** aims to become a modular **dApp deployment studio**—giving founders, DAOs, creators, and hackathon teams audited smart-contract templates paired with customizable frontend kits.

***

## 1. Planned Pre-Built dApp Modules

Developers and non-technical teams can configure parameters through a visual wizard, deploy verified contracts to EVM `76401`, and automatically register UI endpoints inside the LOG ecosystem:

| Template Module                   | What It Deploys                                                                             | Key Integrations                                       |
| --------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------ |
| **Token + Instant LP Kit**        | Fixed-supply ERC-20 + `LOG Swap` pool creation                                              | `UniswapV2Router02`, Central Asset Registry            |
| **Liquidity Farming Vault**       | Single-pair or multi-pair LP staking rewards (`MasterChef`-style / time-weighted emissions) | `UNI-V2` LP tokens, `swap.uselog.xyz/pools`            |
| **Single-Asset Staking & Escrow** | Flexible or time-locked token staking with real-yield reward distribution                   | `xLOG`-inspired escrow vesting curve                   |
| **Vesting & Token Lockers**       | Linear cliff + stream schedules for team, investor, and grant tranches                      | On-chain verifiable locks visible on `scan.uselog.xyz` |
| **NFT Collection & Mint Hub**     | ERC-721 / ERC-1155 collections with allowlists and IPFS/LOG Media Store pinning             | Central NFT Indexer (`/api/assets/nfts`)               |
| **DAO & Treasury Multisig**       | Safe-compatible multisig governance and proposal execution                                  | `scan.uselog.xyz` + Cosmos gov                         |

```mermaid
flowchart LR
    subgraph T["Planned template modules"]
        T1["Token + instant LP kit"]
        T2["Liquidity farming vault"]
        T3["Single-asset staking & escrow"]
        T4["Vesting & token lockers"]
        T5["NFT collection & mint hub"]
        T6["DAO & treasury multisig"]
    end
    T --> W["Visual wizard<br/>configure parameters"]
    W --> D["Deploy verified contracts<br/>EVM 76401"]
    D --> U["Register UI endpoints<br/>in the LOG ecosystem"]
    D --> RG["Central Asset Registry<br/>& wss price feed"]
```

***

## 2. Builder Benefits & Developer Grants

* **Write Once, Reach Two Ecosystems:** Every Studio dApp runs natively on Solidity (`76401`) while accepting bridged Cosmos IBC assets (`USDC`, etc.) and Ethereum/Bitcoin bridged liquidity.
* **Zero Oracle Boilerplate:** Frontends generated via Studio connect automatically to `wss://swap.uselog.xyz/ws/prices` and `/api/assets/tokens` for real-time USD valuations and logos.
* **Direct Grant Pipeline:** Teams deploying novel templates or flagship consumer dApps inside LOG Studio can apply for builder grants at **`https://join.uselog.xyz/developers`**.

<a href="https://join.uselog.xyz/developers" class="button primary" data-icon="rocket">Apply for a builder grant</a>
