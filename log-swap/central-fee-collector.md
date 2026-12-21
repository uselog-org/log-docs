---
description: >-
  How the planned Centralized Fee Collector gathers protocol fees and splits
  them 40/30/20/10 between stakers, burns, validators and grants.
icon: vault
---

# Fee Collector

The Fee Collector is planned for V2 and is not live yet.

It is one contract that gathers protocol fees from every product and splits them by fixed rules, so fees do not stay scattered across separate contracts.

## Fee sources

**(1) LOG Swap**

`20%` of gross AMM trading fees, once the protocol share is activated through governance or a setter.

**(2) LOG Studio**

Small fees in `LOG` when creators deploy tokens or pre-built Studio apps.

**(3) LOG Market**

A `1%` trading fee during bonding-curve price discovery, plus a flat fee when a token graduates into an AMM pool.

**(4) Bridges**

A small routing fee on Ethereum (`ETH`/ERC-20), Bitcoin (`wBTC`/BTC) and relayer-assisted bridge flows.

## Split

Collected fees (in `WLOG`, `USDC` or converted assets) are split 40 / 30 / 20 / 10:

| Share | Goes to                  | Purpose                                                                                                  |
| ----- | ------------------------ | -------------------------------------------------------------------------------------------------------- |
| 40%   | xLOG stakers             | Real yield, shared in proportion to xLOG held                                                            |
| 30%   | LOG buyback and burn     | Buys `LOG` on LOG Swap and sends it to a burn address                                                    |
| 20%   | Validators and stakers   | Adds to PoS block rewards for validators and native `LOG` delegators                                     |
| 10%   | Ecosystem grant treasury | Developer grants (via `join.uselog.xyz/developers`), audits, liquidity incentives and community builders |

## Notes

* Rewards come from real usage, not from printing new tokens.
* Every fee sweep and distribution emits events that you can see on `https://scan.uselog.xyz`.
