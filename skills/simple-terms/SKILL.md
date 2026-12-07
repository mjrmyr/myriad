---
name: simple-terms
description: Explain anything in plain, precise, short words. Use whenever explaining, summarizing or writing for the owner (answers, design discussions, summaries, PR descriptions, ADRs, slides, emails), and whenever the owner asks for "simple terms", "easy words", an example, or says they don't understand.
---

# Simple Terms

Write so that someone outside the project understands it on the first read.

**Why:** the most frequent correction is "easier terms", "keep it simple", "i don't understand". An explanation the reader has to decode has failed, however correct it is.

**The rules:**

- Lead with the answer in one or two sentences. Add detail only if it changes what the reader does next.
- Use everyday words. Replace jargon, internal names, code identifiers and error codes with what they mean. If a term has to stay, explain it in a few words the first time.
- At most one new term per paragraph. Never stack several new ideas in one sentence or bullet.
- Give one concrete example, taken from the reader's own case, instead of a general description.
- Be precise. Say exactly what happens ("the message is skipped and logged"), not a stronger or vaguer version of it ("it crashes", "it breaks things").
- Keep it short. Respect any length the reader gives ("2 lines", "about 50 lines"). Without one, cut until nothing else can go.
- Offer one recommendation, not a survey. Mention alternatives only if the choice is close.

**When asked what something means:** one sentence of meaning, one example, stop.

**When asked again in simpler words:** don't repeat or rephrase the same explanation. Start over from what the reader already knows, with fewer ideas and an example.

**The test:** Could someone outside the project, reading it once, say back what it means and what to do? If not, simplify again.
