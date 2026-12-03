---
codex: 1
project: MindAttic.Cryptography
code: M.CRYP
layer: stories
status: living
updated: 2026-10-12
---
<!-- GENERATED from MindAttic.Tickets/data/Tickets.db by `tickets db render`. Do not edit: this file is rewritten from the database; change stories and tickets with the tickets CLI. -->

# MindAttic.Cryptography — User Stories
> ✅ done (shipped & tested) · 🟡 partial · ⬜ planned. Every ✅ cites the test.

## Priority backlog
_Nothing recorded yet._

## Tickets
> Permanent log of every change and fix — this repo's ticket system. Rows are append-only: never
> delete or reword one; only move its Status (open → closed / wont-do) and fill in Ref. Status is
> a word, not a glyph, so tickets don't count toward the story index. Keep this section last.

| ID | Date | Type | Status | Summary | Ref |
|---|---|---|---|---|---|
| M.CRYP-T1 | 2026-10-12 | docs | closed | Start the permanent ticket log in USER_STORIES.md | — |
| M.CRYP-T2 | 2026-10-15 | chore | closed | Remove duplicate command copies (/quickload, /quicksave) now centralized at the user level (~/.claude/commands) | M.FLOW-T14 |
| M.CRYP-T3 | 2026-10-16 | chore | closed | install.ps1 adds this repo's 9 .prose/commands stubs for the shared global commands, so any LLM client finds them | mindattic-agent-standard/install.ps1 run 2026-10-16 |
| M.CRYP-T4 | 2026-10-16 | chore | closed | Bug hunt: run an exhaustive /bughunt over the whole repo and fix every real bug found (each fix under its own fix ticket), then hunt again; close this only when a full pass finds nothing | clean pass: repo has no source code (placeholder; no project, no tests) |
| M.CRYP-T5 | 2026-10-16 | chore | wont-do | Run the full unit test suite and fix every failure (each under its own fix ticket) until it passes; put the passing run in --ref. No test project: close this wont-do saying so | No test project: repo is a placeholder with no source (see M.CRYP-T4) |
| M.CRYP-T6 | 2026-10-16 | chore | wont-do | Clean up code and docs: remove dead code, stale comments and outdated or duplicated docs, and simplify where behaviour doesn't change (/simplify); tests stay green | portfolio reset: no code exists; archive candidate |
| M.CRYP-T7 | 2026-10-16 | docs | wont-do | Bring README.md up to date with the code as it is now (what it is, setup, usage, commands, current state), following codex-standard/README-STYLE.md; README.htm regenerated if the repo has one | portfolio reset: README already says placeholder; archive candidate |
| M.CRYP-T8 | 2026-10-18 | docs | closed | Update USER_STORIES.md | — |
| M.CRYP-T9 | 2026-10-19 | chore | wont-do | Convert tracked source files to LF line endings via .gitattributes, per HOUSE-LAW-13 (low priority) | — |
| M.CRYP-T10 | 2026-10-20 | docs | closed | Publish MindAttic.Cryptography docs to GitHub Pages via the shared Agency DocFX pipeline: run adopt-docs-site.ps1 (README.md as home page, docs/*.md as articles, API reference only where the code builds in CI), enable Pages with build_type=workflow, set the repo homepage URL, retire tools/build-readme.ps1 and README.htm, confirm the docs Actions run is green and https://mindattic.github.io/MindAttic.Cryptography/ returns 200. Depends on MAT-T8. | — |
| M.CRYP-T11 | 2026-10-31 | docs | closed | Update USER_STORIES.md | — |
| M.CRYP-T12 | 2026-11-02 | docs | closed | Adopt MindAttic.Agency docs-site pipeline, publish README to GitHub Pages (HOUSE-LAW-14) | — |
| M.CRYP-T13 | 2026-11-02 | fix | closed | Bughunt sweep, two passes: find and fix real bugs across tracked source (user request 2026-11-02) | — |
| M.CRYP-T14 | 2026-11-10 | chore | closed | Crash recovery: commit the command-catalog sync (.agent/commands/*.md) and regenerated docs/USER_STORIES.md left uncommitted by the session crash | — |
| M.CRYP-T15 | 2026-11-10 | chore | closed | Adopt the shared docs-site pipeline: turn on GitHub Pages | — |
| M.CRYP-T16 | 2026-11-17 | docs | closed | Update USER_STORIES.md | — |
| M.CRYP-T17 | 2026-11-24 | fix | wont-do | Hunt the whole repo for real bugs with no time limit and fix every confirmed one | portfolio reset: no code exists; archive candidate |
| M.CRYP-T18 | 2026-11-29 | chore | closed | README.md becomes the standard short pointer to the repo's MindAttic docs wiki page; its full content moves to docs/overview.md, the wiki front page (MAT-T355) | — |
| M.CRYP-T19 | 2026-12-03 | chore | closed | Commit the regenerated docs/USER_STORIES.md before the workspace reset (MAT-T541) | 95a8519 |
| M.CRYP-T20 | 2026-12-03 | chore | open | Where a non-epic ticket filed without a parent is seated and flagged, so none enters the plan unseated; move its children to where they really belong | — |
| M.CRYP-T21 | 2026-12-03 | chore | closed | Where a non-epic ticket filed without a parent is seated and flagged, so none enters the plan unseated; move its children to where they really belong | children done |
