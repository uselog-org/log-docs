---
description: >-
  Target token allocation, vesting schedules and the fee flywheel that ties
  usage to burns, staking yield and grants.
keywords:
  - allocation
  - vesting
  - cliff
  - team tokens
  - tokenomics
icon: chart-pie
---

# Supply Allocation, Vesting & Flywheel

LOG Chain adopts a **Community-First Tokenomics Model** designed to maximize long-term decentralization, validator security, developer adoption, and sustainable real-yield value capture rather than short-term insider extraction.

***

## Target Ecosystem Allocation Breakdown

| Allocation Category                         | Share   | Primary Purpose                                                                    | Unlock & Vesting Policy                                             |
| ------------------------------------------- | ------- | ---------------------------------------------------------------------------------- | ------------------------------------------------------------------- |
| **Ecosystem, Builder & Studio Grants**      | **35%** | Developer bounties, LOG Studio template incentives, hackathon grants, integrations | Milestone-gated treasury releases governed transparently            |
| **Liquidity & Studio Market Rewards**       | **25%** | DEX LP farming gauges, bonding-curve graduation boosts, `xLOG` incentives          | Algorithmic multi-year emissions subject to gauge caps              |
| **Proof-of-Stake Validator & Staking Pool** | **20%** | Consensus block rewards, validator bootstrap delegations, security incentives      | Continuous epoch/block issuance under `x/mint` & `x/staking`        |
| **Core Contributors & Team**                | **12%** | Protocol engineering, security audits, infrastructure operations                   | **12-month cliff + 36-month linear monthly vesting (4-year total)** |
| **Treasury & Strategic Backers**            | **8%**  | Institutional liquidity, exchange/oracle listings, strategic ecosystem partners    | **6–12 month cliff + 24–36 month linear vesting**                   |

```mermaid
pie showData title Allocation split (100% total)
    "Ecosystem, builder & studio grants" : 35
    "Liquidity & studio market rewards" : 25
    "Staking & validator incentives" : 20
    "Core team (4-year vest)" : 12
    "Treasury & strategic investors" : 8
```

***

## Centralized Fee Collector Flywheel

Instead of letting swap fees, token-launch fees, and bridge tolls leak away or remain fragmented, LOG Chain routes protocol-level fees through a single **Centralized Fee Collector** module/contract:

| Revenue Stream                                                   | Fee Collector Split | Recipient / Action                                                  |
| ---------------------------------------------------------------- | ------------------- | ------------------------------------------------------------------- |
| **Swap Protocol Fee + Studio Deploy + Market Bonding + Bridges** | **40%**             | **`xLOG` Stakers** (Real Yield distributed pro-rata)                |
|                                                                  | **30%**             | **`LOG` Buyback & Burn** (Deflationary market buy + permanent burn) |
|                                                                  | **20%**             | **Validator & Staking Boost** (Supplements PoS staking APY)         |
|                                                                  | **10%**             | **Ecosystem & Builder Grant Treasury** (Self-funding R\&D & growth) |

### Why This Creates a Self-Reinforcing Flywheel

1. **Builders Launch via LOG Studio:** Creators deploy tokens, bonding curves, and ready-made dApps in minutes without upfront smart-contract engineering overhead.
2. **Activity Concentrates on LOG Market & LOG Swap:** Every bonding-curve trade, LP graduation, swap, and bridge inflow pays deterministic protocol fees into the **Centralized Fee Collector**.
3. **Value Accrues Directly to Stakeholders:**
   * **30% Burn** reduces circulating `LOG` supply as network volume grows.
   * **40% Real Yield** increases demand to lock `LOG` into `xLOG`, further reducing liquid circulating supply.
   * **20% Validator Boost** deepens PoS security and attracts top institutional validators.
   * **10% Self-Funding Grants** attracts the next cohort of builders, restarting the loop.

```mermaid
flowchart LR
    A["1. Builders launch via LOG Studio"] --> B["2. Activity on LOG Market & LOG Swap"] --> C["Protocol fees into the<br/>Centralized Fee Collector"]
    C --> D1["30% burn<br/>less circulating LOG"]
    C --> D2["40% real yield<br/>more LOG locked as xLOG"]
    C --> D3["20% validator boost<br/>stronger PoS security"]
    C --> D4["10% grants<br/>next cohort of builders"]
    D4 --> A
```

***

## Emission Controls & Inflation Discipline

* **Dual Protection Against Hyperinflation:** Planned LP mining rewards distribute largely in escrowed **`xLOG`** rather than purely unlocked `LOG`, forcing short-term sellers to accept a vesting penalty (forfeiting up to 50% back to the burn/treasury sink) while rewarding committed participants at 1:1.
* **Market-Driven Sustainability Target:** As ecosystem fee volume scales across Swap, Studio, Market, and Bridges, protocol fee shares (`40% xLOG + 30% burn + 20% PoS boost`) gradually offset reliance on base inflation.
* **Transparent On-Chain Supply Tracking:** All circulating, staked, escrowed (`xLOG`), and burned balances are observable in real time via Cosmos REST (`/cosmos/bank/v1beta1/supply`), Blockscout (`scan.uselog.xyz`), and the LOG Asset API (`GET /api/assets/native`).
