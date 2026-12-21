---
name: before-implement
disable-model-invocation: true
description: Look for prefactoring opportunities before implementing a change
argument-hint: <change to implement>
---

Planned change: $ARGUMENTS

"Make the change easy, then make the easy change."

1. Identify every file the planned change will touch.
2. For each, find prefactors (rename, extract, move, simplify) that make the change smaller or safer. Behavior stays identical.
3. Report one line each:

   `N. path:line — <prefactor> — <why it eases the change>`

Done when every touched file is checked and each prefactor names how it eases the change. Then ask which to apply; the change itself waits.
