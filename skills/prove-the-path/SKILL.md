---
name: prove-the-path
description: Use when a feature or fix crosses system boundaries, or when it is unclear which step needs to change. Check each uncertain step, then verify the outcome through the whole path.
---

# Prove the path

Start with one observable outcome. Follow the path that produces it, change only what the evidence shows is missing, then prove the pieces work together.

1. **Define success from the outside.** Name the input, the result the caller should see, and what must stay unchanged. Trace what the real sender emits and what the receiver expects. Use the intended contract to decide what should happen and the code to see what happens today. If live input is unavailable, build a synthetic example from that evidence and say what you couldn't verify.
2. **Check the first boundary before changing code.** Send a realistic input and assert what comes out, not just that it was accepted. If the check fails, confirm that it fails for the missing behavior, not because the test setup is broken.
3. **Prove each uncertain step on its own.** Give it the input it would really receive and check its output or the state it owns. If it already works, leave production code alone. If it fails, make the smallest fix that explains the failure.
4. **Run one representative case through the whole path.** Start at the real entry point and check the result where the caller sees it. Don't prefill the state the run is meant to create. Use real components or local equivalents where practical, and say which boundaries the run didn't cover.
5. **Separate discoveries from requirements.** If the outcome doesn't need an improvement you found along the way, leave it out or give it its own change.

Small checks tell you **where** to change code. The full run tells you **whether** the change delivers the outcome. Every step ends with something you can observe, not just something you changed.

Example: To support a new device in an existing upload flow, first check that an upload publishes both expected messages. Feed those messages to the processors independently to see which ones already handle them. Then send one upload through the local stack and check both read APIs without preloading the results.
