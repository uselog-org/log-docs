---
description: >-
  How the Studio token factory, bonding-curve pricing and automatic graduation
  into LOG Swap are designed to work.
icon: industry
---

# Token Factory

The Studio token factory and LOG Market bonding curves are planned for V2 and are not live yet.

This page describes how they are designed to work.

## Token factory

Creators deploy a standard ERC-20 through `StudioTokenFactory.sol` without writing Solidity.

Settings:

* Name and symbol, for example `Alpha Coin` and `ALPHA`.
* Decimals: always `18`.
* Total supply: minted in full at deployment. The default for bonding-curve launches is `1,000,000,000`. Direct-to-pool launches can use a custom fixed cap.
* Metadata: uploaded to the Media Store (`swap.uselog.xyz/api/assets/{address}/metadata`), with an optional EIP-191 ownership signature from the creator.

Protections:

* Ownership is renounced by default. Bonding-curve tokens give up `mint` and `pause` rights at creation, so supply cannot grow later.
* Every token uses the same verified factory code, so Blockscout can verify the source automatically.

## Bonding curve

Before a token has deep AMM liquidity, LOG Market prices it on a virtual constant-product curve:

$$(X_{\text{virtual}} + x) \cdot (Y_{\text{virtual}} - y) = k_{\text{curve}}$$

* $x$ is the total `LOG` (or `USDC`) paid into the market contract.
* $y$ is the total launch tokens bought.
* Each buy raises the price along the curve. Each sell returns `LOG` from the real curve reserves.

Fees and limits:

* Trading fee: `1.0%` on buys and sells, sent to the Fee Collector.
* Anti-snipe: an optional per-wallet maximum buy in the first blocks.

## Graduation into LOG Swap

When the real reserves reach the graduation threshold:

1. The bonding curve locks. Market swaps pause in the graduating transaction.
2. The Market contract wraps `LOG -> WLOG` and calls `UniswapV2Router02.addLiquidity(...)`.
3. The `UNI-V2` LP tokens go to the burn address (`0x000...dEaD`), so the starting liquidity can never be withdrawn.
4. The `log-swap-dex-indexer` sees `PairCreated` within seconds, and the token appears on `swap.uselog.xyz`, the Pro charts and the market oracle.
