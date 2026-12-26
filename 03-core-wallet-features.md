# Core Wallet, Safehouse & Contracts

Once your wallet is unlocked, HAW Wallet gives you eight focused workspaces in the navigation bar. This page covers **Wallet**, **Activity**, **Verify**, **Convert (Safehouse)**, **Contracts**, and **Settings**.

---

## 1. Wallet (Balances, Send & Receive)

### Balances & Assets
- Displays your live native **RTM** balance (`18` decimals), **RTD** balance, and **RCP-20 contract tokens** queried from Retium RPC.
- **Receive:** Shows your canonical `rete...` address, a one-click Copy button, and a clean address-only QR code.

### Sending `RTM` or Tokens
1. Choose the asset (**RTM** or an RCP-20 token), recipient `rete...` address, and amount (or click **MAX**, which reserves fixed network gas automatically).
2. Click **Review & Send** to prepare a gateway ticket.
3. Confirm with the **Hold-to-Confirm** safety control.
4. Your browser signs the canonical transaction locally with **ML-DSA-44** and submits the single-use ticket through the Wallet Gateway.

{% hint style="info" %}
**If a network hiccup happens mid-send:** HAW Wallet keeps the attempt visible in a recovery banner (`Check status` / `Dismiss`) rather than guessing. Clicking `Check status` verifies the real state on Retium RPC before clearing anything, and async status checks never wipe a newer transaction you started afterward.
{% endhint %}

---

## 2. Activity & Transaction Verification

### Activity Tab
- Combines live local submission tracking (`Pending`, `Submitted`, `Confirming`, `SoftFinal`, `HardFinal`, `Rejected`, `Voided`) with **automatic on-chain history backfill** after a fresh restore.
- Confirmed transactions are deduplicated by `tx_id` (preserving active local pending/recovery records at the top, followed by confirmed history sorted newest-first).

### Verify Transaction Tab (`TRANSACTION INSPECTOR`)
- Paste any `tx_id` to inspect its authoritative on-chain record from Retium RPC:
  - **Consensus Finality:** `Pending`, `SoftFinal`, `HardFinal`, `Rejected` (contract error, nonce/gas consumed), or `Voided` (never executed, zero gas charged).
  - **Execution Details:** Block ID, nonce, sender, recipient, gas fee, and execution status.

---

## 3. Convert (`SAFEHOUSE CONVERSION`: `RTM <-> RTD`)

Safehouse lets you convert between native **RTM** and **Retium Dollar (`RTD`)** directly at the protocol level:

| Direction | Gas Fee Currency | Fixed Gas Fee |
| :--- | :--- | :--- |
| **RTM -> RTD** (`safehouse_buy` / sell RTM) | Paid in `RTM` | `0.05 RTM` (`50,000,000,000,000,000` atomic) |
| **RTD -> RTM** (`safehouse_sell` / buy RTM) | Paid in `RTD` | `0.075 RTD` (`75,000,000,000,000,000` atomic) |

- Using **MAX** reserves the exact gas in the appropriate fee currency (`RTM` or `RTD`) automatically.

---

## 4. Contracts Studio (`CONTRACT INTERACTION`)

Built for builders and power users interacting directly with Retium WebAssembly smart contracts:

### Call Contract
- Enter a `contract_id`, method name, JSON/string arguments, and optional `RTM` value.
- Supports **read/query** inspection as well as signed state-changing contract calls.

### Deploy Contract
- Upload a compiled `.wasm` smart contract binary and optional JSON metadata (`MAX_DEPLOY_METADATA_BYTES = 8,192 bytes`).
- HAW Wallet runs `preflight_deploy` inside `wallet-core` WASM and enforces a **`0.50 RTM` (`500,000,000,000,000,000` atomic) deploy fee floor** across both the gateway `/api/gas/estimate` proxy and the UI so deployments are never under-priced.
- On `HardFinal`, the wallet displays the newly deployed `contract_id` and `code_hash` receipt.

---

## 5. Settings

- **Vault Accounts:** Switch active accounts, add new accounts, or export encrypted `retium.keystore.v1` JSON backups.
- **Security Controls:** Toggle the 5-minute auto-lock timer or lock immediately (`Lock Vault`).
- **Network Info:** Displays the active Retium RPC endpoint (`https://rpc.retium.org`) and chain (`Chain ID 3`).
