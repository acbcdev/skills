# Skills

Sharp [Claude Code](https://claude.com/claude-code) skills. Commit, prefactor, ship.

[![skills.sh](https://skills.sh/b/acbcdev/skills)](https://skills.sh/b/acbcdev/skills)

```bash
npx skills@latest add acbcdev/skills
```

## Skills

### Workflow (`skills/workflow/`)

| Skill | What it does |
|-------|--------------|
| **autommit** | Conventional Commits, generated for you. Strategies: `atomic`, `features`, `domain`. |
| **git-cleanup** | Removes extra worktrees and merged branches. Never forces. |
| **setup-feedback-loops** | Wires static check, tests, formatter behind a pre-commit gate. Proves it goes RED. |
| **readme-writer** | Writes a README that sells the project like a landing page. |

### Code (`skills/code/`)

| Skill | What it does |
|-------|--------------|
| **before-implement** | Spots prefactoring before you write code. "Make the change easy, then make the easy change." |
| **code-smells** | Scans for SOLID, KISS, YAGNI, DRY, Demeter, naming, React smells. Ranked findings. |
| **critique** | Runs 3 parallel read-only critics on a spec or code and reduces feedback into one ranked analysis. |
| **tla** | Model-checks TypeScript/JavaScript apps or TLA+ specs with `tla-ts` (invariants, races, deadlocks, liveness, counterexamples, optional interactive statechart). Adapted from [aidenybai/tla-ts](https://github.com/aidenybai/tla-ts) (MIT + upstream terms). |

### UI (`skills/ui/`)

| Skill | What it does |
|-------|--------------|
| **unslop** | Audits AI-looking UI, sets product direction, and runs 9 redline passes (+ URL snapshot & story video). Adapted from [heydamir/unslop](https://github.com/heydamir/unslop) (CC BY 4.0). |
| **unslop-anything** | Audits, fixes, or restyles AI-looking UI/UX across mobile and web apps with deterministic detection, wiring checks, and presets (`review`, `treat`, `style`, `scan`, `chart`, `follow-up`). Adapted from [erkamyaman/unslop-anything](https://github.com/erkamyaman/unslop-anything) (MIT). |
| **prototype** | Builds 3–5 genuinely different versions of a UI piece, every state included, behind a live picker (`←/→` variants, `↑/↓` states). Opens it, then promotes the winner. Adapted from [emilkowalski/skills](https://github.com/emilkowalski/skills/tree/main/skills/prototype) (MIT). |

## Usage

```bash
# Workflow
/autommit atomic                    # one commit per logical change
/git-cleanup                        # prune worktrees + merged branches
/setup-feedback-loops               # run in a project root
/readme-writer library              # write a README (library | app | portfolio)

# Code
/before-implement add OAuth login   # find prefactors before implementing
/code-smells solid src/             # scan for violations (or: all)
/critique docs/auth-spec.md         # parallel critique reduced to ranked feedback
/tla src/checkout.ts chart          # model-check invariants/races and render statechart

# UI
/unslop src/app/dashboard/page.tsx  # audit slop, set direction, run 9 redline passes
/unslop-anything review src/        # diagnose mobile/web UX + UI tells with scores
/prototype share menu x4            # 4 directions + states behind a picker
```

## License

MIT, except `skills/ui/unslop/`, which is adapted from [unslop](https://github.com/heydamir/unslop) by Damir Sokolovsky ([@heydamir](https://x.com/heydamir) · [heydamir.design/unslop](https://heydamir.design/unslop)) and licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). `skills/ui/unslop-anything/` is adapted from [unslop-anything](https://github.com/erkamyaman/unslop-anything) by Erkam Yaman (MIT). `skills/code/tla/` is adapted from [tla-ts](https://github.com/aidenybai/tla-ts) by Aiden Bai ([@aidenybai](https://github.com/aidenybai)) under its [MIT + upstream terms](skills/code/tla/LICENSE). `skills/ui/prototype/` is adapted from [prototype](https://github.com/emilkowalski/skills/tree/main/skills/prototype) by Emil Kowalski ([MIT](skills/ui/prototype/LICENSE)).
