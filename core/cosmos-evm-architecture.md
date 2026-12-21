---
description: >-
  How LOG Chain runs Cosmos and Ethereum transactions in one block, with
  CometBFT finality, EIP-1559 fees and full JSON-RPC support.
icon: microchip
---

# Cosmos EVM

LOG Chain (`logchain-1`, EVM chain ID `76401`) runs Cosmos SDK `v0.54.3`, CometBFT `v0.39.0`, IBC-Go `v10.0.0` and the Cosmos EVM module (`x/vm`) in one state machine.

## Two interfaces, one chain

Cosmos transactions and Ethereum transactions run in the same blocks and are validated by the same validators. You can use Ethereum JSON-RPC tools (MetaMask, Foundry, Viem, Wagmi) or Cosmos tools (Keplr, Leap, Hermes, the CLI).

* One balance. The `0x...` address on Blockscout and the `log1...` address on the Cosmos explorer read the same `alog` balance (BIP-44 `coin_type: 60`).
* Instant finality. A transaction in a committed CometBFT block is final. There is no challenge window and no reorg.
* `x/erc20`. Solidity contracts can use IBC tokens such as USDC through registered token pairs.

## Fees

LOG Chain uses an EIP-1559 style base fee (`x/feemarket`). The base fee moves with block usage, up to a block gas limit of `60,000,000`.

Suggested gas prices for wallets:

* Low: `1.5 Gwei`
* Standard: `2.5 Gwei`
* High: `5.0 Gwei`

## JSON-RPC and WebSocket

The RPC supports `eth_*`, `net_*`, `web3_*`, `txpool_*` and, where enabled, `debug_*`. `eth_subscribe` for logs and new heads works over `wss://ws.uselog.xyz`. It works with:

* MetaMask and WalletConnect / Reown AppKit
* Viem and Wagmi
* Foundry and Hardhat
* Blockscout indexing and contract verification
