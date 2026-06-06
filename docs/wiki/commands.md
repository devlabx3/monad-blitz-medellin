---
name: commands
description: Working shell commands for this project — install, run, test, lint, build. Single source of truth.
type: wiki-spec
updated: 2026-06-01
status: approved
---

# Commands

> Copy-pasteable. Verified on Windows 11 / PowerShell / Node v25.2.1.

## Pre-flight pipeline test

Verifies compile → RPC connect → deploy gas estimate on Monad testnet. **Run this the night before the event.**

```powershell
# Install (once):
npm install --prefix hackathon-prep/preflight-test

# Run — proves pipeline up to funding (no key needed):
node hackathon-prep/preflight-test/preflight.mjs

# Run — full deploy + read-back (needs a funded testnet wallet):
$env:DEPLOYER_PK="0x<private-key>"; node hackathon-prep/preflight-test/preflight.mjs

# Use a custom RPC (e.g. Alchemy backup):
$env:RPC_URL="https://monad-testnet.g.alchemy.com/v2/<key>"; node hackathon-prep/preflight-test/preflight.mjs
```

Expected (unfunded): 5 green ✅ checkmarks, exit 0.

## Install (project app)

```powershell
# Clone the Monad Scaffold-ETH template (recommended starting point):
git clone https://github.com/monad-developers/scaffold-monad-hardhat monad-app
cd monad-app
npm install

# OR: clone the Next.js + Privy + Pimlico gas-sponsorship template:
git clone https://github.com/monad-developers/next-serwist-privy-smart-wallet monad-app
cd monad-app
npm install
```

## Run (dev)

```powershell
npm run dev          # http://localhost:3000
```

## Build (production / demo mode)

```powershell
npm run build
npm run start        # http://localhost:3000 — use this for the demo (enables PWA)
# Expose publicly for QR-code access:
npx ngrok http 3000  # or deploy to Vercel
```

## Test

```powershell
npx hardhat test     # contract unit tests
```

## Deploy contract to Monad testnet

```powershell
# Hardhat Ignition:
$env:PRIVATE_KEY="0x<key>"
npx hardhat ignition deploy ignition/modules/MyModule.ts --network monadTestnet

# ethers v6 one-liner (see preflight-test/preflight.mjs for the pattern):
node deploy.mjs
```

## VAPID keys (for PWA push notifications)

```powershell
npx web-push generate-vapid-keys --json
```

## Faucet

Get testnet MON at `https://faucet.monad.xyz` (browser/wallet — **not scriptable from server IPs, rate-limits**). Fund the night before (~0.2 MON/day; a deploy costs ~0.011 MON).

## Notes

- **Foundry (`forge`/`cast`) is NOT installed on this machine.** Use Hardhat/ethers. To install Foundry on Windows: WSL + `foundryup`, or the native Windows binary — budget time before the event.
- **RPC:** always use `https://testnet-rpc.monad.xyz`. The `rpc.testnet.monad.xyz` variant does not resolve (verified dead 2026-06-01) — see [[gotchas#dead-rpc-url]].
- **Public RPC will rate-limit** under crowd load. Set `$env:RPC_URL` to a paid Alchemy/QuickNode key as backup.
- **PWA install + push notifications** require production HTTPS. Use `npm run build && npm start` + ngrok, or Vercel.
