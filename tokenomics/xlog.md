---
description: How xLOG, the planned escrowed token, is converted, redeemed and used.
icon: lock
---

# xLOG

xLOG is planned for V2 and is not live yet.

## Basic

* Name: xLOG (escrowed LOG)
* Ticker: xLOG
* Chain: LOG Chain
* Transferable: no

xLOG is an escrowed token. You get it by locking LOG. It gives a share of protocol fees, and a say in farming rewards.

You can get xLOG by converting LOG, or by earning it as a reward from farming, LOG Studio or builder programs.

## Conversion and Redemption

LOG and xLOG can be converted into each other, with different rules in each direction.

**(1) Conversion from LOG to xLOG**

LOG can be converted into xLOG at any time. The ratio is 1:1.

**(2) Redemption from xLOG to LOG**

Redeeming xLOG for LOG involves vesting. You choose the vesting period, and the ratio rises with the length of the period:

* The minimum period, 15 days, gives a 1:0.5 ratio.
* The maximum period, 180 days, gives a 1:1 ratio.

The part of the LOG you do not receive is forfeited.

## Utilities

**(1) Fee share**

xLOG stakers receive 40% of the fees collected by the Fee Collector, shared in proportion to what they hold. It is paid in `WLOG` or `USDC`. See [Fee Collector](../log-swap/central-fee-collector.md).

**(2) Farming**

xLOG gives voting weight to steer weekly farm rewards to chosen pools (gauge voting), and raises your farming APR by up to `2.5x`. See [Liquidity Mining](../staking-and-bridges/liquidity-mining-and-farms.md).

**(3) LOG Studio**

Holders get lower deployment and graduation fees, and priority placement on LOG Market.
