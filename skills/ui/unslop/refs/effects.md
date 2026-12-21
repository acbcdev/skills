# Code Treatments (Effects)

Optional, **main visual only** when fitting Character. Never chrome decoration.

## Glyphs
Brightness maps pixels to product-native chars (`cell: 6–10px`, mono font, image/ramp color, slow subtle jitter):
- Finance: `. : 1 7 4 0 8 $ %` | Dev: `. : / { } < > = #` | Music: `c d e g a ♭ ♯` | Writing: product word letters | Data: `. · : | + ▪`

```js
function glyphs(canvas, image, { cell = 8, chars = ".:17408$%", font = "Geist Mono", fps = 8 } = {}) {
  const ctx = canvas.getContext("2d");
  const cols = Math.floor(canvas.width / cell), rows = Math.floor(canvas.height / cell);
  const sample = Object.assign(document.createElement("canvas"), { width: cols, height: rows });
  const sctx = sample.getContext("2d", { willReadFrequently: true });
  sctx.drawImage(image, 0, 0, cols, rows);
  const px = sctx.getImageData(0, 0, cols, rows).data;

  const atlas = Object.assign(document.createElement("canvas"), { width: cell * chars.length, height: cell });
  const pen = atlas.getContext("2d");
  pen.font = `500 ${cell + 1}px ${font}`;
  pen.textAlign = "center"; pen.textBaseline = "middle"; pen.fillStyle = "#fff";
  [...chars].forEach((ch, i) => pen.fillText(ch, i * cell + cell / 2, cell / 2));

  const cells = [];
  for (let y = 0; y < rows; y++) for (let x = 0; x < cols; x++) {
    const i = (y * cols + x) * 4;
    const light = (0.2126 * px[i] + 0.7152 * px[i + 1] + 0.0722 * px[i + 2]) / 255;
    cells.push({ x, y, light, color: `rgb(${px[i]},${px[i + 1]},${px[i + 2]})`, seed: Math.random() });
  }

  const tinted = Object.assign(document.createElement("canvas"), { width: cell, height: cell });
  const tctx = tinted.getContext("2d");
  const draw = (step) => {
    ctx.clearRect(0, 0, canvas.width, canvas.height);
    for (const c of cells) {
      if (c.light < 0.06) continue;
      const pick = Math.min(chars.length - 1, Math.floor(c.light * chars.length) + (Math.sin(c.seed * 999 + step) > 0.92 ? 1 : 0));
      tctx.globalCompositeOperation = "copy";
      tctx.drawImage(atlas, pick * cell, 0, cell, cell, 0, 0, cell, cell);
      tctx.globalCompositeOperation = "source-in";
      tctx.fillStyle = c.color; tctx.fillRect(0, 0, cell, cell);
      ctx.drawImage(tinted, c.x * cell, c.y * cell);
    }
  };

  let frame = 0, last = 0, step = 0, vis = true;
  new IntersectionObserver(([e]) => (vis = e.isIntersecting)).observe(canvas);
  const loop = (now) => {
    frame = requestAnimationFrame(loop);
    if (!vis || now - last < 1000 / fps) return;
    last = now; draw(step++);
  };
  frame = requestAnimationFrame(loop);
  return () => cancelAnimationFrame(frame);
}
```
Large canvas: pre-bake tinted cells offscreen, redraw only changed cells.

## Other treatments
- **Halftone**: same sampling; `arc` circles radius `light * cell / 2`, 1 ink color on page bg (editorial/print).
- **Dithering**: ordered/error-diffusion into 2–3 ramp colors once on load (retro/tech/playful).
- **Duotone**: grayscale under `mix-blend-mode: color` accent layer or SVG `feColorMatrix`.

## Perf rules
- Sample pixels once on load (never `getImageData` in loop).
- Pre-render atlas/tinted cells; draw via `drawImage`.
- Cap `8–12 fps`, update small cell fraction, pause off-screen (`IntersectionObserver`), cap DPR ≤`2`.

---
unslop by Damir Sokolovsky (@heydamir), CC BY 4.0.
