# Game Specs

Default P0 roster: 3 digital, 2 real-life. 5-10 min each. Role-team format.

## Contract (every game spec)

- Goal
- Type: `digital` or `real_life`
- Duration: 5-10 min
- Team format: how role-teams participate
- TV screen: what host/audience sees
- Phone screen: what players do (digital) or "watch TV" (real-life)
- Scoring mode: `auto` or `host_manual`
- Scoring formula
- Power hook (pending O1)
- Host controls
- Edge cases
- Acceptance criteria

## Roster

| # | Slug | Type | Scoring | Spec |
|---|---|---|---|---|
| G1 | `trivia-blizzard` | digital | auto | [g1-trivia-blizzard.md](./g1-trivia-blizzard.md) |
| G2 | `snowball-shake` | digital | auto | [g2-snowball-shake.md](./g2-snowball-shake.md) |
| G3 | `emoji-carol` | digital | auto | [g3-emoji-carol.md](./g3-emoji-carol.md) |
| G4 | `reindeer-ring-toss` | real-life | host manual | [g4-reindeer-ring-toss.md](./g4-reindeer-ring-toss.md) |
| G5 | `gift-wrap-relay` | real-life | host manual | [g5-gift-wrap-relay.md](./g5-gift-wrap-relay.md) |

## Notes
- Real-life games provide flat TV screen for prompt/timer/scoreboard now; NFC scoring later (P1).
- Digital games must work on iPhone 11 Pro Max Safari over flaky hotspot/data.
- Keep inputs low-bandwidth (small WS messages).
