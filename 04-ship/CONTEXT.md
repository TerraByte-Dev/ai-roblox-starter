# 04-ship — everything about the live, published game

## What belongs here

This folder is the only one written for **someone other than you**.

| File | Job | Written for |
|---|---|---|
| `PATCHNOTES.md` | what changed in each release, newest at the top | **players** |
| `playtests.md` | what you tested, what broke, what felt wrong | you |

Also record here: the game's link, whether it's a Beta, and which version you can roll back to.

## What doesn't belong here

- Internal detail of what changed → `02-build/TIMELINE.md`
- What the game is meant to be → `01-design/`

## Patch notes write themselves

This is the bit that pays you back. You're already keeping `TIMELINE.md`. When you publish an
update, turn the last stretch of it into something a player can read:

```text
Read 02-build/TIMELINE.md since the last release. Write player-facing patch notes from it into
04-ship/PATCHNOTES.md, newest at the top.

Plain language, no internal file names, grouped by what a player will actually notice.
Say what changed and why it's better, not which script it was in.
```

`TIMELINE.md` is for you and your agent. `PATCHNOTES.md` is what you paste into your game's
update page or your Discord. Keeping a log stops feeling like admin the first time it hands you
a week of patch notes for free.

## Publishing, briefly

**Save and Publish are different things.** Save (Ctrl+S) keeps your changes and nobody else sees
them. Publish puts them in the live game. *"I swear I fixed that"* is usually a change that got
saved and never published.

**Reopen with File → Open from Roblox**, not from a local file, or you'll edit a stale copy and
wonder why nothing sticks.

**Publish a version you can roll back to before each big change.** Then every step is one undo
away from a working game.

**Publish it as a Beta.** Nobody expects a Beta to be finished, and that one decision removes the
fear of shipping something rough — which is what stops most people shipping at all.

## Before strangers play

Do the cheat audit (the prompt is in `02-build/prompts.md`). AI-written code copies the shape of
working code faithfully, including the shape that forgot to check anything. It'll be perfect for
honest players and fall apart for the first person who pokes at it.
