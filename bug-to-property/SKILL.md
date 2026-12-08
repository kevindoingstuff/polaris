---
name: bug-to-property
description: Turn one fixed bug into a property test that would have caught it. Use after a red build, a reverted commit, or a closed bug issue. States the broken invariant, writes a seeded property test in a new rules block, and proves it fails with the fix reverted and passes with it.
---

# bug-to-property

Input: one source: a closed bug issue, a red-main issue, or a revert commit.

1. Read the fix (or the revert) and the issue. Skip when a test that already fails on the bug exists, or the bug was a
   one-off data fault (say so in the reply).
2. State the invariant the bug broke as one sentence with its input range, for example "real dust on a busy scene keeps
   its heal, for every seeded scene of contrast 0.2 to 0.8".
3. Write a seeded property test (seeded draws plus the boundaries; the run count in the rules text) in a NEW rules block
   of a new or existing test file. Never edit an existing rules block. Use the project's synthetic helpers; no real data
   in unit tests.
4. Prove it bites: in a copy of the tree, revert the fix (or re-apply the reverted commit) and
   show the test fails; on the real tree it passes. Put both result lines in the commit message.
5. Add the module row to the project's test table, and the file to the fast CI list if it runs under about 5 s, else to
   the excluded list with the reason.
6. Land with "Refs" to the bug and the red-main issue.
