# &lt;YOUR GAME&gt; — project floor plan

> **Read this first, every session.** It is the map of this project.
>
> `CLAUDE.md` and `AGENTS.md` in this folder are **identical twins** — same content, two
> filenames, because different AI tools look for different names. Whichever one your tool reads,
> it gets the whole map. **If you change one, change the other in the same reply.**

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

**`02-build/FEEDBACK.md` is the item ledger.** Every note I have ever raised, each with an **ID,
a status and a date**. It is never wiped and nothing is ever deleted — items change status, they
don't disappear. That's what makes any of them referenceable months later.

**`02-build/TIMELINE.md` is the narrative log.** Append-only, newest at the top. What happened
in each round, what we learned, and what patterns are showing up.

So when I say **"read FEEDBACK, iterate"** — that is the whole instruction, and it means:

1. Read `02-build/FEEDBACK.md`. Work the items whose status is **`open`**, in order. Leave
   anything already `verified` or `cut` alone.
2. I write scruffy bullets — **you make them addressable.** Every item I added by hand gets an
   **ID** (`F-001`, `F-002`, … sequential, never reused), the date I raised it, and a status.
3. As you finish each item, set it to **`done`** with today's date and one line underneath
   saying what you actually did.
4. If an item is unclear or you think it's wrong: set it to **`question`** and write your
   question underneath it. **Never guess at what I meant.**
5. Don't touch items outside this round, and don't touch anything that isn't in the file.
6. When you're done, tell me **what to look at when I press Play.** Not that it worked.
7. **Append a dated round summary to the top of `02-build/TIMELINE.md`, citing the IDs you
   moved.** Do this in the same reply — don't wait to be asked, and don't wait for me to play it.
8. When I confirm it plays, flip those items from `done` to **`verified`**. If I say something's
   still wrong, it goes back to **`open`** with my note appended — same ID, another attempt.

**Statuses — this is the whole set. Don't invent more.**

| Status | Means |
|---|---|
| `open` | raised, not done yet. This is the work queue. |
| `done` | changed, waiting for me to play it |
| `verified` | I played it, it's right. Finished. |
| `question` | you need an answer from me before touching it |
| `cut` | decided against — keep the item, add the reason |

Two things still get their own message instead of the ledger: anything actually **broken**, and
any **change of direction**. Feedback rounds improve what exists. They don't decide what we're
making.

## Reading the log

Before you append to `TIMELINE.md`, read back over the last few rounds. If the same kind of
thing keeps showing up — the same file, the same class of bug, the same request from me, the
same manual step — **tell me**, and cite the item IDs that show it. Then propose one of:

- a **standing rule** for this file, so it stops happening, or
- a **system** that removes the whole class of problem instead of this one instance, or
- something I keep doing by hand that could be one script or one command.

Three of the same fix means a rule is missing. Noticing that is what the log is for, and it's
the reason items keep their IDs instead of being wiped.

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
- **Keep `CLAUDE.md` and `AGENTS.md` identical.** Change one, change the other.
