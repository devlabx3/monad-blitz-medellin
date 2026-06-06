---
name: gotchas
description: Project-specific failure modes future agents must avoid. Use the gotcha-recording skill to append.
type: wiki-spec
updated: 2026-05-11
status: draft
---

# Gotchas

> Project-specific traps. Generic discipline issues live in `.claude/rules/behavioral.md`. Use the `gotcha-recording` skill to append entries — keep the When/Symptom/Cause/Fix format.

## Critical
*(Severe — data corruption, security, silent breakage. Read first.)*

### Dead RPC URL — do not use `rpc.testnet.monad.xyz` {#dead-rpc-url}
**When:** Configuring MetaMask, Hardhat network config, or any RPC env var.
**Symptom:** DNS lookup fails; all JSON-RPC calls error immediately.
**Cause:** `https://rpc.testnet.monad.xyz` does not resolve (verified 2026-06-01). This URL appeared in some older documentation alongside the correct one.
**Fix:** Always use `https://testnet-rpc.monad.xyz` (verified working, chain ID 10143). Confirm at `https://docs.monad.xyz` on event day.

## Runtime
*(Things that go wrong while the code runs.)*

### Public RPC rate-limits under crowd load {#rpc-rate-limit}
**When:** During the demo, with the room of attendees all sending transactions.
**Symptom:** `eth_sendRawTransaction` and `eth_call` start returning 429 or timeout errors; the live UI freezes.
**Cause:** The free public endpoint (`testnet-rpc.monad.xyz`) has per-IP or per-minute request limits. A room of 50–100 people hammering it simultaneously triggers throttling.
**Fix:** Pre-configure a paid hosted RPC (Alchemy, QuickNode, Ankr, or thirdweb) as a backup. Store as `RPC_URL` env var so it's a one-line swap. Test with the backup key before the event.

### Faucet rate-limits from server or CI IPs {#faucet-rate-limiting}
**When:** Trying to get testnet MON programmatically or from a server environment.
**Symptom:** HTTP 429 (confirmed — hit this when checking the URL from the dev machine).
**Cause:** The faucet rate-limits by IP. Cloud/server IPs are often pre-blocked.
**Fix:** Use the faucet from your **personal browser + wallet**, not scripts. Do it the **night before** the event. Fund at least two deployer wallets.

### Privy PWA features require production HTTPS {#privy-pwa-prod-only}
**When:** Testing embedded wallet or PWA install prompts on localhost.
**Symptom:** PWA install prompt never appears; push notification subscription fails.
**Cause:** Service workers and Web Push require HTTPS. `localhost` partially works for dev but not for install/push.
**Fix:** For the demo, run `npm run build && npm run start` and expose via ngrok or deploy to Vercel. Test the full flow on the production URL before the event.

### Pimlico / gas-sponsorship free-tier limits unknown {#pimlico-limits}
**When:** Running gas-sponsored transactions for a crowd of 50–100 audience members.
**Symptom:** Sponsored transactions start failing mid-demo with bundler errors.
**Cause:** Pimlico's free tier may cap monthly sponsored tx volume. This was not verified during research (pricing page not checked).
**Fix:** Check Pimlico pricing and free-tier limits before the event. Upgrade to a paid plan if needed, or gate sponsorship (e.g. one sponsored tx per session/wallet).

## Testing
*(Test framework, fixtures, isolation, flake.)*

*(None yet.)*

## Tooling
*(Build, lint, formatter, IDE, env quirks.)*

### Hooks degrade silently when Python is absent
**When:** Python is not on PATH when a PreToolUse or PostToolUse hook fires.
**Symptom (input parsing):** `test-first-check` parses stdin JSON to extract `file_path`. Without Python it falls back to grep+sed, which handles simple flat JSON but may misparse deeply nested or escaped payloads — the hook exits 0 but may not warn when it should.
**Symptom (output / additionalContext):** `test-first-check` and `wiki-drift-check` emit `hookSpecificOutput.additionalContext` via Python for robust JSON escaping. Without Python the hooks fall back to `echo "$msg" >&2` — the reminder appears on stderr for any human watching the transcript, but is **not** injected into the model's context. The agent will not see the nudge; only a human reviewing the transcript will.
**Cause:** `jq` is not guaranteed on all dev machines (especially Windows). Python is more common and handles both robust JSON input parsing and safe output encoding; the fallbacks are best-effort.
**Fix:** Install Python 3.x and ensure it's on PATH. The hooks self-detect and prefer python3 → python → fallback.
**Related:** [[architecture]], [[entities/hooks]]
