# P0 - Reconnect / Resilience (F-010)

## Goal
Keep players in game during flaky hotspot/data and normal phone refreshes.

## Non-goals
- No offline full gameplay.
- No guaranteed recovery after session ended/purged.

## User flow
1. Player joins and confirms profile.
2. Server issues `playerToken`; client stores in localStorage (scoped by session code).
3. Phone disconnects/refreshes.
4. Client reconnects WS with `{code, playerToken}`.
5. Server validates and returns current snapshot.
6. Player resumes same team/role/avatar/game screen.

## Screens / states
- Reconnecting banner on phone.
- Restored current screen.
- Error states: invalid/expired session, token invalid, session ended.

## Data model
```ts
ReconnectRequest {
  code: string;
  playerToken: string;
}

SessionSnapshot {
  session: Session;
  player: Player;
  team: Team;
  currentGame: GameRun | null;
  leaderboard: LeaderboardRow[];
  you: { canUsePower: boolean };
}
```

## Realtime / events
- `ws.hello` -> auth/resume
- `ws.snapshot` -> full state
- `ws.ping/pong` heartbeat
- `player.presence` connected/disconnected

## Edge cases
- Phone airplane mode / refresh during lobby or active game.
- Duplicate tabs with same playerToken: same player identity; last active tab receives input priority (define).
- Stale token after session end: show ended message.
- Host disconnect: players remain; game pauses or waits per host state.
- Clock/timer drift: server is source of truth for timer.

## Acceptance criteria
- Refresh restores player without redoing join when session active.
- Reconnect works during lobby and mid-game.
- Invalid token does not grant another player's state.
- WS reconnect uses bounded retry/backoff.

## Open questions
- O3: Durable Object state guarantees and cleanup TTL.
- Backoff policy (e.g. 1s,2s,5s,max 10s) tuned for mobile.
