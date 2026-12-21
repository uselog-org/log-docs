---
description: WLOG, MUZ and the planned LUSD and Studio credits.
icon: coins
---

# Other Tokens

LOG and xLOG have their own pages. This page covers the other tokens in the ecosystem.

| Token | Role                   | Type                                   | Status                                             |
| ----- | ---------------------- | -------------------------------------- | -------------------------------------------------- |
| WLOG  | Wrapped LOG            | ERC-20, 18 decimals                    | Live, `0xDEA58ba8D4C6DDdf2795c75aCA45Cf97Df953584` |
| MUZ   | Ecosystem token        | ERC-20, 18 decimals                    | Live, `0x0a55f6B96458c9e53EE1f32b2170A75814b35bcC` |
| LUSD  | Studio settlement unit | Collateralized token or Studio receipt | Planned, V2 to V3                                  |

## WLOG

See the [LOG](log.md) page for how WLOG works.

## MUZ

`MUZ` is a verified ecosystem ERC-20. It trades on the `MUZ/WLOG` pool (`0xFAbd7005CB1A913Ca960f9e5A14137191Da1A806`) and is verified on [scan.uselog.xyz](https://scan.uselog.xyz).

* It shows how verification, price derivation (`MUZ/WLOG * WLOG/USD`) and explorer valuation work from start to end.
* It is meant as an ecosystem utility, a co-incentive farming reward, and a participation token for LOG Studio cohorts and campaigns.

## LUSD and Studio credits (planned, V2 to V3)

IBC `USDC` (`0xdC283faA69626Bd371C18cCD0f60f1714b1790b8`) is the live external stablecoin. V2 to V3 plans an ecosystem-native settlement layer:

* Studio fee credits and bonding receipt tokens: they represent bonding-curve reserves and launch credits in LOG Studio and LOG Market, so creators can deploy and test templates easily.
* LUSD: a planned over-collateralized or multi-stable-backed unit (`USDC` plus `LOG` or `ETH` vault collateral) for stable USD pricing inside dApp templates, grants and treasury accounting.
