---
keywords:
  - swap tokens
  - slippage
  - pro charts
  - approve
  - INSUFFICIENT_OUTPUT_AMOUNT
description: >-
  Step-by-step guide to swapping tokens on LOG Swap, reading Pro charts and
  fixing common swap errors.
icon: repeat
---

# How to Swap

1. Open [swap.uselog.xyz](https://swap.uselog.xyz) and click Connect Wallet. Approve switching to LOG Chain (chain ID `76401`).
2. Under You Pay, choose the token you want to sell. Under You Receive, choose the token you want to buy. You can also paste a verified contract address.
3. Enter the amount. LOG Swap finds the best route through the pools, wraps and unwraps `LOG` and `WLOG` for you, and shows the USD value, price impact, minimum received and the `0.30%` LP fee.
4. Optional: click the settings icon to set slippage (for example `0.5%` or `1.0%`) and the transaction deadline.
5. Confirm the swap. The first time you sell an ERC-20 token such as `USDC` or `MUZ`, you sign a one-time approval for the router first. Native `LOG` needs no approval.

## Pro charts

LOG Swap shows TradingView Lightweight Charts next to the swap card.

* Switch the interval between `1m`, `15m`, `1h`, `4h` and `1d`. Data comes from `GET /api/prices/history/{addressOrId}`.
* Prices and 24-hour changes update live over `wss://swap.uselog.xyz/ws/prices`.
* Check pool liquidity in USD and the price confidence (`high`, `medium` or `low`) before you place a large trade.

## If a swap fails

| Problem                      | Cause and fix                                                                                                                |
| ---------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| `INSUFFICIENT_OUTPUT_AMOUNT` | The pool moved faster than your slippage setting. Raise slippage a little or split the trade.                                |
| Not enough gas               | Keep a little native `LOG` (`0.05 LOG` or more) when you swap all of a token or wrap `LOG` into `WLOG`.                      |
| Token not in the list        | Paste the contract address in the search box. The registry reads the token's `symbol`, `decimals` and `name` from the chain. |
