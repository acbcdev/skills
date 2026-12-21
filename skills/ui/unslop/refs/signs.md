# Signs of Slop

Audit all groups. Format: `location — sign → fix`.

## Surfaces & color
- Hue gradients (purple→blue, violet→pink) on bg/cards/buttons/active nav → neutral surface; accent only with meaning
- Gradient text (headings/numbers/logo) → solid primary text
- Colored glows (`shadow-[0_0_20px_...]`), emoji `drop-shadow`, glowing pills → surface steps + hairlines
- Radial washes / blurred blobs behind content → remove
- Neon / high-contrast colored borders → hairline (6–10% primary text)
- Many near-identical hue text tints → 3 text roles, 1 neutral ramp
- Everything highlighted → 1 accent, 1–2 spots/screen
- Glass cards (white inner highlight + colored shadow) → raised surface + hairline

## Type
- Weight 800–900 headings → 400–500 (CJK: 600–700), size = hierarchy
- Uppercase tracked labels (`NAVIGATION`, `PAID THIS MONTH`) → sentence case, normal tracking
- Too many sizes/weights → tight scale, 2 weights (400/500)
- Mixed number formats (`$48,210` vs `$124,860.40`, `07`) → 1 format + `tabular-nums`
- Negative tracking on small text → `0` or slightly positive
- Italic for emphasis → color or weight

## Icons
- Emoji as nav/label/status (`🏠 📥 🚀 💰 ⚠️ 🔥`) → 1 line icon set or none
- Emoji in pills/counts (`18 👤`) → plain number
- Mixed sizes/strokes/colors → 1 size (16–18px), stroke 1.5, text-role color
- Misaligned icons → uniform icon-box width per column
- Sparkle `✨` for AI → remove or plain functional icon

## Spacing
- Arbitrary values (`mt-[13px]`, `h-[31px]`) → 4px scale
- Uneven sibling row heights/gaps or card padding → uniform
- Groups closer to neighbors than own items → tighter inside, looser between
- Unbalanced vertical rhythm → consistent section spacing

## Copy
- Greeting headlines (`Welcome back, X! 👋`) → page name or period (`October 2026`)
- Exclamation marks / `!!` → plain statement
- Unanchored deltas (`+12%!!`, `3 less`) → `+12% vs last month`, `3 fewer vs last month`
- Wordy placeholders (`Search anything...`) → `Search`
- Hype (`supercharge`, `seamless`, `unlock`, `magic`, `revolutionize`, `AI-powered`) → plain function
- Trailing periods on labels/headlines/buttons → remove (keep multi-sentence paragraphs; CJK see `cjk.md`)
- Fake preview data (`$123,456`, `[X]`) → plausible data (never invent marketing proof)

## Components
- Glowing pills (counts/plans/shortcuts/status) → quiet mono text or keycap
- `PRO`, `New ✨`, `Beta 🚀` spam → remove or quiet text badge
- Full pill radius everywhere → size radius + nested radius math
- Rainbow/glowing/pill chart bars, uppercase days → 1–2 series, muted grid + mono labels, 1 highlight
- Multi-shade accent charts (nothing leads) → neutral ramp + accent on 1 key series/point
- Sparklines/mini-bars/icons stuffing stat cards → label + big figure + anchored delta
- Equal identical cards side-by-side → varied rhythm (compact stats + wide chart / chart + narrow list)
- Gradient tile / sparkle / glossy orb logo → flat wordmark or 1-color flat glyph

## Heroes & landing
- Pill badge above headline (`✨ Introducing X 2.0`) → remove or quiet text link
- Generic headline (`Supercharge your workflow with AI`) → specific product + audience
- Gradient/shimmer headline → solid text
- Floating blobs/orbs/grids/glowing lines → plain bg or real product visual
- Centered stacked template default → scene hero, asymmetric split, or text over large product view
- 3+ hero buttons, or chips/avatars under buttons → 1 primary + ≤1 secondary
- Unverified proof (`Trusted by 10,000+`, avatar dots, sourceless 5★) → confirm with user; quiet & specific or remove
- Scroll parallax / floating elements → static
- Emoji feature cards + vague lines → fewer features, concrete copy, line icons or none

## Visuals
- Glossy 3D blobs/orbs/chrome/nebulas → product preview or concrete world metaphor
- Stock robots/brains/circuits/holograms → remove or show actual product output
- Baked text/fake UI/logos in images → real HTML + clean image
- Hard-edged image mismatched to bg → match bg + soft edge mask
- Visual on every section → 1 visual where earned (usually hero)

## Motion
- Looping `animate-pulse`/`ping` on non-live UI, shimmers, breathing glows, floating → static
- `transition-all`, `hover:scale` on cards/buttons → color/surface hover, press scale `0.97–0.98`
- Bouncy springs/overshoot → 1 ease-out curve
- Multi-direction load fly-ins → ≤1 short fade+rise, small stagger
- Animating `width`/`height`/`top`/`left`/margins → `transform` + `opacity` only

## RTL (details: `refs/rtl.md`)
- Missing `dir="rtl"`/`lang` or left-aligned RTL → set on `<html>`, `text-start`
- Unmirrored layout/sidebar or physical CSS (`ml-*`, `mr-*`, `left-*`, `text-left`) → logical (`ms-*`, `me-*`, `start-*`, `text-start`)
- Unmirrored directional icons or LTR progress fill → mirror directional icons only; fill right→left
- Any tracking on Arabic, fake italic/bold, Latin fallback, unchosen Cairo/Tajawal/Heebo → `0` tracking, native script family + real weights
- Mixed digits, unisolated Latin/signed numbers (`12%+`), tight line-height clipping marks → 1 digit system, `<bdi>`/`<bdi dir="ltr">`, looser line-height
- Latin punctuation in Arabic (`,` `?`), calque hype, glowing scripture → `،` `؟`, plain register, verified plain scripture

## Template look (post-pass check)
- Generic `#161616` + Inter + white text + 1 button on warm/bright product → tint ramp & accent from World
- Headline fits another product if name swapped → product's own nouns
- Empty box / generic hero visual → coded preview or world scene
- Same layout/type/palette across products → follow Direction

---
unslop by Damir Sokolovsky (@heydamir), CC BY 4.0.
