---
description: >-
  LOG Swap is the DEX on LOG Chain: token swaps, Pro charts, liquidity pools and
  analytics, live on mainnet.
icon: chart-line
---

# LOG Swap Overview

**LOG Swap** (`https://swap.uselog.xyz`) is the flagship decentralized exchange, automated market maker (AMM), and live market-analytics interface of LOG Chain _(Live on Mainnet)_.

```mermaid
flowchart LR
    U["Your EVM wallet"] --> S["LOG Swap<br/>swap.uselog.xyz"]
    S --> W["Swap & wrap<br/>multi-hop, up to 4 pools"]
    S --> PR["Pro terminal<br/>TradingView charts"]
    S --> PO["Pools<br/>TVL · positions · add / remove"]
    S --> AN["Analytics<br/>network KPIs · asset registry"]
    W --> R["UniswapV2Router02"] --> PA["Verified pairs on LOG Chain"]
    O["Central market oracle<br/>USD prices & sparklines"] --> W
    O --> PR
```

***

## 1. Key Capabilities

### Instant Token Swaps & Wrapping

* **Standard Swaps:** Trade native `LOG`, `WLOG`, `USDC` (IBC), `MUZ`, and any indexed ERC-20 asset directly from your EVM wallet with automatic allowance checks and multi-hop routing across up to 4 pool hops.
* **Native Wrap (`1 LOG ↔ 1 WLOG`):** Convert between native gas `LOG` and wrapped ERC-20 `WLOG` atomically inside the swap card without switching applications.
* **Token Selector Modal:** Search by symbol, name, or contract address, filter by **Verified** or **Starred** favorites, copy contract addresses, open Blockscout links, or add tokens directly to your wallet (`wallet_watchAsset`).

### Pro Trading Terminal

Toggle **Pro** mode on `/` to expand a full desktop & mobile trading layout:

* **TradingView Lightweight Charts:** Interactive Candlestick and Area views across `1m`, `1h`, and `1d` intervals with live crosshair OHLC readouts.
* **Pair Metrics Banner:** Live pair liquidity, central oracle USD price, and pool contract address.
* **Recent Trades Feed:** Live swaps indexed directly from on-chain `Swap` events.
* **Price Reference Sparklines:** Instant mini-charts alongside swap inputs powered by the Central Market Oracle.

### Liquidity Pools & Portfolio

Under `/pools`, users and LPs can:

* View **Total Value Locked (TVL)** and interactive **Liquidity Distribution** bar charts.
* Browse **All Pools** and inspect **My Positions** (`UNI-V2` share %, underlying token reserves).
* **Create a New Pool** or **Add Liquidity** using a guided 3-step deposit flow with automatic reserve-ratio matching.
* **Withdraw Liquidity** at `25%`, `50%`, `75%`, or `100%` shares via `Router02` with slippage protection.

### Market Analytics

Under `/analytics`, view network KPIs, select individual registered tokens to inspect USD candlestick history, analyze pool depth distribution, and explore every verified and discovered asset in the Central Asset Registry.
