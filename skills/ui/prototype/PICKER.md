# The Picker

The picker's appearance is **not a design decision**: it is this spec. Copy markup, CSS, and wiring verbatim; only variant names, count, and the state list change per run. It stays identical across projects so it always reads as harness chrome. Project tokens, fonts, and colors stay out of it.

A floating dark pill, bottom-center. Dark glass reads on any page, light or dark, so it is not theme-aware.

Two axes, two looks:

- **Variants** (`←/→`, `1–N`): round pill buttons with a sliding highlight.
- **States** (`↑/↓`): one amber monospace chip, rounded rect, with stacked ▴▾ steppers that mirror the keys. Different shape, font, and color so it never reads as another variant.

## Markup

Highlight, variant buttons, divider, state chip, divider, replay. Drop the state chip and its divider when `states` has one entry. Drop replay and its divider when no variant has motion to re-trigger.

```html
<nav class="proto-picker" aria-label="Prototype variants">
  <span class="proto-picker-highlight" aria-hidden="true"></span>
  <button class="proto-picker-item" data-active aria-current="true">Quiet</button>
  <button class="proto-picker-item">Editorial</button>
  <button class="proto-picker-item">Playful</button>
  <span class="proto-picker-divider" aria-hidden="true"></span>
  <div class="proto-picker-state" role="group" aria-label="State (↑/↓)">
    <span class="proto-picker-state-label" aria-live="polite">default</span>
    <span class="proto-picker-state-count">1/4</span>
    <span class="proto-picker-state-steps">
      <button class="proto-picker-state-step" data-dir="-1" aria-label="Previous state (↑)">▴</button>
      <button class="proto-picker-state-step" data-dir="1" aria-label="Next state (↓)">▾</button>
    </span>
  </div>
  <span class="proto-picker-divider" aria-hidden="true"></span>
  <button class="proto-picker-item proto-picker-replay" aria-label="Replay animation (R)">↻</button>
</nav>
```

In a framework, keep class names and structure; only the rendering syntax changes.

## Styles

```css
.proto-picker {
  position: fixed;
  bottom: 24px;
  left: 50%;
  transform: translateX(-50%);
  z-index: 2147483647;
  display: flex;
  align-items: center;
  gap: 2px;
  padding: 4px;
  border-radius: 999px;
  background: rgba(10, 10, 10, 0.82);
  -webkit-backdrop-filter: blur(12px) saturate(1.4);
  backdrop-filter: blur(12px) saturate(1.4);
  box-shadow:
    0 0 0 1px rgba(255, 255, 255, 0.08) inset,
    0 8px 24px rgba(0, 0, 0, 0.24),
    0 2px 6px rgba(0, 0, 0, 0.12);
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
  font-size: 13px;
  line-height: 1;
  -webkit-font-smoothing: antialiased;
  user-select: none;
  -webkit-user-select: none;
}

.proto-picker-highlight {
  position: absolute;
  top: 4px;
  left: 0;
  height: 28px;
  border-radius: 999px;
  background: rgba(255, 255, 255, 0.12);
}

/* The slide is enabled only after first paint (data-ready), so load doesn't animate. */
.proto-picker[data-ready] .proto-picker-highlight {
  transition:
    transform 250ms cubic-bezier(0.23, 1, 0.32, 1),
    width 250ms cubic-bezier(0.23, 1, 0.32, 1);
}

@media (prefers-reduced-motion: reduce) {
  .proto-picker[data-ready] .proto-picker-highlight { transition: none; }
}

.proto-picker-item {
  position: relative; /* sits above the highlight */
  display: flex;
  align-items: center;
  height: 28px;
  padding: 0 12px;
  border: 0;
  border-radius: 999px;
  background: transparent;
  color: rgba(255, 255, 255, 0.55);
  font: inherit;
  cursor: pointer;
  transition:
    color 150ms ease-out,
    transform 160ms cubic-bezier(0.23, 1, 0.32, 1);
}

@media (hover: hover) and (pointer: fine) {
  .proto-picker-item:hover { color: rgba(255, 255, 255, 0.85); }
}

.proto-picker-item:active { transform: scale(0.97); }

.proto-picker-item:focus-visible {
  outline: 2px solid rgba(255, 255, 255, 0.4);
  outline-offset: 2px;
}

.proto-picker-item[data-active] { color: #fff; }

.proto-picker-divider {
  width: 1px;
  height: 16px;
  margin: 0 4px;
  background: rgba(255, 255, 255, 0.12);
}

.proto-picker-replay {
  padding: 0 10px;
  font-size: 14px;
}

/* State chip: different axis, different look. */
.proto-picker-state {
  display: flex;
  align-items: center;
  gap: 8px;
  height: 28px;
  padding: 0 2px 0 10px;
  border-radius: 8px;
  background: rgba(251, 191, 36, 0.1);
  box-shadow: 0 0 0 1px rgba(251, 191, 36, 0.22) inset;
  color: #fbbf24;
  font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
  font-size: 11px;
  letter-spacing: 0.02em;
}

.proto-picker-state-count {
  color: rgba(251, 191, 36, 0.55);
  font-variant-numeric: tabular-nums;
}

.proto-picker-state-steps {
  display: flex;
  flex-direction: column;
}

.proto-picker-state-step {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 20px;
  height: 12px;
  padding: 0;
  border: 0;
  border-radius: 4px;
  background: transparent;
  color: rgba(251, 191, 36, 0.55);
  font: inherit;
  font-size: 9px;
  line-height: 1;
  cursor: pointer;
  transition: color 150ms ease-out, background-color 150ms ease-out;
}

@media (hover: hover) and (pointer: fine) {
  .proto-picker-state-step:hover {
    color: #fbbf24;
    background: rgba(251, 191, 36, 0.14);
  }
}

.proto-picker-state-step:focus-visible {
  outline: 2px solid rgba(251, 191, 36, 0.5);
  outline-offset: 1px;
}

.proto-picker[data-position="top"] {
  bottom: auto;
  top: 24px;
}
```

## Rules

- **Verbatim.** These values are the spec: no project fonts, brand colors, theme switching, extra shadows or borders.
- **The highlight slides; the swap stays instant.** The variant pill animates (250ms, strong ease-out) as feedback on the picker itself; the previewed variant and state switch with no transition. The `width` transition is a deliberate exception to transform/opacity: 28px tall, absolutely positioned, no layout dependents.
- **The state label holds its width** (`min-width` = longest state name, set in the wiring), so the centered pill never jitters when the state changes.
- **One allowed modification:** if a variant occupies bottom-center (toast stack, bottom sheet, dock), set `data-position="top"` so the picker never covers the work.

## Behavior contract

Fixed regardless of how the harness renders:

- `←/→` and `1–N` switch variants; `↑/↓` cycle states (wrapping, `preventDefault` so the page doesn't scroll); `R` replays. Skip key events when focus is in an input, textarea, select, or contenteditable, or when a modifier is held.
- **State survives a variant switch, and variant survives a state switch.** Park on `error`, flip `←/→`, compare every variant's error state.
- Clicking an item switches to it; ▴/▾ step the state. Exactly one variant item carries `data-active` and `aria-current="true"`; the highlight slides to it.
- Selection persists across reload via URL params (`?v=2&s=3`, both 1-based), falling back to `1`. The highlight takes its initial position without animating (`data-ready` added after first paint).
- Any switch re-mounts the variant (entrance animations re-run); `R` re-mounts without switching.

## Reference wiring

Verbatim for the standalone-HTML branch. In a framework, keep the behavior and express it idiomatically: `variant` and `state` in component state, a keyed re-mount (`key={`${v}-${s}`}`) instead of `requestAnimationFrame`, refs + a layout effect for the highlight, each variant a component taking a `state` prop.

```js
// `variants`: render functions `(state) => html`, one per variant, in picker order.
// `states`: state names every variant implements, in order. One entry = no state chip.
const stage = document.getElementById('stage');
const picker = document.querySelector('.proto-picker');
const highlight = picker.querySelector('.proto-picker-highlight');
const items = [...picker.querySelectorAll('.proto-picker-item:not(.proto-picker-replay)')];
const replay = picker.querySelector('.proto-picker-replay');
const stateLabel = picker.querySelector('.proto-picker-state-label');
const stateCount = picker.querySelector('.proto-picker-state-count');
let current = 0;
let state = 0;

if (stateLabel) stateLabel.style.minWidth = Math.max(...states.map((s) => s.length)) + 'ch';

function moveHighlight() {
  const el = items[current];
  highlight.style.width = el.offsetWidth + 'px';
  highlight.style.transform = `translateX(${el.offsetLeft}px)`;
}

function mount() {
  stage.innerHTML = '';
  // Clear first, render next frame, so entrance animations re-run.
  requestAnimationFrame(() => { stage.innerHTML = variants[current](states[state]); });
}

function sync() {
  items.forEach((el, j) => {
    el.toggleAttribute('data-active', j === current);
    if (j === current) el.setAttribute('aria-current', 'true');
    else el.removeAttribute('aria-current');
  });
  moveHighlight();
  if (stateLabel) {
    stateLabel.textContent = states[state];
    stateCount.textContent = `${state + 1}/${states.length}`;
  }
  const url = new URL(location);
  url.searchParams.set('v', current + 1);
  url.searchParams.set('s', state + 1);
  history.replaceState(null, '', url);
  mount();
}

const wrap = (i, n) => (i + n) % n;
const setVariant = (i) => { current = wrap(i, variants.length); sync(); };
const setState = (i) => { state = wrap(i, states.length); sync(); };

items.forEach((el, i) => el.addEventListener('click', () => setVariant(i)));
picker.querySelectorAll('.proto-picker-state-step').forEach((b) =>
  b.addEventListener('click', () => setState(state + Number(b.dataset.dir))));
replay?.addEventListener('click', mount);
window.addEventListener('resize', moveHighlight);

document.addEventListener('keydown', (e) => {
  if (/^(INPUT|TEXTAREA|SELECT)$/.test(e.target.tagName) || e.target.isContentEditable) return;
  if (e.metaKey || e.ctrlKey || e.altKey) return;
  const num = parseInt(e.key, 10);
  if (num >= 1 && num <= variants.length) setVariant(num - 1);
  else if (e.key === 'ArrowRight') setVariant(current + 1);
  else if (e.key === 'ArrowLeft') setVariant(current - 1);
  else if (e.key === 'ArrowDown' && states.length > 1) { e.preventDefault(); setState(state + 1); }
  else if (e.key === 'ArrowUp' && states.length > 1) { e.preventDefault(); setState(state - 1); }
  else if (e.key === 'r' || e.key === 'R') mount();
});

const q = new URLSearchParams(location.search);
const v = parseInt(q.get('v'), 10);
const s = parseInt(q.get('s'), 10);
current = v >= 1 && v <= variants.length ? v - 1 : 0;
state = s >= 1 && s <= states.length ? s - 1 : 0;
sync();
// Enable the slide only after first paint, so load doesn't animate.
requestAnimationFrame(() => requestAnimationFrame(() => picker.setAttribute('data-ready', '')));
```
