---
name: measure
description: Make a number another agent can trust and rerun. Use when running an eval, benchmark, sweep, trip or scorecard for an issue. Covers where the command comes from, what the result must name, noise, comparing only like with like, and how results are posted and moved.
---

# measure

1. The command comes from a file in the repo at a named sha. Never a one-off script that is not committed or saved
   next to the result.
2. Heavy work runs through the project's slot tool. Long output goes to
   a file; read it with tail or grep.
3. Every number names: machine, sha, baseline (name and sha), and the rerun noise (run twice if the noise is unknown).
4. Compare only on the same machine and the same inputs. A difference inside the noise is "no change".
5. Report against the bar of the issue only: pass or fail with the number. No advice on what to build next.
6. Post one issue comment with a table: case, metric, baseline, this run, delta, noise, seconds. Edit that comment for
   reruns; do not start a thread.
7. Files that another machine needs leave by the project's transfer tool,
   never by a commit to main.
8. Stop a sweep when two steps in a row change nothing outside the noise.
9. Held-out cases are an alarm, never a target: do not tune on them.
