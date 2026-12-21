# Visuals & Image Gen

Replace filler with product-grounded visual from World.

## Decision flow
1. **Needed?** Dashboards/settings/apps → no gen image (use charts, figures, real content, coded objects). Landing heroes & empty states → yes.
2. **Image tool present?** Full-bleed World scene behind hero (subject 1 side, calm space other) + rising coded product preview.
3. **Coded preview** (below scene, or solo if no tool): build 1 moment proving headline using project components or clean HTML + plausible data + ≥1 moment.
4. **1-sentence subject**: concrete physical sentence from World + Character (e.g. backup tool → "small lighthouse on dark rocky coast, beam into fog"). Unclear in 1 sentence → clarify first.
5. **Ban AI clichés**: glossy blobs, orbs, nebulas, chrome liquid, floating cubes, neon circuits, holograms, glowing brains, robots, rockets, crystals (unless literal product).

## Styles (1/page)
- **Painted background art**: calm sky/landscape, 1 subject, open sky for text (warm/human).
- **Cinematic photo (1 object)**: dramatic light, plain field (calm/serious/trustworthy).
- **Soft stylized 3D**: matte materials, gentle light, 1 small scene/object (playful/friendly).
- **Product object render**: studio-lit physical product item (card/phone/parcel) as in-UI moment.
- **Light & optics**: 1 physical phenomenon on dark field (technical/data).
- **Engraving / print**: 1-ink monochrome on tinted paper — only when whole page matches palette & type.
- **Code treatment**: glyphs/halftone/dither/duotone (`refs/effects.md`).

Avoid: grain prompts (checker artifacts; add in code), isolated print filter on modern UI, busy collages, purple/blue glossy abstractions.

## In-UI objects
- 1 studio-lit object on exact page-bg color, soft contact shadow, specified angle ("tilted 20°, slightly above").
- Remove bg or mask-blend into page color (dark screens get eaten by bg removal → request contrasting flat screen or rebuild outer alpha).
- Real UI on device: generate straight-on (no perspective), overlay HTML on screen rect, rotate both together.
- Keep data consistent across UI & object (same client/ID/amount).

## MCP / image gen protocol
- Check image tools (MCP: fal, Replicate, OpenAI images, Higgsfield, design tool).
- **Always confirm before paid gen**: show prompt, model, size first.
- Run once; judge vs 1-sentence subject & palette; revise prompt before retry (no blind rerolls). Save to project assets (never temp URLs).
- **No tool connected**: inform user before Pass 8, offer MCP setup (fal/Replicate/OpenAI/Higgsfield). If skipped → empty sized surface-step slot (layout radius, zero placeholder text) + prompt, filename, suggested service in report.

## Prompt recipe (in order)
1. **Subject**: 1 concrete physical sentence.
2. **Setting**: simple environment.
3. **Light & palette**: exact page-bg hex + light direction.
4. **Style**: 1 direction matching Character.
5. **Composition**: subject placement leaving calm headline space (+ calm lower fifth for hero product view; `16:9`+ for full-bleed).
6. **Exclusions**: `no text, no letters, no logos, no UI, no watermark`.
7. **Format**: slot aspect ratio @ 2× display size.

## Integration
- WebP/AVIF @ 2×, real `alt`, fixed dimensions, high priority on hero.
- Blend edges into page bg (`mask-image: radial-gradient(closest-side, #000 70%, transparent)` or bg gradient overlay); zero hard mismatched edges.
- Static or 1 slow subtle motion; zero parallax.

---
unslop by Damir Sokolovsky (@heydamir), CC BY 4.0.
