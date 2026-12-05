---
name: code-smells
description: Scan code for clean-code violations (SOLID, KISS, YAGNI, DRY, Demeter, naming, smells) and report ranked findings.
disable-model-invocation: true
argument-hint: "[solid|kiss|yagni|dry|demeter|naming|smells|react|all] [path]"
---

Arguments: `$1` = principle (or `all`; `react` = find where a good React pattern is missing), `$2` = path (default: repo root).

## No `$1`

Print one line and stop, scanning nothing:

`¿Qué parte revisar? solid · kiss · yagni · dry · demeter · naming · smells · react · all — ej: /code-smells solid src/`

## Steps

1. Read `refs/<principle>.md` for each requested principle (`all` = every file in `refs/`).
2. Scan `$2`, hot spots first (`git log --name-only` recent). Every file in scope is checked against every loaded ref.
3. Report findings in chat, one line each, ranked high → low severity:

   `N. path:line — <principle> — <violation> → <fix>`

   Done when every file in scope is checked and each finding has a path, line, and fix.
