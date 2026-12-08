---
name: simplicity-review
description: Check that a design or diff is the smallest change that meets the request. Use before changing an existing design or to review a proposed change for unnecessary additions and leftovers.
---

# Simplicity Review

Read `principle-redesign-from-first-principles` and `principle-smallest-useful-change`.

1. **Before editing:** State what you would build if the requirement had been there from day one. On a revision, start from the updated request, not the previous patch.
2. **Before committing:** Give a fresh reviewer the request and the full diff against the branch base, without your earlier rationale. For each new or retained route, field, type, guard, or compatibility path, ask what would break if it were removed. If no reviewer is available, check the diff yourself.

Name what can go and why. If you are implementing the change, remove it and rerun the relevant checks. If asked only to review, report the findings without editing.
