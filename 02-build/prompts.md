# Prompts that worked

> Your own, not somebody else's — that's the point. A prompt that worked on *your* game is worth
> more than any list you can download, because it's shaped around how you talk and what you're
> building.
>
> Tell your agent once: *"whenever a prompt of mine works especially well, save it here with a
> one-line note on what it's for."* Then stop thinking about it.

## Format

```markdown
### What it's for
`the prompt, verbatim`
```

---

## Three to start you off

These are general. Everything below them should be yours.

### Make it tell you the truth instead of the label
```text
Don't tell me it ran. Tell me what it actually returned, and tell me what I should SEE on
screen when I press Play.
```

### Debug something inexplicable
```text
I can't work out why <thing> isn't working. Add print statements showing <the values you care
about> at each step, so I can watch them in the console while I play.

Tell me exactly what I should see printed if it's working properly.
```

### Check nobody can cheat, before strangers play
```text
Audit this game as if you were trying to cheat at it:

- Every message my device can send the server: does the SERVER check it's allowed? List each
  one and what it checks.
- Anything that matters — damage, money, unlocks — is the SERVER the one deciding it? Show me where.
- What could someone send directly to give themselves something free?

Give me the findings as a list I can fix one at a time.
```

---

_(Yours below. Add as you go.)_
