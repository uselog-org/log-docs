---
description: >-
  How LOG Swap prices trades: constant-product formula, multi-hop routing, fees,
  slippage protection and native LOG handling.
keywords:
  - slippage
  - swap fee
  - 0.30%
  - multi-hop
  - amountOutMin
icon: calculator
---

# AMM Mechanics, Quotes & Slippage

LOG Swap's live V1 execution engine uses a battle-tested **Constant Product Automated Market Maker (`UniswapV2`)** architecture deployed on EVM `76401`, with a future V2 **Concentrated Liquidity (CLMM)** tier planned alongside LOG Studio.

***

## 1. Constant Product Pricing Formula (`x * y = k`)

Every liquidity pool holds reserves of two ERC-20 tokens (`Reserve0`, `Reserve1`). When executing a swap of `Δx` input tokens (after deducting the `0.30%` pool fee), the output `Δy` preserves the invariant `k`:

$$\Delta y = \frac{997 \cdot \Delta x \cdot \text{Reserve}_y}{1000 \cdot \text{Reserve}_x + 997 \cdot \Delta x}$$

### Multi-Hop Pathfinding

When two tokens do not share a direct pool (for example, `MUZ -> USDC`), `TradingInterface` runs breadth-first search across all funded pools (`reserve0 > 0 && reserve1 > 0`) up to 4 hops (e.g., `MUZ -> WLOG -> USDC`) and queries `UniswapV2Router02.getAmountsOut(amountIn, route)` directly on-chain via `https://rpc.uselog.xyz`.

```mermaid
sequenceDiagram
    actor T as Trader
    participant UI as LOG Swap UI
    participant RPC as rpc.uselog.xyz
    participant R as Router02
    participant P as Pools on the route
    T->>UI: Pick tokens and amount
    UI->>UI: Breadth-first route search (up to 4 hops)
    UI->>RPC: getAmountsOut(amountIn, route)
    RPC-->>UI: Quoted output
    UI->>T: Quote, price impact and amountOutMin
    T->>R: Swap transaction with amountOutMin and 20-minute deadline
    R->>P: Execute along the route (0.30% pool fee)
    P-->>T: Output tokens, or revert if below amountOutMin
```

***

## 2. Fee Structure (V1 AMM vs. V2 Upgrade)

| Parameter                    | V1 Live Mainnet (`UniswapV2`)                                            | V2 Planned Upgrade (`Central Fee Collector` Active)       |
| ---------------------------- | ------------------------------------------------------------------------ | --------------------------------------------------------- |
| **Total Swap Fee**           | `0.30%` (`30 bps`)                                                       | Multi-tier (`0.05%`, `0.30%`, `1.00%`)                    |
| **Liquidity Provider Share** | `100%` of the `0.30%` fee compounds inside pool reserves (`feeTo = 0x0`) | `80%` to active LPs (`20%` of fees to Protocol)           |
| **Protocol / Collector Fee** | `0.00%` (currently disabled during liquidity bootstrap)                  | Routed automatically to the **Centralized Fee Collector** |

***

## 3. Slippage Protection & Deadlines

Every swap and liquidity transaction enforces strict on-chain safety bounds inside calldata:

* **Slippage Tolerance Presets:** `0.1%`, `0.5%` (default), `1.0%`, or any custom value between `0.05%` and `50%` configured via the **Slippage Modal**.
* **`amountOutMin` Enforcement:** $$\text{amountOutMin} = \left\lfloor \frac{\text{quotedOut} \times (10000 - \text{slippageBps})}{10000} \right\rfloor$$ If pool prices shift unfavorably before block inclusion, the transaction reverts cleanly on-chain, protecting the trader from frontrunning or unexpected price impact.
* **Transaction Deadline:** All router calls enforce a `20-minute` (`1200s`) block-timestamp expiration so stale pending transactions cannot execute hours later under different market conditions.

***

## 4. Native `LOG` Handling

Because AMM pools wrap native gas tokens for ERC-20 compatibility, `UniswapV2Router02` handles wrapping and unwrapping seamlessly under the hood:

* **`LOG -> Token`:** Calls `swapExactETHForTokens` attaching `msg.value` (automatically wraps to `WLOG`).
* **`Token -> LOG`:** Calls `swapExactTokensForETH` (automatically unwraps `WLOG` and delivers native `LOG`).
* **`Token <-> Token`:** Calls `swapExactTokensForTokens`.
