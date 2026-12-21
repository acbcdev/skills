---
name: readme-writer
description: Write a README that sells the project like a landing page.
argument-hint: (library, app, portfolio)
disable-model-invocation: true
---

Rule: if someone can't understand AND run the project in 5 minutes from the README, it failed.

## 0. Read the project

Read the manifest (`package.json`, `pyproject.toml`, ...) and source: real install command, real entry point, real API. Write the README in the language the existing docs use.

## 1. Write it

1. **Title + one-line hook** — sells the project: "Auth that works. No pain."
2. **Badges** (npm/downloads/license) if published.
3. **Why / features** — 3 bullets, benefit-first with emoji: `⚡ **30s to start** - ...`
4. **Install** — one copy-pasteable line in a `bash` block, prerequisites folded in.
5. **Quick usage** — real code that runs when copy-pasted.
6. **Screenshot/GIF** if there's a UI: `![Demo](./demo.gif)` — GIF over paragraph.
7. **Examples / Docs** links if they exist.
8. **License** — one line.

Drop sections the project doesn't need. Minimum viable README: title + install + usage + license.

By type ($ARGUMENTS):
- `library` — full structure above.
- `app` — live demo link first, then features, install.
- `portfolio` — demo link, tech stack, "What I learned" bullets. Skip install if not runnable.

## 2. Verify

Run the install command and every code block exactly as written.

Done: every command and snippet ran with exit 0 (or is marked not runnable, e.g. portfolio).
