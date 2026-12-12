# P0 - Game Loop + Spin Wheel (F-006, F-007)

## Goal
Run a 90-min night through a clear home -> wheel -> game -> score -> leaderboard loop.

## Non-goals
- No P1 game-pool admin UI.
- No NFC scoring.
- No arbitrary jump-to-state (P1).

## User flow
1. Host starts night from lobby.
2. TV shows home screen: unplayed/played games, current standings.
3. Host spins wheel.
4. Wheel picks weighted random game from `enabled && unplayed`.
5. Host can reroll (before start) or skip.
6. Game intro shown on TV (and phone where relevant).
7. Host starts game; timer runs.
8. Game ends (auto or host action).
9. Scores applied; leaderboard shown.
10. Return home; repeat until selected game count complete.
11. Final standings shown.

## Screens / states
- Home: game count progress, next action, leaderboard peek.
- Wheel: spin animation, selected game card.
- Game intro: rules/timer/role-team note.
- Active game: TV game screen + phone input for digital games.
- Post-game: score delta + leaderboard.

Game states: `pending -> active -> done|skipped`.

## Data model
```ts
GameDef {
  slug: string;
  title: string;
  type: 'digital'|'real_life';
  durationMs: number;        // 5-10 min
  weight: number;            // default 1
  enabled: boolean;          // default true
  scoringMode: 'auto'|'host_manual';
}

GameRun {
  sessionCode: string;
  slug: string;
  status: 'pending'|'active'|'done'|'skipped';
  startedAt: number | null;
  endedAt: number | null;
}
```

## Realtime / events
- `wheel.spin` -> selects eligible game by weight
- `wheel.reroll` -> reselects eligible game
- `game.start` / `game.end` / `game.skip`
- `game.state` (broadcast snapshot)

## Edge cases
- No eligible games: go to final.
- Reroll when only one eligible game: no-op with message.
- Skip mid-game: mark skipped; no placement points unless host enters manual score.
- Host refresh mid-game: restore current game/timer/state.
- Duration overrun: host can end manually; timer shows overtime.
- Weighted pick: zero/negative weight treated as ineligible.

## Acceptance criteria
- Wheel only selects unplayed+enabled games.
- Weight influences selection probability.
- Host can reroll and skip.
- 5 default games can complete in one session.
- Game state survives host refresh/reconnect.

## Open questions
- O4/roster: confirm final featured-role/power hook per game once O1 resolved.
- P1: add/remove games and weight editing UI before start.
