# Tokens

Starting values. Keep coherent project system; let Direction adjust.

## Spacing
Scale: `4, 8, 12, 16, 20, 24, 32, 40, 48, 64, 80, 96, 128`
- Control internal: `4–12` | Related rows: `2–8` | Groups/cards: `12–24` | Sections: `32–64` (landing `80–128`)
- Row heights: `32` compact, `36` default, `40–44` touch
- Stacked hero nav→headline: `96–128` desktop, `48–64` mobile

## App layout
- Sidebar `240–280`; fluid content padding `24–32`, max `1440–1600`; top bar `56–64`.
- Nav rows `32–36`, gap `2–4`, section labels `24` above / `8` below.
- Stat cards: equal height, 3–4/row desktop, numbers only.
- Main chart: `≥2/3` width, `280–360` tall; companion block = narrower list/table.

## Neutral ramps
Apps/dashboards: **Graphite** (grey). Landing: match **World** (Warm = paper/wood/food/craft/human; Ink = night/sky/water/tech). Very low saturation.

### Dark
| Role | Graphite | Warm | Ink |
| --- | --- | --- | --- |
| Deepest (sidebar) | `#0f0f10` | `#12110f` | `#07080d` |
| Page bg | `#141415` | `#161513` | `#0b0d14` |
| Card | `#19191b` | `#1c1a18` | `#11141c` |
| Raised (active/input) | `#232325` | `#262421` | `#1a1e28` |
| Hairline | primary @ 8% | primary @ 8% | primary @ 8% |
| Primary text | `#ededed` | `#efe9de` | `#eef0f5` |
| Secondary text | `#a1a1a6` | `#aaa398` | `#a3a9b8` |
| Muted text/icons | `#85858b` | `#8a847a` | `#7a8296` |

### Light
| Role | Graphite | Warm | Ink |
| --- | --- | --- | --- |
| Page bg | `#fafafa` | `#f7f4ee` | `#f5f7fa` |
| Card | `#ffffff` | `#fdfbf7` | `#ffffff` |
| Raised (active/input) | `#f4f4f5` | `#efe9df` | `#eceff4` |
| Hairline | primary @ 8% | primary @ 8% | primary @ 8% |
| Primary text | `#171717` | `#1f1b16` | `#111827` |
| Secondary text | `#525252` | `#5e554a` | `#4b5565` |
| Muted text/icons | `#737373` | `#7b7266` | `#6b7487` |

- Muted: meta/captions only, ~`4.5:1`.
- Semantic: positive `#4cc38a` (dark) / `#16a34a` (light); negative `#e5484d` (dark) / `#dc2626` (light).

## Accent & buttons
- Keep real brand color (not hue glow gradient). Else from World: warm → amber/coral/ember; cool → cobalt/teal/sky; natural → moss/sage. Avoid purple→blue unless brand.
- Contrast ≥`4.5:1`; coverage few % of screen.
- Buttons: `44–48` hero, `32–36` nav, `px` `16–20`. Primary: off-white+dark (dark) / primary-fill+white (light) / accent. Secondary: raised + hairline + primary text. Dark subtle top highlight: `inset 0 1px 0 rgba(255,255,255,0.12)`.

## Type (Latin; non-Latin → `rtl.md` / `cjk.md`)
| Character | Interface | Optional partner |
| --- | --- | --- |
| Precise, technical, calm | Geist, Inter, IBM Plex Sans | Geist Mono, IBM Plex Mono, JetBrains Mono |
| Warm, friendly, human | Instrument Sans, DM Sans, Figtree | Instrument Serif, Newsreader (hero only) |
| Editorial, literary, crafted | Inter, Instrument Sans | Newsreader, Instrument Serif, Fraunces (headlines) |
| Playful, bold | Space Grotesk, Bricolage Grotesque | Mono (small labels) |

Display serif: large headlines only.

| Role | Size | LH | Weight |
| --- | --- | --- | --- |
| Small labels/meta/counts | `12` | `16` | `400` (mono ok) |
| Secondary/captions | `13–14` | `20` | `400` |
| Body/nav | `14–15` | `20–22` | `400–500` |
| Logo wordmark | `16–18` | `1` | `500–600` |
| Hero subhead | `18–20` | `28–30` | `400`, secondary, `max-w-[36rem]` |
| Card figures | `28–32` | `1` | `500`, `tabular-nums` |
| Page title | `28–36` | `1.15` | `400–500` |
| Hero headline | `56–72` / `36–44` mob | `1.02–1.08` | `400–500` |

Tracking: `0` under `16px` (`+0.01em` small muted ok); `-0.02em` `≥40px`; `-0.03em` `≥56px`.

## Radius, icons, depth, motion
- Radius: keycap/tag/small btn `4–6`; row/input/btn `8–10`; card `12–16`; panel/window `14–20`. Nested: `inner = max(4, outer - padding)`.
- Icons: `lucide`, `16`/`18px`, stroke `1.5`, muted/secondary, `8–10px` gap.
- Depth: dark = surface steps + hairline (+ `inset 0 1px 0 rgba(255,255,255,0.12)` active); light = `0 1px 2px rgba(0,0,0,0.05)` small, `0 8px 24px rgba(0,0,0,0.06)` float.
- Motion: `cubic-bezier(0.22, 1, 0.36, 1)` everywhere. Hover/press/toggle `120–180ms`; menu/popover `160–220ms`; entrance/sheet/layout `300–500ms`; stagger `40–60ms` (≤6). Rise `6–12px`; press scale `0.97–0.98`; animate `color`/`background`/`border`/`opacity`/`transform` only.

---
unslop by Damir Sokolovsky (@heydamir), CC BY 4.0.
