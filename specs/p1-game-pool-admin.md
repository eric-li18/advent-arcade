# P1 - Game Pool Admin (F-012)

## Goal
Let host configure which games are in the night and how likely each is picked.

## Non-goals
- No game-code editor in UI.
- No marketplace/import system.

## User flow
1. Host opens pool settings before start.
2. Host enables/disables games.
3. Host sets weight per enabled game (default 1).
4. Host sets game count (default 5).
5. Wheel uses weighted random among enabled+unplayed games.

## Data model
```ts
GamePoolItem {
  slug: string;
  enabled: boolean;
  weight: number;   // integer >= 0; 0 means not pickable
}

SessionConfig {
  gameCount: number; // default 5
}
```

## Edge cases
- All disabled/zero-weight: cannot start.
- Game count > enabled games: reject or clamp with warning.
- Weight very large: cap (e.g. 100).

## Acceptance criteria
- Host can enable/disable games.
- Host can set weights.
- Wheel selection respects weights.
- Default setup works with no config.

## Open questions
- Allow mid-night pool edits? (default no).
- Expose game count picker in P0 or P1.
