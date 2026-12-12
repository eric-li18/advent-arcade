# P0 - Host Session + Console (F-001)

## Goal
Anyone can create and run a 90-min holiday game night from one laptop browser shown fullscreen over HDMI.

## Non-goals
- No login/account system.
- No separate TV client/app.
- No co-host role (P0).
- No P1 jump-to-state.

## User flow
1. User opens landing page on laptop.
2. Clicks `Create Room`.
3. Server creates session with 4-char code and host-capability token.
4. Browser stores host-capability token in localStorage and opens host console.
5. Host console shows lobby (QR + code + joined teams/players).
6. Host starts night, runs wheel/games, shows leaderboard/final.
7. Host ends session; session data purged.

## Screens / states
- Landing: create room CTA.
- Host lobby: QR (lobby only), code, team list, player count, start button.
- Host game: current game screen, timer, controls (skip/reroll/override score).
- Host leaderboard: post-game standings.
- Host final: winner reveal/drumroll/confetti.

Session states: `lobby -> playing -> paused -> playing -> final -> ended`.

## Data model
```ts
Session {
  code: string;              // 4 chars A-Z, exclude ambiguous chars (O/I)
  status: 'lobby'|'playing'|'paused'|'final'|'ended';
  hostCapabilityTokenHash: string;
  gameCount: number;         // default 5
  currentGameIndex: number;  // 0-based
  currentGameSlug: string | null;
  createdAt: number;
  endedAt: number | null;
}
```

## Realtime / events
- `session.create` (HTTP) -> `{code, hostCapabilityToken, session}`
- `session.state` (WS broadcast) -> full session snapshot
- `host.action` (WS, requires host capability) -> `{type:'start'|'pause'|'resume'|'skip'|'reroll'|'override_score'|'end'}`
- `session.ended` (WS broadcast)

## Edge cases
- Host refresh: recover host console via localStorage host token.
- Multiple tabs: both can control if same host token; last action wins.
- Create clicked twice: one session per click; UI should debounce.
- End session: confirm required; purge player avatars/state.
- No players: start disabled with clear message.
- Cloudflare isolate churn: session state must be reconstructable from durable session store.

## Acceptance criteria
- Anyone can create room without auth.
- Host sees 4-char code and lobby QR.
- Host can run 5 games end-to-end with P0 controls.
- Host refresh restores control.
- Ended session rejects new joins and WS actions.
- Players never receive host-capability token.

## Open questions
- O2: is creator-browser token model sufficient (shared machine risk accepted)?
- O3: Durable Object per session confirmed?
- O6: TTL cleanup after end/abandon.
