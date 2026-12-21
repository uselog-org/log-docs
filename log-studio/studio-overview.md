---
description: >-
  LOG Studio and LOG Market take a token from idea to bonding-curve launch to a
  live LOG Swap pool. Planned for V2.
icon: wand-magic-sparkles
---

# Overview

LOG Studio and LOG Market are planned for V2 and are not live yet.

Together they take a token from creation, to a fair launch, to a live pool on LOG Swap.

## Two parts

| Part       | What it does                                                                                                                                               | Who uses it                                    |
| ---------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------- |
| LOG Studio | Create ERC-20 tokens, add metadata and logos to the Asset Registry, or deploy ready-made apps (staking pools, farms, vaults, NFT drops).                   | Founders, developers, creators, communities    |
| LOG Market | A public marketplace for fair-launch bonding curves. People find new tokens, trade early along the curve, and follow progress to graduation into LOG Swap. | Traders, early supporters, liquidity providers |

## Lifecycle

**(1) LOG Studio.** The creator deploys a token and uploads the logo and links to the Asset API.

**(2) LOG Market.** The token launches on a bonding curve. No upfront liquidity is needed.

**(3) LOG Swap.** When the graduation threshold is reached, the liquidity pool is created automatically and the starting LP tokens are burned.

The Asset Registry and Blockscout show the token's verified metadata and chart from the start.

## What Studio changes

* Metadata (name, symbol, description, links and logo) goes straight into `swap.uselog.xyz/api/assets`, so the token shows up on LOG Swap charts and Blockscout right away.
* Tokens from the Studio factory have a fixed total supply, no hidden mint function, and source code that matches a known template on `scan.uselog.xyz`.
* There are two launch modes:
  * Bonding curve (LOG Market): needs no starting liquidity and moves into a permanent LOG Swap pool when the target is reached.
  * Direct to pool: a founder with `LOG` or `USDC` can mint an ERC-20 and start a `UniswapV2` pool in one guided sequence.
