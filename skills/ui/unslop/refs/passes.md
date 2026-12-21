# Passes (1→9) & Checklist

Run in order across full screen. Values in `refs/tokens.md`.

## 1. Spacing
- Snap margins, paddings, gaps, fixed heights to 4px grid (2px nudge ok in small controls; odd ok for exact centering).
- Uniform sibling row height/gap and sibling card padding.
- Tighter inside groups, looser between groups.
- Align columns: icons 1 column, labels 1 start line, numbers end-aligned 1 column. Remove stray translates/odd margins.
- Density: sidebars/panels ~16, cards 20–24, page edges 24–32.
- Nav: rows 32–36, gap 2–4, section labels ~24 above / 8 below. Verify sidebar after pass.
- Replace arbitrary values (`mt-[13px]`, `py-[11px]`) with scale steps.

## 2. Color
- 1 neutral ramp tinted to World (`tokens.md`). Apps/dashboards stay grey/neutral (content carries color); landing pages can tint further.
- 3 text roles: primary, secondary, muted.
- Chrome: 1 accent used rarely (primary action, selection, 1 key figure). Moments may use richer World hues when each color has meaning.
- Real brand color → accent (off surfaces); else derive from World.
- ≥4.5:1 contrast for text on accent and accent-ink on light.
- Dark theme primary button: off-white + dark text works well; accent lives on selection/key figure.
- Toned semantic colors (positive/negative) inside ramp.
- Zero hue gradients, gradient text, colored glows/shadows, radial washes/blobs, neon borders. Only subtle single-neutral step gradient allowed (e.g. `#2b2b2b → #1f1f1f` active row).
- Hairline borders: primary text @ 6–10%.
- Depth: dark = surface steps + hairlines (soft shadow only over images); light = small soft neutral shadows.

## 3. Icons
- Replace all UI/label emoji with 1 line icon set (project's set, else `lucide`).
- Uniform 16 or 18px, stroke `1.5`, secondary/muted text color.
- Fixed icon-box width + 8–10px gap to label.
- Drop decorative icons (card titles/section labels). Use small status dot for colored categories.

## 4. Copy
- Headlines: what product does + for whom, using real page facts.
- Zero `!`, greeting headlines, hype words, gratuitous `AI-powered`, trailing periods on short strings (keep on multi-sentence paragraphs; CJK see `cjk.md`).
- Short labels (`Search`). Anchored deltas (`+12% vs last month`).
- Unverifiable claims (`Loved by 10,000+`, `10x faster`): ask user; quiet & specific if confirmed, else remove + list in report.
- Plausible mock data in previews. Zero invented marketing proof (counts/quotes/logos); mark `[slot]` or remove + list in report.
- Drop `PRO`/`New ✨`/`Beta 🚀` badges unless needed (then quiet text).

## 5. Type
- Interface family (+ ≤1 partner: mono or display) from `tokens.md` matching Character. Keep real brand fonts; swap unchosen Inter when another fits better.
- Tight size scale, weights 400 & 500 (600 rare; CJK 400/500/700). Hierarchy via size + color, never 700–900.
- Sentence case everywhere (zero uppercase tracked labels).
- Zero negative tracking on small text; tight tracking display only (`≥40px`).
- `tabular-nums`, 1 number format screen-wide. Zero italic emphasis.

## 6. Layout
- Keep sections & order; refine alignment/proportions.
- Apps/dashboards: full viewport (sidebar 240–280, fluid content max 1440–1600, full content height). Framed window on backdrop keeps desktop proportions inside.
- Landing hero order of preference:
  1. **Scene hero** (with image tool): full-bleed scene, subject 1 side, headline optically centered in calm space between nav and rising product view.
  2. **Asymmetric split** (text + ≥50% visual, vertically centered) or **text over large product view**. Centered-stacked only for short text-only heroes.
- Left-align long headlines; center only 1–2 short lines.
- ≤1 primary + ≤1 secondary hero action.
- Quiet nav: logo, existing links, 1 button (Log in = quiet text link); menu button on mobile.
- First screen composed whole, zero dead empty band (product view may cross bottom edge).
- Mobile: stack reading order, mobile headline size, visual after actions, simplify dense previews (never zoom-shrink; min text 11px).

## 7. Details
- Nested radius: `inner = max(4, outer - padding)`. Controls 8–10, cards 12–16, panels 14–20. Buttons share control radius.
- Counts/meta → quiet mono; shortcuts → keycaps.
- Charts: muted grid + mono labels, zero rainbow/glowing bars, real data. 1 dominant chart; secondary data = smaller different form (list/table). 1 accent on key series/point, rest neutral. Match type (trend=line, compare=bars, share=stacked/list, goal=progress).
- Stat cards: label + big figure + anchored delta only (no filler sparklines/mini-bars/icons). Physical object ok only if it IS the counted thing (e.g. payment card beside spend).
- Vary grid rhythm (no identical-width identical cards side-by-side).
- Distinct states: table header, active value, selection, hover, visible keyboard focus ring.
- Flat logo (wordmark + optional 1-color glyph). Signature detail only where it belongs.

## 8. Visuals
- Load `refs/visuals.md` (+ `refs/effects.md` if code treatment).
- Strip filler (blobs/orbs/nebulas/cubes/grids/brains/robots).
- Dashboards/apps: rarely need gen images (moments = charts/figures/real content/coded objects); gen only for empty states, onboarding, marketing, or if asked.
- Landing heroes: World scene + rising coded product preview (or coded preview alone without image tool), carrying ≥1 moment.

## 9. Motion
- Remove gratuitous loops (`animate-pulse`/`ping` non-live, shimmers, breathing glows, floating, parallax).
- Remove `transition-all`, bouncy springs, card `hover:scale`.
- Keep functional motion: color/surface hover, `0.97–0.98` press scale, menu fade+rise, number tween.
- Explicit properties only (`color`, `background`, `border`, `opacity`, `transform`). Never animate layout (`width`/`height`/`top`/`left`/margins) or large blurs.
- 1 easing curve + durations (`tokens.md`). ≤1 load entrance (short fade+rise, small stagger).

## Checklist
- [ ] Direction written; all passes follow it
- [ ] 4px spacing scale; uniform siblings; aligned icon/label/number columns
- [ ] 1 tinted neutral ramp, 3 text roles, 1 accent ≥4.5:1 contrast
- [ ] Zero hue gradients, gradient text, glows, colored shadows, blobs
- [ ] Zero emoji; 1 icon set, uniform size & stroke
- [ ] Type fits Character; weights 400–600 (CJK 400/500/700); zero uppercase tracked labels, italic, or negative small tracking
- [ ] RTL (`refs/rtl.md`) or CJK (`refs/cjk.md`) applied if applicable
- [ ] Zero `!`, short trailing periods, greetings, unverified claims
- [ ] Consistent number format + `tabular-nums`
- [ ] Nested radii valid; buttons share control radius
- [ ] Table/interactive states (header/value/selection/hover/focus) distinct
- [ ] Hero has real visual/preview with ≥1 moment; zero dead empty band
- [ ] Zero looping/bouncy motion; 1 easing curve; zero animated layout props
- [ ] **Template check**: swapping product name breaks fit
- [ ] Story video (if made): step 0 matches real original

---
unslop by Damir Sokolovsky (@heydamir), CC BY 4.0.
