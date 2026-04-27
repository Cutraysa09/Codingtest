# Design Document: Birthday Website

## Overview

A single-file (`index.html`) interactive birthday celebration page built with HTML5, Tailwind CSS (CDN), and Vanilla JavaScript. The page delivers a personalized, festive experience through confetti animations, background music, a live clock, dark/light mode, and a wish board — all without any build step or external JS library.

The entire application lives in one file. Tailwind is loaded via CDN `<script>` tag. All JavaScript is embedded in a `<script>` block at the bottom of `<body>`. No module bundler, no framework, no npm.

---

## Architecture

The page is structured as a set of independent, loosely-coupled UI components that share a single global state object. Each component owns its own DOM subtree and exposes an `init()` function called on `DOMContentLoaded`.

```
index.html
├── <head>  — Tailwind CDN, custom CSS variables (pastel tokens)
└── <body>
    ├── Header          — Clock + Theme Toggle
    ├── Hero            — Title, Name Input, Celebrate button, Message display
    ├── Music Player    — Play/Pause bar
    ├── Wish Board      — Wish input + submitted wish display
    └── <canvas>        — Confetti overlay (position: fixed, pointer-events: none)
    └── <script>        — All JS: state, component inits, event wiring
```

### Component Interaction Diagram

```mermaid
graph TD
    DOM[DOMContentLoaded] --> ClockInit[Clock.init]
    DOM --> ThemeInit[Theme.init]
    DOM --> CelebrationInit[Celebration.init]
    DOM --> MusicInit[Music.init]
    DOM --> WishInit[Wish.init]
    DOM --> ConfettiInit[Confetti.init]

    CelebrationInit -->|on celebrate click| Confetti[Confetti.launch]
    CelebrationInit -->|on celebrate click| MessageDisplay[render message]
    ThemeInit -->|toggles| HTMLRoot[html.classList dark]
    MusicInit -->|controls| AudioEl[HTMLAudioElement]
    ClockInit -->|setInterval 1s| ClockDisplay[update DOM]
    WishInit -->|on wish submit| WishDisplay[render wish]
```

---

## Components and Interfaces

### 1. Clock Component

Reads `new Date()` every second via `setInterval` and writes a formatted time string to a `<span>`.

```js
// Interface
Clock.init(spanEl)
// Internally calls setInterval(update, 1000) immediately on load
```

**Format**: `HH:MM:SS` with AM/PM suffix (12-hour). Example: `03:45:22 PM`.

---

### 2. Theme Component

Toggles the `dark` class on `<html>`. Tailwind's `darkMode: 'class'` strategy is used (configured via the inline Tailwind config block).

```js
// Interface
Theme.init(buttonEl)
Theme.toggle()          // flips dark class, updates button icon/label
Theme.isDark() → bool
```

Button shows ☀️ in dark mode (click to go light) and 🌙 in light mode (click to go dark).

---

### 3. Celebration Component

Validates the name input, renders the personalized message, and triggers the confetti engine.

```js
// Interface
Celebration.init(inputEl, buttonEl, messageEl)
Celebration.celebrate(name: string) → { ok: boolean, message: string }
// Returns { ok: false, message: 'Please enter your name.' } for empty/whitespace input
// Returns { ok: true,  message: 'Happy Birthday, Alice! 🎉' } for valid input
```

`celebrate()` is a **pure function** — it takes a name string and returns a result object. Side effects (DOM update, confetti launch) are handled by the caller in the event handler.

---

### 4. Confetti Engine

Renders colored particles on a full-viewport `<canvas>` element using the Canvas 2D API. No external library.

```js
// Interface
Confetti.init(canvasEl)
Confetti.launch(durationMs: number)   // default 3000ms
Confetti.stop()
```

**Particle model**:
- Each particle has: `x`, `y`, `vx`, `vy`, `color`, `size`, `rotation`, `rotationSpeed`, `opacity`
- On each animation frame: position updated by velocity, `vy` incremented by gravity constant, opacity decremented near end of duration
- Particles are drawn as small rectangles rotated by `rotation`
- `requestAnimationFrame` loop; stops when `durationMs` has elapsed

**Particle count**: 150 particles spawned at launch, distributed across the top of the viewport.

---

### 5. Music Player Component

Wraps an `<audio>` element. Handles play/pause, looping, and error state.

```js
// Interface
Music.init(audioEl, buttonEl, statusEl)
Music.toggle()          // play ↔ pause
Music.getState() → 'playing' | 'paused' | 'error'
```

- `loop` attribute set to `true` on the `<audio>` element
- On `error` event: button disabled, status indicator shows error message
- Button label: ▶ Play / ⏸ Pause depending on state

---

### 6. Wish Board Component

Validates wish input and renders the submitted wish.

```js
// Interface
Wish.init(inputEl, buttonEl, displayEl)
Wish.submit(text: string) → { ok: boolean, wish: string | null, error: string | null }
// Returns { ok: false, wish: null, error: 'Please enter a wish.' } for empty/whitespace
// Returns { ok: true,  wish: 'I wish for...', error: null } for valid input
```

`submit()` is a **pure function**. DOM updates are handled by the caller.

---

## Data Models

### Global State

A single plain object holds ephemeral UI state. No persistence (localStorage, cookies) is required.

```js
const state = {
  theme: 'light',           // 'light' | 'dark'
  music: 'paused',          // 'playing' | 'paused' | 'error'
  celebrationName: '',      // last successfully celebrated name
  currentWish: '',          // last successfully submitted wish
  confettiActive: false,    // whether confetti animation is running
};
```

### Confetti Particle

```js
{
  x: number,            // current x position (px)
  y: number,            // current y position (px)
  vx: number,           // horizontal velocity (px/frame)
  vy: number,           // vertical velocity (px/frame)
  color: string,        // CSS color string (from pastel palette)
  size: number,         // width of rectangle (px)
  rotation: number,     // current rotation angle (radians)
  rotationSpeed: number,// radians per frame
  opacity: number,      // 0.0 – 1.0
}
```

### Pastel Color Tokens

Defined as CSS custom properties on `:root` and referenced in the Tailwind config `extend.colors` block:

| Token              | Light value   | Dark value    |
|--------------------|---------------|---------------|
| `--color-pink`     | `#FFB3C6`     | `#C2185B`     |
| `--color-cream`    | `#FFF8E7`     | `#3E2723`     |
| `--color-blue`     | `#B3D9FF`     | `#1565C0`     |
| `--color-purple`   | `#D9B3FF`     | `#6A1B9A`     |
| `--color-bg`       | `#FFFDF7`     | `#1A1A2E`     |
| `--color-text`     | `#2D2D2D`     | `#F5F5F5`     |

---

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system — essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Celebration message format

*For any* non-empty, non-whitespace name string, calling `Celebration.celebrate(name)` SHALL return `{ ok: true, message: "Happy Birthday, <name>! 🎉" }` where the message contains the exact input name.

**Validates: Requirements 2.3**

---

### Property 2: Empty/whitespace name is rejected

*For any* string that is empty or composed entirely of whitespace characters, calling `Celebration.celebrate(input)` SHALL return `{ ok: false }` and SHALL NOT produce a birthday message.

**Validates: Requirements 2.4**

---

### Property 3: Theme toggle is a round-trip

*For any* initial theme state (dark or light), calling `Theme.toggle()` twice SHALL return the theme to its original state — i.e., `isDark()` after two toggles equals `isDark()` before any toggle.

**Validates: Requirements 4.3**

---

### Property 4: Clock format matches HH:MM:SS AM/PM pattern

*For any* valid `Date` object, the clock formatting function SHALL produce a string matching the pattern `HH:MM:SS AM` or `HH:MM:SS PM`, where HH is 01–12, MM is 00–59, and SS is 00–59.

**Validates: Requirements 5.3**

---

### Property 5: Wish submission round-trip

*For any* non-empty, non-whitespace wish string, calling `Wish.submit(text)` SHALL return `{ ok: true, wish: text }` where the `wish` field is exactly equal to the input string. For any sequence of valid submissions, the returned `wish` SHALL always equal the most recently submitted text.

**Validates: Requirements 6.4, 6.6**

---

### Property 6: Empty/whitespace wish is rejected

*For any* string that is empty or composed entirely of whitespace characters, calling `Wish.submit(input)` SHALL return `{ ok: false, wish: null }` and SHALL NOT update the displayed wish.

**Validates: Requirements 6.5**

---

## Error Handling

| Scenario | Component | Behavior |
|---|---|---|
| Name input is empty or whitespace | Celebration | `celebrate()` returns `ok: false`; message area shows "Please enter your name." |
| Wish input is empty or whitespace | Wish Board | `submit()` returns `ok: false`; display shows "Please enter a wish." |
| Audio file fails to load | Music Player | `error` event sets state to `'error'`; button disabled; status shows error text |
| Browser lacks Audio support | Music Player | `<audio>` element absent or unsupported; Music.init detects missing element and sets error state |
| Canvas not supported | Confetti Engine | `getContext('2d')` returns null; `Confetti.launch()` exits silently without throwing |
| `Date` constructor edge cases | Clock | `toLocaleTimeString` used as fallback if manual formatting fails |

---

## Testing Strategy

### Approach

This feature uses a **dual testing approach**:

- **Unit / example-based tests** — verify specific DOM structure, initialization behavior, and error states
- **Property-based tests** — verify universal correctness properties across randomized inputs for the pure JS logic functions

Property-based testing is appropriate here because the core logic functions (`celebrate()`, `submit()`, clock formatter, `toggle()`) are **pure functions** with clear input/output contracts and large input spaces where edge cases matter (e.g., Unicode names, whitespace-only strings, all possible time values).

**PBT Library**: [fast-check](https://github.com/dubzzz/fast-check) (JavaScript, runs in Node with jsdom or a browser test runner like Vitest).

Each property test runs a **minimum of 100 iterations**.

---

### Unit Tests (Example-Based)

| Test | What it verifies |
|---|---|
| Page heading exists | DOM contains element with text "Happy Birthday!" |
| Name input exists | `<input>` for name is present |
| Celebrate button exists | Button labeled "Celebrate" is present |
| Wish board heading | Element with "Make a Wish" text is present |
| Wish input and button exist | Wish `<input>` and "Wish" button are present |
| Theme toggle exists | Theme toggle button is present |
| Clock element exists | Clock `<span>` is present |
| Music player button exists | Play/pause button is present |
| Confetti launches on celebrate | Spy on `Confetti.launch`; verify called with `durationMs >= 3000` |
| Music play/pause calls audio API | Mock `<audio>`; verify `.play()` / `.pause()` called on toggle |
| Audio error disables button | Simulate `error` event; verify button disabled and state is `'error'` |
| Clock init starts interval | Verify `setInterval` called with 1000ms |

---

### Property-Based Tests

Each test is tagged with a comment referencing the design property.

```
// Feature: birthday-website, Property 1: Celebration message format
fc.assert(fc.property(
  fc.string({ minLength: 1 }).filter(s => s.trim().length > 0),
  (name) => {
    const result = Celebration.celebrate(name);
    return result.ok === true &&
           result.message === `Happy Birthday, ${name}! 🎉`;
  }
), { numRuns: 100 });
```

```
// Feature: birthday-website, Property 2: Empty/whitespace name is rejected
fc.assert(fc.property(
  fc.oneof(fc.constant(''), fc.stringOf(fc.constantFrom(' ', '\t', '\n'))),
  (input) => {
    const result = Celebration.celebrate(input);
    return result.ok === false;
  }
), { numRuns: 100 });
```

```
// Feature: birthday-website, Property 3: Theme toggle is a round-trip
fc.assert(fc.property(
  fc.boolean(),   // initial dark state
  (startDark) => {
    // set initial state
    if (startDark) Theme.setDark(true); else Theme.setDark(false);
    const before = Theme.isDark();
    Theme.toggle();
    Theme.toggle();
    return Theme.isDark() === before;
  }
), { numRuns: 100 });
```

```
// Feature: birthday-website, Property 4: Clock format matches HH:MM:SS AM/PM pattern
const pattern = /^(0[1-9]|1[0-2]):[0-5]\d:[0-5]\d (AM|PM)$/;
fc.assert(fc.property(
  fc.date(),
  (date) => pattern.test(Clock.format(date))
), { numRuns: 100 });
```

```
// Feature: birthday-website, Property 5: Wish submission round-trip
fc.assert(fc.property(
  fc.string({ minLength: 1 }).filter(s => s.trim().length > 0),
  (text) => {
    const result = Wish.submit(text);
    return result.ok === true && result.wish === text;
  }
), { numRuns: 100 });
```

```
// Feature: birthday-website, Property 6: Empty/whitespace wish is rejected
fc.assert(fc.property(
  fc.oneof(fc.constant(''), fc.stringOf(fc.constantFrom(' ', '\t', '\n'))),
  (input) => {
    const result = Wish.submit(input);
    return result.ok === false && result.wish === null;
  }
), { numRuns: 100 });
```

---

### Integration / Smoke Tests

- Verify `<audio loop>` attribute is set on the audio element
- Verify Tailwind CDN `<script>` tag is present in `<head>`
- Verify `<canvas>` element exists for confetti overlay
- Verify page renders without JS errors in a headless browser (Playwright or Puppeteer smoke test)
