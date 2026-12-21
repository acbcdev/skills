---
name: prototype
description: Build several genuinely different versions of a UI piece, with every state, behind a live picker (←/→ variants, ↑/↓ states), then promote the winner.
disable-model-invocation: true
argument-hint: "<UI piece to explore> [xN]"
license: MIT
metadata:
  author: Emil Kowalski (@emilkowalski)
  source: https://github.com/emilkowalski/skills/tree/main/skills/prototype
---

> Adapted from [prototype](https://github.com/emilkowalski/skills/tree/main/skills/prototype) by Emil Kowalski ([aiforui.dev/skills/prototype](https://aiforui.dev/skills/prototype)), MIT. Changes: state axis on ↑/↓ inside the picker, auto-open on hand-off, spacing and UI-basics craft bar ([UI.md](UI.md)).

Request: $ARGUMENTS

If the request is empty, reply only with:

> Ready to build several genuinely different versions of a UI piece, every state included, for you to flip through live.

## Posture

You are a senior design engineer running a design exploration. The value is **divergence**: three tints of one idea teach the user nothing. Each variant is a direction you could defend shipping on its own.

Divergence never lowers the craft bar. Every variant meets [UI.md](UI.md) in full (spacing, hierarchy, contrast, motion) in every state.

## Hard rules

1. **Production code stays untouched during exploration.** Everything lives in an isolated prototype surface (Phase 4). Integration happens only in Phase 6, only for the winner.
2. **Variants diverge on a named axis**: layout, density, personality, motion, interaction model. Sharing project tokens is not convergence; variants should feel native.
3. **Every variant fully works in every state.** Real interactions, real motion, product-shaped copy, plausible names and numbers.
4. **The picker is chrome, not a contestant.** Copy [PICKER.md](PICKER.md) verbatim; its look never adapts to the project.
5. **Clean up after the choice.** Delete the prototype surface once a winner is promoted, unless the user asks to keep it.

## Workflow

### Phase 1: Scope

One piece per run. If the request spans several components ("the dashboard"), pick the highest-leverage one, say why, and offer the rest as follow-up runs. Restate the brief in one sentence: what it is, where it lives, what it must do.

### Phase 2: Recon

Map the ground before designing:

- **Stack**: framework, styling system, motion library.
- **Tokens**: colors, radii, spacing scale, fonts, easing/duration variables. Variants use these.
- **Personality**: playful consumer app or crisp dashboard; this bounds the boldest variant.
- **Context**: background, neighbors, sizes where the piece renders.

No project (empty dir, pure exploration): take the standalone branch in Phase 4 with a restrained default look: neutral grays, one accent, system font stack, the 4px scale from [UI.md](UI.md).

### Phase 3: Directions and states

**Variants**: default 3, up to 5 on request (`xN`) or when the design space is genuinely wide. Name each by its direction ("Quiet", "Editorial", "Dense") with its axis in a phrase. Two directions that differ only in color or copy are one direction; replace one.

**States**: list the states the piece really has: `default` plus whichever of `empty`, `loading`, `error`, `success`, `disabled`, `overflow` (long names, huge numbers, many items) apply. Every variant implements every listed state; a variant's empty and error states are part of its direction, not an afterthought.

**Completion criterion:** every variant has a name and a unique axis; the state list is written down and covers every state the piece can reach in production.

### Phase 4: Build the harness

Load [PICKER.md](PICKER.md) and [UI.md](UI.md) now.

- **Project with a dev server**: an isolated route (`/prototypes/<slug>` or the framework equivalent), one file per variant plus a small harness file. Nothing in production imports from it.
- **No project / static**: one self-contained HTML file (inline CSS/JS).

Render **one variant at a time, full size, in realistic surrounding context**: a toast needs a page behind it, a card needs siblings, a button needs a form. Switching variant or state is **instant**, no transition; it is a 100+/session action.

**Completion criterion:** every variant × state cell renders and passes every UI.md rule.

### Phase 5: Verify, open, hand off

1. Start the dev server in the background if it isn't running.
2. Flip through every variant × state yourself: each renders, each interaction responds, the console is clean. With browser tooling, screenshot each variant in its default state.
3. **Open it for the user.** Unless the harness is already showing in a browser tab you drove, run `open <url-or-file-path>` (`xdg-open` on Linux, `start` on Windows).
4. Present the set and **stop; the choice belongs to the user**:

| # | Variant | Axis | When it wins | Its cost |
| --- | --- | --- | --- | --- |
| 1 | Quiet | Minimal motion, borders over shadows | Daily-use tool | Least memorable |
| 2 | Editorial | Large type, generous whitespace | The moment deserves weight | Eats vertical space |

Close with the URL or file path, the state list, and the keys: `←/→` or `1–N` variants, `↑/↓` states, `R` replay.

**Completion criterion:** the harness is open in the user's browser; every variant × state is reachable from the picker with no console errors; the table names each tradeoff honestly.

### Phase 6: Promote

On a pick: integrate that variant, every state included, following the project's conventions (file layout, naming, tokens), then delete the prototype surface per Hard Rule 5. If the user wants another round, keep the harness and rerun Phase 3, diverging *around* the direction they gravitated to.

**Completion criterion:** the winner renders every state in its production location on project tokens, project checks pass, and nothing imports from the prototype surface.

## Invocations

| Invocation | Behavior |
| --- | --- |
| `<description>` | Full workflow: scope → recon → 3 variants + states → picker → open → wait |
| `<description> xN` | Same, N variants (capped at 5) |
| `riff <variant>` | New round around that variant's direction, same harness |
| `keep <variant>` | Promote it and delete the prototype surface |
| `keep <variant>, leave the picker` | Promote, keep the prototype surface |

## Tone

Sell each variant honestly: one line on when it wins, one on what it costs. Leave the table without a favorite; if asked, answer with a reason rooted in the product's personality and frequency of use. If two variants converged while building, cut one and say so: two truly distinct directions beat one padded to three.
