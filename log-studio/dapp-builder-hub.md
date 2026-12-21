---
description: >-
  Planned ready-made dApp templates in LOG Studio: LP kits, farms, staking,
  vesting, NFT drops and DAO multisigs.
icon: cubes
---

# dApp Templates

These templates are planned for V2 and are not live yet.

LOG Studio is meant to become a place where founders, DAOs, creators and hackathon teams can deploy audited contract templates with a customizable frontend kit.

## Templates

A team sets parameters in a visual wizard, deploys verified contracts to EVM `76401`, and registers the app UI in the LOG ecosystem.

| Template                        | What it deploys                                                                | Integrations                                |
| ------------------------------- | ------------------------------------------------------------------------------ | ------------------------------------------- |
| Token + instant LP kit          | A fixed-supply ERC-20 and a `LOG Swap` pool                                    | `UniswapV2Router02`, Asset Registry         |
| Liquidity farming vault         | LP staking rewards for one or more pairs (`MasterChef`-style, time-weighted)   | `UNI-V2` LP tokens, `swap.uselog.xyz/pools` |
| Single-asset staking and escrow | Flexible or time-locked token staking with real-yield rewards                  | `xLOG`-style escrow vesting                 |
| Vesting and token lockers       | Linear cliff and stream schedules for team, investor and grant tranches        | Locks visible on `scan.uselog.xyz`          |
| NFT collection and mint hub     | ERC-721 / ERC-1155 collections with allowlists and IPFS or Media Store pinning | NFT indexer (`/api/assets/nfts`)            |
| DAO and treasury multisig       | Safe-compatible multisig governance and proposal execution                     | `scan.uselog.xyz` and Cosmos governance     |

## For builders

* Studio apps are written in Solidity (`76401`) and can accept bridged Cosmos IBC assets (such as `USDC`) and, later, Ethereum and Bitcoin liquidity.
* Generated frontends connect to `wss://swap.uselog.xyz/ws/prices` and `/api/assets/tokens` for USD values and logos, so no oracle code is needed.
* Teams that build new templates or major consumer apps can apply for a builder grant at `https://join.uselog.xyz/developers`.
