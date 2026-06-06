---
name: monad-network
description: Monad testnet — verified network config, deploy commands, faucet, explorer, and runtime behaviour.
type: wiki-entity
updated: 2026-06-01
status: approved
---

# Monad Network (testnet)

The blockchain target for this project. See [[summaries/monad-ecosystem]] for full background on the chain.

## Verified configuration (2026-06-01)

| Field | Value |
|---|---|
| **Chain ID** | `10143` |
| **RPC URL** | `https://testnet-rpc.monad.xyz` ✅ verified |
| ~~Dead URL~~ | ~~`https://rpc.testnet.monad.xyz`~~ — DNS does not resolve, do not use |
| **Currency** | MON (testnet — no real value) |
| **Block explorer** | `https://testnet.monadscan.com` |
| **Faucet** | `https://faucet.monad.xyz` (⚠️ rate-limits; fund wallets the night before) |
| **Faucet drip** | ~0.2 MON / day |
| **Block time** | ~400 ms |
| **Gas price** | ~102 gwei (verified 2026-06-01) |
| **Deploy cost** | ~0.011 MON (108,910 gas for a minimal contract) |

## MetaMask setup

```
Network name:   Monad Testnet
RPC URL:        https://testnet-rpc.monad.xyz
Chain ID:       10143
Currency:       MON
Block Explorer: https://testnet.monadscan.com
```

Or use the one-click "Add to wallet" button at `https://docs.monad.xyz/guides/add-monad-to-wallet/testnet`.

## Behavior

- **EVM-compatible:** Solidity contracts, ethers/viem, Hardhat/Foundry all work unchanged.
- **Parallel execution:** sub-second settlement is real. Design demos to make this visible.
- **Public RPC rate-limits** under crowd load. Pre-configure a paid RPC (Alchemy, QuickNode, thirdweb) as a backup environment variable.

## Verified preflight pipeline

`hackathon-prep/preflight-test/preflight.mjs` — proves compile → RPC connect → deploy on this machine:

```powershell
# Install once:
npm install --prefix hackathon-prep/preflight-test

# Run (no funded key — verifies up to gas estimate):
node hackathon-prep/preflight-test/preflight.mjs

# Run (with funded key — full deploy + read-back):
$env:DEPLOYER_PK="0x<key>"; node hackathon-prep/preflight-test/preflight.mjs
```

Expected output (unfunded):
```
✅ compiled OK — bytecode 279 bytes, 3 ABI entries
✅ chainId 10143 (expected 10143)
✅ current block 35,524,157
✅ gasPrice ~102.0 gwei
✅ deploy gas estimate 108,910 → ~0.01110882 MON to deploy
✅ deploy tx is valid and accepted by the chain (gas estimate succeeded)
```

## Deploy commands

```bash
# Hardhat Ignition
npx hardhat ignition deploy ignition/modules/MyModule.ts --network monadTestnet

# ethers v6 (Node script) — see preflight.mjs for pattern
```

## Related

- [[architecture]] — full stack choice
- [[gotchas]] — dead RPC URL, faucet rate-limit, RPC rate-limit under load
- [[commands]] — copy-pasteable commands
- [[summaries/monad-ecosystem]] — full Monad research
