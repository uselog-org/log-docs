---
keywords:
  - add liquidity
  - LP tokens
  - UNI-V2
  - provide liquidity
description: How to add liquidity to a LOG Swap pool and receive UNI-V2 LP tokens.
icon: water
---

# How to Add Liquidity

1. Open [swap.uselog.xyz](https://swap.uselog.xyz) and go to the Pools tab.
2. Choose an active pool, such as `USDC / WLOG` or `MUZ / WLOG`, and click Add Liquidity.
3. Enter the amount of the first token. LOG Swap fills in the amount of the second token to match the pool ratio.
4. Approve spending for any ERC-20 token involved. Native `LOG` is wrapped for you through `addLiquidityETH` on `UniswapV2Router02`.
5. Confirm Supply. You receive `UNI-V2` LP tokens for your share of the pool, and your share earns the `0.30%` swap fee.

If the pair does not exist yet, see [How to Create a New Pool](how-to-create-a-new-pool.md). To withdraw, see [How to Remove Liquidity](how-to-remove-liquidity.md).

## Contracts

| Contract            | Address                                      |
| ------------------- | -------------------------------------------- |
| `UniswapV2Factory`  | `0x9a5979ECB335e8CDdA610ED13814D34926F2Ffa7` |
| `UniswapV2Router02` | `0x670C9835D44cF26365406cE0E3667984e9e4ed3F` |
| `WLOG`              | `0xDEA58ba8D4C6DDdf2795c75aCA45Cf97Df953584` |
| `USDC / WLOG` pair  | `0xcb6aa912AEd3DDe3515f9A9b1d24F482d71b5D13` |
| `MUZ / WLOG` pair   | `0xFAbd7005CB1A913Ca960f9e5A14137191Da1A806` |
