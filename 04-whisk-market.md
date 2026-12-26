# Whisk Market & Launchpad

Whisk Market is HAW Wallet's integrated decentralized exchange (DEX), liquidity engine, and token launchpad built on Retium.

---

## 1. The Six Whisk Sectors

Inside **Market**, the workspace is organized into six tabs:

| Tab | Purpose |
| :--- | :--- |
| **Swap** | Trade `RTM` and RCP-20 tokens across Standard and V2 pools with exact `minimumReceived` slippage protection |
| **Market** | Browse live Standard and V2 pools, reserves, prices, and recent pool activity |
| **Liquidity** | Add two-sided liquidity (`RTM` + token), remove liquidity proportionally, or lock LP tokens (`Lock LP`) |
| **Deploy** | Create a new permissionless Whisk liquidity pool for a token |
| **Launch** | Launch a V2 community/holder-reward token |
| **Claims** | Check and claim general Whisk fee credits, V2 token holder rewards (`holder_due`), and community NFT claims |

---

## 2. How Swaps & Liquidity Work

### Deterministic Quotes & Gas Coalescing
- Swap quotes (`quotePool`) compute expected output and `minimumReceived` from live pool reserves before you sign.
- Client-side gas estimation (`/api/gas/estimate`) coalesces in-flight calls and caches estimates for `5 seconds` (`300 req / 60s` gateway ceiling) so rapid tab switching between **Market**, **Liquidity**, **Claims**, and **Contracts** stays smooth without `429` throttling.

### Standard Gas Floors
- **Token Approval (`approve`):** `0.01 RTM` (`10,000,000,000,000,000` atomic)
- **Whisk Swap / Add Liquidity / Lock LP:** `0.50 RTM` (`500,000,000,000,000,000` atomic)

### Multi-Step Liquidity Flow
Adding liquidity executes cleanly in two sequential on-chain steps:
1. **Step 1 (`Approve`):** Approves the pool contract to spend your token amount (`0.01 RTM` gas).
2. **Step 2 (`Add Liquidity`):** Deposits `RTM` + approved tokens and mints LP shares (`0.50 RTM` gas).
3. **Optional `Lock LP`:** Locks a chosen LP balance for a set duration (for example, `30 days`) on-chain for project trust verification.

---

## 3. Whisk Claims Rules

The **Claims** tab checks three distinct reward sources:
1. **General Fee Credit:** Protocol fee share accrued to your `rete...` address.
2. **V2 Token Holder Claim (`holder_due`):** Applies specifically to V2 Launchpad pools (`v2:<tokenId>`). Standard pools do not expose V2 holder-claim storage, so querying a standard pool token keeps Claim disabled safely.
3. **Community NFT Claim:** Checks eligible Whisk Community NFT IDs (`1, 2, 3, ...`) for claimable `RTM` rewards.
