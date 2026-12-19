# Frequently Asked Questions (FAQ)

### What is LOG Chain?
LOG Chain is a dual-runtime **Cosmos SDK + full EVM Layer-1 blockchain** (`logchain-1` / EVM Chain ID `76401`) purpose-built as a **Creator & dApp Launch Studio Chain** with native Cosmos IBC interoperability and unified DEX liquidity.

---

### Can I use MetaMask and standard Solidity tools like Foundry and Hardhat?
Yes. LOG Chain runs full EVM compatibility (`chainId: 76401`, `coin_type: 60`) with `Multicall3` pre-deployed at genesis (`0xcA11bde05977b3631167028862bE2a173976CA11`). You can deploy Solidity contracts, verify source code on [scan.uselog.xyz](https://scan.uselog.xyz), and sign transactions via MetaMask, Rabby, or WalletConnect.

---

### Why do I have both a `0x...` address and a `log1...` address?
They are two encodings of the same underlying `secp256k1` public key hash (`ethsecp256k1`). Smart contracts, MetaMask, and Blockscout use the `0x...` hex representation, while Cosmos modules (staking, governance, IBC relayers) use `log1...` Bech32 encoding.

---

### How are USD prices calculated on LOG Swap and Blockscout?
Prices are served by a single **Central Price Engine** (`swap.uselog.xyz/api/prices`) combining CoinGecko, Coinbase, and DefiLlama external oracle feeds with live AMM liquidity pools (`USDC/WLOG`, `MUZ/WLOG`), filtered by strict minimum TVL confidence gates (`high`, `medium`, `low`, `unavailable`). Thin or easily manipulated pools are never promoted as authoritative USD market prices.

---

### Are `LOG Studio`, `LOG Market`, `xLOG`, and the Ethereum/Bitcoin bridges live right now?
* **Live on Mainnet today:** LOG Chain L1 (`logchain-1` / `76401`), CometBFT PoS consensus, Injective IBC `USDC` bridge (`channel-0`), LOG Swap AMM (`swap.uselog.xyz`), Blockscout Explorer (`scan.uselog.xyz`), Ping.pub Cosmos Explorer, Central Asset Registry & USD Price Engine, and Ecosystem Intake Portals (`join.uselog.xyz`).
* **Active Roadmap (V2–V3):** `LOG Studio` (No-Code Token Factory & dApp Builder), `LOG Market` (Bonding-Curve Launchpad), `xLOG` escrowed fee-sharing, LP Farming Gauges, the `Centralized Fee Collector`, and Ethereum/Bitcoin canonical bridges. Always check [Network Coordinates](../overview/network-and-contracts.md) for verified live contract addresses.

---

### Where can developers and validators apply to join the ecosystem?
* **General Updates & Waitlist:** [https://join.uselog.xyz](https://join.uselog.xyz)
* **Builders & Studio Cohort:** [https://join.uselog.xyz/developers](https://join.uselog.xyz/developers)
* **Validator Node Operators:** [https://join.uselog.xyz/validators](https://join.uselog.xyz/validators)
