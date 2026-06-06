---
name: architecture
description: Stack, patterns, layout, testing strategy. The how-built companion to requirements.md.
type: wiki-spec
updated: 2026-06-01
status: approved
---

# Architecture

## Stack

| Layer | Choice | Notes |
|---|---|---|
| **Smart contracts** | Solidity ^0.8.19, compiled via `solc` (npm) | Foundry not installed on this machine; use Hardhat/ethers path |
| **Contract framework** | Hardhat or Scaffold-ETH (Monad fork) | Scaffold: `github.com/monad-developers/scaffold-monad-hardhat` |
| **Frontend** | Next.js (App Router), TypeScript | Start from a Monad Next.js template (see External services) |
| **Wallet / auth** | Privy (embedded wallet, email/social login) | Users never see a wallet; created invisibly on login |
| **Gas sponsorship** | Pimlico (ERC-4337 bundler + paymaster) | Audience transacts without holding MON |
| **Chain interaction** | ethers v6 / viem + wagmi | Already verified working against Monad testnet |
| **Real-time events** | WebSocket `eth_subscribe` (new logs) | Fall back to short-poll if WS is blocked by venue firewall |
| **Runtime** | Node.js v25.2.1, npm 11.6.2 | Verified on the dev machine (Windows 11) |
| **Blockchain target** | Monad testnet (Chain ID `10143`) | See [[entities/monad-network]] |

## Layout

```
monad-hackathon/
├── hackathon-prep/               # research, proposals, verified preflight test
│   ├── README.md                 # day-of workflow + pre-flight checklist
│   ├── monad-dev-guide.md        # Monad network config + tooling reference
│   ├── project-proposals.md     # 7 ranked project proposals
│   └── preflight-test/          # verified compile→deploy→read pipeline
│       ├── Counter.sol           # hello-world contract (starting point)
│       ├── preflight.mjs         # Node/ethers pipeline check (run this night-before)
│       └── package.json
├── contracts/                    # (to create) Solidity source files
├── app/ (or src/)                # (to create) Next.js frontend
├── docs/
│   ├── raw/                      # immutable research sources
│   └── wiki/                     # this wiki
└── .claude/                      # agent config, hooks, skills
```

## Data

- **On-chain state** is the primary data store — all user actions are Monad transactions.
- **No off-chain database** for the hackathon scope. Indexing via WebSocket event subscription from the public RPC (or a hosted RPC as backup).
- **No user PII** stored anywhere — Privy handles identity; we only store wallet addresses on-chain.

## External services

| Service | Purpose | Where to get key | Env var |
|---|---|---|---|
| **Monad testnet RPC** | Chain access — deploy + read | Public: `https://testnet-rpc.monad.xyz` (verified ✅) | `RPC_URL` |
| **Alchemy / QuickNode** | Paid backup RPC (rate-limit fallback) | Sign up → create Monad Testnet app | `RPC_URL` (swap) |
| **Privy** | Embedded wallet + social login | privy.io → create app | `NEXT_PUBLIC_PRIVY_APP_ID` |
| **Pimlico** | ERC-4337 bundler + gas sponsorship | pimlico.io → API keys → Monad Testnet RPC | `NEXT_PUBLIC_PIMLICO_BUNDLER_URL` |
| **Monad faucet** | Testnet MON for deployer wallets | `https://faucet.monad.xyz` | — (manual) |

### Privy + Pimlico setup (night-before)
1. Create Privy app → enable "Automatically create embedded wallets on login" → EVM Wallets → save App ID.
2. Create Pimlico account → API Keys → RPC URLs → select "Monad Testnet" → copy bundler URL.
3. Generate VAPID keys: `npx web-push generate-vapid-keys --json` (needed for PWA push notifications).
4. Create `.env.local`:
```
NEXT_PUBLIC_PRIVY_APP_ID=<privy app id>
NEXT_PUBLIC_PIMLICO_BUNDLER_URL=<pimlico bundler url>
WEB_PUSH_EMAIL=<your email>
WEB_PUSH_PRIVATE_KEY=<vapid private>
NEXT_PUBLIC_WEB_PUSH_PUBLIC_KEY=<vapid public>
```
5. Clone template: `git clone https://github.com/monad-developers/next-serwist-privy-smart-wallet`
6. `npm install && npm run dev` → verify at `localhost:3000`.

> ⚠️ PWA install prompts and push notifications only work in **production (HTTPS)**. For the demo, run `npm run build && npm run start` behind a tunnel (e.g. ngrok) or deploy to Vercel.

## Security

- **Threat model:** hackathon prototype on testnet — no real funds, no PII.
- **Trust boundaries:** smart contract input (any connected wallet can call) — validate on-chain only where rules matter (e.g. per-wallet cooldown).
- **Secrets handling:** private keys and API keys in `.env.local` — never committed. Use `.gitignore`.
- **Data classification:** all data public (it's on a public testnet blockchain).

## Testing strategy

- **Preflight check:** `hackathon-prep/preflight-test/preflight.mjs` — verifies compile → RPC connect → deploy gas estimate end-to-end. Run night-before with a funded key for full round-trip.
- **Contract unit tests:** Hardhat test suite (`npx hardhat test`) — write at least one test per contract function before the demo.
- **Manual demo dry-run:** 3× on venue Wi-Fi with a real phone via QR code before code freeze.
- No automated frontend tests in scope for a one-day build.

## Conventions

- **Solidity:** SPDX-License-Identifier + pragma on every file; emit events for every state change (the frontend listens to events, not storage reads).
- **TypeScript:** strict mode; no `any`.
- **Env vars:** all secrets in `.env.local` (gitignored); public config via `NEXT_PUBLIC_*`.
- **Commits:** conventional commits (`feat:`, `fix:`, `chore:`).

## Deployment

| Stage | How |
|---|---|
| **Smart contract** | `npx hardhat ignition deploy --network monadTestnet` (or `forge create` if Foundry installed) |
| **Frontend (dev)** | `npm run dev` (localhost:3000) |
| **Frontend (demo/prod)** | `npm run build && npm run start` + ngrok tunnel, or Vercel deploy |
| **Verify contract** | `testnet.monadscan.com` — paste contract address |

## Related

- [[requirements]]
- [[entities/monad-network]]
- [[entities/project-proposals]]
- [[commands]]
- [[gotchas]]
