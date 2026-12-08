---
name: issue
description: Write a GitHub issue an agent or developer can finish without asking a question - one outcome, measurable success criteria with the command that checks them, and developer notes (where to start, what was tried, pitfalls). Use when opening any issue, splitting work, after a missed bar, or when the work queue runs low.
---

# issue

An issue is a contract: the person who picks it up must know what done looks like, how to prove it, and where to
start, without reading the conversation that produced it.

## Template

```markdown
<Blocked by #m.  |  Found by #k (machine, sha).>          <- first line, always

**Why.** The measured fact that makes this worth doing: the number, where it came from, who sees the harm.

**Goal.** One outcome, in one sentence. If you need "and", it is two issues.

**Success criteria** (all must hold; each is checkable):
- [ ] <metric> <comparator> <number> on <data set>, measured by `<command>` on <machine>.
- [ ] A test that fails before the change and passes after (name the property in one sentence).
- [ ] No regression: <guard metric> stays within <noise> of baseline <name/sha>.

**Developer notes.**
- Start here: `<file>:<function>` (the entry point), and the callers to check: `<grep pattern>`.
- Known facts: numbers and findings so far, with links to the comments that hold them.
- Tried and failed: <idea> -> <result>, so nobody repeats it.
- Pitfalls: data that must not be touched, shared files another issue owns, slow or flaky steps, held-out sets.
- Suggested approach (optional, non-binding): the smallest change that could reach the bar; the cheapest measurement
  that could refute it comes first.

**Out of scope.** What this issue must not grow into; name the follow-up issue if one exists.

**Done when:** <the success criteria in one line, for the closing commit and the queue scripts>.
```

## Rules

- Title = the outcome, not the activity: "Upload: a 2 GB file finishes in under 60 s on 100 Mbit", not "Look at uploads".
- Every criterion has a number, a comparator, the data, the command and the machine. "Faster", "better", "robust" are
  not criteria. A criterion that needs another machine says so: the builder lands with "Refs" and the measurer closes.
- The guard criterion is not optional for engine or data changes: say which metric must not move and the noise.
- Developer notes carry facts with sources, never a paraphrase of a spec: link the spec, design doc or comment.
- One issue = one deliverable = one agent run. Split anything bigger and link the parts ("Part of #e").
- Labels: one `status:`, one `machine:`, one `area:`, plus `bug`, `needs-user` or `v1-path` when true.
- Bugs add: steps to reproduce (exact command), expected vs actual, the first bad commit if known.
- Write in plain, short sentences; active voice; numbers with units.

## A batch

When asked to fill the queue: at least 6 issues, ranked against the project's launch bar. Mark which can run at the
same time (no shared files) and which machine each needs, so every slot can be filled.

## A missed bar

Do not reopen the same idea. Write a decision note: the facts (numbers), 2 or 3 options, the bar, your choice and why,
and the next issue for that choice. A product-behaviour choice goes to the user as one question.
