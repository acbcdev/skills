# The Picker

The picker's appearance is **not a design decision**: it is this spec. Copy markup, CSS, and wiring verbatim; only variant names, count, and the state list change per run. It stays identical across projects so it always reads as harness chrome. Project tokens, fonts, and colors stay out of it.

A floating dark pill, bottom-center. Dark glass reads on any page, light or dark, so it is not theme-aware.

Two axes, two looks:

- **Variants** (`←/→`, `1–N`): round pill buttons with a sliding highlight.
- **States** (`↑/↓`): a customizable native `<select>` showing the current state; its menu lists them all. No fill: only the active variant gets a filled shape, so the state never reads as another variant.

## Markup

Highlight, variant buttons, divider, state select, divider, replay. Drop the state select and its divider when `states` has one entry. Drop replay and its divider when no variant has motion to re-trigger.

```html
<nav class="proto-picker" aria-label="Prototype variants">
  <span class="proto-picker-highlight" aria-hidden="true"></span>
  <button class="proto-picker-item" data-active aria-current="true">Quiet</button>
  <button class="proto-picker-item">Editorial</button>
  <button class="proto-picker-item">Playful</button>
  <span class="proto-picker-divider" aria-hidden="true"></span>
  <select class="proto-picker-state" aria-label="State (↑/↓)"></select>
  <span class="proto-picker-divider" aria-hidden="true"></span>
  <button class="proto-picker-item proto-picker-replay" aria-label="Replay animation (R)"><svg width="14" height="14" viewBox="0 0 12 12" aria-hidden="true"><path d="M10 6A4 4 0 1 1 8.8 3.2L10 4.4M10 2V4.4H7.6"/></svg></button>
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
  width: max-content;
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

.proto-picker svg {
  fill: none;
  stroke: currentColor;
  stroke-width: 1.25;
  stroke-linecap: round;
  stroke-linejoin: round;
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
  justify-content: center;
  width: 28px;
  padding: 0;
}

/* State select. Browsers without base-select keep their own native menu. */
.proto-picker-state {
  height: 28px;
  padding: 0 12px;
  border: 0;
  border-radius: 999px;
  background: transparent;
  color: #fff;
  color-scheme: dark;
  font: inherit;
  cursor: pointer;
}

.proto-picker-state:focus-visible {
  outline: 2px solid rgba(255, 255, 255, 0.4);
  outline-offset: -2px;
}

@supports (appearance: base-select) {
  .proto-picker-state,
  .proto-picker-state::picker(select) {
    appearance: base-select;
  }

  .proto-picker-state {
    display: inline-flex;
    align-items: center;
    justify-content: space-between;
    gap: 8px;
    min-height: 0;
  }

  .proto-picker-state::picker-icon {
    content: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='12' height='12' fill='none' stroke='white' stroke-width='1.25' stroke-linecap='round' stroke-linejoin='round'%3E%3Cpath d='M3 4.5 6 7.5 9 4.5'/%3E%3C/svg%3E");
    height: 12px;
    opacity: 0.55;
  }

  .proto-picker-state::picker(select) {
    position-area: block-start span-inline-end;
    position-try-fallbacks: flip-block;
    min-width: anchor-size(width);
    margin: 0 0 12px;
    padding: 4px;
    border: 0;
    border-radius: 14px;
    background: rgb(20, 20, 20);
    box-shadow:
      0 0 0 1px rgba(255, 255, 255, 0.08) inset,
      0 8px 24px rgba(0, 0, 0, 0.24),
      0 2px 6px rgba(0, 0, 0, 0.12);
  }

  .proto-picker-state option {
    display: flex;
    align-items: center;
    gap: 16px;
    height: 28px;
    min-height: 0;
    padding: 0 8px;
    border-radius: 10px;
    background: transparent;
    color: rgba(255, 255, 255, 0.7);
    outline: 0;
    cursor: pointer;
  }

  .proto-picker-state option + option { margin-top: 2px; }

  .proto-picker-state option:checked { color: #fff; }

  .proto-picker-state option:hover,
  .proto-picker-state option:focus-visible {
    background: rgba(255, 255, 255, 0.12);
    color: #fff;
  }

  .proto-picker-state option::checkmark {
    content: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='12' height='12' fill='none' stroke='white' stroke-width='1.25' stroke-linecap='round' stroke-linejoin='round'%3E%3Cpath d='M2.5 6.5 5 9 9.5 3.5'/%3E%3C/svg%3E");
    order: 1;
    height: 12px;
    margin-left: auto;
  }
}

.proto-picker[data-position="top"] {
  bottom: auto;
  top: 24px;
}
```

## Rules

- **Verbatim.** These values are the spec: no project fonts, brand colors, theme switching, extra shadows or borders.
- **The highlight slides; the swap stays instant.** The variant pill animates (250ms, strong ease-out) as feedback on the picker itself; the previewed variant and state switch with no transition. The `width` transition is a deliberate exception to transform/opacity: 28px tall, absolutely positioned, no layout dependents.
- **The state select holds its width** (widest state name, measured in the wiring), so the centered pill never jitters when the state changes.
- **One allowed modification:** if a variant occupies bottom-center (toast stack, bottom sheet, dock), set `data-position="top"` so the picker never covers the work.

## Behavior contract

Fixed regardless of how the harness renders:

- `←/→` and `1–N` switch variants; `↑/↓` cycle states (wrapping, `preventDefault` so the page doesn't scroll); `R` replays. Skip key events when focus is in an input, textarea, contenteditable, or any select other than the closed state select, or when a modifier is held.
- **State survives a variant switch, and variant survives a state switch.** Park on `error`, flip `←/→`, compare every variant's error state.
- Clicking an item switches to it; the select jumps to any state. With its menu closed, the picker keys keep working even while the select has focus; with it open, the arrows belong to the menu. Exactly one variant item carries `data-active` and `aria-current="true"`; the highlight slides to it.
- Selection persists across reload via URL params (`?v=2&s=3`, both 1-based), falling back to `1`. The highlight takes its initial position without animating (`data-ready` added after first paint).
- Any switch re-mounts the variant (entrance animations re-run); `R` re-mounts without switching.

## Reference wiring

Verbatim for the standalone-HTML branch. In a framework, keep the behavior and express it idiomatically: `variant` and `state` in component state, a keyed re-mount (`key={`${v}-${s}`}`) instead of `requestAnimationFrame`, refs + a layout effect for the highlight, each variant a component taking a `state` prop.

```js
// `variants`: render functions `(state) => html`, one per variant, in picker order.
// `states`: state names every variant implements, in order. One entry = no state select.
const stage = document.getElementById('stage');
const picker = document.querySelector('.proto-picker');
const highlight = picker.querySelector('.proto-picker-highlight');
const items = [...picker.querySelectorAll('.proto-picker-item:not(.proto-picker-replay)')];
const replay = picker.querySelector('.proto-picker-replay');
const stateSelect = picker.querySelector('.proto-picker-state');
let current = 0;
let state = 0;

if (stateSelect) {
  stateSelect.append(...states.map((name, i) => new Option(name, i)));
  // Lock to the widest state, so the centered pill never jitters.
  const widths = states.map((_, i) => {
    stateSelect.value = i;
    return stateSelect.getBoundingClientRect().width;
  });
  stateSelect.style.width = Math.ceil(Math.max(...widths)) + 'px';
}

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
  if (stateSelect) stateSelect.value = state;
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
stateSelect?.addEventListener('change', () => setState(Number(stateSelect.value)));
replay?.addEventListener('click', mount);
window.addEventListener('resize', moveHighlight);

document.addEventListener('keydown', (e) => {
  // An open customizable select focuses its <option>, so the state select itself is a target only when closed.
  if ((/^(INPUT|TEXTAREA|SELECT|OPTION)$/.test(e.target.tagName) && e.target !== stateSelect) || e.target.isContentEditable) return;
  if (e.metaKey || e.ctrlKey || e.altKey) return;
  const num = parseInt(e.key, 10);
  if (num >= 1 && num <= variants.length) setVariant(num - 1);
  else if (e.key === 'ArrowRight') { e.preventDefault(); setVariant(current + 1); }
  else if (e.key === 'ArrowLeft') { e.preventDefault(); setVariant(current - 1); }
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
