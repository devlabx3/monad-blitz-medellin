---
name: todos
description: Priority-ordered work queue. /project:work pulls from the top.
type: wiki-spec
updated: 2026-06-01
status: approved
---

# Todos

> Priority-ordered. `/project:work` takes the top item (or a batch sharing context). When complete, items are removed — git history is the record of shipped work. Lines tagged `[wiki]` are wiki-cleanup deferrals for `/project:wiki-lint`, not `/project:work`.

## Now (P0 — next)

- [ ] **Verify Pimlico free-tier limits** — check pimlico.io pricing for sponsored tx volume; confirm it covers 50–100 audience wallets on the day. Upgrade plan if needed. See [[gotchas#pimlico-limits]].
- [ ] **Register for the event** — RSVP on Luma + wallet token-ownership verification at `https://luma.com/o56ekpyb`.
- [ ] **Fund two deployer wallets** — drip MON from `https://faucet.monad.xyz` the night before June 6. Need ~0.2 MON each (deploy costs ~0.011 MON). See [[entities/monad-network]].
- [ ] **Run preflight with funded key** — complete the full deploy + read-back: `$env:DEPLOYER_PK="0x<key>"; node hackathon-prep/preflight-test/preflight.mjs`. See [[commands]].
- [ ] **Get a paid backup RPC key** — sign up for Alchemy or QuickNode Monad Testnet app; store key in `.env.local` as `RPC_URL` fallback. See [[gotchas#rpc-rate-limit]].

## Next (P1)

- [ ] **Scaffold MonadCanvas project** — clone `scaffold-monad-hardhat` or `next-serwist-privy-smart-wallet`; write the pixel contract (`setPixel(x,y,color)` + event); wire Privy embedded wallet + Pimlico sponsorship + WebSocket log listener + canvas render. See [[entities/project-proposals#1-monadcanvas]].
- [ ] **Set up Privy + Pimlico accounts and env vars** — follow the setup in [[architecture#privy--pimlico-setup-night-before]].
- [ ] **Write and run Hardhat contract unit tests** — at least one test per public contract function before the demo.
- [ ] **Build the projector-optimized view** — large fonts, high contrast, live counter/canvas, QR code on screen.
- [ ] **Record a backup demo video** — full golden-path demo with a phone, in case venue Wi-Fi or projector fails live.

## Later (P2)

- [ ] **Prepare the 90-second pitch** — write and rehearse the demo script: the one-sentence audience call-to-action, the climax moment, the Monad speed stat. See `hackathon-prep/README.md`.
- [ ] **Test on venue Wi-Fi** — arrive early; confirm RPC latency and WebSocket reliability from the actual network before demo time.
- [ ] **Consider TapMint hardware (#4)** — if bringing IoT: order NFC tags + ESP32, test end-to-end at home. NFC-tag-URL route is the bulletproof fallback.
- [ ] **Check Privy free-tier wallet count** — confirm the free tier supports creating 50–100 embedded wallets (crowd size).

## Backlog

- [ ] **Post-event: write a project retrospective** — what worked, what didn't, what we'd build differently. Append to `docs/wiki/log.md`.
- [ ] [wiki] Review `summaries/` for any stale claims after the event; update network config if testnet parameters changed.
