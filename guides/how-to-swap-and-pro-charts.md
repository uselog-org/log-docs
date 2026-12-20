---
description: >-
  Step-by-step guide to swapping tokens on LOG Swap, reading Pro charts and
  fixing common swap errors.
keywords:
  - swap tokens
  - slippage
  - pro charts
  - approve
  - INSUFFICIENT_OUTPUT_AMOUNT
icon: repeat
---

# How to Swap & Use Pro Charts

**LOG Swap** ([https://swap.uselog.xyz](https://swap.uselog.xyz)) combines instant AMM execution with professional real-time market charting powered by the Central Asset & Market Data Service.

***

## 1. Executing a Token Swap

{% stepper %}
{% step %}
### Connect Your Wallet

Navigate to [swap.uselog.xyz](https://swap.uselog.xyz), click **Connect Wallet**, and approve switching to **LOG Chain (Chain ID `76401`)**.
{% endstep %}

{% step %}
### Select Input & Output Tokens

* Click the **You Pay** token selector to pick from native `LOG`, `WLOG`, `USDC`, `MUZ`, or any auto-discovered ERC-20 token in the Central Asset Registry.
* Click the **You Receive** token selector to choose your target asset (or paste any verified contract address).
{% endstep %}

{% step %}
### Enter Amount & Inspect Quote

* LOG Swap automatically computes optimal multi-hop routing through `UniswapV2Router02` (`0x670C9835D44cF26365406cE0E3667984e9e4ed3F`) — wrapping/unwrapping `LOG <-> WLOG` transparently when needed.
* Inspect **USD equivalent values**, **price impact**, **minimum received**, and **0.30% LP fee** before confirming.
{% endstep %}

{% step %}
### Adjust Slippage & Deadline (Optional)

Click the **Slippage / Settings** gear icon to set custom slippage tolerance (e.g., `0.5%`, `1.0%`, or custom) and transaction deadline.
{% endstep %}

{% step %}
### Approve & Swap

* For ERC-20 input tokens (`USDC`, `MUZ`, etc.) on your first trade, sign a one-time ERC-20 `approve()` transaction for the router contract, then confirm the `swap` transaction.
* Native `LOG` swaps execute in a single transaction with zero prior approval required.
{% endstep %}
{% endstepper %}

```mermaid
flowchart TB
    A["Connect wallet<br/>switch to LOG Chain 76401"] --> B["Choose You Pay and You Receive tokens"]
    B --> C["Review the quote<br/>USD value · price impact · minimum received · 0.30% LP fee"]
    C --> D["Optional: set slippage and deadline"]
    D --> E{"Paying with native LOG?"}
    E -->|"yes"| F["One swap transaction<br/>no approval needed"]
    E -->|"no, ERC-20 input"| G["First trade only:<br/>one-time approve() for the router"] --> F
    F --> H["Swap confirmed"]
```

***

## 2. Reading Pro Charts & Market Analytics

LOG Swap embeds interactive **TradingView Lightweight Charts** directly alongside the swap terminal:

* **Timeframe Switching:** Toggle candle/line history intervals (`1m`, `15m`, `1h`, `4h`, `1d`) streamed from `GET /api/prices/history/{addressOrId}`.
* **Live WebSocket Updates:** Active price ticks and 24-hour percentage badges refresh automatically over `wss://swap.uselog.xyz/ws/prices` without manual page reloads.
* **Pool Depth & Price Confidence:** View pool liquidity in USD and verify whether a token carries **`high`**, **`medium`**, or **`low`** pricing confidence before committing large trades.

***

## 3. Troubleshooting Swaps

| Symptom                             | Cause & Resolution                                                                                                                                    |
| ----------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| **`INSUFFICIENT_OUTPUT_AMOUNT`**    | Pool reserves shifted faster than your slippage tolerance; slightly raise slippage or split large trades.                                             |
| **Insufficient Gas Balance**        | Keep a small amount of native `LOG` (`0.05 LOG`+) reserved when swapping 100% of a token or wrapping `LOG` into `WLOG`.                               |
| **Token Missing from Default List** | Paste the EIP-55 contract address into the search modal; the registry automatically resolves on-chain ERC-20 metadata (`symbol`, `decimals`, `name`). |
