---
description: Deep-dive into HAW Wallet's browser trust boundary, PBKDF2 + AES-256-GCM AAD encryption, crash quarantine ledger, three-domain PostgreSQL RLS isolation, and HTTP hardening.
cover: assets/haw-cover-security.png
coverY: 0
---

# Security & System Architecture

HAW Wallet is engineered from first principles around strict trust boundaries, post-quantum cryptography, fail-closed crash recovery, and defense-in-depth backend isolation.

---

## 1. End-to-End Trust Boundaries

```mermaid
flowchart TB
  subgraph Browser["Browser Trust Boundary (Zero Key Export)"]
    UI["React + TypeScript UI (Demand-Loaded)"]
    Vault["IndexedDB Local Vault (PBKDF2 310k + AES-256-GCM AAD)"]
    WASM["wallet-core Rust/WASM (ML-DSA-44 FIPS 204)"]
    UI --> Vault
    Vault --> WASM
  end

  subgraph LocalServices["Gateway & Agent Boundaries"]
    GW["Wallet Gateway (:8787) + SQLite WAL Ledger"]
    AG["Agent Gateway (:8788) — Read-Only Capability Proxy"]
    MCP["MCP / OAuth 2.1 Server (:8790) + PostgreSQL RLS"]
  end

  subgraph Network["Authoritative Network Truth"]
    RPC["Retium RPC (https://rpc.retium.org, Chain ID 3)"]
  end

  WASM -->|Signed ML-DSA-44 envelope only| GW
  GW --> RPC
  AG --> RPC
  MCP --> AG
```

---

## 2. Browser Vault & Post-Quantum Cryptography

| Layer | Implementation Details |
| :--- | :--- |
| **Signature Scheme** | **ML-DSA-44** (FIPS 204 post-quantum lattice signatures) compiled from Rust (`wallet-core` + `retium-sdk`) to `wasm32-unknown-unknown` |
| **Address Derivation** | BLAKE3 / SDK key hash formatted as `rete...` |
| **Vault KDF** | `PBKDF2-HMAC-SHA256` with **`310,000` iterations**; password byte buffers zeroized (`passwordBytes.fill(0)`) in `finally` |
| **Vault Cipher** | `AES-256-GCM` (`VERSION = 2`) with Additional Authenticated Data (`${version}:${address}`) binding ciphertext to the exact address |
| **Keystore Format** | Portable encrypted JSON (`retium.keystore.v1`, `aadVersion = 1`) |
| **Payload Caps** | `MAX_DEPLOY_METADATA_BYTES = 8,192 B`; `MAX_JSON_PAYLOAD_BYTES = 16,384 B` |
| **Auto-Lock & Disposal** | `5-minute` inactivity lock + multi-tab `BroadcastChannel` sync + explicit WASM pointer cleanup (`key.free()`) |

---

## 3. Crash-Safe Wallet Gateway & Recovery Ledger

`server.mjs`, `gateway-ledger.mjs`, and `gateway-recovery.mjs` guarantee that network crashes never cause silent double-spends:

1. **Two-Phase Single-Use Tickets:** Every state-changing action obtains a single-use prepared ticket (`PREPARED`) before local signing, transitions atomically to `SUBMITTING`, and records the authoritative `tx_id` (`ACCEPTED` -> `SETTLED` on `HardFinal`).
2. **Quarantine Instead of Blind Resubmission:** If the upstream RPC times out or drops before returning a `tx_id` (`UPSTREAM_SUCCESS_WITHOUT_TX_ID`, `MALFORMED_RESPONSE`, `RECOVERY_ATTEMPTS_EXHAUSTED`), the ticket transitions to `RECOVERY_REQUIRED` and is excluded from `autoExpireStaleAttempt` background cleanup until reconciled.
3. **Persistence-Failure Transparency:** If local ledger persistence fails (`ledger_persisted === false` or `tx_id_persisted === false`), the UI surfaces an explicit warning rather than clearing the active attempt banner.

---

## 4. Three-Domain Production Isolation (`ADR-001`)

The production platform separates state into three isolated PostgreSQL databases within a cluster (while retaining local SQLite WAL `gateway.db` `SCHEMA_VERSION = 4` for standalone Wallet Core sovereignty under `ADR-001a`):

- **Database 1 (`wallet_core`):** Accounts, fingerprints, single-use tickets, and recovery state.
- **Database 2 (`agent_domain`):** OAuth clients, pairings, policies, KMS-envelope secrets (with AAD & DEK rotation), audit logs, and outbox relays.
- **Database 3 (`whisk_market`):** Pool snapshots, quotes, and launchpad metadata.

### PostgreSQL Multi-Tenant Safeguards
- **Separate Schema Owners vs. Runtime Roles:** Runtime roles (`*_svc_role`) have zero `SUPERUSER` or `BYPASSRLS` privileges and never own protected tables.
- **`FORCE ROW LEVEL SECURITY`:** Every multi-tenant table binds `tenant_id` to transaction-local `SET LOCAL app.current_tenant_id` and fails closed (returning zero rows) if unset.
- **Transactional Outbox (`SKIP LOCKED` + DLQ):** Cross-domain events flow asynchronously via outbox tables with idempotency deduplication and dead-letter handling (zero 2PC or cross-DB SQL).

---

## 5. HTTP, Origin & Secret-Redaction Hardening

- **Single Raw `Host` & Cross-Site Checks:** Rejects duplicate raw `Host` headers and duplicate or cross-site `Sec-Fetch-Site` headers (`403`) across ops, agent, pairing, and OAuth session endpoints.
- **Bounded `413` Safe-Drain:** Oversized requests (`> 100 KB`) receive immediate `413` JSON headers and drain in-flight request chunks up to a `2 MiB` / `250 ms` bound before closing, preventing Windows loopback `ECONNRESET` races while blocking slowloris DoS.
- **Recursive Log & Error Redaction:** Automatically redacts nested `{...}` and `[...]` JSON payloads and sensitive fields (`private_key`, `seed`, `mnemonic`, `api_key`, `refresh_token`, `code_verifier`, `csrf_token`, `x-companion-attestation`, `signedEnvelope`, `gatewayResponse`, `authorization`, `cookie`).
- **Node Server Hardening:** Explicit HTTP timeouts (`requestTimeout = 30_000`, `headersTimeout = 10_000`, `keepAliveTimeout = 5_000`) and strict `NODE_OPTIONS` exclusion from runtime env overrides.
