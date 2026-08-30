# Cadence — Daily Discipline

A private, local-first personal discipline and consistency tracker. No login, no backend, no cloud — everything lives in your browser's local storage.

## Running it

This is a plain static site (no build step required):

1. Serve the folder with any static file server, e.g.:
   ```
   npx serve .
   ```
   or
   ```
   python3 -m http.server 8080
   ```
2. Open the printed local URL in your browser.
3. On mobile, open it in Chrome and use "Add to Home screen" (Settings → Install in-app) to install it as a PWA.

Opening `index.html` directly via `file://` will work for the checklist itself, but the service worker (offline caching) and install prompt only activate when served over `http://` or `https://`.

## What's included

- `index.html` — the entire app (UI + logic), single file
- `manifest.json` — PWA manifest
- `sw.js` — service worker for offline app-shell caching
- `icon.svg`, `icon-192.png`, `icon-512.png` — app icons

## Features

- **Today** — daily checklist grouped into your own sections, weighted discipline score with a calm coaching line under it, manual walking distance/steps entry, an optional end-of-day note
- **Progress** — current & best streak, weekly bars, monthly calendar heatmap of past scores, tap any day for its snapshot
- **Lists** — nothing is preset: create, rename, reorder (↑/↓), enable/disable, or delete any section or task; each task can have a weight and an optional note
- **Settings** — your name for the greeting, light/dark theme, a muted accent colour picker (Bronze / Slate / Sage / Stone — no bright colours), browser-notification reminders (with an honest note on their limits when the tab isn't open), PWA install, JSON export/import, and a confirmed full data reset

## Design language

True soft neumorphism: every surface is the same base tone as the background, and depth comes only from dual light/dark shadows — raised for interactive elements, pressed-in for a completed or selected state. No borders, no gradients standing in for hardware buttons, no bright or saturated colours; the single accent colour (your choice of four muted tones) is used sparingly for state and emphasis only.

The checklist ships completely empty on first run — you build your own sections and tasks from the Lists tab. Nothing is fixed.

## Notes on the build

- Built as a single static HTML/CSS/JS file rather than a React/Vite/TypeScript project, so it runs anywhere with zero install step. If you'd rather have the React/TS/Vite/Tailwind version from your original spec (e.g. to extend it further), that's a straightforward follow-up — just ask.
- Data model matches the spec: `Sections → Tasks`, `DailyRecord` snapshots per date (editing today's list never rewrites past days), `Settings`. A `StorageService` module wraps all reads/writes so a future backend could replace `localStorage` without touching the UI layer.
- Reminders use the Notification API; true background/OS-level scheduling isn't something a browser can guarantee, so the Settings screen says so directly rather than pretending otherwise.
- Calendar heatmap and progress bars derive their color from the single accent variable via `color-mix()`, so switching accents in Settings restyles the whole app consistently.
