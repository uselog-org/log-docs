---
description: >-
  How to add and remove liquidity, create a new trading pair, and set a safe
  initial price on LOG Swap.
keywords:
  - add liquidity
  - remove liquidity
  - create pool
  - LP tokens
  - createPair
icon: water
---

# How to Create Pools & Provide Liquidity

Anyone can provide liquidity to existing markets on [LOG Swap](https://swap.uselog.xyz) or deploy permissionless AMM pools via the verified `UniswapV2Factory` (`0x9a5979ECB335e8CDdA610ED13814D34926F2Ffa7`).

```mermaid
flowchart TB
    S["Provide liquidity"] --> Q{"Does the pair already exist?"}
    Q -->|"yes"| A["Pools tab, Add Liquidity<br/>token B amount matched to the pool ratio"]
    Q -->|"no"| C["Create Pool, or call<br/>UniswapV2Factory.createPair"]
    C --> A2["First deposit sets the initial price<br/>PairCreated + Mint events"]
    A --> M["Receive UNI-V2 LP tokens<br/>pool share + 0.30% swap fees"]
    A2 --> M
    A2 --> I["Scanner indexes the LP contract in seconds<br/>USD pricing starts once TVL meets thresholds"]
    M --> R["Pools, Your Positions, Remove Liquidity<br/>25% · 50% · 75% · MAX"]
    R --> T["Receive both tokens<br/>plus accumulated fees"]
```

***

## 1. Adding Liquidity to an Existing Pool

{% stepper %}
{% step %}
### Open the Pools tab

Open [swap.uselog.xyz](https://swap.uselog.xyz) and select the **Pools** tab.
{% endstep %}

{% step %}
### Choose a market

Choose an active market (for example, `USDC / WLOG` or `MUZ / WLOG`) and click **Add Liquidity**.
{% endstep %}

{% step %}
### Enter the deposit amount

Enter the desired deposit amount for Token A; LOG Swap automatically calculates the proportional reserve amount for Token B based on the current pool ratio.
{% endstep %}

{% step %}
### Approve spending

Approve spending for any ERC-20 tokens involved (native `LOG` wraps seamlessly via `addLiquidityETH` on `UniswapV2Router02`).
{% endstep %}

{% step %}
### Confirm Supply

Confirm **Supply**. You immediately receive **`UNI-V2` LP tokens** representing your share of pool reserves and **0.30% swap fee revenue**.
{% endstep %}
{% endstepper %}

***

## 2. Creating a New Trading Pair

If no pair currently exists for two ERC-20 assets (or `<Token> / WLOG`):

{% stepper %}
{% step %}
### Prepare both sides

Ensure you hold liquidity for both sides of the pair, plus `LOG` for gas.
{% endstep %}

{% step %}
### Create the pool

Select **Create Pool / Add Liquidity** on LOG Swap (or call `UniswapV2Factory.createPair(tokenA, tokenB)` directly).
{% endstep %}

{% step %}
### Set the initial price ratio carefully

{% hint style="warning" %}
On first deposit, **you define the initial pool price** (`price = reserveB / reserveA`). Verify USD parity against external markets before confirming; an incorrect initial ratio allows arbitrageurs to immediately rebalance against your deposit.
{% endhint %}
{% endstep %}

{% step %}
### Wait for indexing

Upon the first `PairCreated` event and `Mint`:

* The LOG Asset Discovery Scanner indexes the new LP contract (`UNI-V2`) within seconds.
* Once pool TVL meets minimum liquidity thresholds, the Central Price Engine begins computing derived USD valuations automatically.
{% endstep %}
{% endstepper %}

***

## 3. Removing Liquidity

{% stepper %}
{% step %}
### Open your positions

Open **Pools -> Your Positions** on [swap.uselog.xyz](https://swap.uselog.xyz).
{% endstep %}

{% step %}
### Choose an amount

Choose the percentage of LP tokens (`25%`, `50%`, `75%`, `MAX`) you want to withdraw.
{% endstep %}

{% step %}
### Approve and remove

Approve `UniswapV2Router02` to spend your `UNI-V2` LP tokens if prompted, then execute **Remove Liquidity**.
{% endstep %}

{% step %}
### Receive your tokens

Your wallet receives both underlying tokens in proportion to current pool reserves, including accumulated `0.30%` swap fees.
{% endstep %}
{% endstepper %}

***

## 4. Direct Contract Reference (Developers)

| Contract                | Verified Address                             |
| ----------------------- | -------------------------------------------- |
| **`UniswapV2Factory`**  | `0x9a5979ECB335e8CDdA610ED13814D34926F2Ffa7` |
| **`UniswapV2Router02`** | `0x670C9835D44cF26365406cE0E3667984e9e4ed3F` |
| **`WLOG`**              | `0xDEA58ba8D4C6DDdf2795c75aCA45Cf97Df953584` |
| **`USDC / WLOG` Pair**  | `0xcb6aa912AEd3DDe3515f9A9b1d24F482d71b5D13` |
| **`MUZ / WLOG` Pair**   | `0xFAbd7005CB1A913Ca960f9e5A14137191Da1A806` |
