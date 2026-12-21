---
description: How to create a new trading pair on LOG Swap and set its starting price.
keywords:
  - create pool
  - new pair
  - createPair
  - initial price
icon: plus
---

# How to Create a New Pool

Use this when no pool exists yet for two tokens (or for `<Token> / WLOG`). Pools are created by the verified `UniswapV2Factory` (`0x9a5979ECB335e8CDdA610ED13814D34926F2Ffa7`).

1. Make sure you hold both tokens in the amounts you want to deposit, and some `LOG` for gas.
2. On [swap.uselog.xyz](https://swap.uselog.xyz), open Pools and choose Create Pool / Add Liquidity. You can also call `UniswapV2Factory.createPair(tokenA, tokenB)` directly.
3. Set the starting price. Your first deposit sets the pool price (`price = reserveB / reserveA`). Check it against outside markets before you confirm. If the ratio is wrong, traders will arbitrage it against your deposit right away.
4. Confirm. The first deposit emits `PairCreated` and `Mint`. The Asset Registry picks up the new LP token within seconds, and USD prices start once the pool has the minimum liquidity.

To add more later, see [How to Add Liquidity](how-to-provide-liquidity-and-create-pools.md).
