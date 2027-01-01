# ⛓️ Dynamic Interconnection Blockchain

> Educational, in-memory experiment with a toy blockchain and ephemeral local state channels. **All balances and mining rewards are fictional demo units, not money.** This is not an audited cryptocurrency, payment service, production consensus system, or secure state-channel implementation.

[![Node.js](https://img.shields.io/badge/Node.js-18%2B-green?logo=node.js)](https://nodejs.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Architecture: Hybrid](https://img.shields.io/badge/Architecture-Hybrid%20Blockchain-purple)]()
[![GitHub Sponsors](https://img.shields.io/badge/Sponsor-%E2%9D%A4-pink?logo=github-sponsors)](https://github.com/sponsors/ziuus)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](./CONTRIBUTING.md)

---

## 🧠 The Problem

Traditional blockchains suffer from the **scalability trilemma**: as transaction volume grows, the network faces:

- ⏱️ **Congestion** — mempool backlogs, slow confirmations
- 💸 **High fees** — gas wars during peak load
- 📉 **Degraded throughput** — Bitcoin ~7 TPS, Ethereum ~15–30 TPS

## 💡 The Solution: Ephemeral Off-Chain Channels

This model introduces **Dynamic Interconnection Channels** — ephemeral, bilateral state channels that:

1. **Record** a simulated channel opening and initial balances (one toy transaction)
2. **Update** fictional balances in memory
3. **Record** the final simulated state (one toy transaction)

This prototype demonstrates the shape of the workflow, not enforceable locking, measured distributed-network throughput, or cryptographic finality.

---

## 📊 Benchmark Scope

The included local benchmark measures toy code paths. It does not measure distributed
network throughput, actual fees, or production security; sub-timer durations must
not be interpreted as infinite TPS.

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────┐
│                    REST API Layer                    │
│              Express HTTP (port 3000+)               │
└──────────────────────┬──────────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────────┐
│                    Node Layer                        │
│         Identity · Peers · State Management          │
└────────────┬─────────────────────┬──────────────────┘
             │                     │
┌────────────▼──────┐  ┌──────────▼──────────────────┐
│   Main Chain      │  │   Ephemeral Channel Layer    │
│  Block · PoW      │  │  Channel · ChannelManager    │
│  Merkle · Txs     │  │  Off-chain State · Settle    │
└────────────┬──────┘  └──────────────────────────────┘
             │
┌────────────▼──────────────────────────────────────┐
│                  P2P Network Layer                  │
│            WebSocket Gossip Protocol                │
└────────────────────────────────────────────────────┘
```

### Module Map

| Path | Responsibility |
|------|---------------|
| `core/Block.js` | Block structure, PoW mining, Merkle root |
| `core/Blockchain.js` | Chain management, validation, balance tracking |
| `core/Transaction.js` | Transaction format, hashing, signature validation |
| `ephemeral/Channel.js` | Bilateral off-chain state channel lifecycle |
| `ephemeral/ChannelManager.js` | Multi-channel orchestration per node |
| `network/Node.js` | Node identity, peer management, state |
| `network/P2P.js` | WebSocket-based P2P gossip protocol |
| `api/server.js` | REST API (blockchain, channels, mining, P2P) |
| `simulation/runNetwork.js` | Multi-node network simulation |
| `simulation/benchmark.js` | Throughput comparison benchmark |

---

## 🚀 Quick Start

### Prerequisites

- Node.js 18+
- pnpm (`npm install -g pnpm`)

### Install

```bash
git clone https://github.com/ziuus/Dynamic-Blockchain.git
cd Dynamic-Blockchain
pnpm install
```

### Run the API Server

```bash
pnpm start
# Local demo dashboard/API: http://127.0.0.1:3000
```

The local start command opens a new in-memory toy ledger, with no peer networking.
Use **Queue Demo Transaction**, then **Mine Block**, or **Open Channel** with
fictional whole units. Empty mining is a no-op. A restart discards state. Do not
expose this unauthenticated experimental API or use actual funds.

### Run the Network Simulation (3 nodes)

```bash
pnpm simulate
# Spins up 3 nodes with P2P sync, channels, and mining
```

### Run the Benchmark

```bash
pnpm benchmark
# Compares main chain TPS vs ephemeral channel TPS
```

---

## 🔌 REST API Reference

### Blockchain

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/blockchain` | Full chain state |
| `GET` | `/api/blockchain/height` | Current block height |
| `GET` | `/api/blockchain/valid` | Chain validity check |
| `GET` | `/api/block/:index` | Block by index |

### Transactions

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/transactions` | Submit a transaction |
| `GET` | `/api/transactions/pending` | Mempool |
| `GET` | `/api/transactions/history/:address` | Address history |
| `POST` | `/api/mine` | Mine pending transactions |
| `GET` | `/api/balance/:address` | Address balance |

### Ephemeral Channels

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/channels` | Open a new channel |
| `GET` | `/api/channels` | List all channels |
| `GET` | `/api/channels/:id` | Channel details |
| `GET` | `/api/channels/for/:address` | Channels for address |
| `POST` | `/api/channels/:id/transactions` | Off-chain transaction |
| `POST` | `/api/channels/:id/settle` | Settle channel on-chain |
| `POST` | `/api/channels/:id/close` | Force close channel |
| `GET` | `/api/channels/stats` | Channel statistics |

### Node & P2P

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/node/status` | Node health & stats |
| `GET` | `/api/p2p/peers` | Connected peers |
| `POST` | `/api/p2p/connect` | Connect to peer |
| `POST` | `/api/p2p/sync` | Trigger sync |
| `GET` | `/api/health` | Health check |

---

## 🔬 How Ephemeral Channels Work

```
Alice                    Channel Contract              Bob
  │                           │                         │
  │──── open(1000, 1000) ────►│                         │
  │                           │◄── open(1000, 1000) ────│
  │                           │  [On-chain: 1 tx]        │
  │                                                      │
  │◄──────────────── off-chain transactions ────────────►│
  │   (tx1: Alice→Bob 50)  (tx2: Bob→Alice 20)  ...     │
  │   [Instant, zero fees, unlimited]                    │
  │                                                      │
  │──── settle() ──────────────────────────────────────►│
  │   [On-chain: 1 settlement tx with final balances]   │
```

**Security:** All off-chain state is cryptographically signed. Either party can force-close using the latest agreed state at any time.

---

## 🗺️ Roadmap

- [x] Core blockchain (PoW, Merkle, validation)
- [x] Ephemeral state channels
- [x] P2P WebSocket gossip
- [x] REST API
- [x] Simulation & benchmark suite
- [ ] Dashboard UI (real-time network visualizer)
- [ ] Proof-of-Stake consensus layer
- [ ] Multi-hop channel routing (payment network)
- [ ] RSA keypair-based transaction signing
- [ ] Persistent storage (LevelDB)
- [ ] Docker / multi-node devnet setup

---

## 📁 Project Structure

```
Dynamic-Blockchain/
├── core/
│   ├── Block.js           # Block with PoW + Merkle root
│   ├── Blockchain.js      # Main chain state machine
│   └── Transaction.js     # Transaction format & validation
├── ephemeral/
│   ├── Channel.js         # Off-chain state channel
│   └── ChannelManager.js  # Channel lifecycle manager
├── network/
│   ├── Node.js            # P2P node identity & state
│   └── P2P.js             # WebSocket gossip protocol
├── api/
│   └── server.js          # Express REST API
├── simulation/
│   ├── runNetwork.js      # 3-node network simulator
│   └── benchmark.js       # Throughput benchmarking
├── docs/
│   └── ARCHITECTURE.md    # Deep-dive architecture docs
├── .gitignore
├── package.json
└── README.md
```

---

## 🤝 Contributing

All contributions are welcome — from beginners to experts. You don't need to know everything about blockchain to help!

**Ways to contribute:**

| Type | How |
|------|-----|
| 🐛 Bug report | [Open an issue](https://github.com/ziuus/Dynamic-Blockchain/issues/new) |
| 💡 Feature idea | [Start a discussion](https://github.com/ziuus/Dynamic-Blockchain/discussions) |
| 🔧 Code | Fork → branch → PR (see [CONTRIBUTING.md](./CONTRIBUTING.md)) |
| 📖 Docs | Fix typos, improve explanations, add examples |
| ⭐ Star | Helps the project get discovered — much appreciated! |

---

## 💖 Support the Project

This is an independent open-source project built and maintained in spare time. If it's useful to you — or you just want to see it grow — any support means a lot:

- ⭐ **Star the repo** — it's free and helps enormously with discovery
- 🐦 **Share it** — tweet it, post it, tell a friend
- 💰 **Sponsor** — [github.com/sponsors/ziuus](https://github.com/sponsors/ziuus)
- 🛠️ **Contribute** — code, docs, tests, ideas — all welcome
- 🐛 **Report bugs** — helps everyone using the project

> Every star, share, and contribution directly funds time to work on the roadmap:
> PoS consensus · LevelDB storage · multi-hop routing · test suite · Docker devnet

---

## 📄 License

MIT © [ziuus](https://github.com/ziuus)
