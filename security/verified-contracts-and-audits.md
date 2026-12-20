---
description: >-
  Official verified contract addresses on LOG Chain and how the price engine
  guards against fake tokens and manipulation.
keywords:
  - contract addresses
  - fake token
  - USDC address
  - scam
  - verified
icon: circle-check
---

# Verified Contracts & Price Safety

Every canonical protocol contract on **LOG Chain Mainnet (`76401`)** is publicly source-verified on **Blockscout** ([https://scan.uselog.xyz](https://scan.uselog.xyz)) so users, wallets, and security researchers can inspect exact bytecode and source logic before interacting.

***

## 1. Canonical Verified Mainnet Addresses

| Contract                          | EIP-55 Address                               | Explorer Verification         |
| --------------------------------- | -------------------------------------------- | ----------------------------- |
| **`Multicall3`**                  | `0xcA11bde05977b3631167028862bE2a173976CA11` | Verified on `scan.uselog.xyz` |
| **`WLOG`**                        | `0xDEA58ba8D4C6DDdf2795c75aCA45Cf97Df953584` | Verified on `scan.uselog.xyz` |
| **`UniswapV2Factory`**            | `0x9a5979ECB335e8CDdA610ED13814D34926F2Ffa7` | Verified on `scan.uselog.xyz` |
| **`UniswapV2Router02`**           | `0x670C9835D44cF26365406cE0E3667984e9e4ed3F` | Verified on `scan.uselog.xyz` |
| **`USDC` (IBC ERC-20)**           | `0xdC283faA69626Bd371C18cCD0f60f1714b1790b8` | Verified on `scan.uselog.xyz` |
| **`MUZ`**                         | `0x0a55f6B96458c9e53EE1f32b2170A75814b35bcC` | Verified on `scan.uselog.xyz` |
| **`MUZ / WLOG` Pair (`UNI-V2`)**  | `0xFAbd7005CB1A913Ca960f9e5A14137191Da1A806` | Verified on `scan.uselog.xyz` |
| **`USDC / WLOG` Pair (`UNI-V2`)** | `0xcb6aa912AEd3DDe3515f9A9b1d24F482d71b5D13` | Verified on `scan.uselog.xyz` |

{% hint style="danger" %}
**Always verify EIP-55 contract addresses against this list or `https://swap.uselog.xyz/api/token-list.json`.** Anyone can deploy an ERC-20 token with an arbitrary name or ticker such as `"USDC"` or `"LOG"`. Never rely solely on ticker symbols.
{% endhint %}

```mermaid
flowchart TB
    T["Token or contract address"] --> C{"Listed on this page or in<br/>swap.uselog.xyz/api/token-list.json?"}
    C -->|"yes"| OK["Official asset<br/>verified = true and source-verified on Blockscout"]
    C -->|"no"| W["Treat as unverified<br/>anyone can deploy a token named USDC or LOG"]
    OK --> P["Price shown with a confidence level<br/>high · medium · low · unavailable"]
    W --> N["Cannot overwrite official records<br/>or impersonate verified logos"]
    classDef good fill:#0f766e,stroke:#2dd4bf,color:#ffffff
    classDef bad fill:#7f1d1d,stroke:#fb7185,color:#ffffff
    class OK good
    class W bad
```

***

## 2. Asset Registry & Metadata Safety Controls

1. **Duplicate / Impersonation Prevention:** Official ecosystem tokens and canonical IBC vouchers are explicitly tagged `verified = true` in the Central Asset Registry; unverified user-deployed tokens cannot overwrite official asset records or impersonate verified logos.
2. **Content-Addressed Immutable Media:** Uploaded images pass MIME verification, size bounds, and active-script sanitization (preventing malicious inline SVG XSS), then store by `SHA-256` hash.
3. **EIP-55 Checksum Enforcement:** All EVM addresses normalized across APIs, Token Lists, and UI components adhere strictly to mixed-case EIP-55 checksums.

***

## 3. Price Engine Anti-Manipulation Guarantees

On-chain DEX spot prices are susceptible to flash-loan or micro-pool manipulation if used naively. LOG Chain enforces strict validation rules inside the **Central Price Engine**:

* **External Oracle Anchor First:** Stablecoins (`USDC`) and major external assets prioritize CoinGecko/Coinbase/DefiLlama medians with divergence outlier checks.
* **Liquidity Depth Gates:** Pool-derived prices require minimum USD liquidity thresholds (`>= $2,000` derived, `>= $5,000` anchor) before achieving `medium` or `high` confidence. Pools below threshold are marked `low` (`low_liquidity_below_threshold`) or `unavailable`.
* **Stale-Data Detection:** Feeds older than configured staleness thresholds trigger explicit health warnings (`/api/market/health`) rather than silently serving stale numbers.
* **Blockscout / Wallet Alignment:** Downstream apps receive honest price availability status so explorer portfolio estimates do not display fabricated token valuations.
