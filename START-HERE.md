# Start here

Your first session, in five prompts. Copy them, paste them, in this order. About an hour total,
and most of that is you playing.

You need: **Roblox Studio** open with your game, an **AI coding agent** started from inside this
folder, and the **Roblox Studio MCP** installed (a program on your machine plus a plugin inside
Studio — both have to be running).

*Stuck on any of that, or want the reasoning behind these five prompts? It's all in the free
guide, **Building a Roblox Game With AI** — [terrabyte.page](https://terrabyte.page) for the
newest, [terrabytesolutions.com/guides](https://terrabytesolutions.com/guides/) for all of them.*

---

## 1 · Prove the bridge is alive

Don't trust a list of tools. Make it read something real and check the answer is *your* game.

```text
Call get_place_info and tell me the name of the place I have open.
```

**It should say your game's name.** If it doesn't, or nothing comes back: check the plugin is
enabled in Studio's **Plugins** tab, make sure your game is open, and fully restart your
agent — not just the conversation. That fixes it almost every time.

---

## 2 · Tell it what you're making

`CLAUDE.md` is already here with the rules and the routing table filled in — and `AGENTS.md` is
an identical copy of it, so tools that look for that name instead get the same map. The top three
lines are blank because only you know the answers.

```text
Read CLAUDE.md. Then interview me — ask me questions until you can fill in the three blanks at
the top: what the game is in one sentence, who plays it and on what, and what we're working on
right now. Fill them in, keep them short, and show me the diff.

AGENTS.md is an identical twin of CLAUDE.md — make the same edit in both.

Then tell me where you'd file "the player's save data got wiped" — I want to check the map
actually works.
```

That last line is a test. If your agent can say where a save-data bug gets written down, the map
works. If it hesitates, fix the routing table, not the folders.

---

## 3 · Get something playable today

Don't plan. Don't design. Ask for the smallest playable version and watch it exist.

```text
Build me the smallest version of this I can actually play right now. The core thing only —
no menus, no UI, no scoring, no art.

When you're done, tell me what I should look for when I press Play.
```

Then **press Play.** Something will be wrong. That's the loop starting.

---

## 4 · Design it properly, once you've felt it

Now that you've played a broken version, you know things you didn't an hour ago.

```text
I want to properly design this before we build more. Ask me questions first — as many as you
need — then write it up as 01-design/GAME.md.

Before you write anything, go and RESEARCH how real games in this genre actually handle this,
and keep it grounded — no inventing.

Then be honest: which of these is going to be the most annoying to build, and what should we cut?
```

When it hands you the design, make it argue with itself:

```text
Now critique this. What's boring? What contradicts something else? What can't realistically be
built by one person? Give me a numbered list of what to cut.
```

An AI asked to please you says your idea is great. An AI asked to attack it finds the hole in
your economy before you build it.

---

## 5 · Learn the loop, and you're done here

From now on, this is the whole job. Open `02-build/FEEDBACK.md`, play with it on screen, and
write down what's wrong **while** you play — don't stop to send. Scruffy bullets are the correct
format. Don't number them, don't date them, don't tidy them.

Then one message:

```text
Read FEEDBACK, iterate.
```

That's it. `CLAUDE.md` / `AGENTS.md` already tells your agent what that means: work the `open`
items in order, turn each of your bullets into a numbered item with a status and a date, say in
one line what it actually did, ask a question instead of guessing, and log the round to
`TIMELINE.md`. Nothing gets deleted — items just move from `open` to `done` to `verified`, so
you can still find and cite a note you made months ago.

Then play again. That's the rest of the project.

---

**One habit worth starting now.** When a prompt of yours works especially well, save it to
`02-build/prompts.md` with a one-line note on what it's for. Six weeks in, that file is what
makes you fast.
