---
keywords:
  - alog
  - xLOG
  - WLOG
  - bonding curve
  - price confidence
description: >-
  Plain-language definitions of LOG Chain terms such as alog, WLOG, xLOG, IBC,
  bonding curve and price confidence.
icon: book-bookmark
---

# Glossary

* **AMM (automated market maker):** A smart contract pool that lets people swap tokens without an order book. LOG Swap uses the constant-product rule `x * y = k`.
* **alog:** The smallest unit of LOG. 1 LOG = 10^18 alog.
* **Bonding curve:** A pricing rule used in LOG Market. The price rises along a curve as more of a token is bought. When enough funds are raised, the token moves into an AMM pool.
* **Central Asset Registry:** The asset database at `swap.uselog.xyz/api/assets`. It lists ERC-20 tokens, native LOG, wrapped assets, IBC tokens, LP tokens and NFTs.
* **Fee Collector (planned):** A contract that gathers protocol fees from LOG Swap, LOG Studio, bridges and farming, and splits them between xLOG stakers, LOG buyback and burn, validators and the grant treasury.
* **CometBFT:** The consensus engine of LOG Chain. Blocks finalize immediately.
* **Cosmos EVM:** The module that runs Ethereum transactions (`0x...`), EIP-1559 fees and Solidity contracts on Cosmos SDK state.
* **IBC (Inter-Blockchain Communication):** The protocol that moves tokens and messages between LOG Chain and other Cosmos chains.
* **LP token (UNI-V2):** The token you receive for adding liquidity. It represents your share of the pool and the 0.30% swap fees the pool has earned.
* **Price confidence:** A label on each USD price: `high`, `medium`, `low` or `unavailable`. It reflects pool depth and agreement between outside sources.
* **Slippage tolerance:** The largest price change you accept between the quote and the final trade (`0.1%`, `0.5%`, `1.0%` or a custom value).
* **WLOG (Wrapped LOG):** The ERC-20 version of LOG, at `0xDEA58ba8D4C6DDdf2795c75aCA45Cf97Df953584`. Pools use it because they trade ERC-20 tokens.
* **xLOG (planned):** A non-transferable escrowed token you get by locking LOG. It gives a share of fees and a say in governance.
