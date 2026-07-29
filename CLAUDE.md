# &lt;YOUR GAME&gt; — project floor plan

> Read this first, every session. It is the map of this project.
> `AGENTS.md` next to it just points back here.

## What this game is

**In one sentence:** _(fill in — what is it, and why does someone press Play?)_

**Who plays it, and on what:** _(fill in — who they are, phone or PC, how long a session is)_

**What we're working on right now:** _(fill in — the one thing in progress. Keep this current.)_

The long version lives in `01-design/GAME.md` once it's written. This stays short on purpose.

## Routing table — where things go

| Folder | What goes here | Read first |
|---|---|---|
| `01-design/` | what the game is meant to be | `01-design/CONTEXT.md` |
| `02-build/` | what we built, what broke, what we learned | `02-build/CONTEXT.md` |
| `03-assets/` | every model, image and sound, by ID | `03-assets/CONTEXT.md` |
| `04-ship/` | everything about the live, published game | `04-ship/CONTEXT.md` |

One row per folder, so nothing gets guessed at. If something you write has no home here, **say
so and add a row** — don't file it somewhere close enough.

## The loop

This project runs on two files. Learn these two and you know how I work.

**`02-build/FEEDBACK.md` is a whiteboard.** One round of notes, and only one. I fill it while I
play. You work it. Then it gets wiped clean for the next round. It is never a history and it
should never grow.

**`02-build/TIMELINE.md` is the log.** Append-only, newest at the top, nothing ever deleted.

So when I say **"read FEEDBACK, iterate"** — that is the whole instruction, and it means:

1. Read `02-build/FEEDBACK.md` top to bottom. That file is the entire scope of the job.
2. Work the items **in order**. Tick each one off in the file with one line saying what you did.
3. If an item is unclear, or you think it's wrong: **leave it unticked** and write your question
   underneath it. Never guess at what I meant.
4. Don't touch anything that isn't in the file.
5. When you're done, tell me **what to look at when I press Play**. Not that it worked.
6. **Wait for me to confirm it plays.** Then, and only then:
   - append a dated summary of the round to the **top** of `02-build/TIMELINE.md`
   - wipe `FEEDBACK.md` back to its blank header with the round number bumped by one

Two things still get their own message instead of the whiteboard: anything actually **broken**,
and any **change of direction**. Feedback rounds improve what exists. They don't decide what
we're making.

## Reading the log

Before you append to `TIMELINE.md`, read back over the last few rounds. If the same kind of
thing keeps showing up — the same file, the same class of bug, the same request from me, the
same manual step — **tell me**. Then propose one of:

- a **standing rule** for this file, so it stops happening, or
- a **system** that removes the whole class of problem instead of this one instance, or
- something I keep doing by hand that could be one script or one command.

Three of the same fix means a rule is missing. Noticing that is what the log is for.

## Rules

- **Ask me before adding a whole new system.** Small changes, just make them.
- **The server decides anything that matters** — damage, money, unlocks, ownership. Never the
  player's device. It can be made to say anything.
- **One system, one script.** Anything new gets its own script from line one. Don't pile
  features into an existing file.
- **If you're not sure what I meant, ask** instead of guessing.
- **Don't tell me it ran.** Tell me what it actually returned, and what I should SEE on screen.
- **Never invent an asset ID.** If you need one that isn't in `03-assets/assets.md`, stop and ask.
- **Write things down as you learn them** — in the same reply, in the right file, without me
  asking. A thing I corrected you on is worth more than a fact you could look up again.
- **Size and position UI in scale, not pixels.** Assume a phone held in two hands, thumbs over
  the bottom corners. Never cover the top-right corner — that's Roblox's own menu button.
