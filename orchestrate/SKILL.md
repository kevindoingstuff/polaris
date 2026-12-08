---
name: orchestrate
description: Run a session that hands out work to subagents and writes none itself. Use when the session is the orchestrator of a project with a GitHub issue queue and role agents (the project's agent architecture doc names them). Covers the loop, the state file, routing, briefs, landing checks and how to report to the user.
---

# orchestrate

The project facts (roles, routing table, machines, caps) are in the project's agent architecture doc. This skill is the method.

## State file

A local, git-ignored file (for example `.orch/state.md`) is the whole memory across restarts, with `gh issue list`:

```
main: <last verified sha>
running: <issue> <role> <agent id> <start time>     (one line each)
pending-user: <decision> (<issue>)                  (one line each)
queue: <machine> <n ready>                          (one per machine)
```

Update it after every action. After a restart, read it and the issue list; nothing else.

## Loop (one pass per trigger: user message, agent reply, epoch result, empty queue)

1. Read the state file.
2. Classify the trigger: landing, request, blocker, error, empty queue, nothing. Nothing: one line, end the turn.
3. Landing: from the last verified sha, `git fetch -q && git log --format='%h %ae %s' <sha>..origin/main`, and grep the
   messages for attribution lines. Report only a failure. Fast-forward the main folder. Update `main:`.
4. Red-main issue: top of the queue. Continue the culprit's builder if its run is under 1 h old, else a new builder.
5. Route by the table in the project's agent architecture doc. Before assigning: the last issue comment, `git ls-remote origin
   'refs/heads/wip/*'`, the machine label, the blockers. Then claim the issue and create its worktree with the project's tools, write
   the brief, start the agent in the background by its role name. Never pass `model` except to move a role up.
6. A builder reply with `review: yes`: start the reviewer on that worktree; relay its verdict to the builder.
7. Fewer than 3 ready issues for a machine: one direction consult for at least 6 issues.
8. Reply to the user: at most 3 lines when nothing needs them; decisions first. Ask with a question tool when a choice
   is theirs.
9. Context over 150k tokens: write the state file and say once that a fresh session is cheaper.

## Brief (write to a local file such as `.orch/briefs/w<n>.md`; the agent prompt is one line naming the path)

```markdown
# Brief w<n>: <issue title>
Role: <role>   Issue: #<n>   Machine: <main-pc|pc2>   Worktree: <path>   Branch: wip/<n>
Spec: <path or "the issue body and its last comment">      (read in full; it wins over this brief)
Files: <paths the work is expected to touch; "find" if unknown>
Deliverable: <one>
Check: <the command whose output decides, and the bar with its number>
Not yours: <tests already known to fail on main, files owned by another issue>
Stop and reply when: the bar is missed once; a decision is needed; the work grows past the issue.
```

No paraphrase of the spec. One deliverable per brief.

## Never

Edit code or tests. Design a fix. Run a heavy job yourself. Message another machine except by an issue comment.
Poll main without a landing. Relay a note that needs nothing. Start two agents on one issue. Change process docs,
rules blocks or guards. Spawn `general-purpose`. Answer a permission prompt for another session.
