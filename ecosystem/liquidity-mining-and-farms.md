---
description: >-
  How liquidity providers earn swap fees today and how planned V2 farming gauges
  and xLOG boosts will add rewards.
keywords:
  - liquidity mining
  - farming
  - LP rewards
  - yield
  - impermanent loss
icon: droplet
---

# Liquidity Mining & Farming

{% hint style="info" %}
**Status:** Core AMM pairs and LP tokens are **Live on Mainnet**. Incentivized Farming Pools, Reward Gauges, and Boosted Emissions are part of the **LOG Ecosystem V2 Roadmap**.
{% endhint %}

***

## How Liquidity & Yield Work on LOG Chain

Liquidity providers (LPs) on [LOG Swap](https://swap.uselog.xyz) supply equal-value pairs of tokens into constant-product AMM pools (`UniswapV2Pair`) and receive **UNI-V2 LP tokens** representing their pro-rata share of pool reserves.

### Current Yield Layer (Live on Mainnet)

Every swap executed on LOG Swap incurs a **0.30% swap fee** (`30 bps`) deducted directly from the input amount inside the pool contract, permanently increasing the reserve value (`k = x * y`) backing each LP token.

Currently active indexed LP pairs include:

| Pair          | Pair Contract (LP Token)                     | Status |
| ------------- | -------------------------------------------- | ------ |
| `MUZ / WLOG`  | `0xFAbd7005CB1A913Ca960f9e5A14137191Da1A806` | Live   |
| `USDC / WLOG` | `0xcb6aa912AEd3DDe3515f9A9b1d24F482d71b5D13` | Live   |

All LP tokens are automatically discovered by the LOG Asset Registry (`asset_type = 'lp_token'`) and surfaced alongside pool reserve values and USD valuations at [swap.uselog.xyz](https://swap.uselog.xyz).

```mermaid
flowchart LR
    subgraph LIVE["Live on mainnet"]
        LP["Liquidity provider"] -->|"deposits an equal-value pair"| POOL["UniswapV2Pair pool"]
        SW["Every swap pays 0.30%"] --> POOL
        POOL -->|"mints"| T["UNI-V2 LP token"]
    end
    subgraph V2["Planned V2 roadmap"]
        G["MasterChef / LiquidityGauge farm"]
        RW["Multi-reward emissions<br/>LOG / xLOG · sponsored tokens · fee-collector boosts"]
        XB["xLOG gauge voting<br/>and boosts up to 2.5x"]
    end
    T -->|"stake"| G
    G --> RW
    XB --> G
```

***

## V2 Farming Architecture (Planned)

To bootstrap deep, sticky liquidity for core ecosystem pairs (`USDC/WLOG`, `MUZ/WLOG`, bridged `ETH/WLOG`, `BTC/WLOG`) and graduated **LOG Market** tokens, LOG Chain V2 introduces non-custodial LP farming gauges inspired by proven high-capital-efficiency DeFi ecosystems.

### Farm Mechanics

1. **Stake LP Tokens:** Users deposit `UNI-V2` (or future concentrated-liquidity NFT) LP positions into audited `MasterChef` / `LiquidityGauge` contracts.
2. **Multi-Reward Emissions:** A single LP pool can distribute multiple reward streams simultaneously:
   * Base `LOG` / `xLOG` ecosystem incentives (from the **25% Liquidity & Studio Rewards** allocation).
   * Project-sponsored co-incentives (e.g., `MUZ` or newly launched Studio project tokens).
   * Fee-Collector real-yield boosts (`USDC` / `WLOG`).
3. **xLOG Multiplier Boosts:** Staking `xLOG` grants voting weight to direct weekly farm emissions toward specific liquidity pools (gauge voting) and boosts personal LP farming APRs up to **2.5x** depending on lock commitments.

### Farm Creation by Token Founders (Studio Integration)

When a token graduates from **LOG Market** or launches through **LOG Studio**, creators can optionally attach a pre-funded **Co-Incentive Farm**:

* Specify reward token, total emission budget, and duration (e.g., 30 / 60 / 90 days).
* Emission tokens are escrowed into an immutable vault with zero admin drain functions.
* Live APR, TVL, and daily USD rewards automatically propagate to the Central Market Data Service (`GET /api/market/*`) and LOG Swap UI.

***

## Liquidity Risk & Protection

| Risk                                        | Mitigation on LOG Chain                                                                                                                                                        |
| ------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Impermanent Loss (IL)**                   | Clearly documented in UI; balanced against trading fees + V2 farm emissions.                                                                                                   |
| **Fake / Low-Liquidity Price Manipulation** | The LOG Central Price Engine enforces minimum USD liquidity thresholds (`$100` soft floor / confidence scoring) and TWAP smoothing before publishing authoritative USD prices. |
| **Admin Rug / Token Drain**                 | Planned farming vaults use time-locked reward schedules where only depositors can withdraw staked LP principal.                                                                |
| **Fake LP Tokens**                          | All official pairs must originate from the verified `UniswapV2Factory` (`0x9a5979ECB335e8CDdA610ED13814D34926F2Ffa7`).                                                         |
