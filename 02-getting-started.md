# Getting Started & Vault Setup

This guide explains how everyday users create, import, restore, and manage wallets inside HAW Wallet without exposing private keys or recovery phrases.

---

## 1. Local Vault vs. Connected Mode

HAW Wallet supports two ways to interact with the Retium network:

| Mode | Where Keys Live | Best For |
| :--- | :--- | :--- |
| **Local Vault (Built-In WASM)** | Encrypted in your browser's IndexedDB (`retium-wallet`) | Everyday self-custody, fast ML-DSA-44 signing, multi-account management, keystore backups |
| **Connected Wallet (Provider)** | External Retium browser extension / provider | Users who already store keys in an external wallet extension |

{% hint style="success" %}
You can switch between accounts or inspect public balances without leaving the app. Local Vault keys never leave your browser.
{% endhint %}

---

## 2. Creating a New Wallet

1. Open HAW Wallet and choose **Create new wallet** on the onboarding screen.
2. Select your recovery phrase length (**12 words** or **24 words**, standard English BIP-39).
3. Write down your recovery phrase offline in exact word order. Never paste it into websites, chats, or cloud notes.
4. Set a strong **Vault Password** to encrypt your key locally (`PBKDF2-SHA256` `310,000` iterations + `AES-256-GCM`).
5. Confirm creation. Your `rete...` address (`ML-DSA-44` public key hash) is derived immediately inside WebAssembly.

---

## 3. Importing or Restoring an Existing Wallet

On a fresh browser or after clearing site data, HAW Wallet gives you two direct restore paths right from onboarding (no throwaway wallet needed):

### Option A: Import Seed / Recovery Phrase
- Switch to **Import wallet** and paste either:
  - A **12-word** or **24-word** BIP-39 recovery phrase, or
  - A **64-character hex seed**.
- Enter a local Vault Password to encrypt it in your browser.

### Option B: Restore Keystore (`retium.keystore.v1`)
- Choose **Restore keystore** directly on onboarding (or later under **Settings -> Keystore Backup**).
- Upload or paste your `.json` keystore file (`version: "retium.keystore.v1"`).
- Enter the password that encrypted that keystore.
- Once unlocked, HAW Wallet automatically backfills your confirmed on-chain transactions from Retium RPC into the **Activity** tab.

{% hint style="warning" %}
Switching tabs between recovery phrase and keystore import automatically clears any secret typed in the hidden tab so stale sensitive text is never retained in memory.
{% endhint %}

---

## 4. Multi-Account Management & Auto-Lock

- **Multiple Accounts:** Under **Settings**, you can add, label, rename, switch, or export encrypted backups for individual accounts stored in your Local Vault.
- **5-Minute Auto-Lock:** Auto-lock is enabled by default (`5 minutes` of inactivity). When locked:
  - The live WebAssembly `WalletKey` handle is immediately freed (`key.free()`).
  - All open browser tabs on the same origin lock simultaneously via `BroadcastChannel`.
  - In-flight signing steps reject stale sessions safely so nothing signs after lock.
- **Keystore Backup:** Always export a `retium.keystore.v1` JSON backup from **Settings** and store it safely alongside your written recovery phrase.

---

## 5. Browser Extension (`v0.1.11` — Chromium & Firefox MV3)

HAW Wallet also ships as a standalone Manifest V3 browser extension (`dist-extension-chromium.zip` and `dist-extension-firefox.xpi`):

- **Popup & Icon-Only Side Panel:** Use the `400×600` extension popup or pop out into the persistent Side Panel (`>= 420px`) without interrupting your active dApp tab.
- **Local Relay (`haw-relay`):** Connects over `127.0.0.1` (`:8788` default) for Retium RPC balance, nonce, finality polling, and signed-transaction broadcast. Private keys and mnemonics never leave the extension's local WASM/storage boundary.
- **dApp Bridge (`window.retium`):** Exposes `retium_requestAccounts` and transaction signing via explicit `approval.html` origin and payload review prompts.
- **Live Connected dApps:** Newly approved origins appear immediately across open Popup and Side Panel views and can be revoked anytime with one-click **Disconnect**.
