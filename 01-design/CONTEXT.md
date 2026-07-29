# 01-design — what the game is meant to be

## What belongs here

The thinking, not the code. What the game is, who it's for, the loop the player repeats, what
you're building first and what you're deliberately not building yet.

This folder is the source of truth for **intent**. When the built game and this folder disagree,
this is what the game was *supposed* to be — which is exactly the conversation worth having.

- `GAME.md` — the design doc. The one file here that matters.
- Add more files when one topic gets big enough to deserve its own page: a map, an economy, a
  progression curve, one system you keep rethinking. Then add a row to the routing table in
  `CLAUDE.md`, or your agent won't know it exists.

## What doesn't belong here

- Code, or notes about code → `02-build/`
- What actually got built or broke → `02-build/TIMELINE.md`
- Asset IDs → `03-assets/assets.md`
- What players can see in the live game → `04-ship/`

## How to use it

Be greedy in `GAME.md`. Describe the game you actually want, not the version you think is
realistic — asking for everything and cutting back costs you nothing. Then make your agent
attack it and tell you what to cut.

Design changes made *after* building starts get logged in `02-build/TIMELINE.md` too, so the
reason for the change survives, not just the change.
