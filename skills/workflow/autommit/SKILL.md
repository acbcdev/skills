---
name: autommit
description: Automate commit messages using the Conventional Commits specification.
disable-model-invocation: true
argument-hint: (atomic, features, domain)
allowed-tools:
    - Bash(git status*)
    - Bash(git log*)
    - Bash(git diff*)
    - Bash(git show*)
    - Bash(git config*)
    - Bash(git add*)
    - Bash(git reset*)
    - Bash(git hook*)
    - Bash(git commit*)
    - Bash(git branch*)
    - Bash(git switch*)
    - Bash(git merge*)
---

Strategy: $ARGUMENTS

Format: `<type>(<scope>): <description>`

## Strategies
- `atomic` (default) - atomic commits
- `features` - feature commit across files
- `domain` - group by business domain (auth, payments, etc.)

## Branch gate
Commits land on a work branch. `git branch --show-current` is `main` or `master` → `git switch -c <type>/<scope>` first, using the dominant type and scope of the planned commits (e.g. `feat/auth`). Uncommitted changes carry over. Already on another branch → commit there.

Gate created the branch → after the last commit, merge it back: `git switch <default> && git merge --ff-only <type>/<scope>`. `--ff-only` fails → stop and report; resolving divergence is the user's call.

Group changes by strategy, then commit each group: `git add <files-affected> && git commit -m "<message>"`. Never include co-author info.

## Pre-commit gate
Pre-commit hook present (`git config core.hooksPath` dir or `.git/hooks/pre-commit`) → gate runs once, over ALL changes:
1. `git add -A && git hook run pre-commit` — RED → fix, re-run until GREEN. Commits wait.
2. `git reset` (worktree keeps formatter fixes), then commit per strategy with `git commit --no-verify`.

## Rules
- Imperative present tense ("add" not "added")
- `!` for breaking changes: `feat(api)!: change user response`
- Body only when "why" isn't obvious

Done: `git status` clean, every commit matches the format, commits made on a work branch, and a gate-created branch fast-forwarded into the default.
