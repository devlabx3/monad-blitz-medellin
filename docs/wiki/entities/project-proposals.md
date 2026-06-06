---
name: project-proposals
description: 7 ranked hackathon project proposals for Monad Blitz Medellín, optimized for live audience vote. Full spec in hackathon-prep/project-proposals.md.
type: wiki-entity
updated: 2026-06-01
status: approved
sources:
  - hackathon-prep/project-proposals.md
---

# Project Proposals

Seven one-day hackathon build ideas, ranked for winning the live audience vote at Monad Blitz Medellín (June 6, 2026). Full detail in `hackathon-prep/project-proposals.md`.

**Current selection:** #1 MonadCanvas. Fallback: #7 TapWar (shares ~80% of stack).

> Full detail and 90-second demo scripts in `hackathon-prep/project-proposals.md` (updated 2026-06-01 with verified research: prize amounts, schedule, specific templates, Pimlico/PWA gotchas).

## Selection criteria (audience vote)

A winning demo must:
- Be understandable in 10 seconds without explanation
- Let the audience **participate** (QR → phone → something happens on screen)
- Make Monad's speed **visible** (real-time updates, many txs)
- Have a single screenshot-able climax moment
- Be shippable in ~6 hours

## Ranked proposals

### #1 MonadCanvas ⭐ — selected hero
**Category:** Consumer / Game

Shared pixel canvas. Every pixel placed = 1 on-chain transaction, confirmed in ~400 ms, rendered live. Audience floods the canvas from their phones during the demo.

- **The moment:** "Scan this — everyone start painting." Canvas fills in real time on the projector.
- **Contract:** `setPixel(x,y,color)` + event per pixel. ~30 lines.
- **Frontend:** Next.js + canvas element + Privy embedded wallet + Pimlico gas sponsorship + WebSocket `eth_subscribe` for live updates.
- **Fallback:** TapWar (#7) shares ~80% of this stack — a cheap same-day pivot.
- **Risk:** public RPC rate-limits under crowd. Mitigation: paid RPC backup.

### #2 Agent Arena ⭐ — strong contender
**Category:** AI agents / Game

2–4 AI agents (rules-based or LLM) competing on-chain in real time. Every move = a Monad tx. Audience picks a side and watches the race.

- **The moment:** "Pick your agent. Watch it fight."
- **Contract:** simple game/market (price prediction, rock-paper-scissors tournament, competitive "mining").
- **Extra:** uses `monad-mcp-tutorial` pattern to give an LLM read/act access to Monad.
- **Risk:** LLM latency and non-determinism. Mitigation: rules-based agents as the reliable core.

### #3 ChainBeat
**Category:** Tooling / Infra

Full-screen live visualization of Monad itself — tx particles raining, blocks landing every 400 ms, TPS gauge pulsing.

- **The moment:** let it run as ambient background art while talking. No explanation needed.
- **Contract:** none required (or a tiny "leave your mark" contract for interactivity).
- **Risk:** lower interactivity — harder to make participatory. Add a "tap to send a tx" hook.

### #4 TapMint ⭐ — IoT differentiator
**Category:** IoT / Consumer

Physical NFC tag on stage (primary) or ESP32 button (optional). Tap → mints a "Proof-of-Presence" NFT on Monad, confirmed in <0.5s. Screen shows a live wall of everyone who's tapped.

- **The moment:** hand a tag to a judge. "Tap." NFT appears instantly.
- **Primary stack:** NFC tag (≈$0.50, order now) encodes URL → Privy PWA → Pimlico-sponsored mint. Zero firmware.
- **Optional:** ESP32 button relay → backend signer → Monad RPC. Cooler, more risk — only commit if pre-tested.
- **Differentiator:** almost nobody else brings hardware to a software hackathon.
- **Risk:** NFC-tag-URL route is now the *primary recommendation*, not the fallback — it's lower risk with equal audience impact.

### #5 Medellín Live Markets
**Category:** Consumer / DeFi-lite

Real-time play-money prediction market on the hackathon itself. "Which team wins the Blitz?" Bets open during the demo; odds shift as the room piles in.

- **The moment:** open a bet on the audience vote itself while they're voting.
- **Local angle:** Colombia/Medellín-themed markets (fútbol match, weather).
- **Risk:** "gambling" optics → keep framing as forecasting; use testnet-only play money.

### #6 PropinaYA
**Category:** Consumer / Payments / Local flavor

Stream micro-tips per second to a street artist by scanning a QR. Money flows while you watch; stops when you walk away. Medellín-flavored story.

- **The moment:** "I tip this musician per second, live." Show balance climbing on both screens.
- **Local angle:** strongest Medellín narrative of any proposal.
- **Risk:** "streaming" is simulated micro-txs; be transparent about the mechanism.

### #7 TapWar — fallback
**Category:** Consumer / Game (simplest)

Room splits into two teams. Every tap = a Monad tx incrementing your team's counter. Live bar race on the projector. Code-freeze-safe — buildable in 2–3 hours.

- **The moment:** "Left side vs right side — tap to win — go!" Photo-finish bar race.
- **Why keep it:** shares ~80% of MonadCanvas stack (contract + embedded wallet + live event feed + projector). A same-day pivot from Canvas costs half a day, not a full restart.

## Combo play (high risk / high reward)

**MonadCanvas + TapMint:** NFC button on stage that places a pixel on the shared canvas. Software spectacle + a tangible object in one demo. Maximum differentiation; requires pre-tested hardware.

## Stack overlap matrix

| Project | Contract | Embedded wallet | Gas sponsor | Live events | Hardware |
|---|---|---|---|---|---|
| MonadCanvas | ✅ tiny | ✅ Privy | ✅ Pimlico | ✅ WS logs | — |
| TapWar | ✅ tiny | ✅ Privy | ✅ Pimlico | ✅ WS logs | — |
| TapMint | ✅ NFT | ✅ Privy | ✅ Pimlico | ✅ WS logs | ✅ NFC/ESP32 |
| Agent Arena | ✅ game | optional | optional | ✅ WS logs | — |
| Live Markets | ✅ AMM | ✅ Privy | ✅ Pimlico | ✅ WS logs | — |

## Related

- [[requirements]] — audience-vote success criteria
- [[architecture]] — chosen stack
- [[entities/monad-network]] — chain details
- `hackathon-prep/project-proposals.md` — full 90-second demo scripts and stretch goals
