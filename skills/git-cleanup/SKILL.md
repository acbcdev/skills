---
name: git-cleanup
description: Remove extra worktrees and merged branches, keeping only the current ones.
disable-model-invocation: true
allowed-tools:
    - Bash(git worktree*)
    - Bash(git branch*)
---

Leave one worktree and one branch (the current):
- `git worktree remove <path>` for each extra worktree, no `--force`.
- `git branch -d <branch>` for each other branch, never `-D`.
- Refuses (dirty worktree, unmerged branch) → keep it, list it to user.

Done: `git worktree list` and `git branch` show only the current entry plus the listed refusals.
