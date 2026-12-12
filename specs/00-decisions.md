# Decisions

Locked product/tech decisions for Advent Arcade. Update this file when a decision changes.

## Locked

### Event
- Duration: 90 minutes.
- Players: 10-20 adults (25+).
- Tone: holiday/Xmas, adult-friendly.

### Network / devices
- Network may be flaky phone hotspot or mobile data.
- Oldest target device: iPhone 11 Pro Max (Safari-safe patterns required).
- Hosting target: Cloudflare-hosted.

### Display / host
- Laptop browser fullscreen, HDMI to TV. No separate TV app.
- One host screen.
- P0 host controls: start/pause/resume, skip game, reroll wheel, override scores, end session.
- P1 host controls: jump to arbitrary game state/screen.
- QR code shown in lobby only.
- 4-char alphabetic session code shown in lobby and always on every phone top bar.

### Session / access
- Anyone can create a room. No auth gate to create.
- Once a player joins, player must not gain admin/host controls.
- Host capability model: room creation returns host-capability token stored in creator browser localStorage; host actions require it. No PIN, no login. (Implementation detail; satisfies "no special auth to create" and "players cannot become admin".)

### Join / lobby
- Join fields: name + team.
- Team size: 1-5 players.
- No mid-night join for P0 (2-way door; keep model extensible).
- No name/selfie moderation.

### Roles
- 5 roles (tentative names): Santa, Elf, Rudolph, Snowman, Grinch.
- Player picks 1 role.
- One role per player per team; no duplicate role inside same team, ever.
- Roles are gameplay-changing via active power (one use/night). Concrete power rules: see Open O1.

### Character / selfie
- Selfie required at creation.
- Camera denied/failure fallback: role-default avatar allowed (`avatarFallback=true`).
- Avatar shape: circle only.
- Retake allowed on creation screen before confirm; not after confirm (P0).
- Storage: session-only. Delete/purge on session end.

### Games
- 5 games total for a night (default), 3 digital + 2 real-life.
- Host can pick game count (default 5). P0 ships default 5.
- 5-10 minutes per game.
- Role-team format.
- Real-life games use flat TV screen for prompt/timer/scoreboard now; NFC scoring later (P1).
- Digital scoring: automatic from game input.
- Real-life scoring: host enters scores/placements (P0), NFC later.
- Game pool editable (P1): add/remove games, set weight.
- P0 data model includes `enabled` + `weight` per game. Wheel picks by weight among unplayed+enabled games.

### Scoring / winner
- Fixed placement points.
- Leaderboard shown after every game.
- Tie-breaker: final mini-game result. If still tied: shared winner.
- Final screen: winner reveal/drumroll/confetti + team/avatars.

### Tech
- Start with in-memory session model; Cloudflare target requires session-scoped durable state (Durable Object target).
- Realtime: WebSocket.
- Reconnect: `playerToken` stored in localStorage; WS reconnect sends `{code, playerToken}` and receives session snapshot.

## Default roster

| Slug | Type | Scoring | Featured role (placeholder) | Weight |
|---|---|---|---:|---:|
| `trivia-blizzard` | digital | auto | TBD | 1 |
| `snowball-shake` | digital | auto | TBD | 1 |
| `emoji-carol` | digital | auto | TBD | 1 |
| `reindeer-ring-toss` | real-life | host manual | TBD | 1 |
| `gift-wrap-relay` | real-life | host manual | TBD | 1 |

## Open (resolve before build)

- O1 **Active power rules (P0 blocker):** define per-role power, trigger, target, limit, effect, UI, and edge cases. Recommended default for P0 simplicity: uniform mechanic (`+3` to own team, once/night, activated before game score lock) with role-themed name/animation. Alternative: distinct powers per role (higher complexity).
- O2 **Host capability enforcement:** confirm creator-browser token model is enough (no PIN, no login). If host opens on shared machine, anyone with tab can control; accepted?
- O3 **Cloudflare state shape:** Durable Object per session (recommended) vs other. Must support WS + snapshot + cleanup.
- O4 **Score formula:** fixed placement points default proposed `10/7/5/3/1` scaled to team count; confirm.
- O5 **Final mini-game tie-break:** if final game is team-tied or skipped, fallback is shared winner; confirm.
- O6 **Session cleanup:** when to purge session/avatar data (on end, TTL, both).
