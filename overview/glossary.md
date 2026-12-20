---
description: >-
  Plain-language definitions of LOG Chain terms such as alog, WLOG, xLOG, IBC,
  bonding curve and price confidence.
keywords:
  - alog
  - xLOG
  - WLOG
  - bonding curve
  - price confidence
icon: book-bookmark
---

# Glossary

```mermaid
flowchart LR
    LOG["LOG (native)<br/>1 LOG = 10^18 alog"] <-->|"1:1 wrap"| WLOG["WLOG"]
    WLOG --> AMM["AMM pool<br/>x * y = k"]
    AMM -->|"mints"| LP["LP token (UNI-V2)"]
    BC["Bonding curve"] -->|"graduates into"| AMM
    LOG -->|"locked into"| X["xLOG (planned)"]
    FC["Centralized Fee Collector (planned)"] -->|"40% real yield"| X
    PE["USD Price Engine"] -->|"emits"| C["Price Confidence<br/>high · medium · low · unavailable"]
```

* **AMM (Automated Market Maker):** Smart-contract liquidity pools (`x * y = k` constant-product model) enabling continuous, permissionless token swaps without traditional order books.
* **`alog` (Atto-LOG):** The smallest indivisible denomination of `LOG` (`1 LOG = 10^18 alog`), used internally by Cosmos modules and EVM wei accounting.
* **Band / Bonding Curve:** An automated pricing function inside LOG Market where token price rises programmatically along a mathematical curve as supply is purchased, graduating into an AMM pool once a liquidity threshold is reached.
* **Central Asset Registry:** LOG Chain's canonical asset database at `swap.uselog.xyz/api/assets`, unifying ERC-20s, native `LOG`, wrapped assets, IBC vouchers, LP tokens, and NFTs.
* **Centralized Fee Collector:** Planned treasury/router module aggregating protocol fees across LOG Swap, LOG Studio, Bridges, and Farming into transparent programmatic splits (`xLOG` yield, `LOG` buyback & burn, validator boost, grant treasury).
* **CometBFT:** The Byzantine Fault Tolerant (BFT) consensus engine powering `logchain-1` with fast single-slot finality.
* **Cosmos EVM:** The execution layer enabling Ethereum transactions (`0x...`), EIP-1559 gas fees, and Solidity smart contracts on top of Cosmos SDK state.
* **IBC (Inter-Blockchain Communication):** Trust-minimized protocol enabling native token and message transfers between LOG Chain and external Cosmos appchains.
* **LP Token (`UNI-V2`):** Fungible ERC-20 receipt token minted to liquidity providers representing proportional ownership of an AMM pool's reserves and accrued `0.30%` swap fees.
* **Price Confidence:** Metadata flag (`high`, `medium`, `low`, `unavailable`) emitted by LOG Chain's USD Price Engine reflecting underlying liquidity depth and external oracle agreement.
* **Slippage Tolerance:** Maximum acceptable price deviation between quote preview and on-chain execution (`0.1%`, `0.5%`, `1.0%`, or custom).
* **`WLOG` (Wrapped LOG):** ERC-20 representation of native `LOG` (`0xDEA58ba8D4C6DDdf2795c75aCA45Cf97Df953584`) required for standardized smart-contract composability.
* **`xLOG`:** Planned non-transferable escrowed governance and real-yield token minted by locking `LOG`, modeled on Sui DeFi's `xCETUS` escrow mechanics.
