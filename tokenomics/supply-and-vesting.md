---
keywords:
  - allocation
  - vesting
  - cliff
  - team tokens
  - tokenomics
description: >-
  Maximum supply, allocation by category, vesting terms and how fees flow back
  to holders.
icon: chart-pie
---

# Distribution & Schedule

## Basic

* Ticker: LOG
* Maximum supply: 1,000,000,000 LOG
* Supply at launch: 10,000,000 LOG. The rest is released over time, up to the maximum.

The allocation favors the community, builders and validators over short-term insider holdings.

![LOG allocation](../.gitbook/assets/log-allocation.svg)

| Category                           | Share | Use                                                                                   | Vesting                                                  |
| ---------------------------------- | ----- | ------------------------------------------------------------------------------------- | -------------------------------------------------------- |
| Ecosystem, Builder & Studio Grants | 35%   | Developer bounties, LOG Studio template incentives, hackathon grants and integrations | Released from the treasury against milestones            |
| Liquidity & Studio Market Rewards  | 25%   | LP farming gauges, bonding-curve graduation boosts and xLOG incentives                | Emitted over several years, with caps per gauge          |
| Staking & Validator Pool           | 20%   | Block rewards, validator bootstrap delegations and security incentives                | Issued every block through `x/mint` and `x/staking`      |
| Core Contributors & Team           | 12%   | Engineering, security audits and infrastructure                                       | 12 months locking + 36 months monthly vesting            |
| Treasury & Strategic Backers       | 8%    | Institutional liquidity, listings and strategic partners                              | 6 to 12 months locking + 24 to 36 months monthly vesting |

## Fee flow

Protocol fees go to the Fee Collector (planned, V2) and are split 40% to xLOG stakers, 30% to LOG buyback and burn, 20% to validators and stakers, and 10% to the grant treasury. See [Fee Collector](../log-swap/central-fee-collector.md).

This ties usage to supply. More activity means more burn, more xLOG yield, stronger validator rewards and more grants for the next builders.

## Emissions

* Planned LP rewards are paid mostly in xLOG. A holder who redeems early forfeits part of the reward (up to 50%), so short-term selling costs more than holding.
* Circulating, staked, escrowed (xLOG) and burned balances can be read on Cosmos REST (`/cosmos/bank/v1beta1/supply`), on Blockscout (`scan.uselog.xyz`) and from the Asset API (`GET /api/assets/native`).
