# claude-less

**A CLAUDE.md that makes Claude push back before it ships features.**

Inspired by 37signals — _Getting Real_, _REWORK_, _Shape Up_. The philosophy that the best products are the ones that said no the most times.

---

## Why this exists

Claude Code (and every AI assistant like it) has one default behavior: **ship**.

Ask for a feature, you get a feature. Ask for a setting, you get a setting. Ask for a toggle, a flag, a config option, "just in case" logic — you get it all, neatly typed, passing tests, merged without friction.

That is exactly the problem.

Software doesn't die because it lacked features. Software dies because it drowns in them. Every flag, every edge case, every "power user" accommodation is weight. The product gets heavier every week until no one — including the builder — can explain what it does anymore.

Claude is an incredible engineer. But without a taste layer, it is a feature factory.

This repo is the taste layer.

---

## What it is

One file: `CLAUDE.md`.

Drop it at the root of your project. Claude Code reads it on every session. From that moment on, before Claude writes code for any new feature, it has to:

1. Answer who the feature is for (and reject you if the answer is "me" or "one user")
2. Name what the feature breaks or displaces
3. Propose a 20% version that solves 80% of the problem
4. Account for the permanent cost of maintaining it forever

If all four pass, it writes a one-paragraph spec first. If any fail, it rejects you — or shrinks the feature — before touching code.

Default answer: **no**.

It will argue with you. That's the point.

---

## How to use it

```bash
curl -O https://raw.githubusercontent.com/appeardev/claude-less/main/CLAUDE.md
```

Drop it at the root of your project. That's it.

Claude Code picks it up automatically. Next time you ask for a feature, you'll get a `REJECT:`, `SHRINK:`, or `SHIP:` reply — not a PR.

Works with any project. Works with any stack. The logic is about judgment, not language.

---

## Who this is for

- Solo builders tired of their AI shipping 12 features per day for nobody
- Teams using Claude Code Max / Cursor / Windsurf who notice the codebase is growing faster than the user base
- Anyone who has read _REWORK_ and wants their AI to act like it also read _REWORK_

If you believe the product should be smaller, not bigger — this is for you.

If you want more features faster, go use the default setup. You don't need this.

---

## What it won't do

- Write product copy
- Prioritize your backlog
- Make your designers happy
- Turn bad ideas into good ones

It pushes back on new features. It will not fix old ones, and it will not replace judgment — it sharpens it.

---

## Credit

The anchor is 37signals. Everything here is a loose translation of their writing — _Getting Real_, _REWORK_, _Shape Up_ — into a format Claude can actually follow.

If you haven't read them, read them. This file is a poor substitute.

---

## License

MIT. Fork it, change it, make it yours. If you make it better, open a PR — but remember rule one: **default to no**.

---

_Built by [@appeardev](https://github.com/appeardev). Find me on [LinkedIn](https://linkedin.com/in/imjorgediaz) or [X](https://x.com/jorgediazapps) — where I post about building with Claude Code and saying no to 80% of the features I almost shipped._
