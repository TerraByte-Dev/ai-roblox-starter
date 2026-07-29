# 02-build — what we built, what broke, what we learned

## The place

- **Place name:** _(the Studio place this project builds)_
- **placeId:** _(record it — step zero of every session is having the right place open)_

Only one place is open in Studio at a time, and the bridge only sees the open one. If this
project grows into two places (a lobby and a match place, say), list both here and always tell
your agent which one you're in.

## What belongs here

The record of making the thing.

| File | Job |
|---|---|
| `FEEDBACK.md` | the item ledger — every note ever raised, each with an ID, a status and a date. Nothing deleted. |
| `TIMELINE.md` | the narrative log — what happened each round, append-only, newest at top. |
| `prompts.md` | your own prompts that worked. Grows into the most useful file you own. |
| `src/` | optional — a readable copy of the code, exported from Studio. |

**Two files, two questions.** `FEEDBACK.md` answers *"what did I ask for, and where does it
stand?"* — item by item, and an item never disappears, it only changes status. `TIMELINE.md`
answers *"what happened, and what did we learn?"* — one entry per round, never edited.

Keeping them apart is what stops either from rotting. Items get IDs so a note from three months
ago is still citable; the log stays append-only so it's still trustworthy. And because nothing
gets wiped, the ledger is also the record of what you keep asking for — which is exactly how a
missing rule or a missing system becomes visible.

## What doesn't belong here

- What the game is *meant* to be → `01-design/`
- Asset IDs → `03-assets/assets.md`
- Anything players read → `04-ship/PATCHNOTES.md`

## How to use it

**Play with `FEEDBACK.md` open.** Write scruffy bullets as you go — no IDs, no dates, don't stop
to send. Then one message: "Read FEEDBACK, iterate." Your agent adds the IDs and statuses; the
contract for what that means is in `CLAUDE.md` / `AGENTS.md`.

**Never accept "it works."** Ask what you should *see*. When an agent runs something in Studio,
the reply tells you the message arrived — it says nothing about whether the code was happy. An
error that got caught politely comes home labelled "executed successfully."

**Use the console.** Press **F9** in a running game for everything your code printed, plus
errors and live performance stats. When something's inexplicable, have your agent add prints at
each step, play, then paste back what you saw. "It prints the request but never the confirm"
tells it which half is dead. "The swap feels broken" buys you a guess.

**If an edit seems to do nothing,** stop the playtest and start it again before assuming it's
broken. A running game holds the version it already loaded.
