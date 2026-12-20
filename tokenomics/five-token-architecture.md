---
description: >-
  The five ecosystem tokens, LOG, WLOG, xLOG, MUZ and LUSD, what each does and
  which are live or planned.
icon: coins
---

# Five-Token Ecosystem Architecture

LOG Chain employs a **Dual-Role + Utility Suite** token model inspired by proven Cosmos PoS chains and high-efficiency DeFi ecosystems (such as Sui/Cetus `xCETUS` escrowed governance). Rather than overloading a single volatile asset with conflicting responsibilities (gas, staking, governance, AMM wrapping, launch pairing, and unit-of-account pricing), responsibilities are cleanly separated across five complementary assets.

***

## Ecosystem Asset Matrix

| Token                       | Role                              | Standard / Layer                 | Contract / Denom Status                                 | Primary Utility                                                                                     |
| --------------------------- | --------------------------------- | -------------------------------- | ------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| **`LOG`**                   | Native Gas & PoS Staking          | Native (`alog`, 18 dec)          | **Live on Mainnet**                                     | Transaction gas fees, validator staking, Cosmos governance, security                                |
| **`WLOG`**                  | Wrapped Native Gas Token          | ERC-20 (`WLOG`, 18 dec)          | **Live** (`0xDEA58ba8D4C6DDdf2795c75aCA45Cf97Df953584`) | Base liquidity routing pair on LOG Swap, bonding curve settlement, DeFi composability               |
| **`xLOG`**                  | Escrowed Fee-Share & Governance   | Non-transferable / Vested ERC-20 | **Planned (V2)**                                        | Protocol real-yield fee share (`40%`), LP farm boost multiplier, gauge voting, Studio fee discounts |
| **`MUZ`**                   | Core Verified Ecosystem Token     | ERC-20 (`MUZ`, 18 dec)           | **Live** (`0x0a55f6B96458c9e53EE1f32b2170A75814b35bcC`) | Flagship ecosystem community & launch pairing asset, creator/partner incentive medium               |
| **`LUSD` / Studio Utility** | Protocol Settlement & Launch Unit | Collateralized / Studio Receipt  | **Planned (V2–V3)**                                     | USD-denominated launch collateral, stable AMM base pairing alongside IBC `USDC`, Studio fee credit  |

***

## Deep Dive: Each Token in Detail

### 1. `LOG` — Native Settlement, Gas & Security Asset (Live)

`LOG` (`alog`, `1 LOG = 10^18 alog`) is the foundational Layer-1 asset of `logchain-1` / EVM Chain `76401`:

* **Gas Fee Asset:** Every EVM transaction, smart contract deployment, Cosmos transfer, and IBC packet settles gas in `LOG`.
* **Proof-of-Stake Security:** Bonded with validators in `x/staking` to elect block producers and protect CometBFT consensus.
* **Deflationary Sink:** Under the V2 **Centralized Fee Collector**, **30% of all protocol revenue** (from LOG Swap, LOG Studio, Market graduations, and Bridges) systematically buys back `LOG` from open liquidity pools and permanently burns it.

### 2. `WLOG` — Canonical Wrapped LOG (Live)

Because native `LOG` lives at the protocol balance layer (`bank` module) while AMM pairs (`UniswapV2Pair`) operate strictly on ERC-20 interfaces, `WLOG` (`0xDEA58ba8D4C6DDdf2795c75aCA45Cf97Df953584`) provides standard `deposit()` / `withdraw()` 1:1 wrapping:

* Serves as the default routing quote currency across [LOG Swap](https://swap.uselog.xyz) (`USDC/WLOG`, `MUZ/WLOG`, and future Studio pairs).
* Registered as `asset_type = 'wrapped'` inside the central Asset Registry so downstream UIs transparently display unified `LOG`/`WLOG` balances and swap flows.

### 3. `xLOG` — Escrowed Governance, Gauge Voting & Real Yield (Planned V2)

Modeled directly after Battle-Tested Escrowed Tokenomics (`xCETUS` / `ve` architectures), `xLOG` aligns long-term builders and liquidity providers with protocol growth without forcing mercenaries to farm-and-dump:

* **How Users Acquire `xLOG`:**
  * Converting liquid `LOG` 1:1 into `xLOG` (instant conversion).
  * Earning farming, Studio creator, or builder incentives directly as `xLOG`.
* **Benefits of Staking `xLOG`:**
  * **40% Real-Yield Revenue Share:** Pro-rata claims on the Centralized Fee Collector's weekly `xLOG` fee-share stream (paid in `WLOG` / `USDC`, never purely inflationary dilution).
  * **Liquidity Gauge Voting:** Direct weekly `LOG` farming emissions toward specific LP pairs.
  * **LP Farm Multiplier (up to 2.5x):** Higher `xLOG` stake unlocks boosted APYs on `MasterChef` / `LiquidityGauge` pools.
  * **LOG Studio Perks:** Reduced deployment/graduation fees and priority featured placement on LOG Market.
* **Vesting Redemption (`xLOG -> LOG`):**
  * **Short Redeem (e.g., 15 days):** `1 xLOG -> 0.50 LOG` (remaining 50% forfeited/burned, protecting spot `LOG` supply).
  * **Full Maturity Redeem (e.g., 180 days):** `1 xLOG -> 1.00 LOG` linearly unlocked at 100% parity.

### 4. `MUZ` — Core Ecosystem & Launch Catalyst Token (Live)

`MUZ` (`0x0a55f6B96458c9e53EE1f32b2170A75814b35bcC`) is one of LOG Chain's flagship verified ecosystem ERC-20 assets, trading live on the `MUZ/WLOG` pool (`0xFAbd7005CB1A913Ca960f9e5A14137191Da1A806`) and verified on [scan.uselog.xyz](https://scan.uselog.xyz):

* Demonstrates end-to-end verification, Market Data price derivation (`MUZ/WLOG * WLOG/USD`), and Explorer valuation.
* Designed to function as a flagship ecosystem utility, co-incentive farming reward, and community participation token across LOG Studio creator cohorts and ecosystem campaigns.

### 5. `LUSD` & Studio Utility Layer (Planned V2–V3)

While **IBC `USDC`** (`0xdC283faA69626Bd371C18cCD0f60f1714b1790b8`) serves as LOG Chain's live external bridged stablecoin, V2–V3 introduces an ecosystem-native settlement/receipt layer:

* **Studio Fee Credits / Bonding Receipt Tokens:** Represent intermediate bonding-curve reserves and gas/launch credits inside **LOG Studio & LOG Market** so dApp creators can deploy and test templates frictionlessly.
* **Ecosystem Stable Utility (`LUSD`):** Planned over-collateralized or multi-stable-backed accounting unit (`USDC` + `LOG`/`ETH` vault collateral) enabling deterministic USD pricing inside dApp templates, creator grants, and cross-protocol treasury accounting.

***

## How the Five Assets Interlock

```mermaid
flowchart TB
    LOG["LOG<br/>native gas & staking"]:::live <-->|"1:1 wrap / unwrap"| WLOG["WLOG<br/>primary DEX & bonding quote asset"]:::live
    LOG -->|"1:1 convert, 15-180 day redeem"| X["xLOG<br/>escrowed governance & yield"]:::planned
    F["Protocol swap, Studio & bridge fees"] --> FC["Centralized Fee Collector"]:::planned
    FC -->|"40% real yield"| X
    FC -->|"30% buyback & burn"| LOG
    FC -->|"20% validator / staking boost"| V["Validators & stakers"]
    FC -->|"10% ecosystem & MUZ / Studio grants"| GR["Grants"]
    X --> GV["Gauge voting & LP boosts"]
    classDef live fill:#0f766e,stroke:#2dd4bf,color:#ffffff
    classDef planned fill:#92400e,stroke:#fbbf24,color:#ffffff
```
