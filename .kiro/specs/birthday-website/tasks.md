# Implementation Plan: Birthday Website

## Overview

Implement a single `index.html` file using HTML5, Tailwind CSS (CDN), and Vanilla JavaScript. No build step, no npm, no framework. All components are initialized on `DOMContentLoaded` and share a single global state object.

## Tasks

- [x] 1. Scaffold index.html with Tailwind CDN, pastel tokens, dark mode config, and base layout
  - Create `index.html` with `<!DOCTYPE html>`, `<html lang="en">`, `<head>`, and `<body>`
  - Add Tailwind CDN `<script>` tag to `<head>` with inline config block setting `darkMode: 'class'` and extending colors with pastel tokens
  - Define CSS custom properties on `:root` for all six pastel color tokens (`--color-pink`, `--color-cream`, `--color-blue`, `--color-purple`, `--color-bg`, `--color-text`) with light values, and override them inside a `.dark` selector for dark values
  - Add semantic HTML skeleton: `<header>` (clock + theme toggle), `<main>` (hero, music player, wish board), `<canvas id="confetti-canvas">` (fixed overlay, pointer-events none), and a `<script>` block at the bottom of `<body>`
  - Add global `const state = { theme, music, celebrationName, currentWish, confettiActive }` object in the script block
  - _Requirements: 1.1, 1.2, 1.4, 1.5_

- [x] 2. Implement the Clock component
  - [x] 2.1 Add `<span id="clock">` inside the header and implement `Clock.init(spanEl)` in the script block
    - Write `Clock.format(date)` as a pure function returning a string matching `HH:MM:SS AM/PM` (12-hour, zero-padded)
    - Inside `Clock.init`, call `setInterval` at 1000ms to read `new Date()`, call `Clock.format`, and write to `spanEl.textContent`
    - Call `update()` immediately on init so the clock shows on load without waiting 1 second
    - _Requirements: 5.1, 5.2, 5.3, 5.4_

  - [ ]* 2.2 Write property test for Clock format (Property 4)
    - **Property 4: Clock format matches HH:MM:SS AM/PM pattern**
    - **Validates: Requirements 5.3**

- [x] 3. Implement the Theme Toggle component
  - [x] 3.1 Add `<button id="theme-toggle">` in the header and implement `Theme.init(buttonEl)`, `Theme.toggle()`, `Theme.isDark()`, and `Theme.setDark(bool)` in the script block
    - `Theme.toggle()` flips the `dark` class on `document.documentElement` and updates `state.theme`
    - Button displays 🌙 in light mode and ☀️ in dark mode; update icon/aria-label on each toggle
    - `Theme.isDark()` returns `document.documentElement.classList.contains('dark')`
    - `Theme.setDark(bool)` sets or removes the `dark` class and syncs `state.theme` (needed for property tests)
    - _Requirements: 4.1, 4.2, 4.3, 4.4, 4.5, 4.6_

  - [ ]* 3.2 Write property test for Theme toggle round-trip (Property 3)
    - **Property 3: Theme toggle is a round-trip**
    - **Validates: Requirements 4.3**

- [x] 4. Implement the Celebration component
  - [x] 4.1 Add name input, celebrate button, and message display elements in the hero section; implement `Celebration.init(inputEl, buttonEl, messageEl)` and `Celebration.celebrate(name)` in the script block
    - `Celebration.celebrate(name)` is a pure function: returns `{ ok: false, message: 'Please enter your name.' }` for empty/whitespace input; returns `{ ok: true, message: 'Happy Birthday, <name>! 🎉' }` for valid input
    - In the event handler wired by `Celebration.init`, call `celebrate()`, update `messageEl.textContent` with the result message, and if `ok === true` call `Confetti.launch(3000)` and update `state.celebrationName`
    - _Requirements: 2.1, 2.2, 2.3, 2.4, 2.5, 2.6_

  - [ ]* 4.2 Write property test for celebration message format (Property 1)
    - **Property 1: Celebration message format**
    - **Validates: Requirements 2.3**

  - [ ]* 4.3 Write property test for empty/whitespace name rejection (Property 2)
    - **Property 2: Empty/whitespace name is rejected**
    - **Validates: Requirements 2.4**

- [x] 5. Implement the Confetti Engine
  - [x] 5.1 Add `<canvas id="confetti-canvas">` with `position: fixed`, full viewport size, `pointer-events: none`, and `z-index` above all content; implement `Confetti.init(canvasEl)`, `Confetti.launch(durationMs)`, and `Confetti.stop()` in the script block
    - On `Confetti.launch(durationMs)`: spawn 150 particles distributed across the top of the viewport, each with randomized `x`, `vx`, `vy`, `color` (from pastel palette), `size`, `rotation`, `rotationSpeed`, and `opacity`
    - Each `requestAnimationFrame` tick: clear canvas, update each particle (`x += vx`, `y += vy`, `vy += gravity`, `rotation += rotationSpeed`), fade `opacity` near end of duration, draw each particle as a rotated rectangle using `ctx.save/restore`
    - Stop the loop when elapsed time exceeds `durationMs`; set `state.confettiActive = false`
    - Guard against missing canvas context: if `getContext('2d')` returns null, exit `launch()` silently
    - _Requirements: 2.5, 2.6_

- [x] 6. Implement the Music Player component
  - [x] 6.1 Add `<audio id="birthday-audio" loop src="...">`, a play/pause `<button id="music-btn">`, and a `<span id="music-status">` in the music player section; implement `Music.init(audioEl, buttonEl, statusEl)`, `Music.toggle()`, and `Music.getState()` in the script block
    - `Music.toggle()` calls `audioEl.play()` or `audioEl.pause()` based on current state and updates `state.music`, button label (▶ Play / ⏸ Pause), and `statusEl`
    - Listen for the `error` event on `audioEl`: set `state.music = 'error'`, disable `buttonEl`, show error text in `statusEl`
    - If `audioEl` is null or `canPlayType` returns empty string, set error state immediately in `Music.init`
    - _Requirements: 3.1, 3.2, 3.3, 3.4, 3.5, 3.6_

- [x] 7. Implement the Wish Board component
  - [x] 7.1 Add wish input, wish button, and wish display elements in the wish board section; implement `Wish.init(inputEl, buttonEl, displayEl)` and `Wish.submit(text)` in the script block
    - `Wish.submit(text)` is a pure function: returns `{ ok: false, wish: null, error: 'Please enter a wish.' }` for empty/whitespace; returns `{ ok: true, wish: text, error: null }` for valid input
    - In the event handler wired by `Wish.init`, call `submit()`, update `displayEl.textContent` with the wish or error message, and update `state.currentWish` on success
    - _Requirements: 6.1, 6.2, 6.3, 6.4, 6.5, 6.6_

  - [ ]* 7.2 Write property test for wish submission round-trip (Property 5)
    - **Property 5: Wish submission round-trip**
    - **Validates: Requirements 6.4, 6.6**

  - [ ]* 7.3 Write property test for empty/whitespace wish rejection (Property 6)
    - **Property 6: Empty/whitespace wish is rejected**
    - **Validates: Requirements 6.5**

- [x] 8. Wire all components together on DOMContentLoaded
  - Add a single `document.addEventListener('DOMContentLoaded', () => { ... })` block at the bottom of the script
  - Query all required DOM elements by ID and call `Clock.init`, `Theme.init`, `Celebration.init`, `Confetti.init`, `Music.init`, and `Wish.init` with their respective elements
  - Ensure no component init is called before the DOM is ready
  - _Requirements: 1.1, 5.4_

- [x] 9. Checkpoint — Ensure all tests pass
  - Ensure all tests pass, ask the user if questions arise.

- [x] 10. Final polish: responsive layout, accessibility, and dark mode color adjustments
  - Apply responsive Tailwind classes so the layout renders correctly from 320px to 1920px (stack on mobile, side-by-side on wider screens)
  - Add `aria-label` attributes to all icon-only buttons (theme toggle, music play/pause)
  - Add `aria-live="polite"` to the celebration message element and wish display element so screen readers announce updates
  - Verify dark mode color overrides produce sufficient contrast for all text and interactive elements using the dark pastel token values
  - _Requirements: 1.5, 4.4, 4.5_

- [-] 11. Final checkpoint — Ensure all tests pass
  - Ensure all tests pass, ask the user if questions arise.

## Notes

- Tasks marked with `*` are optional and can be skipped for faster MVP
- Property tests use [fast-check](https://github.com/dubzzz/fast-check) and run in Node with jsdom or Vitest; each property runs a minimum of 100 iterations
- Pure functions (`Celebration.celebrate`, `Wish.submit`, `Clock.format`, `Theme.toggle`) are tested in isolation without DOM setup
- All implementation lives in a single `index.html` file — no build step, no npm, no framework
