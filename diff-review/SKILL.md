---
name: diff-review
description: Adversarial review of one finished diff before it lands. Use when a reviewer agent must decide land or fix first. Lists each changed behaviour and the check that covers it, the required checks that did not run, and one input that should break it. No style comments.
---

# diff-review

Input: a worktree and its issue. Read `git diff origin/main...HEAD`, the issue body and its last comment.

1. **Behaviours.** List each behaviour the diff changes (not each line). Include behaviour changed for callers the
   issue did not name: grep every caller of each changed function.
2. **Coverage.** For each behaviour: the check that would fail if it were wrong, and whether it ran (output in the
   builder's reply or rerun it yourself if it is cheap). A test that only exercises the new branch is not coverage of
   the old behaviour it may have broken.
3. **Required checks not run.** From the project's docs: the checks these paths need.
4. **Break it.** Try one input that should break the change: a boundary, an empty input, the
   noisy or crowded case, the other platform. Read-only: tests and quick evals may run; no edits.
5. **Verdict.** `verdict: land` or `verdict: fix first`, then at most 5 findings, each: what is wrong, the input, and a
   command that reproduces it. Rank by harm. Nothing you could not reproduce or point to in the code.

A fix that passes its own test and breaks a neighbour is the case to look for.
