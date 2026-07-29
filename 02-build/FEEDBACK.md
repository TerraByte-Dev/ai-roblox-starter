# Feedback ledger

<!-- ─────────────────────────────────────────────────────────────────────────────
     NOTHING IN THIS FILE IS EVER DELETED. Items change STATUS, they don't disappear.
     That's what makes any note from three months ago still findable and citable.

     YOU (the human):  play with this file open. Under the newest round heading, write
                       scruffy bullets — whatever's wrong, however you'd say it out loud.
                       Don't add IDs, don't add dates, don't stop to send anything.
                       When you're done playing:  "Read FEEDBACK, iterate."

     YOUR AGENT:       full contract is in CLAUDE.md / AGENTS.md under "The loop".
                       Short version — work the `open` items in order, give every
                       hand-written bullet an ID + date + status, set each to `done`
                       with one line on what you did, use `question` instead of
                       guessing, then log the round to TIMELINE.md citing the IDs.
                       Never renumber and never delete.
     ───────────────────────────────────────────────────────────────────────────── -->

**Statuses:** `open` (the work queue) · `done` (awaiting my playtest) · `verified` (confirmed
right) · `question` (needs my answer) · `cut` (decided against, reason kept)

**Next ID:** `F-001` _(agent: bump this as you assign. Never reuse a number.)_

---

## Round 1 — _(date)_

_(Write your bullets here. Group them under `###` sub-headings if you like — Movement, Shop,
The map, Sound, UI. Your agent adds the IDs and statuses.)_

-
-

---

<!-- Once a round is fully `verified`, leave it here. Rounds stack downward, newest on top.
     If this file ever gets genuinely unwieldy, move the oldest closed rounds into
     02-build/feedback-archive.md — move them, never delete them, and keep the IDs. -->

## What a worked round looks like

_(Reference only — delete this section once you have real rounds of your own.)_

### Guns

- `F-014` **verified** · raised 2026-07-20 · done 2026-07-20 · confirmed 2026-07-21
  Slugger one-shots way past close range. Should fall off hard after ~58 studs.
  → Added falloff: full damage to 58 studs, scaling to 35% by 90. Mag 3, reserve 9.

- `F-015` **question** · raised 2026-07-20
  No reload sound on the Ranger.
  → There's no Ranger reload in `03-assets/assets.md` and I won't invent an ID. Want a
  placeholder from the Roblox library, or are you making one?

### Buy phase

- `F-016` **done** · raised 2026-07-20 · done 2026-07-20
  I can still shoot during the buy phase. Shouldn't be able to.
  → Round-state flag was staying on through warmup; the server now rejects fire requests
  unless state is `live`. Watch for: clicking during buy does nothing, no error in F9.

- `F-017` **cut** · raised 2026-07-20 · cut 2026-07-20
  Prices unreadable on a phone.
  → Superseded by the HUD rework in `F-021`; not worth fixing this layout twice.
