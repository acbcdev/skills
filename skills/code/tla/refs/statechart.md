# Statechart generation

`<skill-dir>/scripts/statechart.ts` (Node 22.18+) explores reachable states via `tla-ts`, renders statechart from view module.

Outputs (`--out`):
- `chart.html` — interactive (pan/zoom/drag, hover steps, click backing states); shortest bug paths red.
- `chart.svg` — static SVG.
- `chart.mmd` — Mermaid `stateDiagram-v2`.
- `report.md` — shortest path per broken rule.

> Disables deadlock check, continues past invariant violations, reports invariant violations only. Trust direct `tla` for deadlocks, temporal properties, pass/fail.

## Steps

1. Write view module beside model.
2. Run:
   ```sh
   node <skill-dir>/scripts/statechart.ts src/checkout.ts --view src/checkout-view.ts --out <scratch folder>
   ```
3. Read `report.md` + `chart.mmd`. Iterate view until ≤~20 arrows, readable without code.
4. Hand off: `chart.html` path, `chart.mmd` in `mermaid` block, 1 line/broken rule with numbered path from `report.md`, plus every step hidden by `step(...)`.

## View module

Called once per state and once per step:

```ts
export const title = "Checkout";

export const state = (checkout) =>
  checkout.status === "cart" ? (checkout.items === 0 ? "Empty cart" : "Cart with items") : "Paid";

export const step = (action, before, after) =>
  action === "pay" && before.status === "declined" ? "you try the card again" : "you pay";

export const group = (checkout) => (checkout.status === "cart" ? "shopping" : "payment");

export const colors = { shopping: "blue", payment: "yellow" };
```

Exports:
- `state(vars)` → box name (`string` merges matching states; `string[]` like `["Order", "Paid"]` nests in parent).
- `step(action, before, after)` → arrow label (`null` hides step; omit `step` → fn name).
- `group(vars)` → phase name. `colors` maps phase → `blue | orange | purple | yellow | teal | tan | pink` (tinted frame + icon/dot tint).
- `icon(vars)` → [Pierre icon](https://github.com/pierrecomputer/icons) name (e.g. `CreditCard`, `BoxTape`). Needs `@pierre/icons` in project or `--out`; else dot.
- `vars` = file's top-level `let`/`const` values (`string`, `number`, `Array`/`Set` → arrays, `Map`/object → objects).

Rules:
- State names = what user sees/cares about (`"Charging the card"`), not var names.
- Arrow labels = what happens (`"the bank declines"`), not fn names.
- Split every `mayBreak` box (all fail = `breaks`, mixed pass/fail = `mayBreak`) so failing states stay separate from passing.
- Keep every bug-path step visible (never return `null`); list all hidden steps in handoff.
- Keep `state`, `step`, `group` pure (args only).

## Reading chart

- Red box: every state breaks rule; red arrows = shortest path.
- Red-bordered box: `mayBreak` (mixed pass/fail).
- Self-transitions in same box omitted.
- Exploration continues past bugs → post-bug states appear.
- No outgoing arrow = end state (deadlock check off).
