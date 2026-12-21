# RTL (Arabic, Persian, Urdu, Hebrew)

Read before passes on RTL screens. Overrides Latin rules where conflicting.

## Direction & layout
- `<html lang="ar|fa|ur|he" dir="rtl">`.
- Logical CSS only: `margin-inline-start`, `padding-inline-end`, `inset-inline-start`, `text-align: start`, `border-start-start-radius` (Tailwind `ms-*`, `me-*`, `ps-*`, `pe-*`, `start-*`, `end-*`, `text-start`, `rounded-s-*`). Ban physical `left`/`right`/`ml-*`/`mr-*`/`text-left`.
- Mirror full layout: sidebar right, logo top-right, primary action rightmost, progress/sliders/steppers fill right→left. Never `scaleX(-1)` containers (flips text).

## Icons
- Mirror **directional** only: arrows, chevrons, undo/redo, indent, reply, send, sidebar toggle (`[dir="rtl"] .icon-directional { transform: scaleX(-1) }`).
- Keep **objects/universal** unmirrored: media controls, clock, check, search, phone, download-down, logos, Latin letters.

## Mixed text & digits
- Inline Latin/code/links/emails → `<bdi>` or `unicode-bidi: isolate`.
- Signed numbers (`+12%`, `-3`) → `<bdi dir="ltr">`.
- User text → `<bdi>` or inline `dir="auto"` (never on `<td>`/blocks).
- Email/URL/phone/code inputs → `dir="ltr"` + `text-align: end`.
- **1 digit system/screen**: Western (`0–9`, North Africa/tech), Arabic-Indic (`٠–٩`, Gulf/Egypt/traditional), Persian (`۰–۹`). Format via `Intl.NumberFormat` + `tabular-nums`, end-aligned.

## Arabic / Persian / Urdu
| Character | Arabic | Latin partner | Optional display |
| --- | --- | --- | --- |
| Technical, calm | IBM Plex Sans Arabic | IBM Plex Sans | IBM Plex Mono |
| Neutral | Noto Sans Arabic | Noto Sans | Noto Kufi Arabic |
| Warm, modern | Readex Pro | Readex Pro | Reem Kufi (hero) |
| Persian | Vazirmatn | Vazirmatn | — |
| Literary, religious | Noto Sans / IBM Plex Sans Arabic | matching | Noto Naskh Arabic, Amiri |

- Urdu: `Noto Nastaliq Urdu`. Swap unchosen Cairo/Tajawal unless brand.
- Tracking strictly `0` everywhere (joins break). Zero capitals/italic. Body `15–17px`, captions `≥13px`. LH: body `1.6–1.8`, headings `1.3–1.4`.
- Align `start`; never justify short UI or stretch with tatweel (`ـ`).
- Punctuation: `،` `؛` `؟` (no space before, 1 after); quotes `«»` or `""`.
- Strip hype (`ثوري`, `سحري`, `مذهل`, `بلا حدود`, `بضغطة زر`, `مدعوم بالذكاء الاصطناعي`), greetings, English calques; 1 register (MSA unless dialect brand). Short labels (`بحث`).

## Hebrew
| Character | Hebrew | Latin partner | Optional display |
| --- | --- | --- | --- |
| Technical/neutral | Noto Sans Hebrew | Noto Sans | Noto Sans Mono |
| Warm, modern | Rubik | Rubik | — |
| Literary, editorial | Noto Sans Hebrew | matching | Frank Ruhl Libre |

- Swap unchosen Heebo/Open Sans unless brand. Tracking `0` on UI; zero italic.
- LH: headings `1.15–1.25` (descenders `ק ך ן ף ץ`), body `1.5–1.6` (nikud `1.7–1.9`).
- Punctuation: geresh `׳` (U+05F3), gershayim `״` (U+05F4) for abbreviations (no smart quotes); hyphenate 1-letter prefix before Latin/digits (`ב-2026`, `ה-API`); quotes `""`/`„”`; maqaf `־` editorial only.
- Western digits; `Intl.NumberFormat("he-IL", { style: "currency", currency: "ILS" })`, `Intl.DateTimeFormat("he-IL")`.
- Gender-neutral UI: nouns/infinitives (`הרשמה`, `שמירה`, `חיפוש`, `להמשך`), avoid `הירשם/י`. Strip hype (`מהפכני`, `פורץ דרך`, `קסום`, `חוויה חלקה`, `בלחיצת כפתור`, `ללא מאמץ`, `מבוסס בינה מלאכותית`) + calques.

## Scripture & quotes
- Verbatim from verified source with diacritics/nikud/cantillation; never invent/truncate (leave slot + note in report).
- Reading face: `Amiri Quran`/mushaf (Quran), `Taamey Frank`/`SBL Hebrew` (Hebrew).
- Plain text only (zero gradient/glow/outline/animation). Quran verse end: `۝` (U+06DD) + screen digits.

---
unslop by Damir Sokolovsky (@heydamir), CC BY 4.0.
