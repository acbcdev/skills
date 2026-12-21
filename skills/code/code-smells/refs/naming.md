# Naming

- Vague names: `data`, `info`, `tmp`, `handle`, `process`, `manager`.
- Name lies about behavior (`get*` that mutates, `isX` returning non-boolean).
- Cryptic abbreviations; same concept under 2+ names.
- Boolean/flag params whose call sites read `fn(true, false)`.
