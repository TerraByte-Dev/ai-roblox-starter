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
| `FEEDBACK.md` | the whiteboard — one round of notes, wiped every round. Never a history. |
| `TIMELINE.md` | the log — append-only, newest at top, nothing ever deleted. |
| `prompts.md` | your own prompts that worked. Grows into the most useful file you own. |
| `src/` | optional — a readable copy of the code, exported from Studio. |

Keeping the whiteboard and the log apart is the whole trick. A whiteboard nobody erases becomes
a pile you stop opening. A log people keep editing stops being something you can trust.

## What doesn't belong here

- What the game is *meant* to be → `01-design/`
- Asset IDs → `03-assets/assets.md`
- Anything players read → `04-ship/PATCHNOTES.md`

## How to use it

**Play with `FEEDBACK.md` open.** Write as you go, don't stop to send, then one message:
"Read FEEDBACK, iterate." The contract for what that means is in `CLAUDE.md`.

**Never accept "it works."** Ask what you should *see*. When an agent runs something in Studio,
the reply tells you the message arrived — it says nothing about whether the code was happy. An
error that got caught politely comes home labelled "executed successfully."

**Use the console.** Press **F9** in a running game for everything your code printed, plus
errors and live performance stats. When something's inexplicable, have your agent add prints at
each step, play, then paste back what you saw. "It prints the request but never the confirm"
tells it which half is dead. "The swap feels broken" buys you a guess.

**If an edit seems to do nothing,** stop the playtest and start it again before assuming it's
broken. A running game holds the version it already loaded.
