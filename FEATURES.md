# Advent Arcade - Features

Source of truth for product ideas, priority, and status.

## Priority
- `P0`: required for playable end-to-end 90-min night.
- `P1`: polish/resilience after P0.
- `P2`: nice-to-have.

## Status
- `idea` -> `draft` -> `spec-ready` -> `building` -> `done`

## Feature list

| ID | Feature | Pri | Status | Summary |
|---|---|---:|---|---|
| F-001 | Host session + console | P0 | spec-ready | Anyone creates room. 4-char code. Laptop fullscreen + HDMI host view. |
| F-002 | Join by QR/code + lobby | P0 | spec-ready | QR in lobby only. Code always visible on phone. Name + team join. |
| F-003 | Teams | P0 | spec-ready | 1-5 players/team. Unique team name. Team score. |
| F-004 | Roles + active power | P0 | draft | Santa/Elf/Rudolph/Snowman/Grinch. Unique per team. One active power/night (rule TBD). |
| F-005 | Selfie avatar | P0 | spec-ready | Required selfie; camera fail => role-default fallback. Circle avatar. Session-only. |
| F-006 | Home + spin wheel | P0 | spec-ready | Weighted random pick among unplayed+enabled games. Reroll/skip. |
| F-007 | Mini-game roster (5) | P0 | spec-ready | 3 digital + 2 real-life. Role-team format. 5-10 min each. |
| F-008 | Scoring + leaderboard | P0 | spec-ready | Fixed points. Per-game + total. Host override. Leaderboard after every game. |
| F-009 | Final standings / winner | P0 | spec-ready | Podium + full ranking + reveal/drumroll/confetti. Tie-break = final mini-game. |
| F-010 | Reconnect / resume | P0 | spec-ready | `playerToken` in localStorage + WS state snapshot replay. |
| F-011 | Advanced host controls | P1 | draft | Jump to arbitrary game state/screen. |
| F-012 | Game pool admin | P1 | draft | Add/remove games, set weight, set game count before start. |
| F-013 | NFC real-life scoring | P1 | idea | NFC integration after host-manual scoring baseline. |
| F-014 | Sound/music pack | P1 | idea | Holiday SFX/music + mute toggle. |
| F-015 | Save/share moments | P2 | idea | Explicit opt-in only. Out of P0. |

## P0 default game roster

| Slug | Type | Scoring | Notes |
|---|---|---|---|
| `trivia-blizzard` | digital | auto | Holiday trivia on phones, timed. |
| `snowball-shake` | digital | auto | Tap/rapid input team total (no motion sensor dependency). |
| `emoji-carol` | digital | auto | Emoji clue on TV, team submits guess on phone. |
| `reindeer-ring-toss` | real-life | host manual | Physical toss, TV timer/rules/score entry. |
| `gift-wrap-relay` | real-life | host manual | Physical relay, TV timer/rules/score entry. |

## Notes
- Build gate: no P0 implementation until feature has spec in `specs/` with goal, flow, data, edge cases, acceptance criteria.
- Network assumption: flaky hotspot/data possible; reconnect/resume is P0.
- Session identity: 4-char A-Z code (no ambiguous chars), shown in lobby on TV and always on phone top bar.
- Privacy: selfies are in-session avatars only; delete on session end.
- Hosting: Cloudflare-hosted target. Session state must be scoped per room (Durable Object target).
