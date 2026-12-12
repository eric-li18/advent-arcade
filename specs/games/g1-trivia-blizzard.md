# G1 - Trivia Blizzard (digital)

## Goal
Fast holiday trivia on phones. Teams compete by correct answers + speed.

## Type
Digital (`auto` scoring).

## Duration
5-8 min.

## Team format
Role-teams. Each round: one answer per team (first submitted by any team member counts) or all players answer and team score aggregates (pick in build spec; default: one team answer).

## TV screen
- Question, 4 options, countdown timer.
- Teams answered indicator.
- Reveal correct answer + round delta.
- Running mini-leaderboard.

## Phone screen
- Big 4 answer buttons.
- Locked after submit/time.
- "Answer sent" feedback.

## Scoring
- Correct answer: base points (e.g. 100).
- Speed bonus: optional small bonus by remaining time.
- End-of-game: convert team totals to fixed placement points.

## Power hook
Pending O1 active-power decision.

## Host controls
- Start game, next question, skip question, end game, override final placement.

## Edge cases
- Disconnect mid-question: unanswered = 0 for round.
- Tie on final points: use total correct, then fastest cumulative time.
- Duplicate submits: first counts.

## Acceptance criteria
- All teams can answer on iPhone Safari.
- Timer and lock state are server-authoritative.
- Placement points emitted once at game end.
