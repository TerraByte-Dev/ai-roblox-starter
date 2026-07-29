# 03-assets — every model, image and sound, by ID

## What belongs here

**A list, not files.** You upload something to Roblox, Roblox stores it and hands back a number,
and your code only ever uses that number. **The number is the asset.** Lose the list and your
files are unreachable even though they still exist.

| File | Job |
|---|---|
| `assets.md` | the ledger. One row per asset. Every asset the game references. |
| `audio.md` | what each sound should sound like, grouped by what it's for. |

Add a file for image briefs too once you have more than a handful — one line each, describing
what each one is. A set of textures written in one file looks like a set. The same textures
described one at a time in a chat don't.

## What doesn't belong here

- Actual image, audio or model files. They live on Roblox's cloud. This folder holds the map.
- Code that uses the assets → `02-build/`

## How to use it

**Log on use.** The moment you get an ID, it gets a row. Use the *name* in code, never the bare
number.

**Never let your agent invent an ID.** A made-up number is a silent, confusing failure. If it
needs one that isn't in the ledger, it should stop and ask.

## Two things that will confuse you

**A brand new upload looks failed.** It's waiting for Roblox's moderation, not broken. Upload the
day before you need things.

**Roblox scans asset names for rude words hidden inside longer words** and rejects the whole
upload. Give files boring names and keep the pretty ones in your code.
