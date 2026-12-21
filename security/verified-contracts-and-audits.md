---
keywords:
  - contract addresses
  - fake token
  - USDC address
  - scam
  - verified
description: >-
  Official verified contract addresses on LOG Chain and how the price engine
  guards against fake tokens and manipulation.
icon: circle-check
---

# Verified Contracts

Every core contract on LOG Chain mainnet (`76401`) is source-verified on Blockscout ([scan.uselog.xyz](https://scan.uselog.xyz)), so you can read the exact code before you use it.

## Verified addresses

| Contract                      | Address                                      |
| ----------------------------- | -------------------------------------------- |
| `Multicall3`                  | `0xcA11bde05977b3631167028862bE2a173976CA11` |
| `WLOG`                        | `0xDEA58ba8D4C6DDdf2795c75aCA45Cf97Df953584` |
| `UniswapV2Factory`            | `0x9a5979ECB335e8CDdA610ED13814D34926F2Ffa7` |
| `UniswapV2Router02`           | `0x670C9835D44cF26365406cE0E3667984e9e4ed3F` |
| `USDC` (IBC ERC-20)           | `0xdC283faA69626Bd371C18cCD0f60f1714b1790b8` |
| `MUZ`                         | `0x0a55f6B96458c9e53EE1f32b2170A75814b35bcC` |
| `MUZ / WLOG` pair (`UNI-V2`)  | `0xFAbd7005CB1A913Ca960f9e5A14137191Da1A806` |
| `USDC / WLOG` pair (`UNI-V2`) | `0xcb6aa912AEd3DDe3515f9A9b1d24F482d71b5D13` |

Always check addresses against this list or `https://swap.uselog.xyz/api/token-list.json`. Anyone can deploy a token named `"USDC"` or `"LOG"`, so never rely on the ticker alone.

## Asset Registry safety

1. Official tokens and canonical IBC tokens are tagged `verified = true`. Unverified tokens cannot overwrite official records or copy verified logos.
2. Uploaded images are checked for file type and size, cleaned of scripts (so no SVG XSS), and stored by `SHA-256` hash.
3. All EVM addresses in the APIs, token lists and UI use the mixed-case EIP-55 checksum.

## Price safety

A DEX spot price can be moved with a flash loan or a tiny pool. The price engine guards against this:

* External prices first. Stablecoins (`USDC`) and major external assets use the median of CoinGecko, Coinbase and DefiLlama, with outlier checks.
* Liquidity minimums. A pool-based price needs at least `$2,000` (derived) or `$5,000` (anchor) of liquidity to reach `medium` or `high` confidence. Smaller pools are marked `low` (`low_liquidity_below_threshold`) or `unavailable`.
* Stale data. Feeds older than the allowed age show a health warning (`/api/market/health`) instead of an old number.
* Honest status. Explorers and wallets receive the real availability status, so they do not show made-up valuations.
