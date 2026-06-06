---
name: blitz-resources
description: Curated resources from blitz.devnads.com/resources — setup guides, core Monad docs, cloneable templates, account abstraction, and community tools for the Blitz hackathon.
type: wiki-summary
sources:
  - https://blitz.devnads.com/resources
updated: 2026-06-06
status: approved
---

# Blitz Hackathon — Curated Resources

Source: https://blitz.devnads.com/resources

## Pre-Event Essentials

| Resource | Description | Link |
|----------|-------------|------|
| Monad Setup | One-stop guide: wallet, RPCs, and dev tools before the event | setup.devnads.com |
| Add Monad to Wallet | Add Monad networks to wallets before testing and demoing | docs.monad.xyz |
| Deploy a Smart Contract | Deploy Solidity contracts from common dev toolchains (Hardhat, Foundry, Remix) | docs.monad.xyz |

## Blitz Essentials — Network & Core References

| Resource | Description |
|----------|-------------|
| Monad Testnet information | RPC details, chain IDs, explorers, faucets, network basics |
| Monad Mainnet information | Mainnet network parameters and production chain details |
| Custom Monad Foundry | Configure Foundry for smart contract development on Monad |
| Verify smart contract | Verify deployed contracts so users and judges can inspect source code |
| Tokens & Bridges | Token information and bridge routes for asset transfers |
| Differences between Monad and Ethereum | Key execution and developer-experience distinctions |
| Tooling and Infrastructure | RPCs, explorers, oracles, indexers, wallets, supported tools |
| Using Indexers | Query onchain data without building your own indexing pipeline |
| x402 on Monad | Build payment-gated agent and API flows with x402 on Monad |
| ERC-8004 on Monad | Agent identity and trust primitives for applications |
| Add swaps via Kuru Flow | Embed token swap flows directly inside your product |
| Blinks | Create interactive links and actions for Monad apps |
| Monad Architecture | Understand Monad's execution, consensus, and performance model |

All of the above live under `docs.monad.xyz`. See [[entities/monad-network]] for verified network config.

## Cloneable Starter Templates

| Template | Stack | Notes |
|----------|-------|-------|
| Farcaster Mini App | Next.js + Farcaster | Monad-powered Farcaster mini apps |
| React Native Privy embedded wallet | React Native + Privy | Mobile starter with embedded wallet onboarding |
| Next.js PWA Privy embedded wallet | Next.js PWA + Privy | Web app with PWA support and embedded wallets |
| React Native sponsored transactions | React Native + Privy + Pimlico | Gas-sponsored transactions on mobile |
| Next.js PWA sponsored transactions | Next.js PWA + Privy + Pimlico | Smart wallets and sponsored transactions for web |

> The sponsored-transaction templates are the fastest path to a frictionless demo — users pay no gas. See [[summaries/monad-ecosystem#privy--pimlico-gas-sponsorship-setup]] for setup steps.

## Account Abstraction — Smart Wallet Flows

| Resource | Description |
|----------|-------------|
| EIP-7702 on Monad | Give EOAs smart-account capabilities using EIP-7702 patterns |
| Reserve Balance | Understand reserve balance behavior before designing gas flows |

## External / Community Resources

| Resource | Description | Link |
|----------|-------------|------|
| Monskills | Community-maintained Monad skills and agent resources | skills.devnads.com |
| Puddleswap | Swap assets in live Monad ecosystem app | app.puddleswap.org |
| OpenClaw on AWS + Monad skill | Walkthrough for running OpenClaw with Monad skill support | notion.so |
| Launch a token on Nad.fun via OpenClaw | Community guide for token launches on Nad.fun | destiny-alloy-6d2.notion.site |
| Moltbook terminologies | Terminology notes for builders using Moltbook | x.com |
| OpenClaw → sign up on Moltbook | Prompting guide for account setup via OpenClaw | moltbook.com |
| Sign in with Moltbook | Integration notes for adding Moltbook sign-in to your app | x.com |

## Related

- [[entities/monad-network]] — verified testnet config (chain ID, RPC, explorer, faucet)
- [[summaries/monad-ecosystem]] — broader ecosystem research (tooling, templates, prior hackathon projects)
- [[entities/project-proposals]] — build ideas for this hackathon
- [[summaries/monad-blitz-medellin]] — event-specific context
