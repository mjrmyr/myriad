---
name: principle-name-what-it-does
description: Apply when naming, renaming or reviewing functions, variables, types, tables or files. A name says what the code does, to what and for whom, so a call site reads without opening the definition.
---

# Name what it does

A name says what the code does, to what, and for whom. A reader should understand a call site without opening the definition.

**Why:** names are the most frequent review correction after scope. "can't read from the name" and "doesn't describe anything" mean the reader had to open the code to understand the call.

**Functions:**

- Use verb + object: `createNotification`, not `create`. `countUnreadUserNotifications`, not `countUnread`.
- Say what happens, not how it is called. Avoid names made only of prepositions or vague verbs, like `profileOf`, `updateFrom`, `applyChanges`, `handle` or `process`. Use `updateUserNotification` instead of `applyChanges`.
- Name what the caller gets back. If it returns notifications, call it `getNotifications`, even if they are grouped inside.
- Name the purpose, not the shape: `isEligibleForDiscount` tells the reader why, `isEligibleCustomer` doesn't.

**Booleans:** start with `is`, `has`, `can` or `should`, followed by the exact condition. Use the official term: `isUniqueConstraintViolation`, not `isUniqueViolation`.

**Types and tables:** scope generic words by their owner when the codebase has more than one kind: `UserNotification` and `UserPreferences`, not `Notification` and `Preferences`.

**Consistency:**

- Use one word per concept across the codebase. Don't mix `fetch`, `get` and `load` for the same thing.
- Longer is fine when it is clearer. Don't abbreviate.

**When renaming more than a few names:** first list the proposed names, old → new, and get a yes. Then rename everything in one commit. Don't change direction halfway.

**The test:** Read only the call site. Can you tell what happens, to what, and what comes back? If not, rename.
