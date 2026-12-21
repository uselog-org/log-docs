---
keywords:
  - liquidity mining
  - farming
  - LP rewards
  - yield
  - impermanent loss
description: >-
  How liquidity providers earn swap fees today and how planned V2 farming gauges
  and xLOG boosts will add rewards.
icon: droplet
---

# Liquidity Mining

The core AMM pairs and LP tokens are live on mainnet. Farming pools, reward gauges and boosted emissions are planned for V2.

## Today

Liquidity providers (LPs) on [LOG Swap](https://swap.uselog.xyz) put equal values of two tokens into a constant-product pool (`UniswapV2Pair`) and receive `UNI-V2` LP tokens for their share of the reserves.

Every swap pays a `0.30%` fee (`30 bps`). The fee stays in the pool, so the reserves behind each LP token grow (`k = x * y`).

Active LP pairs:

| Pair          | Pair contract (LP token)                     | Status |
| ------------- | -------------------------------------------- | ------ |
| `MUZ / WLOG`  | `0xFAbd7005CB1A913Ca960f9e5A14137191Da1A806` | Live   |
| `USDC / WLOG` | `0xcb6aa912AEd3DDe3515f9A9b1d24F482d71b5D13` | Live   |

The Asset Registry finds all LP tokens automatically (`asset_type = 'lp_token'`) and shows them with reserves and USD values at [swap.uselog.xyz](https://swap.uselog.xyz).

## Farming (planned, V2)

To build lasting liquidity for core pairs (`USDC/WLOG`, `MUZ/WLOG`, bridged `ETH/WLOG` and `BTC/WLOG`) and for tokens that graduate from LOG Market, V2 adds non-custodial LP farming gauges.

**(1) Stake LP tokens**

Deposit `UNI-V2` LP tokens (or future concentrated-liquidity NFT positions) into audited `MasterChef` / `LiquidityGauge` contracts.

**(2) Multiple rewards**

One pool can pay several rewards at once:

* `LOG` or `xLOG` incentives, from the `25%` Liquidity & Studio Market Rewards allocation.
* Rewards from projects (for example `MUZ`, or a new Studio token).
* Fee Collector yield (`USDC` / `WLOG`).

**(3) xLOG boosts**

Staking `xLOG` gives voting weight to steer weekly farm rewards to chosen pools (gauge voting), and raises your own farming APR by up to `2.5x`, depending on your lock.

**(4) Farms for token founders**

When a token graduates from LOG Market or launches in LOG Studio, the creator can attach a pre-funded farm:

* Pick a reward token, a total budget and a duration (for example 30, 60 or 90 days).
* The reward tokens are held in a vault with no admin withdrawal.
* APR, TVL and daily USD rewards appear in the market data service (`GET /api/market/*`) and on LOG Swap.

## Risks

| Risk                     | What LOG Chain does                                                                                                                       |
| ------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------- |
| Impermanent loss         | Explained in the app, and offset by trading fees and V2 farm rewards.                                                                     |
| Fake or thin-pool prices | The price engine applies minimum USD liquidity (`$100` soft floor and confidence scoring) and TWAP smoothing before it publishes a price. |
| Admin rug or token drain | Planned farm vaults use time-locked reward schedules, and only depositors can withdraw LP principal.                                      |
| Fake LP tokens           | Official pairs must come from the verified `UniswapV2Factory` (`0x9a5979ECB335e8CDdA610ED13814D34926F2Ffa7`).                             |
