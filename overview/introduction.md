---
description: >-
  Why LOG Chain exists and its five ecosystem pillars, from the live core chain
  and DEX to the planned Studio and Fee Collector.
icon: lightbulb
---

# Introduction

LOG Chain is a Layer 1 blockchain that joins two things builders usually have to choose between: the Ethereum toolset and Cosmos IBC.

* You can deploy Solidity contracts and use MetaMask, Foundry, Hardhat, Viem and Wagmi, with EVM chain ID `76401`.
* You can bring in assets from other Cosmos chains through IBC. USDC from Injective is already live.

The chain also runs shared services that most chains leave to each app: an Asset Registry for tokens and logos, a USD price engine, and a DEX.

## Live

**(1) Core chain**

Cosmos SDK `v0.54.3`, CometBFT `v0.39.0` and the Cosmos EVM runtime. Blocks finalize immediately, fees follow EIP-1559, and `Multicall3` is deployed.

**(2) Asset and market data**

Public APIs at `swap.uselog.xyz/api` find new tokens from chain blocks, store logos, and publish USD prices with confidence levels.

**(3) LOG Swap**

A constant-product AMM built from the verified `UniswapV2Factory`, `UniswapV2Router02` and `WLOG` contracts. It has swaps, pools, Pro charts and analytics.

## Planned

**(4) LOG Studio and LOG Market**

A token factory, bonding-curve launches that move into LOG Swap pools, and ready-made app templates.

**(5) Fee Collector**

Fees from LOG Swap, LOG Studio, bridges and app templates go to one contract that splits them: 40% to xLOG stakers, 30% to LOG buyback and burn, 20% to validators and stakers, and 10% to the grant treasury.
