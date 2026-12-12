# G3 - Emoji Carol (digital)

## Goal
Teams guess Christmas/carol titles from emoji clues.

## Type
Digital (`auto` scoring).

## Duration
5-8 min.

## Team format
Role-teams. One guess submission per team per round (first counts).

## TV screen
- Emoji clue.
- Round timer.
- Revealed answer.
- Team score/placement.

## Phone screen
- Text input or multiple-choice (pick one for build; default multiple-choice for speed).
- Submit button.
- Correct/incorrect feedback.

## Scoring
- Correct: base points.
- Faster correct: speed bonus (optional).
- End-of-game: convert to fixed placement points.

## Power hook
Pending O1 active-power decision.

## Host controls
- Start, next clue, reveal, skip, end, override placement.

## Edge cases
- Text-input mode: normalize case/punctuation/spacing.
- Duplicate submission: first counts.
- No correct answers: 0 round; continue.

## Acceptance criteria
- Clues readable on TV at distance.
- Phone submission works on flaky network.
- Placement points emitted once at game end.
