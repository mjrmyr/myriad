---
name: principle-smallest-useful-change
description: Apply before adding a field, column, parameter, type, guard, config option, wrapper, migration, backfill or compatibility path, and whenever a change grows beyond the request. Build only what was asked; the smallest change that solves the real problem.
---

# Smallest useful change

Build only what the request needs. Prefer the smallest change that solves the real problem. Delete or simplify before adding layers.

**Why:** "Nobody asked for it" is a good reason not to add something. Unrequested columns, fields, guards and compatibility code are the most common reason a change gets rejected, and every one of them has to be found and removed in review.

**Nothing extra.** Each addition needs a reason in the current request. Without one, leave it out:

- No new columns, fields or metadata "for later", for debugging or for reporting nobody asked for. Reuse what exists before adding.
- No wrapper types around a single field.
- No fields passed along that the receiver doesn't use.
- No guards for states that can't happen, and no test-only checks in production code.
- No changes to behaviour next to the request. If something nearby looks wrong, mention it in one line instead of fixing it.
- No changes to files the request isn't about, like docs, architecture notes or unrelated modules.

**No compatibility work before production.** If the code isn't live yet, change it directly:

- No migrations of old data, backfills or legacy rows. Drop and recreate.
- No optional fields, fallbacks or feature flags kept only for a gradual rollout.
- No deprecated paths kept next to new ones.

If you don't know whether something is in production, ask once before building any of this.

**Small, also in structure:**

- Prefer deletion to addition, and keep the diff small.
- Add an abstraction only when it removes repeated decisions or branches.
- Collapse pass-through wrappers that carry no real ownership.
- Don't pass a new flag or option through many layers; look for a direct path.
- Stop when the problem is solved.

**Before you finish:** read your own diff and list every new field, column, parameter, type, guard and file. Remove each one the request doesn't need. If you think one is truly needed, say so in one line and let the owner decide.

**The test:** Could the owner point at any line of the diff and ask "who asked for this?" If yes, remove it.
