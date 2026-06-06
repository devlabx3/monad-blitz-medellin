---
name: requirements
description: Living spec — what the project must do. Code that disagrees with this file is the bug.
type: wiki-spec
updated: 2026-06-01
status: approved
---

# Requirements

## Vision

Compete in and win the **Monad Blitz Medellín** hackathon (June 6, 2026) by building and deploying a working consumer app on the Monad testnet that earns the **live audience vote** — the single judging criterion. The project is a one-day sprint: scope must be narrow enough to ship a polished, immediately-understandable demo in ~6 hours of hacking time.

## The event

| Detail | Value |
|---|---|
| **Event** | Monad Blitz Medellín — part of Monad Tour Colombia 2026 |
| **Date** | June 6, 2026 |
| **Venue** | Indie Universe Hotel, Medellín, Colombia |
| **Organizers** | Medellín Blockchain Community · Monad Foundation · DevLabX3 |
| **Format** | 1-day IRL hackathon: workshops → build sprint → live demos |
| **Judging** | Live audience vote |
| **Prize pool** | $2,000 USD total: 1st $1,000 · 2nd $700 · 3rd $300 |

### Day schedule

| Time | Phase |
|---|---|
| 9:00 AM | Doors open |
| 11:00 AM | Hacking begins |
| 6:00 PM | Code freeze |
| 7:00–9:00 PM | Demos and presentations |
| 10:00 PM | Winners announced |

Venue provides WiFi, meals, snacks, swag, and technical mentors.

## Users

- **Hackathon attendees** — present in the room, using smartphones. They are the judges. They must be able to interact with the app during the 90-second demo without installing anything or holding testnet MON.
- **The demo presenter** — one team member controlling the live display, narrating, and triggering key moments.

## Functional requirements

The shipped prototype must:

1. **Deploy at least one smart contract to Monad testnet** before the code freeze at 6 PM.
2. **Have a working web frontend** accessible by QR code from smartphones in the room.
3. **Onboard users without friction** — embedded wallet (email/social login) + gas sponsorship (no MON required from the audience).
4. **Produce a live, visible real-time reaction** to on-chain events — counter, canvas, scoreboard, or similar — readable on a projector from across the room.
5. **Include a single audience-participation moment** — a call-to-action the presenter can deliver in one sentence: "Scan this → tap → watch it appear."

## Non-functional requirements

- **Performance:** UI must reflect a confirmed Monad tx within ≤1 second of on-chain confirmation (~400 ms blocks). No 5-second spinner.
- **Reliability:** demo must survive the venue Wi-Fi and the public Monad RPC rate-limiting under crowd load. A paid RPC backup must be pre-configured (env var swap).
- **Accessibility:** zero-install for the audience — Progressive Web App or mobile-optimised Next.js page, wallet created invisibly.
- **Deployment target:** Monad testnet (`chainId: 10143`). Mainnet is out of scope for the hackathon.
- **Security:** no real funds at risk. Testnet MON only. Private keys stay in env vars / `.env.local`, never committed.

## Success metrics

- **Primary:** audience vote places us 1st, 2nd, or 3rd.
- **Demo metric:** ≥10 audience members interact with the app live during the demo.
- **Technical metric:** ≥1 smart contract successfully deployed and called on Monad testnet.

## Out of scope

- Mainnet deployment
- Mainnet MON or real-money flows
- Mobile-native apps (React Native / Expo) — browser-first to minimise build time
- ENS / name resolution
- Persistent backend / database beyond the chain itself

## Selected project proposal

See [[entities/project-proposals]] for the full shortlist. **Current selection: MonadCanvas** (live on-chain pixel war — audience paints a shared canvas, every pixel = 1 Monad tx, live WebSocket render on projector). Fallback: **TapWar** (shares ~80% of the stack — same contract, embedded wallet, live event feed).

## Risks

| Risk | Likelihood | Mitigation |
|---|---|---|
| Public RPC rate-limits under crowd load | High | Paid RPC key (Alchemy/QuickNode) in env as backup |
| Faucet doesn't drip fast enough on event day | Medium | Fund wallet the night before; have 2 funded wallets |
| Venue Wi-Fi too slow for live WebSocket | Medium | Pre-test on venue Wi-Fi; record fallback demo video |
| Hardware failure (IoT build) | Medium | NFC tag URL as bulletproof fallback; no bare hardware mid-demo |
| Scope overrun — can't ship in 6 h | Medium | Start from scaffold template; fall back to TapWar if stuck |
| Dead RPC URL in config | Already hit | `rpc.testnet.monad.xyz` is dead — use `testnet-rpc.monad.xyz` only — see [[gotchas#dead-rpc-url]] |

## Open questions

- Confirm exact Pimlico free-tier limits for gas sponsorship (need before event to know if we need a paid plan).
- Confirm Privy free-tier: how many embedded wallets can we create? (crowd of ~50–100 people).
