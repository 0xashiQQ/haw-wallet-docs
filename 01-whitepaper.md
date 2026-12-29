---
description: Technical whitepaper covering HAW Wallet's post-quantum ML-DSA-44 custody, two-phase crash-safe transaction tickets, Safehouse, Whisk DEX, and read-only OAuth 2.1 MCP platform.
cover: assets/haw-cover-security.png
coverY: 0
---

# HAW Wallet Whitepaper

**Document Version:** 1.0 (Testnet Edition)  
**Product:** HAW Wallet (`HAW INFRA`)  
**Target Network:** Retium Blockchain (`Chain ID 3` Public Testnet, `https://rpc.retium.org`)

---

## 1. Abstract

HAW Wallet (`HAW INFRA`) is an independent, non-custodial Web3 wallet, decentralized trading terminal, smart-contract studio, and AI-ready Model Context Protocol (MCP) platform engineered for the post-quantum Retium blockchain.

Traditional cryptocurrency wallets treat transaction submission as fire-and-forget, rely on classical elliptic-curve signatures vulnerable to future quantum attacks, and either block AI automation completely or expose dangerous signing capabilities without verifiable recovery guarantees. HAW Wallet resolves these gaps through four foundational pillars:

1. **Browser-Isolated Post-Quantum Cryptography:** All seed derivation and **ML-DSA-44** (FIPS 204) transaction signing execute inside a compiled Rust-to-WebAssembly (`wallet-core`) sandbox, backed by `PBKDF2-SHA256` (`310,000` iterations) and authenticated `AES-256-GCM` encryption in IndexedDB.
2. **Crash-Safe Transaction Durability:** Every outbound transaction passes through a two-phase Gateway prepare-and-submit pipeline backed by a Write-Ahead Log (WAL) ledger, canonical submission fingerprinting, and fail-closed quarantine states so ambiguous network timeouts never trigger accidental double-spends.
3. **Unified On-Chain Utility:** Users manage native `RTM`, Retium Dollar (`RTD`) conversions via Safehouse, **Whisk DEX** swaps, liquidity provisioning, LP locking, token launches, and custom WebAssembly smart contract deployments in one demand-loaded application.
4. **Standards-Based Read-Only AI Connectivity:** AI assistants connect via stdio MCP or **OAuth 2.1 + PKCE (`S256`)** Streamable HTTP (`/mcp`) with strict per-tenant isolation and eight read-only tools, while autonomous AI signing (`Channel B`) remains disabled by design until upstream protocol recovery guarantees exist.

---

## 2. The Problem Space

### 2.1 Quantum Vulnerability & Custodial Leakage
Legacy Web3 wallets rely on ECDSA/EdDSA signatures and frequently bridge secrets through background scripts or cloud custodians. On a post-quantum network like Retium, keys and signatures must use standardized lattice cryptography without leaking key material to backend proxies or AI runtimes.

### 2.2 Ambiguous Network Failures & Double-Spend Risk
When a wallet submits a signed transaction and an HTTP timeout or proxy crash occurs mid-flight, naive wallets either mark the transaction failed (encouraging the user to re-sign with a new nonce) or blindly guess success from temporary UI indicators. Both behaviors risk stuck nonces, lost funds, or silent double execution.

### 2.3 Fragmented Ecosystem Workflows
Moving between coin transfers, stable-asset conversions (`RTM <-> RTD`), DEX liquidity, contract deployment, and AI portfolio queries typically requires five separate apps, each introducing new phishing surfaces and inconsistent gas estimates.

### 2.4 Unsafe AI Agent Integrations
Granting LLM agents unrestricted wallet APIs creates catastrophic prompt-injection and key-exfiltration risks. Conversely, forcing users to copy-paste JSON manually breaks everyday productivity.

---

## 3. Core Design Philosophy: "Flow Like Water, Fail Closed"

Every layer of HAW Wallet enforces two rules:

1. **Authoritative Network Truth:** The Retium RPC (`https://rpc.retium.org`) is the sole source of truth for balances, nonces, smart contract state, and settlement finality (`Pending`, `SoftFinal`, `HardFinal`, `Rejected`, `Voided`). Local caches never fabricate finality.
2. **Fail Closed on Ambiguity:** If a cryptographic check, HTTP `Host` / `Origin` / `Sec-Fetch-Site` check, scope validation, or recovery lookup is missing or indeterminate, HAW Wallet halts the transition and surfaces exact recovery state rather than guessing.

---

## 4. Cryptographic & Vault Architecture

### 4.1 Local Vault & Key Custody
- **Key Generation & Recovery:** Supports 12-word and 24-word BIP-39 English mnemonics (`@scure/bip39`), 64-character hex seeds, and portable encrypted backups (`retium.keystore.v1`).
- **Encryption at Rest:** Vault records in IndexedDB use `PBKDF2` (`SHA-256`, `310,000` iterations) and `AES-256-GCM` (`VERSION = 2`) with Additional Authenticated Data (`${version}:${address}`) binding each ciphertext strictly to its account address.
- **Session Hygiene:**
  - Configurable `5-minute` inactivity auto-lock timer (`AUTO_LOCK_MS = 300_000`).
  - Cross-tab lock synchronization via `BroadcastChannel`.
  - Explicit Rust/WASM pointer disposal (`key.free()`) and transient buffer zeroization (`passwordBytes.fill(0)`) on lock, error, or tab switch.

### 4.2 Post-Quantum Signing in Rust/WASM (`wallet-core`)
`wallet-core` wraps `retium-sdk` canonical payload construction and **ML-DSA-44** signing inside WebAssembly:

- `sign_transfer`: Native `RTM` transfers (`18` decimal atomic units).
- `sign_safehouse`: Safehouse `RTM <-> RTD` conversions.
- `sign_call`: Smart contract execution and Whisk DEX actions.
- `sign_deploy`: Compiled WebAssembly smart contract deployment (`8,192 B` metadata limit, `16 KiB` signed JSON cap).
- Stale-session protection: Signing callbacks validate live `session` tokens so a background lock invalidates in-flight approvals immediately.

---

## 5. Transaction Durability & Crash Recovery

HAW Wallet separates signing from network dispatch using a two-phase Gateway ledger (`server.mjs`, `gateway-ledger.mjs`, `gateway-recovery.mjs`):

```mermaid
sequenceDiagram
  participant UI as Browser Local Vault
  participant GW as Wallet Gateway
  participant DB as Durable Ledger (WAL)
  participant RPC as Retium RPC

  UI->>GW: 1. Prepare Ticket (sender, nonce, action)
  GW->>DB: Persist PREPARED ticket + clientAttemptId
  UI->>UI: Sign ML-DSA-44 locally in WASM
  UI->>GW: 2. Submit Signed Envelope (single-use ticket)
  GW->>DB: Mark SUBMITTING -> dispatch to RPC
  GW->>RPC: Broadcast signed transaction
  alt Network returns tx_id
    GW->>DB: Persist upstream_tx_id (ACCEPTED -> SETTLED on HardFinal)
  else Timeout / Drop before tx_id
    GW->>DB: Mark RECOVERY_REQUIRED (quarantined, no blind retry)
  end
```

### Key Safeguards
- **Single-Use Tickets & Write Lock:** Prevents duplicate concurrent submissions for the same attempt.
- **Unattributed Timeout Quarantine:** Attempts ending in `UPSTREAM_SUCCESS_WITHOUT_TX_ID`, `MALFORMED_RESPONSE`, or `RECOVERY_ATTEMPTS_EXHAUSTED` are never silently expired by background cleanup (`autoExpireStaleAttempt`), preventing accidental nonce reuse while an unconfirmed transaction may still exist in flight.
- **On-Chain History Backfill:** Restoring a keystore on a fresh browser automatically fetches confirmed on-chain transactions from Retium RPC, deduplicates by `tx_id`, prioritizes active local pending/recovery records, and sorts confirmed history chronologically descending.

---

## 6. On-Chain Financial & Developer Modules

### 6.1 Safehouse (`RTM <-> RTD`)
Provides direct protocol-level conversion between native `RTM` and Retium Dollar (`RTD`, fixed reference `$1.00` backing on testnet) with explicit fee accounting (`0.05 RTM` gas for `RTM -> RTD`; `0.075 RTD` gas for `RTD -> RTM`) and MAX balance calculations that automatically reserve gas.

### 6.2 Whisk Market & Launchpad
A full-featured DEX suite built directly into the wallet:
- **Swap:** Deterministic quotes (`quotePool`) and strict `minimumReceived` slippage bounds.
- **Market & Liquidity:** Pool discovery across Standard and V2 pools, two-step token approval + LP deposit, proportional removal, and time-locked LP (`Lock LP`).
- **Deploy & Launch:** Permissionless pool creation (`Deploy`), V2 token launches (`Launch`), and fee/holder/community claim verification (`Claims`).

### 6.3 Smart Contract Studio
Supports read/write contract method calls (`Call`) and direct `.wasm` smart contract deployment (`Deploy`), enforcing a `0.50 RTM` (`500,000,000,000,000,000` atomic) deploy weight floor on both the gateway gas proxy and client UI so under-priced estimates never cause silent deployment rejections.

---

## 7. AI Agent Platform & Read-Only MCP Protocol

HAW Wallet treats AI as a **read-only research and quoting co-pilot**, never a key custodian:

- **Eight Read-Only Tools:** `wallet_balance`, `token_holdings`, `contract_inspect`, `contract_query`, `whisk_pools`, `quote_preview`, `safehouse_rate`, and `transaction_status`.
- **Local & Remote Transports:**
  - **Stdio MCP** (`scripts/run-mcp-server.mjs`) for Claude Desktop, Cursor, OpenBot, and OpenCode CLI (stripping `RETIUM_API_KEY` and sensitive env vars).
  - **Streamable HTTP MCP** (`/mcp` on `:8790`) secured with **OAuth 2.1 + PKCE (`S256`)**, RFC 9728/8414 discovery, bounded RFC 7591 registration, audience (`aud`) binding, and HTTP `413` bounded safe-drain protection.
- **Three-Domain Isolation (`ADR-001`):** In production architecture, `wallet_core`, `agent_domain`, and `whisk_market` reside in separate PostgreSQL databases with `FORCE ROW LEVEL SECURITY`, non-owner runtime roles, envelope-encrypted KMS credentials, and transactional outbox relays (zero cross-database SQL or 2PC).
- **Channel B Policy:** Autonomous AI signing (`Channel B`) remains hard-disabled (`writesEnabled: false`, `403 APPROVAL_PROOF_REQUIRED`) until Retium provides upstream `(sender, nonce) -> tx_id` recovery lookup and signed freshness timestamps (`D5`).

---

## 8. Roadmap & Current Verification State

| Phase | Scope | Current Status |
| :--- | :--- | :--- |
| **Local Wallet, Safehouse & Whisk** | Vault WASM, Gateway WAL, Send, Convert, Whisk Swap/LP/Lock/Deploy, Contract Deploy | **Verified Live (`HardFinal` proofs on Chain ID 3)** |
| **Read-Only AI & OAuth 2.1 MCP** | 8 read-only tools, PG17-persisted OAuth 2.1 PKCE, live ML-DSA-44 owner proof, external KMS/WORM mode, and PG17 RLS + PITR drills | **Verified (`PASS` across isolated & Docker suites)** |
| **Whisk `Claims` Live Write** | Live claim execution on an account holding `due > 0` or eligible NFT | **Pending eligible testnet account** |
| **Upstream `D5` & `Channel B`** | `(sender, nonce) -> tx_id` & signed `observed_at_ms` from Retium RPC team | **Blocked on upstream RPC (`Channel B` off)** |
| **Production Cloud (`Step 8`) & Mainnet** | Public HTTPS hosting, cloud KMS, and Mainnet chain launch | **Pending owner hosting & Retium Mainnet** |
