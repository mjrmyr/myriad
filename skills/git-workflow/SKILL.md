---
name: git-workflow
description: The owner's rules for commits, branches and pull requests. Load whenever changing code, committing, branching, pushing or opening a PR for the owner, in any repository.
---

# Git Workflow

These rules apply in every repository, including ones with no linting for them.

- Commit each change as soon as it is done and checked, without asking. This is a standing request to commit. Never end a turn with finished work left uncommitted.
  Why: the owner keeps having to ask "you didn't commit? why?".
- Make one change per commit. When fixing several review points or bugs, make one commit for each, not one for all.
  Why: each change can be reviewed and reverted on its own.
- Write commit messages as a single all-lowercase headline: `feat|fix|refactor|chore: summary`. Only those four types, no scope, no body. A required co-author trailer is the only extra line.
  Why: the owner rewrote commits that had bodies and "hates" anything else.
- Branch from the default branch (`main`) unless told otherwise. Never branch from another feature branch on your own; if a stacked branch seems needed, ask first. Before creating a branch, check that the base is right.
  Why: a wrong base pulls unrelated commits into the PR.
- Give each feature its own branch and PR. Split work along natural seams, like database, processing and endpoints, into separate PRs.
  Why: small PRs get reviewed fast and properly.
- Before pushing, check the PR size with `git diff --stat <base>...HEAD` and `git log --oneline <base>..HEAD`. If the diff is larger than the request explains, or has more commits than expected, stop and tell the owner before pushing.
  Why: the owner should never be surprised by a PR's size on GitHub.
- Add follow-up commits to the existing PR instead of opening a new one. Don't force-push a shared branch unless asked.
  Why: history stays readable and nobody loses work.
- Open PRs ready for review, not as drafts. Rationale goes in the PR description, not in commits or code.
  Why: the PR is where review and discussion happen.
- Work in a fresh branch, and a fresh worktree when the tool supports it. Push and open a PR when done.
  Why: parallel work stays isolated and every change gets reviewed.
- Don't add scope nobody asked for. Record decisions in the PR description so other agents and reviewers on the same branch see them. Fetch before pushing; if another agent pushed, look at what it changed before overriding it.
  Why: several agents may share a branch.
