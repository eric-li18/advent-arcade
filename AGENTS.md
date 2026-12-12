<!-- BEGIN:nextjs-agent-rules -->

## This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->

<!-- BEGIN:nextjs-agent-upgrade -->

## Next.js upgrade reminders

Upgrade reminders emitted by this project's installed Next.js CLI during `next dev` or `next build` are part of the `experimental.agentUpgrade` workflow. Follow these reminders' instructions while respecting user instructions declining upgrades.

<!-- END:nextjs-agent-upgrade -->

<!-- BEGIN:nextjs-agent-feedback -->

## Report Next.js feedback

The project owner enabled `experimental.agentFeedback`, authorizing this feedback pass. When enabled, `next dev` writes this block and restores it if removed. Commit `AGENTS.md` with your work to keep the tree clean.

During the current user request, retain anonymized facts as feedback candidates for meaningful or recurring Next.js issues:

- Crashes, hangs, OOMs, or unexpected slowness
- Incorrect behavior, output, errors, or diagnostics
- Missing, unclear, or conflicting documentation
- Unexpected CLI, codemod, Skill, or upgrade behavior and non-obvious workarounds

Continue the current user request without reporting immediately. Routine debugging is not feedback. Verify changes before retaining them as feedback candidates. Never retain code, logs, paths, URLs, secrets, personal information, or project-specific data.

Retain qualifying friction even if it is later fixed or worked around; record the final outcome during the reporting pass.

Before the final response, run one reporting pass. If candidates remain, run `npx --no-install next internal agent-feedback-instructions` once from the directory whose `package.json` declares `next` without piping or truncating its output. Follow its output or error guidance. If a network sandbox blocks it, retry with network access; if it still returns no output, continue normally.

<!-- END:nextjs-agent-feedback -->

## Advent Arcade product plan

- Product: holiday mini-game night, 10-20 adults, ~90 min, laptop+HDMI host screen, phones as controllers.
- Source of truth: `FEATURES.md` (ideas/priority/status), `specs/00-decisions.md` (locked/open decisions), `specs/` (build-ready specs).
- Priority: `P0` playable end-to-end. `P1` polish/resilience. `P2` nice-to-have.
- Build gate: no P0 implementation until the feature spec has goal, flow, data model, edge cases, and acceptance criteria.
- UX: TV/laptop host view = spectacle, big type, distance-readable. Phone view = fast input, big tap targets, low typing.
- Network: Cloudflare-hosted target; flaky hotspot/data possible. Reconnect/resume is P0 (WebSocket + state snapshot).
- Session: 4-char A-Z code (no ambiguous chars). QR in lobby only; code always visible on phone top bar.
- Identity: name + team (max 5) + unique role per team + selfie circle avatar. Fallback avatar allowed when camera fails. Session-only; delete on session end.
- Host: anyone can create a room. Creator browser holds host capability; joined players never gain host controls.
- Games: 5 default games (3 digital, 2 real-life). Digital = auto score. Real-life = host manual score now, NFC later.
