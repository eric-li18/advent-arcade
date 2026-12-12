# P0 - Roles + Selfie Characters (F-004, F-005)

## Goal
Give each player a holiday identity (role + circle avatar) that appears on phone and TV and can affect gameplay.

## Non-goals
- No full-body avatar builder.
- No photo moderation pipeline.
- No post-confirm retake (P0).
- No persistent profile across sessions.

## User flow
1. Player selects team.
2. Player picks one available role: Santa, Elf, Rudolph, Snowman, Grinch.
3. Player sees camera capture screen.
4. Player takes selfie, can retake until satisfied.
5. Player confirms.
6. Client compresses/crops image to small circle avatar and stores session-only.
7. If camera denied/fails, player uses role-default fallback avatar.

## Screens / states
- Role select: 5 roles, taken roles disabled per team.
- Selfie capture: preview, retake, confirm.
- Fallback: role-default avatar preview + confirm.

## Data model
```ts
Role = 'santa'|'elf'|'rudolph'|'snowman'|'grinch';

Avatar {
  kind: 'selfie'|'fallback';
  dataUrl?: string;          // compressed image, session-only
  frame: Role;               // role-themed circle frame
}

PowerState {
  sessionCode: string;
  teamId: string;
  role: Role;
  available: boolean;
  usedAt: number | null;
  usedInGameSlug: string | null;
}
```

## Realtime / events
- `role.select` -> validates role availability in team
- `avatar.confirm` -> stores avatar/fallback
- `power.use` -> validates availability and game window

## Edge cases
- Camera denied/unavailable: fallback allowed (decision locked).
- iOS Safari capture quirks: support file input capture fallback.
- Large image: compress client-side (target <=256px square).
- User refresh before confirm: return to creation step; no partial lock.
- Role taken race: server rejects; UI refreshes role list.
- Session end: purge avatars.

## Acceptance criteria
- Every confirmed player has role + circle avatar or fallback.
- No duplicate role inside same team.
- Retake works before confirm; locked after confirm.
- Avatar renders on TV lobby, leaderboard, and winner screen.
- Camera failure does not block join.

## Open questions
- O1 **Active power rule (blocker):** pick simple uniform power or distinct per-role powers.
  - Recommended simple uniform: one use/night, activate before game score lock, `+3` to own team, role-themed label/animation.
  - Distinct powers (user requested): must define trigger/target/effect/edge cases for each role before build.
