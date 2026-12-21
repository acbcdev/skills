# Example: JS/TS stack

Concrete fill of the [SKILL.md](./SKILL.md) steps for a TS project with pnpm.

## 1. Static check — TypeScript + oxlint

TS = free feedback. Catch error AI never find without browser test. Use over JS.

oxc = Rust toolchain: `oxlint` (lint) + `oxfmt` (format). ~50x faster than ESLint/Prettier, zero config.

```sh
pnpm add -D typescript oxlint oxfmt
```

```json
{ "scripts": { "typecheck": "tsc --noEmit", "lint": "oxlint", "format": "oxfmt" } }
```

## 2. Tests — Vitest

Run-once mode: bare `vitest` watches on a TTY and hangs the hook.

```json
{ "scripts": { "test": "vitest run" } }
```

## 3. Formatter — lint-staged + oxfmt

Auto-format staged files before commit, auto-restage.

```sh
pnpm add -D lint-staged
```

`.lintstagedrc`:

```json
{ "*.{js,ts,jsx,tsx}": ["oxlint --fix", "oxfmt"] }
```

## 4. Pre-commit gate — Husky

```sh
pnpm add -D husky
pnpm exec husky init
```

`.husky/pre-commit`, order formatter → static check → tests:

```sh
pnpm exec lint-staged
pnpm typecheck
pnpm lint
pnpm test
```

Any step fail → commit blocked, AI get error message.

## 5. Prove RED

Add `const x: number = "a"` to a staged file, `git commit` → blocked by `pnpm typecheck`. Remove it.
