# Specs

Build-ready specs for Advent Arcade P0/P1 features.

## Rules
- No P0 implementation starts until the feature spec has: goal, non-goals, flow, data model, realtime/events, edge cases, acceptance criteria.
- TV/laptop host view = spectacle, readable at distance.
- Phone view = fast input, big tap targets, low typing, flaky-network tolerant.
- Keep specs small and testable. Update spec before changing behavior.

## Index

| Spec | Feature(s) | Pri | Status |
|---|---|---:|---|
| [00-decisions.md](./00-decisions.md) | all | P0 | locked/open |
| [p0-host-session.md](./p0-host-session.md) | F-001 | P0 | draft |
| [p0-join-lobby-teams.md](./p0-join-lobby-teams.md) | F-002,F-003 | P0 | draft |
| [p0-roles-characters.md](./p0-roles-characters.md) | F-004,F-005 | P0 | draft (O1) |
| [p0-game-loop-wheel.md](./p0-game-loop-wheel.md) | F-006,F-007 | P0 | draft |
| [p0-scoreboard-winner.md](./p0-scoreboard-winner.md) | F-008,F-009 | P0 | draft |
| [p0-reconnect-resilience.md](./p0-reconnect-resilience.md) | F-010 | P0 | draft |
| [p1-host-controls-advanced.md](./p1-host-controls-advanced.md) | F-011 | P1 | draft |
| [p1-game-pool-admin.md](./p1-game-pool-admin.md) | F-012 | P1 | draft |
| [games/README.md](./games/README.md) | F-007 | P0 | draft |
| [games/g1-trivia-blizzard.md](./games/g1-trivia-blizzard.md) | F-007 | P0 | draft |
| [games/g2-snowball-shake.md](./games/g2-snowball-shake.md) | F-007 | P0 | draft |
| [games/g3-emoji-carol.md](./games/g3-emoji-carol.md) | F-007 | P0 | draft |
| [games/g4-reindeer-ring-toss.md](./games/g4-reindeer-ring-toss.md) | F-007 | P0 | draft |
| [games/g5-gift-wrap-relay.md](./games/g5-gift-wrap-relay.md) | F-007 | P0 | draft |

## Spec template

```md
# <Feature>

## Goal
## Non-goals
## User flow
## Screens / states
## Data model
## Realtime / events
## Edge cases
## Acceptance criteria
## Open questions
```
