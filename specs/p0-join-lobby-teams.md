# P0 - Join, Lobby, Teams (F-002, F-003)

## Goal
10-20 adult players join from phones quickly using QR/code, pick name/team/role, and appear in TV lobby.

## Non-goals
- No mid-night join (P0).
- No moderation/reporting.
- No account auth.

## User flow
1. TV lobby shows QR + 4-char code.
2. Player scans QR (`/play?code=ABCD`) or enters code.
3. Player enters name.
4. Player creates team or joins existing team (max 5).
5. Player picks available role in team.
6. Player captures selfie (or fallback avatar).
7. Player confirms and enters lobby/wait screen.
8. Phone top bar always shows `CODE · TEAM · ROLE`.

## Screens / states
- Phone join: code + name.
- Phone team: create/join.
- Phone role: available role slots.
- Phone avatar: camera/retake/confirm.
- Phone lobby: waiting + current status.
- TV lobby: QR, code, teams, players, ready count.

## Data model
```ts
Team {
  id: string;
  sessionCode: string;
  name: string;
  color: string;
  scoreTotal: number;
}

Player {
  id: string;
  sessionCode: string;
  teamId: string;
  name: string;
  role: 'santa'|'elf'|'rudolph'|'snowman'|'grinch';
  avatar: string;            // small data URL/blob ref, session-only
  avatarFallback: boolean;
  playerToken: string;       // secret resume token
  connected: boolean;
  lastSeenAt: number;
}
```

## Realtime / events
- `player.join` -> validates code/name/team/role
- `team.create` / `team.join`
- `lobby.state` (broadcast) -> teams + players (no secrets)
- `player.presence` -> connected/disconnected

## Edge cases
- Bad code: clear error.
- Duplicate team name: reject.
- Team full (5): reject join.
- Role already taken in team: reject/select disabled.
- Duplicate player names: allowed; disambiguate by team/avatar.
- Lobby locked after start: reject new join with friendly message.
- QR hidden after lobby; code remains on phone.
- Flaky network: join steps retry-safe/idempotent.

## Acceptance criteria
- 20 players can join same session.
- TV lobby updates live as players join.
- Team cannot exceed 5 players.
- No duplicate role inside same team.
- Phone always shows 4-char code after join.
- New joins blocked after session starts (P0).

## Open questions
- Should team color be auto-assigned or host/player picked?
- Should host be able to lock/unlock lobby manually (P1)?
