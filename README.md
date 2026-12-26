---
description: Post-quantum self-custody wallet, Safehouse converter, Whisk DEX, smart-contract studio, and read-only OAuth 2.1 AI gateway built on Retium (Chain ID 3).
cover: assets/haw-cover-hero.png
coverY: 0
---

# HAW Wallet (`HAW INFRA`)

**Your keys. Your coins. Post-quantum self-custody, Safehouse conversion, Whisk DEX, Smart Contract Studio, and read-only AI connectivity built on the Retium network.**

![ML-DSA-44](https://img.shields.io/badge/Post--Quantum-ML--DSA--44%20(FIPS%20204)-FF5C1A?style=for-the-badge&labelColor=0A0D14)
![OAuth 2.1](https://img.shields.io/badge/AI%20Gateway-OAuth%202.1%20PKCE%20S256-1D5BFF?style=for-the-badge&labelColor=0A0D14)
![HardFinal](https://img.shields.io/badge/Testnet%20Chain%203-HardFinal%20Verified-00D65B?style=for-the-badge&labelColor=0A0D14)

> [!NOTE]
> **Independent Product Identity:** HAW Wallet (`HAW INFRA`) is an independent, non-custodial wallet and decentralized platform built for the **Retium** blockchain (`Chain ID 3` public testnet via `https://rpc.retium.org`). It is an independent integration, separate from Retium's native wallet tools.

---

## Why HAW Wallet Exists

Most crypto wallets force a tradeoff between security, speed, and usability. Either you juggle fragmented tools for sending coins, swapping tokens, deploying smart contracts, and checking on-chain receipts, or you hand keys to third-party servers.

**HAW Wallet brings eight core workflows into one demand-loaded, post-quantum interface without ever letting your keys leave your browser:**

| Pillar | What It Does | Security Guarantee |
| :--- | :--- | :--- |
| **Local Vault (WASM)** | Creates, imports, and unlocks 12/24-word BIP-39 or `retium.keystore.v1` accounts | **ML-DSA-44** (FIPS 204) keys encrypted locally (`PBKDF2` `310,000` rounds + `AES-256-GCM`) |
| **Durable Send & Activity** | Sends `RTM` / RCP-20 tokens, auto-backfills confirmed history, and tracks finality | Two-phase gateway tickets + crash-recovery ledger (`HardFinal` proof required) |
| **Verify Inspector** | Inspects any `tx_id` directly against the Retium RPC | Live finality (`Pending`, `SoftFinal`, `HardFinal`, `Rejected`, `Voided`) |
| **Safehouse (`RTM <-> RTD`)** | Converts between native `RTM` and Retium Dollar (`RTD`) | Explicit fixed gas floors (`0.05 RTM` / `0.075 RTD`) enforced pre-sign |
| **Whisk Market & Launchpad** | Swaps tokens, adds/locks LP, deploys pools, launches V2 tokens, and checks claims | Exact `minimumReceived` slippage previews + multi-step guarded execution |
| **Contract Studio** | Calls contract methods and deploys compiled `.wasm` smart contracts | `8,192 B` metadata cap, `16 KiB` signed JSON cap, `0.50 RTM` deploy fee floor |
| **Read-Only AI & MCP** | Connects Claude, Cursor, OpenCode, or ChatGPT to inspect balances, pools, and txs | OAuth 2.1 + PKCE (`S256`) & strict `writesEnabled: false` (`Channel B` locked off) |

---

## At a Glance: Architecture Flow

```mermaid
flowchart LR
  User["User Browser (Local Vault WASM)"] -->|Signs ML-DSA-44 locally| Gateway["Wallet Gateway (:8787)"]
  Gateway -->|Durable tickets & WAL| Ledger["SQLite / PostgreSQL Ledger"]
  Gateway -->|Submits signed tx| RPC["Retium RPC (Chain ID 3)"]
  AI["AI Clients (Claude / Cursor / OpenCode)"] -->|OAuth 2.1 PKCE / Stdio MCP| MCP["Agent & MCP Gateway (:8788 / :8790)"]
  MCP -->|Read-only queries| RPC
```

---

## Quick Navigation

- **New to HAW Wallet?** Start with [Getting Started & Vault Setup](02-getting-started.md).
- **Looking for the full product thesis and technical model?** Read the [HAW Wallet Whitepaper](01-whitepaper.md).
- **Exploring trading, LP locking, and token launches?** Check [Whisk Market & Launchpad](04-whisk-market.md).
- **Connecting an AI assistant safely?** Follow [AI Agent & Read-Only MCP](05-ai-agent-and-mcp.md).
- **Auditing the cryptography and isolation model?** Jump to [Security & System Architecture](06-security-and-architecture.md).
