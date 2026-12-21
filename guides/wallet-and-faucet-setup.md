---
keywords:
  - add network
  - metamask
  - custom rpc
  - 0x address
  - log1 address
  - import token
description: >-
  Add LOG Chain to MetaMask or any EVM wallet, import tokens, and understand
  your 0x and log1 addresses.
icon: wallet
---

# Add LOG Chain to Your Wallet

LOG Chain works with EVM wallets such as MetaMask, Rabby, Rainbow, Coinbase Wallet and WalletConnect. Cosmos tools can use the same key through a `log1...` address.

## Add the network

**(1) One click**

Open [swap.uselog.xyz](https://swap.uselog.xyz) or [scan.uselog.xyz](https://scan.uselog.xyz) and click Connect Wallet or Add LOG Chain to MetaMask. Approve the network in your wallet.

**(2) Manual setup**

| Field                    | Value                     |
| ------------------------ | ------------------------- |
| Network name             | `LOG Chain`               |
| New RPC URL              | `https://rpc.uselog.xyz`  |
| Chain ID                 | `76401` (hex: `0x12a71`)  |
| Currency symbol          | `LOG`                     |
| Block explorer URL       | `https://scan.uselog.xyz` |
| WebSocket RPC (optional) | `wss://ws.uselog.xyz`     |

## Import tokens

You can add verified tokens from [LOG Swap](https://swap.uselog.xyz) or the [Blockscout token list](https://scan.uselog.xyz/tokens), or paste the contract address:

| Symbol | Name           | Decimals | Contract address                             |
| ------ | -------------- | -------- | -------------------------------------------- |
| `WLOG` | Wrapped LOG    | `18`     | `0xDEA58ba8D4C6DDdf2795c75aCA45Cf97Df953584` |
| `USDC` | USD Coin (IBC) | `6`      | `0xdC283faA69626Bd371C18cCD0f60f1714b1790b8` |
| `MUZ`  | Muz Coin       | `18`     | `0x0a55f6B96458c9e53EE1f32b2170A75814b35bcC` |

Wallets and apps can also import the Uniswap-compatible token list:

```
https://swap.uselog.xyz/api/token-list.json
```

## Your two addresses

LOG Chain uses `coin_type = 60` (`ethsecp256k1`), so each account has two forms of the same 20-byte address:

* `0x...` (EVM): used in MetaMask, LOG Swap, Blockscout and Solidity contracts.
* `log1...` (Cosmos): used for IBC transfers, staking commands and the Ping.pub explorer.

Tokens sent over IBC to your `log1...` address and registered in `x/erc20` appear in MetaMask under your `0x...` address.

## Get LOG for gas

Keep a small amount of `LOG` in your wallet to pay gas.

1. Send `USDC` over IBC from Injective (`channel-515` to `channel-0`), or get `LOG` through ecosystem onboarding partners.
2. Early users, testers and builders who want onboarding grants can apply at [join.uselog.xyz](https://join.uselog.xyz) or [join.uselog.xyz/developers](https://join.uselog.xyz/developers).
