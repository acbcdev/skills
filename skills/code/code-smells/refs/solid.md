# SOLID

- **SRP**: class/module changes for 2+ unrelated reasons; name needs "and"/"Manager"/"Utils".
- **SRP (UI)**: component mixes render with fetching, complex state, or business rules → extract to a hook/function; 2+ components in one file.
- **OCP**: new case = edit a growing `if/switch` on type instead of adding a variant.
- **LSP**: subclass throws "not supported", narrows inputs, or needs `instanceof` at call sites.
- **ISP**: interface forces implementers to stub methods they never use.
- **DIP**: business logic instantiates concrete IO (`new Db()`, `fetch`, `fs`) instead of receiving it.
