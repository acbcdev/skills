# Smells

- Function > ~30 lines or doing 2+ jobs.
- Nesting > 3 levels (use early returns).
- > 3 parameters (group or split).
- Magic numbers/strings without a named constant.
- Swallowed errors (`catch {}`), commented-out code, stale TODOs.
- File > ~300 lines; god object/module.
