# Story Video

~10s square video morphing screen step-by-step from real original to unslopped result with live redlines. Build only when asked.

## Rules
- **Morph in place**: 1 file `unslop-story/story.html`; each step adds CSS rules so values tween live.
- **Step 0 = real original**: never exaggerate unless asked. Capture first (`snapshot.mjs`/screenshot); skip video if unavailable.
- **Presentation only**: shipped app code stays clean (no `.s*`/story attrs). Keep `unslop by @heydamir` credit.

## Authoring `unslop-story/story.html`
1. **Steps meta** (3–5 merged steps): `<meta name="unslop-steps" content="Spacing, Color and icons, Type and copy, Details">`
   - Name with `Spacing` → live gap redlines; `Details` → corner radius outlines.
2. **Camera meta** (`x y width` in 1440px coords): `<meta name="unslop-frame" content="0 0 960">`
   - `(x, y)` = screen top-left; crop close on biggest change. Canvas `1440 × ≥900`: ban `100vh`, `position: fixed` bg layers only, anchor growing windows left.
3. **Cumulative CSS**: step 0 = original; `.s1`, `.s2`... stack cumulatively. Change values, never DOM structure.
4. **Non-tweenables**:
   - Gradients/glows/washes: separate layer fading `opacity: 0` over tweening solid bg. Gradient text on `.from` only.
   - Pills: half-height px radius (`23px`), never `9999px`.
   - Word swaps (≤8 total, words only — size/weight/color tween natively, font switches directly): `<span class="swap" data-at="3"><span class="from">Old</span><span class="to">New</span></span>`.
   - Emoji → icon: stack absolutely in same box, crossfade `opacity` (excluded from swap limit).
   - Remove: `data-out="2"`. Appear: `data-in="4"` (reserve space).
5. **Redlines**:
   - `data-gap` (or `data-gap="sidebar"`/`"main"`): 5–7 major blocks/stack (4–6 gaps), not every row.
   - `data-radius`: 2–4 buttons/cards with changing corners.
   - `data-slop="Short tag"` (optional, ≤5): clearest spaced-apart slop for opening beat.

## Render & verify
- Live preview: `node <skill-dir>/scripts/story.mjs unslop-story/story.html --play`
- Render MP4: `node <skill-dir>/scripts/story.mjs unslop-story/story.html unslop-story.mp4` (`--wide` = 16:9; default 1080×1080).
- Needs Playwright+Chromium (`npm install -D playwright && npx playwright install chromium`) + `ffmpeg` (`brew install ffmpeg`).
- Extract frames with `ffmpeg` and verify visually; confirm step 0 matches original screenshot.

---
unslop by Damir Sokolovsky (@heydamir), CC BY 4.0.
