# CJK (Korean, Japanese, Chinese)

Read before passes on CJK screens. Overrides Latin rules where conflicting.

## Fonts & root
- `<html lang="ko|ja|zh-Hans|zh-Hant">` (sets Han glyph shapes + line breaking).
- Script-native family with real weights (never Latin fallback):
  - KO: `Pretendard`, `Noto Sans KR`, `IBM Plex Sans KR`
  - JA: `Noto Sans JP`, `Zen Kaku Gothic New`
  - ZH: `Noto Sans SC` (Simplified), `Noto Sans TC` (Traditional)
- Verify web font actually loads.

## Type & line breaking
- Headings `600–700` normal (3 weights: `400`, `500`, `700`). Zero italic (use weight/color).
- Body LH `1.5–1.7`. Tracking `0` body/small; `-0.01em` to `-0.02em` large headings.
- KO: `word-break: keep-all; overflow-wrap: anywhere;`.
- JA/ZH: `line-break: strict;`.
- Short headings: `text-wrap: balance;`.

## Copy & punctuation
- No sentence case; drop decorative bold eyebrow labels above headings unless distinct info.
- Keep periods on full-sentence captions (`요`/`다` KO, `。` JA/ZH); zero periods on labels/buttons/titles.
- 1 punctuation system/screen: JA & ZH-Hant `、。「」`; ZH-Hans `，。“”‘’`; KO Latin punctuation.

---
unslop by Damir Sokolovsky (@heydamir), CC BY 4.0.
