# P0 - Scoreboard + Final Winner (F-008, F-009)

## Goal
Make competition visible: update scores after every game and end with a clear winner moment.

## Non-goals
- No historical stats across sessions.
- No complex analytics dashboard.

## User flow
1. Game ends.
2. Points calculated (digital auto or host manual for real-life).
3. Host confirms/overrides if needed.
4. Leaderboard shown on TV and phone summary.
5. After final game, final standings screen shows podium + full ranking.
6. Winner reveal plays (drumroll/confetti) with team + avatars.

## Screens / states
- Post-game leaderboard: rank, team, delta, total.
- Host score panel (real-life): enter placements/scores, apply override.
- Final standings: top 3 podium, full list, winner moment.

## Data model
```ts
ScoreEvent {
  id: string;
  sessionCode: string;
  gameSlug: string;
  teamId: string;
  points: number;
  reason: 'placement'|'power'|'override'|'adjustment';
  createdAt: number;
  byHost: boolean;
}

LeaderboardRow {
  teamId: string;
  rank: number;
  totalPoints: number;
  wins: number;              // 1st-place finishes
  lastGameDelta: number;
}
```

## Scoring
- Fixed placement points (default proposal, confirm O4):
  - 1st 10, 2nd 7, 3rd 5, 4th 3, 5th 1
  - if fewer teams, use top N ranks.
- Digital games: auto-generate placement score events.
- Real-life games: host enters placements; system generates score events.
- Host override: add adjustment/override score event; totals recalc from events.

## Tie-breaker
- Primary: final mini-game placement/result.
- Fallback (final tied/skipped): shared winner.

## Realtime / events
- `score.apply` (server/host)
- `score.override` (host capability required)
- `leaderboard.state` (broadcast)
- `final.state` (broadcast)

## Edge cases
- Override after later games: totals recalc globally.
- Negative/invalid points: reject.
- Missing team/player disconnect: score by team, not connection.
- Tie at final: follow tie-breaker rule deterministically.

## Acceptance criteria
- Leaderboard shown after every game.
- Totals equal sum of score events.
- Host override works and is reflected on TV/phone.
- Final screen shows deterministic winner/shared winners.
- Winner screen includes team name and avatars.

## Open questions
- O4: confirm point table.
- O5: confirm tie fallback when final mini-game cannot break tie.
