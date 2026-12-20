---
description: >-
  Add LOG Chain to MetaMask or any EVM wallet, import tokens, and understand
  your 0x and log1 addresses.
keywords:
  - add network
  - metamask
  - custom rpc
  - 0x address
  - log1 address
  - import token
icon: wallet
---

# Wallet Setup & Network Configuration

LOG Chain supports standard **Ethereum EVM wallets** (MetaMask, Rabby, Rainbow, Coinbase Wallet, WalletConnect) via Ethereum EIP-155 signing (`coin_type: 60`) as well as **Cosmos ecosystem interfaces** via Bech32 `log1...` addresses backed by the same underlying `secp256k1` keypair.

***

## 1. Add LOG Chain to MetaMask / EVM Wallets

{% tabs %}
{% tab title="One-click setup" %}
Visit [swap.uselog.xyz](https://swap.uselog.xyz) or [scan.uselog.xyz](https://scan.uselog.xyz) and click **Connect Wallet** or **Add LOG Chain to MetaMask**. Your wallet will prompt you to approve the network parameters automatically.
{% endtab %}

{% tab title="Manual custom RPC" %}
| Setting Field                | Value                      |
| ---------------------------- | -------------------------- |
| **Network Name**             | `LOG Chain`                |
| **New RPC URL**              | `https://rpc.uselog.xyz`   |
| **Chain ID**                 | `76401` _(hex: `0x12a71`)_ |
| **Currency Symbol**          | `LOG`                      |
| **Block Explorer URL**       | `https://scan.uselog.xyz`  |
| **WebSocket RPC (Optional)** | `wss://ws.uselog.xyz`      |
{% endtab %}
{% endtabs %}

***

## 2. Import Canonical Ecosystem Tokens

You can view and one-click add verified assets directly from [LOG Swap](https://swap.uselog.xyz) or the [Blockscout Token Directory](https://scan.uselog.xyz/tokens), or paste contract addresses manually:

| Symbol     | Name           | Decimals | Contract Address (EIP-55)                    |
| ---------- | -------------- | -------- | -------------------------------------------- |
| **`WLOG`** | Wrapped LOG    | `18`     | `0xDEA58ba8D4C6DDdf2795c75aCA45Cf97Df953584` |
| **`USDC`** | USD Coin (IBC) | `6`      | `0xdC283faA69626Bd371C18cCD0f60f1714b1790b8` |
| **`MUZ`**  | Muz Coin       | `18`     | `0x0a55f6B96458c9e53EE1f32b2170A75814b35bcC` |

External wallets and dApp integrations can also import the canonical Uniswap-compatible Token List JSON directly from:

```
https://swap.uselog.xyz/api/token-list.json
```

***

## 3. Address Dual-Representation (`0x...` & `log1...`)

Because LOG Chain uses `coin_type = 60` (`ethsecp256k1`), every account has two equivalent encodings of the exact same 20-byte address:

* **EVM Hex Format:** `0x...` (used in MetaMask, LOG Swap, Blockscout, Solidity contracts)
* **Cosmos Bech32 Format:** `log1...` (used in Cosmos IBC transfers, staking CLI, Ping.pub explorer)

{% hint style="info" %}
Tokens sent via IBC to your `log1...` address and registered in `x/erc20` immediately appear in MetaMask under your corresponding `0x...` address.
{% endhint %}

```mermaid
flowchart TB
    K["One secp256k1 keypair<br/>coin_type 60 (ethsecp256k1)"] --> H["EVM hex address<br/>0x..."]
    K --> B["Cosmos Bech32 address<br/>log1..."]
    H --> U1["MetaMask · LOG Swap · Blockscout<br/>Solidity contracts"]
    B --> U2["IBC transfers · staking CLI<br/>Ping.pub explorer"]
    U2 -->|"registered x/erc20 tokens show up instantly"| U1
```

***

## 4. Acquiring `LOG` for Gas & Ecosystem Onboarding

To interact with smart contracts or perform swaps on LOG Chain, keep a small balance of native `LOG` in your wallet for gas:

{% stepper %}
{% step %}
### Swap / Bridge

Transfer `USDC` over IBC from Injective (`channel-515` -> `channel-0`) or acquire `LOG` via ecosystem onboarding partners.
{% endstep %}

{% step %}
### Waitlist & Builder Support

Early adopters, testers, and builders seeking onboarding grants can apply via [join.uselog.xyz](https://join.uselog.xyz) or [join.uselog.xyz/developers](https://join.uselog.xyz/developers).
{% endstep %}
{% endstepper %}
