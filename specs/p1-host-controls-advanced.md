# P1 - Advanced Host Controls (F-011)

## Goal
Give host recovery tools for live-event mistakes.

## Non-goals
- No full audit UI (P2).

## Controls
- Jump to arbitrary game state/screen.
- Force-unlock/reopen lobby (if product allows).
- Manual player/team fix tools (rename, move team) - TBD.

## Edge cases
- Jumping mid-score can invalidate pending score events.
- Jump to ended game must define whether scores remain.

## Acceptance criteria
- Host can recover from wrong-screen/wrong-state without restarting room.

## Open questions
- Which states are legal jump targets?
- Require confirmation text for destructive jumps.
