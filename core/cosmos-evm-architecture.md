# Cosmos EVM Execution & Consensus

LOG Chain (`logchain-1` / EVM `76401`) runs **Cosmos SDK `v0.54.3`**, **CometBFT `v0.39.0`**, **IBC-Go `v10.0.0`**, and the **Cosmos EVM (`x/vm`)** execution environment inside a single unified state machine.

---

## 1. Dual-Interface Architecture

Unlike rollups that bolt EVM compatibility onto a centralized sequencer or separate bridge contracts, LOG Chain executes Cosmos transactions and Ethereum transactions inside the **same block and validator consensus set**:

```
┌──────────────────────────────────┐       ┌──────────────────────────────────┐
│     Ethereum JSON-RPC Client     │       │       Cosmos gRPC / REST         │
│ (MetaMask, Foundry, Viem, Wagmi) │       │ (Keplr, Leap, Hermes IBC, CLI)   │
└────────────────┬─────────────────┘       └────────────────┬─────────────────┘
                 │ EIP-1559 / Legacy Tx                      │ MsgSend / MsgDelegate / IBC
                 ▼                                           ▼
        ┌────────────────────────────────────────────────────────────┐
        │               LOG Chain AnteHandler & Mempool              │
        │   Chain ID Check (76401) · Sequence · Dynamic Fee Market   │
        └────────────────────────────┬───────────────────────────────┘
                                     ▼
        ┌────────────────────────────────────────────────────────────┐
        │                 CometBFT Consensus Engine                  │
        │          Byzantine Fault Tolerant Finality (~BFT)          │
        └────────────────────────────┬───────────────────────────────┘
                                     ▼
        ┌────────────────────────────────────────────────────────────┐
        │           Unified State (x/vm + x/bank + x/erc20)          │
        │  Solidity Contracts · ERC-20 <-> IBC Denom Bridge Mapping  │
        └────────────────────────────────────────────────────────────┘
```

### Key Properties
- **Single Account Balance (`alog`):** Whether you inspect an address from `scan.uselog.xyz` (EVM hex `0x...`) or `cosmos.explorer.uselog.xyz` (Bech32 `log1...`), both views read the exact same underlying `x/bank` `alog` ledger via BIP-44 `coin_type: 60`.
- **Single-Slot Finality:** Transactions confirmed in a CometBFT block are finalized immediately—no 7-day optimistic challenge windows or probabilistic reorgs.
- **Native Precompiles & `x/erc20`:** Standard Solidity contracts interact seamlessly with bridged Cosmos IBC tokens (such as IBC `USDC`) via registered `ERC20MinterBurnerDecimals` token pairs.

---

## 2. Dynamic Fee Market (`x/feemarket`)

LOG Chain implements EIP-1559 style dynamic base fees backed by the `x/feemarket` module:
- **Standard Base Fee:** Adjusts automatically with block gas utilization up to the block gas limit (`60,000,000` gas).
- **Recommended Gas Steps (Wallets & Tooling):**
  - Low: `1.5 Gwei`
  - Standard / Average: `2.5 Gwei`
  - High / Priority: `5.0 Gwei`

---

## 3. JSON-RPC & WebSocket Support

Full Ethereum JSON-RPC compliance (`eth_*`, `net_*`, `web3_*`, `txpool_*`, `debug_*` where enabled, plus `eth_subscribe` logs and newHeads over `wss://ws.uselog.xyz`) ensures zero-friction compatibility with:
- **MetaMask & WalletConnect / Reown AppKit**
- **Viem & Wagmi (`logChain` definition)**
- **Foundry (`forge`, `cast`, `anvil` fork) and Hardhat**
- **Blockscout Indexing & Contract Verification** (`Sourcify` / EVM bytecode verification)
