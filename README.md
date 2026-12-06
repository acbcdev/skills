# Skills

Sharp [Claude Code](https://claude.com/claude-code) skills. Commit, prefactor, ship.

[![skills.sh](https://skills.sh/b/acbcdev/skills)](https://skills.sh/acbcdev/skills)

```bash
npx skills@latest add acbcdev/skills
```

## Skills

| Skill | What it does |
|-------|--------------|
| **autommit** | Conventional Commits, generated for you. Strategies: `atomic`, `features`, `domain`. |
| **before-implement** | Spots prefactoring before you write code. "Make the change easy, then make the easy change." |
| **readme-writer** | Writes a README that sells the project like a landing page. |
| **code-smells** | Scans for SOLID, KISS, YAGNI, DRY, Demeter, naming, React smells. Ranked findings. |
| **setup-feedback-loops** | Wires static check, tests, formatter behind a pre-commit gate. Proves it goes RED. |
| **git-cleanup** | Removes extra worktrees and merged branches. Never forces. |

## Usage

```bash
/autommit atomic                    # one commit per logical change
/before-implement add OAuth login   # find prefactors before implementing
/readme-writer library              # write a README (library | app | portfolio)
/code-smells solid src/             # scan for violations (or: all)
/setup-feedback-loops               # run in a project root
/git-cleanup                        # prune worktrees + merged branches
```

## License

MIT
