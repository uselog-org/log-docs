---
description: >-
  How the planned Centralized Fee Collector gathers protocol fees and splits
  them 40/30/20/10 between stakers, burns, validators and grants.
icon: vault
---

# Centralized Fee Collector

{% hint style="warning" %}
**Status: Planned (V2 roadmap).** This module is not live on mainnet yet. Design details may change before launch; see the [Legal Disclaimer](../legal-disclaimer.md).
{% endhint %}

A core design principle of the LOG ecosystem is that **protocol value capture must never remain scattered across disconnected products**. Instead of letting DEX swap fees, launchpad fees, bridge tolls, and dApp template royalties sit fragmented in separate contracts, all modules route protocol revenue into one audited **Centralized Fee Collector**.

***

## 1. Revenue Sources Feeding the Collector

```mermaid
flowchart LR
    A["LOG Swap AMM<br/>20% of pool fees"] --> FC
    B["LOG Studio<br/>token deployments"] --> FC
    C["Market bonding curve<br/>trade & graduation"] --> FC
    D["Ready-made dApp<br/>subscription / fee"] --> FC
    E["ETH / BTC / IBC<br/>bridge routing fees"] --> FC
    FC(["Centralized Fee Collector<br/>EVM smart-contract vault"])
    classDef core fill:#1e3a8a,stroke:#5b8cff,color:#ffffff
    class FC core
```

1. **LOG Swap Protocol Share:** Protocol fee cut (`20%` of gross AMM trading fees once activated via governance / setter).
2. **LOG Studio Launch & Factory Fees:** Fixed micro-fees paid in `LOG` when creators deploy tokens or spin up pre-built Studio dApps.
3. **Market Bonding-Curve Trading & Graduation Fees:** `1%` trading fee during bonding-curve price discovery plus a flat graduation conversion fee upon AMM LP seeding.
4. **Cross-Chain Bridge Toll:** Minimal protocol routing fee collected on Ethereum (`ETH/ERC-20`), Bitcoin (`wBTC/BTC`), and relayer-assisted bridge flows.

***

## 2. Automated 40 / 30 / 20 / 10 Distribution Split

Collected fees (in `WLOG`, `USDC`, or converted basket assets) are distributed transparently according to the **40 / 30 / 20 / 10** split:

```mermaid
pie showData title Share of collected fees
    "xLOG stakers (real yield)" : 40
    "LOG buyback & burn" : 30
    "Validator & staking boost" : 20
    "Ecosystem grant treasury" : 10
```

| Allocation                      | Share   | Mechanism & Purpose                                                                                                                                                               |
| ------------------------------- | ------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **`xLOG` Stakers (Real Yield)** | **40%** | Distributed proportionally to long-term holders who escrow `LOG` into `xLOG`, rewarding committed governance participants with real protocol cashflow.                            |
| **`LOG` Buyback & Burn**        | **30%** | Programmatically swaps collected protocol stablecoins/fees for `LOG` on LOG Swap and sends purchased `LOG` to a verifiable burn address, creating continuous deflationary demand. |
| **Validator & Staking Boost**   | **20%** | Supplements PoS block rewards distributed to CometBFT validators and native `LOG` delegators, strengthening consensus security.                                                   |
| **Ecosystem Grant Treasury**    | **10%** | Funds developer grants (via `join.uselog.xyz/developers`), security audits, liquidity bootstrapping incentives, and community builders.                                           |

***

## 3. Why This Matters for Builders & Investors

* **Aligned Flywheel:** More Studio creators -> more Market volume -> more Swap trades & Bridge inflows -> higher `xLOG` yield + stronger `LOG` buyback-and-burn + larger validator & developer grant budgets.
* **No Extractive Mercenary Emissions:** Rewards come primarily from _real economic usage_ across four product verticals rather than endless inflationary token printing.
* **Transparent On-Chain Accounting:** Every fee sweep and distribution epoch emits indexed events visible on `https://scan.uselog.xyz`.
