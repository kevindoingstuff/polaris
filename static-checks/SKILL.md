---
name: static-checks
description: Set up and keep static checks that only fail on new findings: type check, lint, format, import-boundary rules and dead-code detection, as one command with a baseline file. Use when adding a static check to a project, or when a check finding must be fixed or accepted.
---

# static-checks

## One command, one baseline

- One script runs every check: lint and format (ruff), types (pyright or mypy), dead
  code (vulture, report only), import boundaries (an `ast` test).
- A baseline file lists today's findings. The command fails only on a finding that is not in the baseline. A fixed
  finding is removed from the baseline in the same commit; a new finding is fixed, never added, unless the commit
  message says why.
- Pin each tool version in a dev requirements file.

## Where it runs

In CI and in the scheduled full run, never in the push hook (pushes stay fast). Builders may run it before a push.

## Import boundaries

Write the project's module rules as a test that reads the imports with `ast`. A rule is one line of rules text and one assert.

## Dead code

vulture reports; a deletion is its own commit, proved by the test suite and the quick eval unchanged. Delete old APIs so
agents cannot copy the wrong pattern.

## Codemods

Repo-wide changes are done with a syntax-tree tool (LibCST, or `ast` to find), never find-and-replace, and land as one
commit with a differential run (old tree against new tree, same outputs).
