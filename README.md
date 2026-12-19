# Welcome to LOG Chain Documentation

**LOG Chain** is a sovereign **Creator & dApp Launch Studio Chain** built on **Cosmos EVM (`logchain-1` / EVM Chain ID `76401`)**. It pairs native **Cosmos IBC interoperability** and instant CometBFT finality with **full Ethereum EVM smart-contract compatibility**, a centralized Asset Registry & USD Market Oracle, an on-chain AMM (**LOG Swap**), and an integrated **LOG Studio + Market** creation suite designed to let anyone launch tokens, bootstrap instant liquidity pools, deploy ready-made decentralized applications, and connect cross-chain liquidity without fragmenting ecosystems.

```
                   ┌──────────────────────────────────────┐
                   │        ETH / BTC / Cosmos IBC        │
                   └──────────────────┬───────────────────┘
                                      ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│                 LOG CHAIN (logchain-1 · EVM 76401 · CometBFT)               │
│                                                                              │
│  ┌─────────────────┐    ┌──────────────────┐    ┌─────────────────────────┐  │
│  │   LOG Studio    │───▶│  LOG Swap AMM    │───▶│  Central Asset Registry │  │
│  │ Token Factory & │    │ Swaps & LP Pools │    │  Media & USD Oracle API │  │
│  │ Bonding Market  │    │   (Router02)     │    │   (swap.uselog.xyz)     │  │
│  └────────┬────────┘    └────────┬─────────┘    └────────────┬────────────┘  │
│           │                      │                           │               │
│           ▼                      ▼                           ▼               │
│  ┌─────────────────────────────────────────────────────────────────────────┐ │
│  │                 Centralized Fee Collector & xLOG Flywheel               │ │
│  │    40% xLOG Real Yield · 30% LOG Buyback & Burn · 20% Staking · 10% Dev │ │
│  └─────────────────────────────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────────────────────────┘
```

## Official Ecosystem Portals

| Resource | Purpose | URL |
|---|---|---|
| **Main Website** | Ecosystem overview & network telemetry | `https://uselog.xyz` |
| **LOG Swap DEX** | Token swaps, Pro TradingView charts, Liquidity & Analytics | `https://swap.uselog.xyz` |
| **Blockscout Explorer** | EVM blocks, verified contracts & token analytics | `https://scan.uselog.xyz` |
| **Cosmos Explorer** | Validator set, PoS staking, governance & IBC | `https://cosmos.explorer.uselog.xyz/logchain` |
| **Join / Builder Portal** | Email Waitlist, Developer Grants & Validator Applications | `https://join.uselog.xyz` |
| **JSON-RPC / WebSocket** | EVM RPC for MetaMask, Foundry, Viem & Hardhat | `https://rpc.uselog.xyz` / `wss://ws.uselog.xyz` |
| **GitHub Organization** | Open-source repositories & protocol specifications | `https://github.com/uselog-org` |

## Documentation Status Indicators

Throughout these docs, components are clearly labeled by lifecycle status:
- **Live on Mainnet:** Production infrastructure deployed and operating on Chain ID `76401` (`logchain-1`).
- **In Active Development / Roadmap:** Smart contracts and modules being built for upcoming ecosystem releases (clearly noted so builders and partners always have an exact picture of live vs. planned functionality).
