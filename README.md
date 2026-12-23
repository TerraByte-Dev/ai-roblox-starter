# ai-roblox-starter

**A blank project folder that makes your AI good at your Roblox game.**

Four folders and a dozen short markdown files, nearly all of them empty. Point an AI coding agent
at this folder and it knows where your game's design lives, where to write down what it built,
and how you like to work — before you've explained anything.

Works with **any** agent that can use tools — Claude Code, Codex, opencode, Cursor. The map is
written to both `CLAUDE.md` and `AGENTS.md`, so whichever filename your tool looks for, it finds
the whole thing.

You don't need to code. You describe what you want, press Play, and say what's wrong. This
folder is the part that makes that loop survive past week one.

```
├── CLAUDE.md ┐          the map. Your agent reads this every session.
├── AGENTS.md ┘          identical twin, for tools that look for this name instead.
├── START-HERE.md        your first session, in five copy-paste prompts.
│
├── 01-design/           what the game is meant to be
│   └── GAME.md            the design doc
├── 02-build/            what we built, what broke, what we learned
│   ├── FEEDBACK.md        ← the ledger. Every note, with a status. You'll live in this one.
│   ├── TIMELINE.md        ← the log. What happened each round. Append-only.
│   └── prompts.md         your own prompts that worked
├── 03-assets/           every model, image and sound, by ID
│   ├── assets.md          the ledger
│   └── audio.md           what each sound should sound like
└── 04-ship/             everything about the live, published game
    ├── PATCHNOTES.md      ← written for players. Generated from TIMELINE.md.
    └── playtests.md       what you tested, what felt wrong
```

Every folder has a `CONTEXT.md` saying what belongs in it and what doesn't.

> ### 📕 There's a free guide that teaches the whole method
>
> **Building a Roblox Game With AI** — how to go from a misspelled one-line idea to a published
> game without writing the code. This repo is the folder that guide tells you to make.
>
> **Newest guides → [terrabyte.page](https://terrabyte.page)**
> **Every guide → [terrabytesolutions.com/guides](https://terrabytesolutions.com/guides/)**
>
> Free, no email required. The repo works on its own, but the guide is where the *why* lives.

## Get going

1. **Use this template** (green button, top right) or just download the folder.
2. Install **Roblox Studio**, an **AI coding agent** (Claude Code, Codex, opencode — anything
   that can use tools), and the **[Roblox Studio MCP](https://github.com/Roblox/studio-rust-mcp-server)**.
   The MCP is what lets your agent actually touch Studio.
3. Open your game in Studio and leave it open.
4. Start your agent **from inside this folder** — it reads whatever folder it starts in.
5. Open **[`START-HERE.md`](START-HERE.md)** and work down it. Five prompts, about an hour, and
   most of that is you playing.

## The loop this is built around

Everything here exists to serve one habit.

**Play with `02-build/FEEDBACK.md` open.** Write down what's wrong *while* you play — don't stop
to send anything. Twenty small notes, grouped however you like.

Then send **one message**:

```
Read FEEDBACK, iterate.
```

Your agent already knows what that means, because `CLAUDE.md` / `AGENTS.md` tells it: work the
`open` items in order, give each of your scruffy bullets an **ID, a status and a date**, say in
one line what it actually did, ask a question instead of guessing, and log the round to
`TIMELINE.md` citing the IDs it moved. You write notes; it makes them addressable.

**Nothing is ever wiped or deleted.** Items change status — `open` → `done` → `verified` — so a
note you made three months ago is still findable and still citable.

| Status | Means |
|---|---|
| `open` | raised, not done yet. The work queue. |
| `done` | changed, waiting for you to play it |
| `verified` | you played it, it's right |
| `question` | needs your answer — deliberately not guessed at |
| `cut` | decided against, with the reason kept |

Three files, three different jobs, and none of them rot:

| File | Answers | Lifespan |
|---|---|---|
| `FEEDBACK.md` | what did I ask for, and where does it stand? | forever, status changes |
| `TIMELINE.md` | what happened, and what did we learn? | forever, append-only |
| `PATCHNOTES.md` | what will a player notice? | forever, per release |

**That's the part that pays you back.** Your patch notes get written *from* the log, for free.
And because the ledger keeps everything, the third time the same fix shows up it's visible — and
your agent is told to stop and say *that's a missing rule or a missing system*, not to fix it a
fourth time.

## Why bother with folders at all

Your agent will produce a lot of writing worth keeping: design decisions, explanations of bugs it
fixed, asset IDs, reasons it did something a particular way. **None of it survives in a chat** —
long conversations get squashed into summaries and the details fall out. Then you explain your
economy for the third time on a Thursday.

Anything in a file survives, because your agent re-reads it. That's the difference between an
assistant who forgets you every morning and one who's been on the project since day one.

Two rules keep it working:

- **Keep the map short.** A rule buried on page four is a wish. And keep `CLAUDE.md` and
  `AGENTS.md` identical — edit one, edit the other.
- **When something has no home, add a row to the routing table.** A folder your agent doesn't
  know about is one it won't use, and you end up with an orderly cupboard nobody opens.

*(The idea underneath this is the Interpretable Context Methodology — folders as memory, with a
note on each door. You don't need to know that to use this. It's a labelled cupboard, and the
labels are for a reader who forgets everything overnight.)*

## Use it however you like

MIT. Delete what you don't want, rename anything, fork it into your own thing. It's a template —
it's supposed to end up not looking like this.

The one thing worth keeping intact is the `FEEDBACK` / `TIMELINE` split. That's the part that
does the work.

---

Built out of shipping **ShellShift**, a tactical shooter live on Roblox under **TerraByteStudios**
— the swap, the buy phase, a hundred-plus camos, all made this way without writing the code.

**The guide:** *Building a Roblox Game With AI* — free at
[terrabyte.page](https://terrabyte.page) (newest) or
[terrabytesolutions.com/guides](https://terrabytesolutions.com/guides/) (all of them).

**Come show me what you make** — broken first attempts are my favourite thing in there:
[discord.gg/MXBYHMpWk8](https://discord.gg/MXBYHMpWk8) · **@terrabyte.dev** ·
[terrabytesolutions.com](https://terrabytesolutions.com)
