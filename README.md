# FluentPath AI — installable English learning PWA

Learn English your way, at your level, with your personal AI tutor.

## What it is

- Adaptive CEFR placement test (A1–C2) across grammar, vocabulary, reading, listening and writing
- British / American accent selection
- Personalized dashboard, XP, streaks and missions, A1 → C2 learning path
- Six modules: vocabulary (spaced repetition), grammar, listening, speaking, reading, writing
- On-device tutor: free, no API keys, nothing leaves the phone
- Progress is saved on the device (browser storage) — closing and reopening returns to the dashboard

Placement results are estimates, not official certified exam results.

## Run it

Open `index.html` in any modern browser, or host this folder with any static host.
On GitHub Pages: Settings → Pages → Deploy from a branch → `main` / root.
Then open the Pages link on iPhone or Android and use **Add to Home Screen** to install it like an app.

## Files

- `index.html` — the whole app (single file)
- `manifest.json` — PWA manifest
- `sw.js` — service worker caching the app shell for offline use
- `icon.svg` — app icon
