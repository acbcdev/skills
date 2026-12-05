---
name: autommit
description: Automate commit messages using the Conventional Commits specification.
disable-model-invocation: true
argument-hint: (atomic, feature, domain)
model: haiku
allowed-tools: 
    - Bash(git stash*)
    - Bash(git log*)
    - Bash(git diff*)
    - Bash(git show*)
---

Format: `<type>(<scope>): <description>`

<default> strategy `atomic` </default>
## Strategies
- `atomic` - atomic commits
- `features` - feature commit across files
- `domain` - group by business domain (auth, payments, etc.)

$ARGUMENTS

Determine grouping strategy, generate conventional commit messages. Never include co-author info.

`git add <files-affected> && git commit -m "<message>"`

## Pre-commit gate
Pre-commit hook present (`git config core.hooksPath` dir or `.git/hooks/pre-commit`) → gate runs once, over ALL changes:
1. `git add -A && git hook run pre-commit` — RED → fix, re-run until GREEN. Commits wait.
2. `git reset` (worktree keeps formatter fixes), then commit per strategy with `git commit --no-verify`.

## Cleanup
After last commit, leave one worktree and one branch (the current):
- `git worktree remove <path>` for each extra worktree, no `--force`.
- `git branch -d <branch>` for each other branch, never `-D`.
- Refuses (dirty worktree, unmerged branch) → keep it, list it to user.

## Rules
- Imperative present tense ("add" not "added")
- `!` for breaking changes: `feat(api)!: change user response`
- Body only when "why" isn't obvious
