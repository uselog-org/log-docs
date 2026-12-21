---
keywords:
  - slippage
  - swap fee
  - 0.30%
  - multi-hop
  - amountOutMin
description: >-
  How LOG Swap prices trades: constant-product formula, multi-hop routing, fees,
  slippage protection and native LOG handling.
icon: calculator
---

# Mechanics

LOG Swap uses a constant-product AMM (`UniswapV2`) on EVM chain `76401`. A concentrated-liquidity version is planned for V2.

## Pricing

Each pool holds reserves of two ERC-20 tokens. For a swap of `Δx` input tokens (after the `0.30%` fee), the output `Δy` keeps `x * y = k`:

$$\Delta y = \frac{997 \cdot \Delta x \cdot \text{Reserve}_y}{1000 \cdot \text{Reserve}_x + 997 \cdot \Delta x}$$

## Routing

If two tokens have no direct pool (for example `MUZ -> USDC`), the app searches the funded pools (`reserve0 > 0 && reserve1 > 0`) for a route of up to 4 hops (for example `MUZ -> WLOG -> USDC`). It then asks `UniswapV2Router02.getAmountsOut(amountIn, route)` through `https://rpc.uselog.xyz`.

## Fees

| Parameter           | V1 (live)                                                  | V2 (planned)                    |
| ------------------- | ---------------------------------------------------------- | ------------------------------- |
| Swap fee            | `0.30%` (`30 bps`)                                         | `0.05%`, `0.30%` or `1.00%`     |
| Liquidity providers | 100% of the fee stays in the pool reserves (`feeTo = 0x0`) | 80% to LPs, 20% to the protocol |
| Protocol fee        | `0.00%` for now, while liquidity is bootstrapped           | Sent to the Fee Collector       |

## Slippage and deadline

* Slippage presets are `0.1%`, `0.5%` (default) and `1.0%`. You can set any value from `0.05%` to `50%`.
* The minimum output sent with each swap is:

$$\text{amountOutMin} = \left\lfloor \frac{\text{quotedOut} \times (10000 - \text{slippageBps})}{10000} \right\rfloor$$

* If the price moves against you before the block, the transaction reverts.
* Every router call has a deadline of `20 minutes` (`1200s`), so an old pending transaction cannot run later at a different price.

## Native LOG

Pools hold WLOG, so `UniswapV2Router02` wraps and unwraps for you:

* `LOG -> Token`: `swapExactETHForTokens`, with `msg.value` wrapped to `WLOG`.
* `Token -> LOG`: `swapExactTokensForETH`, which unwraps `WLOG` and sends native `LOG`.
* `Token <-> Token`: `swapExactTokensForTokens`.
