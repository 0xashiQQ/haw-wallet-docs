# FAQ & Roadmap

---

## 1. Frequently Asked Questions (Plain Language)

### Does HAW Wallet ever send my seed phrase or password to a server?
No. Your recovery phrase, password, and **ML-DSA-44** private key stay inside your browser's Local Vault (`IndexedDB` + WebAssembly). Only the finished cryptographic signature leaves your browser when you confirm a transaction.

### Is HAW Wallet the same as Retium's official wallet?
No. HAW Wallet (`HAW INFRA`) is an independent wallet and DEX platform built specifically for the Retium blockchain (`Chain ID 3` testnet at `https://rpc.retium.org`).

### What happens if my internet drops right after I click Confirm?
Your wallet does **not** blindly send the transaction a second time. The Gateway Ledger locks that attempt in a recovery state (`RECOVERY_REQUIRED` / `uncertain`) so you can safely check its real on-chain status without risking a double-spend.

### Why is AI access read-only right now?
AI assistants (Claude, Cursor, OpenCode, ChatGPT) can read your balances, tokens, Whisk quotes, and transaction status safely today. Autonomous AI transaction signing (`Channel B`) is intentionally kept turned off until the Retium blockchain team ships two upstream recovery guarantees (`D5`: querying transactions by `(sender, nonce)` and signed freshness timestamps).

### What are `RTM` and `RTD`?
- **`RTM`** is the native coin of the Retium network (`18` decimal places).
- **`RTD` (Retium Dollar)** is the Safehouse stable asset (`$1.00` fixed reference on testnet) that you can convert to and from `RTM` inside the **Convert** tab.

---

## 2. Verified Milestones vs. Upcoming Roadmap

| Milestone | Status | Notes |
| :--- | :--- | :--- |
| **Core Wallet & Local Vault (WASM)** | **Completed & Audited** | 12/24-word BIP-39, `retium.keystore.v1` restore, multi-account, `PBKDF2 310k` + `AES-256-GCM AAD`, ML-DSA-44 signing |
| **Browser Extension (`v0.1.11` MV3)** | **Completed & Audited** | Chromium & Firefox MV3 Popup + Side Panel, `window.retium` dApp bridge, `haw-relay`, live isolated Chromium QA verified |
| **Live Testnet Transactions (`HardFinal`)** | **Verified Live** | Send `RTM`, Safehouse `RTM <-> RTD`, Whisk Swap, Add LP, Lock LP, and Contract Deploy (`0.50 RTM` floor) all settled `HardFinal` on `Chain ID 3` |
| **Read-Only AI & OAuth 2.1 MCP** | **Completed & Audited** | 8 read-only tools, stdio + Streamable HTTP `/mcp`, OAuth 2.1 PKCE `S256` (PG17 persisted), live ML-DSA-44 owner proof, external KMS/WORM mode, and 251 Gate C invariants |
| **GitHub Repository Backup** | **Completed** | Private repositories pushed to GitHub (`0xashiQQ/haw-wallet` @ `d35919c`, `0xashiQQ/haw-wallet-agent` @ `26a5ead`) |
| **Whisk `Claims` Live Write** | **Pending Eligible Wallet** | Requires a testnet account holding `due > 0` fee credit, V2 `holder_due`, or an eligible Community NFT |
| **Retium `D5` Upstream & `Channel B`** | **Externally Blocked** | Waiting on Retium RPC `(sender, nonce) -> tx_id` lookup and signed `observed_at_ms` before any owner-approved `Channel B` activation |
| **Public HTTPS Cloud Hosting (`Step 8`)** | **Planned** | VPS/cloud deployment with TLS + cloud KMS for remote ChatGPT/Claude Web MCP connectors |
| **Mainnet Launch** | **Gated** | Waits for Retium network Mainnet launch and explicit owner security go-live sign-off |
