# AI Agent & Read-Only MCP Platform

HAW Wallet lets AI assistants read your wallet balances, token holdings, Whisk pool quotes, and transaction status safely **without ever gaining access to your private keys or spending authority**.

---

## 1. Security Model: Read-Only First (`Channel B` Locked Off)

By design, HAW Wallet separates **AI observation** from **human transaction signing**:

- **Reads Enabled (`writesEnabled: false`):** Connected AI clients can inspect balances, holdings, DEX quotes, and finality status for the specific wallet address you authorize.
- **Autonomous Signing Disabled (`Channel B`):** Any attempt to execute transactions autonomously through `/api/agent/execute` fails closed (`403 APPROVAL_PROOF_REQUIRED`, `channelBExecutionEnabled: false`). Private keys remain strictly inside your browser Local Vault.

---

## 2. Eight Exposed Read-Only MCP Tools

Both the local **stdio** bridge and the **Streamable HTTP** MCP server expose exactly eight audited read-only tools:

| Tool Name | Required Scope | What It Returns |
| :--- | :--- | :--- |
| `wallet_balance` | `wallet:read` | Live `RTM` / `RTD` balance and current nonce for the pinned `rete...` address |
| `transaction_status` | `wallet:read` | Authoritative transaction/recovery lookup (`UNKNOWN_TIMEOUT` / `BLOCKED_EXTERNAL_ACTIVITY_UNVERIFIABLE` on unverified txs) |
| `token_holdings` | `tokens:read` | RCP-20 contract token balances for the pinned wallet address |
| `contract_inspect` | `tokens:read` | Deployed contract metadata and ABI/interface summary |
| `contract_query` | `tokens:read` | Read-only contract method query output |
| `whisk_pools` | `market:read` | Live Standard and V2 Whisk DEX pools (`(standard\|v2):<tokenId>`) |
| `quote_preview` | `market:read` | Read-only swap output and `minimumReceived` estimate (defaults to `RTD` if omitted) |
| `safehouse_rate` | `market:read` | Authoritative Safehouse `RTM <-> RTD` conversion quote and fixed gas preview |

---

## 3. Connecting Local AI Clients (One-Click Copy in Wallet)

Open the **Agent** tab in HAW Wallet and scroll to **Connect Local AI (MCP)** to copy ready-made configs pre-filled with your selected `rete...` address (with zero secrets or API keys):

### Claude Desktop / Cursor (`mcpServers`)
```json
{
  "mcpServers": {
    "retium-wallet": {
      "command": "node",
      "args": ["<path-to-retium-agent-isolated>/scripts/run-mcp-server.mjs"],
      "env": {
        "RETIUM_LIVE_READ_ENABLED": "true",
        "RETIUM_GATEWAY_CAPABILITY_URL": "http://127.0.0.1:8788",
        "RETIUM_GATEWAY_ORIGIN": "http://localhost:5173",
        "RETIUM_WALLET_ADDRESS": "rete<your-address>"
      }
    }
  }
}
```

### OpenCode CLI (`opencode.json`)
```json
{
  "mcp": {
    "servers": {
      "retium-wallet": {
        "type": "local",
        "command": ["node", "<path-to-retium-agent-isolated>/scripts/run-mcp-server.mjs"],
        "environment": {
          "RETIUM_LIVE_READ_ENABLED": "true",
          "RETIUM_GATEWAY_CAPABILITY_URL": "http://127.0.0.1:8788",
          "RETIUM_GATEWAY_ORIGIN": "http://localhost:5173",
          "RETIUM_WALLET_ADDRESS": "rete<your-address>"
        }
      }
    }
  }
}
```

{% hint style="info" %}
`scripts/run-mcp-server.mjs` actively strips `RETIUM_API_KEY` and sensitive environment variables from child processes so AI runtimes never inherit gateway credentials.
{% endhint %}

---

## 4. Streamable HTTP MCP & OAuth 2.1 + PKCE (`/mcp`)

For remote or HTTP-based MCP connectors (such as Claude Code `--transport http`, ChatGPT, or web-hosted agents), the `retium-agent-isolated` HTTP gateway (`http://127.0.0.1:8790/mcp`) implements full standards-based authorization:

- **Discovery:** `GET /.well-known/oauth-protected-resource` (RFC 9728) and `GET /.well-known/oauth-authorization-server` (RFC 8414).
- **Dynamic Client Registration:** `POST /oauth/register` (RFC 7591), restricted strictly to `S256` PKCE public clients and allowlisted HTTPS or loopback redirect URIs.
- **Scoped Consent & Token Lifecycle:** `GET /oauth/authorize`, `POST /oauth/authorize/approve` (explicit `scopes` required), `POST /oauth/token` (`aud` resource binding + refresh-token rotation with replay tombstones), `POST /oauth/revoke`, and `GET /oauth/sessions` / `POST /oauth/sessions/revoke` backed by PostgreSQL 17 persistence (`PgOAuthStore`) and live **ML-DSA-44** owner proof verification.
- **Mode B Production Guards:** Production mode fails closed without external KMS/WORM endpoints, validates rotated key hashes against `RETIUM_READ_RPC_URL`, and propagates transient `40001` database contention as HTTP `503` (`Retry-After: 1`).
- **Stage D Scope Gate:** Every `tools/call` request verifies that the bearer token carries the exact required scope (`wallet:read`, `tokens:read`, or `market:read`) before reaching the MCP tool handler.
