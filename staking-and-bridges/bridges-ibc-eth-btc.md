---
keywords:
  - IBC
  - Injective
  - USDC bridge
  - Ethereum bridge
  - Bitcoin
description: >-
  How assets reach LOG Chain: the live Injective IBC bridge and the planned
  Ethereum (V2) and Bitcoin (V3) bridges.
icon: bridge
---

# Bridges

LOG Chain is built to connect Cosmos IBC chains, Ethereum and EVM networks, and Bitcoin.

| Bridge                          | Status      |
| ------------------------------- | ----------- |
| Cosmos IBC (Injective)          | Live        |
| Ethereum / EVM canonical bridge | Planned, V2 |
| Bitcoin                         | Planned, V3 |

## Cosmos IBC (live)

LOG Chain combines Cosmos SDK IBC (`ibc-go`) with the `x/erc20` module, so a token sent over IBC works in Cosmos modules and in EVM contracts (MetaMask, LOG Swap, Blockscout).

Active channel:

| Counterparty              | LOG Chain channel | Counterparty channel | Token               | ERC-20 contract                              |
| ------------------------- | ----------------- | -------------------- | ------------------- | -------------------------------------------- |
| Injective (`injective-1`) | `channel-0`       | `channel-515`        | `USDC` (6 decimals) | `0xdC283faA69626Bd371C18cCD0f60f1714b1790b8` |

How a token becomes an ERC-20:

1. A relayer delivers an ICS-20 `MsgRecvPacket` from the other chain (such as Injective) to `logchain-1`.
2. LOG Chain verifies the light-client proofs and mints the IBC voucher (`ibc/<HASH>`).
3. `x/erc20` maps registered vouchers to an EVM ERC-20 contract, so you can trade the token on [LOG Swap](https://swap.uselog.xyz) with a normal EVM wallet and no manual wrapping.

Registered IBC tokens such as `USDC` are tagged `asset_type = 'ibc'` in the Asset Registry and listed with native ERC-20 tokens.

## Ethereum and EVM bridge (planned, V2)

This bridge is not live yet. It is designed to bring in native Ethereum liquidity (`ETH`, `USDC`, `USDT`, `WBTC`) without splitting token standards.

* Lock-and-mint and burn-and-release vaults: assets locked on Ethereum L1 (or supported L2s) mint verified copies on LOG Chain (`chainId: 76401`).
* Security: cross-chain state commitments backed by validator attestations, challenge windows and rate-limited withdrawal circuit breakers.
* Gas for new users: a user who arrives with `USDC` or `ETH` can get sponsored gas, or an automatic swap for `LOG` during the claim, so they are not stuck without gas.
* Fees: a small bridge fee goes to the Fee Collector.

## Bitcoin (planned, V3)

This bridge is not live yet. V3 is planned to add native Bitcoin liquidity.

* Wrapped or threshold-secured BTC (`LBTC` / `WBTC`) for LOG Swap pools, LOG Studio collateral pairs and lending markets.
* Adapters for Cosmos routing, such as Babylon- or Nomic-style custody or institutional threshold custody, so bridged BTC is auditable and backed 1:1 on-chain.

## Security rules for bridged assets

| Control              | Standard                                                                                                           |
| -------------------- | ------------------------------------------------------------------------------------------------------------------ |
| One issuer per asset | Each bridged asset has one registry mapping per origin chain and channel (`ibc_denom` or bridge vault ID).         |
| Rate limits          | Planned EVM and BTC bridges cap outflows in a sliding 24-hour window, to limit the damage of an exploit.           |
| Registry tags        | Bridged tokens carry `Verified`, origin chain, channel ID and decimals on `scan.uselog.xyz` and `swap.uselog.xyz`. |
