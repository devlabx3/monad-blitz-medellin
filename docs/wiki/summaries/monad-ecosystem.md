---
name: monad-ecosystem
description: Research summary for the Monad blockchain — network config, EVM compatibility, dev tooling, templates, and example projects from prior hackathons.
type: wiki-summary
sources:
  - https://docs.monad.xyz
  - https://developers.monad.xyz
  - https://github.com/monad-developers
  - https://chainlist.org/chain/10143
  - https://blog.monad.xyz/blog/home-for-builders
  - https://docs.envio.dev/blog/metamask-smart-accounts-hackathon-winners
updated: 2026-06-01
status: approved
---

# Monad Ecosystem — Research Summary

## What Monad is

Monad is a **fully EVM-compatible, parallel-execution Layer 1 blockchain** marketed at ~10,000 TPS with ~400 ms block times and near-zero fees. All existing Ethereum tooling (Solidity, Hardhat, Foundry, Scaffold-ETH, viem, wagmi, ethers) works unchanged — just point the RPC at Monad.

The performance delta versus Ethereum L1 (and most L2s) is visible in a live demo. That is the main thing to exploit: any app that makes each user action a transaction and renders the result instantly is an implicit proof of Monad's superiority.

## Network configuration (verified 2026-06-01)

| Field | Value | Status |
|---|---|---|
| **Chain ID** | `10143` | ✅ verified |
| **RPC URL** | `https://testnet-rpc.monad.xyz` | ✅ verified (chain ID confirmed, block ~35.5M) |
| ~~`https://rpc.testnet.monad.xyz`~~ | **dead — DNS does not resolve** | ❌ verified broken |
| **Gas price (testnet)** | ~102 gwei | ✅ verified 2026-06-01 |
| **Deploy cost** | ~0.011 MON (~108,910 gas) for a minimal contract | ✅ verified via gas estimate |
| **Currency** | MON (testnet token, no real value) | — |
| **Block explorer** | `https://testnet.monadscan.com` | ✅ HTTP 200 |
| **Docs** | `https://docs.monad.xyz` | ✅ HTTP 200 |
| **Dev portal** | `https://developers.monad.xyz` | ✅ HTTP 200 |
| **Faucet** | `https://faucet.monad.xyz` | ⚠️ live but rate-limits (HTTP 429 from server IPs) |
| **Faucet drip** | ~0.2 MON / day | — |

Paid hosted RPCs (Alchemy, QuickNode, Ankr, thirdweb) also support Monad testnet. **Use one as a backup** — the public RPC rate-limits under crowd load.

See [[gotchas#dead-rpc-url]] and [[gotchas#faucet-rate-limiting]].

## Developer tooling

### Contract frameworks

| Tool | Notes |
|---|---|
| **Hardhat** | Recommended for this project (Windows, no WSL needed). Template: `github.com/monad-developers/hardhat-monad`. Deploy: `npx hardhat ignition deploy --network monadTestnet`. |
| **Foundry** | Faster for Solidity-native teams, but **not installed on this machine**. Template: `github.com/monad-developers/foundry-monad`. Needs WSL on Windows or the native Windows build. |
| **Remix** | Zero-setup browser IDE — workable for quick iterations but no local test suite. |
| **Scaffold-ETH (Monad)** | Full-stack dApp: contracts + Next.js wired together. Template: `github.com/monad-developers/scaffold-monad-hardhat`. Best for hackathon speed. |

### Full-stack / frontend templates (all from `github.com/monad-developers`)

| Template | Stack | Key feature |
|---|---|---|
| `next-serwist-privy-embedded-wallet` | Next.js PWA + Privy | Embedded wallet, email/social login, no MetaMask needed |
| `next-serwist-privy-smart-wallet` | Next.js PWA + Privy + Pimlico | **Gas sponsorship** — users transact for free (audience-demo superpower) |
| `next-serwist-privy-0x` | Next.js PWA + Privy + 0x | Token swap integration |
| `monad-miniapp-template` | Next.js + Farcaster | Mini-app inside Farcaster frames |
| `monad-mcp-tutorial` | MCP server + Monad | LLM (Claude/GPT) reads and acts on Monad testnet |
| `react-native-privy-pimlico-gas-sponsorship-template` | React Native + Privy + Pimlico | Mobile-native, gas-sponsored |
| `expo-thirdweb-example` | Expo + thirdweb | React Native with thirdweb wallet |

### Privy + Pimlico gas sponsorship setup

Needed for frictionless audience onboarding (zero-install, zero-gas):
1. **Privy account** → create app → enable "Automatically create embedded wallets on login" → EVM Wallets → save `App ID`.
2. **Pimlico account** → API Keys → RPC URLs → select "Monad Testnet" → copy bundler URL.
3. VAPID keys (for PWA push): `npx web-push generate-vapid-keys --json`.
4. Env vars: `NEXT_PUBLIC_PRIVY_APP_ID`, `NEXT_PUBLIC_PIMLICO_BUNDLER_URL`, plus VAPID keys.

> ⚠️ Gas sponsorship free-tier limits unknown — check Pimlico pricing before the event. Privy free-tier wallet count also unconfirmed for crowd use.

### Real-time indexing

- **WebSocket `eth_subscribe` (new logs)** — simplest; available on most Monad RPC endpoints.
- **Envio HyperIndex** — fast Monad-native indexer used in prior hackathon winners.
- **The Graph / Goldsky / Ponder** — more setup, more power.

## Example projects from prior Monad hackathons

From **MetaMask Smart Accounts × Monad** and **Blitz** series:

- **TradeClub** — automated on-chain execution via smart accounts; intent-based triggers powered by indexing.
- **ShieldAI** — on-chain monitoring agent detecting anomalous contract interactions in real time.
- **Smart Account Explorer** — clean UI for inspecting smart-account activity.
- **Last Monad** — live network dashboard showing Monad activity in real time; a pure "speed as spectacle" tooling demo.
- **ProofPulse** — on-chain proof system demoed at a Blitz event (referenced via LinkedIn).

From **Moltiverse** ($200K, AI agents on Monad):
- Autonomous agents executing transactions on Monad
- Agent-to-agent commerce
- Gaming / wagering agents
- World-model and robotics agents

## Blitz hackathon context (broader series)

Across nine 2026 Blitz events: ~1,700 unique developers, 688 attendees, 282 projects deployed. Total prizes across all 2026 hackathons: $292K. The Blitz format consistently rewards consumer apps that demo live in 90 seconds.

## Related

- [[entities/monad-network]] — entity page for the Monad testnet (config, commands, notes)
- [[entities/project-proposals]] — 7 build ideas for this hackathon
- [[architecture]] — chosen stack
- [[gotchas]] — verified failure modes
