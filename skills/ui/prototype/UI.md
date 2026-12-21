# UI craft bar

Every variant, in every state, passes every rule below. Project tokens win over these defaults when they exist; these fill the gaps.

## Spacing

- **One scale, 4px base**: `4 8 12 16 24 32 48 64 96`. Every margin, padding, and gap is a step on it (or the project's own scale). Off-scale values like `13px` or `18px` are the tell of an undesigned layout.
- **Proximity carries grouping**: space *inside* a group is smaller than space *between* groups. Label → input `4–8`, field → field `16`, section → section `32–64`. When two gaps are equal, the eye can't tell what belongs together.
- **Spacing grows with level**: element `4–12`, component `16–24`, section `32–96`. Each level up takes a clearly bigger step, not a slightly bigger one.
- **Padding is balanced**: buttons and chips run horizontal ≈ 2× vertical (`8 16`, `6 12`); cards and panels use equal padding on all sides.
- **Nested radii**: inner radius = outer radius − padding (card `16` with padding `8` → inner `8`).
- **Separate with space first**, then background tint, then a border, and a shadow last. Whitespace is the cheapest divider.
- **Start generous, then tighten.** Dense is a deliberate direction (a named axis), not the default.

## Hierarchy

- **One primary action per view**, visually loudest. Secondary actions are quieter (ghost/outline), destructive ones are clearly marked.
- **Emphasis through weight and color before size**: de-emphasize secondary text with a muted neutral rather than shrinking it.
- **Limited type scale**: 4–6 sizes, 2–3 weights per surface. Body `14–16px`, line-height `1.5`; headings line-height `1.1–1.25`.
- **Line length 45–75 characters** for prose (`max-width: 65ch`).

## Alignment

- **Shared edges**: elements align to a common left edge or grid column; prose is left-aligned.
- **Optical fixes**: icons next to text are centered to the text's x-height; play/arrow glyphs get nudged to look centered.
- **Numbers that change or stack use `font-variant-numeric: tabular-nums`**, right-aligned in tables.

## Color and contrast

- **Neutrals plus one accent.** The accent marks the primary action and active state; the rest of the surface stays neutral.
- **Contrast**: body text ≥ 4.5:1, large text and UI boundaries (inputs, focus rings, icons) ≥ 3:1 (WCAG AA).
- **Text on color uses a tint of that color**, not plain gray.

## Interaction

- **Every interactive element has hover, `:focus-visible`, active, and disabled styles.** The focus ring is visible on every background.
- **Hit targets ≥ 44×44px on touch, ≥ 24×24px on pointer** (extend with padding or a pseudo-element when the visual is smaller).
- **Feedback within 100ms**: press states on `:active`, optimistic UI or a spinner for anything slower.

## Motion

- `ease-out` on entrances, `ease-in-out` for on-screen movement; UI motion under 300ms (modals, drawers, sheets, toasts may run longer).
- Animate `transform` and `opacity`; correct `transform-origin` (a popover grows from its trigger).
- `prefers-reduced-motion: reduce` swaps motion for an instant change or a fade.

## States

- **Empty**: says what goes here and offers the action that fills it.
- **Loading**: skeletons that match the final layout's shape, so nothing jumps when data lands.
- **Error**: says what happened and what to do next, next to where it happened; input is preserved.
- **Overflow**: long names truncate with an ellipsis (full text on hover/title), big numbers abbreviate, lists cap with "+N more".
