# G2 - Snowball Shake (digital)

## Goal
High-energy digital team game using rapid taps (no motion sensor dependency).

## Type
Digital (`auto` scoring).

## Duration
5 min.

## Team format
Role-teams. Team total = sum of member taps/clicks during active window.

## TV screen
- Big timer.
- Team snowball meters (live totals).
- Final ranking.

## Phone screen
- Single large "Throw Snowball" tap button.
- Local tap count + team total.
- Disabled before start / after end.

## Scoring
- Count valid taps during active window.
- Convert final team totals to fixed placement points.
- Anti-spam cap: server-side max taps/sec threshold.

## Power hook
Pending O1 active-power decision.

## Host controls
- Start, pause/resume (optional), end, override placement.

## Edge cases
- Flaky network: batch tap increments (e.g. every 500ms) to reduce WS traffic.
- Client clock skew: server start/end window authoritative.
- Button mashing beyond cap: excess ignored.

## Acceptance criteria
- Works on iPhone 11 Pro Max Safari.
- No motion permission required.
- Team totals update live on TV.
- Placement points emitted once at game end.
