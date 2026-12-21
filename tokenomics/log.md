---
description: >-
  Basic facts, supply and utilities of LOG, the native token of LOG Chain, and
  its wrapped version WLOG.
icon: coins
---

# LOG

## Basic

* Name: LOG
* Ticker: LOG
* Chain: LOG Chain (`logchain-1`, EVM chain ID `76401`)
* Decimals: 18
* Base denom: `alog` (1 LOG = 10^18 alog)
* Maximum supply: 1,000,000,000 LOG
* Supply at launch: 10,000,000 LOG. The rest is released over time, up to the maximum. See [Distribution & Schedule](supply-and-vesting.md).
* Wrapped version: WLOG, `0xDEA58ba8D4C6DDdf2795c75aCA45Cf97Df953584`

LOG is the native token of LOG Chain. It is live on mainnet.

## Utilities

**(1) Gas**

Every EVM transaction, contract deployment, Cosmos transfer and IBC packet pays gas in LOG.

**(2) Staking**

Validators and delegators bond LOG in `x/staking`. This chooses the block producers and secures CometBFT consensus.

**(3) Governance**

LOG is used in Cosmos governance.

**(4) Buyback and burn**

Once the Fee Collector is live (planned, V2), 30% of protocol revenue will buy LOG from open pools and burn it. See [Fee Collector](../log-swap/central-fee-collector.md).

## WLOG (Wrapped LOG)

Native LOG is held in the chain's bank module, but AMM pools only handle ERC-20 tokens. WLOG wraps LOG 1:1 with `deposit()` and `withdraw()`.

* WLOG is the main quote token on LOG Swap (`USDC/WLOG`, `MUZ/WLOG` and future Studio pairs).
* The Asset Registry lists it as `asset_type = 'wrapped'`, so apps can show LOG and WLOG balances together.
