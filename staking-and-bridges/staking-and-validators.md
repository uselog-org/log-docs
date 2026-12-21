---
keywords:
  - staking
  - delegate
  - validator
  - slashing
  - unjail
description: >-
  How proof-of-stake works on LOG Chain: bonding, voting power, rewards,
  slashing and how to become a validator.
icon: lock
---

# Staking & Validators

LOG Chain uses CometBFT proof-of-stake with the Cosmos SDK modules `x/staking`, `x/slashing` and `x/distribution`, together with the EVM module `x/vm`.

## Basic

* Consensus engine: CometBFT, with instant finality
* Cosmos chain ID: `logchain-1`
* EVM chain ID: `76401` (`0x12a71`)
* Staking and gas token: `LOG` (`alog`, 18 decimals)
* Block time target: about 1.5 to 2 seconds
* Governance and slashing: Cosmos SDK `x/gov` and `x/slashing`

CometBFT agrees on a block before it commits, so a confirmed transaction is final. There are no probabilistic confirmations or reorgs.

## Validators

Validators secure the network by bonding `LOG` (their own and delegated), checking transactions, proposing blocks in proportion to voting power, and signing prevote and precommit messages.

**(1) Bonding and voting power**

* Voting power is proportional to total bonded `LOG` (self-bond plus delegations).
* Anyone can delegate `LOG` to an active validator with `MsgDelegate` and earn staking rewards from inflation and transaction fees.
* Unbonding takes the Cosmos SDK unbonding period. During it, tokens earn no rewards and can still be slashed for earlier misbehavior.

**(2) Rewards**

* Validators earn block rewards and transaction fees in `alog` through `x/distribution`, after their commission.
* Planned (V2): `20%` of Fee Collector revenue goes to a pool that adds to base block rewards.

**(3) Slashing**

* Double-sign: signing two conflicting blocks or votes at the same height and round causes a large slash and permanent tombstoning. Never run the same `priv_validator_key.json` on two live signing machines.
* Downtime: missing blocks beyond the `signed_blocks_window` jails the validator and applies a small slash until it unjails with `MsgUnjail`.

## Delegating

| Feature                     | Now                                                                      | Planned                                                  |
| --------------------------- | ------------------------------------------------------------------------ | -------------------------------------------------------- |
| Native delegation           | Live through `x/staking`                                                 | One staking UI with EVM precompile helpers               |
| xLOG boost                  | -                                                                        | Extra validator rewards from the 20% Fee Collector share |
| Liquid staked LOG (`stLOG`) | -                                                                        | An EVM token usable as DeFi and LP collateral            |
| Validator onboarding        | Open at [join.uselog.xyz/validators](https://join.uselog.xyz/validators) | Telemetry monitoring and delegation grants               |

## Become a validator

Read the [Run a Validator](../guides/validator-node-guide.md) guide for node requirements, then apply at [join.uselog.xyz/validators](https://join.uselog.xyz/validators). The validator set is visible on the [Cosmos explorer](https://cosmos.explorer.uselog.xyz/logchain).
