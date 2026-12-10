# TracePace

A simracing fuel & strategy calculator. Works as a PWA — install it to your home screen for quick access during race prep.

## Features

- **Sprint & Endurance modes** — single-stint fuel or full pit strategy
- **Timed or fixed-lap races** — enter duration (h:mm) or lap count
- **+1 lap after timer** — timed races round up, which already includes the lap the leader finishes after the timer. If the clock hits zero exactly on the line, that base also includes the lap they start at that moment (ceil alone would stop one short). The switch, on by default, adds one full extra lap after that finish. Fixed-lap races hide it. Endurance folds the extra lap into the pit-stop iteration
- **Pit stop time loss** — endurance timed races account for time spent in the pits when estimating lap count (laps ↔ stops solved iteratively)
- **Fuel per stop** — endurance results show the fuel to add at each stop (the next stint). A shorter last stint is listed separately, and the summary matches the stint bar
- **Litres or gallons** — unit toggle; values convert in place and the preference is remembered
- **Safety margin** — adds extra laps of fuel for formation lap, safety car, or early pit
- **Tank warning in Sprint** — optionally enter tank capacity to be warned when the fuel needed won't fit
- **Stint breakdown** — visual bar showing fuel per stint and minimum pit stops
- **Car / Track / Game selector** — searchable dropdowns with a built-in list, plus add your own (deletions persist)
- **Save combos** — saves your inputs and results per car/track/game combo, auto-fills when you pick that combo again
- **Copy summary** — one tap copies a plain-text strategy summary for pasting into Discord
- **Export / Import** — back up and restore saved combos and custom lists as JSON
- **Fully offline** — self-hosted fonts, no third-party requests; the service worker fetches app updates when online
- **Light and dark** — follows the phone. One orange accent, readable at a glance

## Usage

Serve the folder with any static web server:

```
npx serve .
```

Opening `index.html` directly from disk also works (the service worker and PWA install require HTTP).

No build step, no dependencies.

## Files

```
index.html            — app (single file)
manifest.json         — PWA manifest
sw.js                 — service worker (offline support, network-first app shell)
data/cars-tracks.json — default car and track lists
fonts/                — self-hosted DM Sans + DM Mono (woff2)
favicon/              — icons for browser tabs and home screen
icons/                — PWA icons
V1/                   — backup of the original release
```

## PWA Install

Visit the hosted URL in Chrome or Safari and use **Add to Home Screen** to install as a standalone app.

## Releasing updates

The service worker serves `index.html` network-first, so app changes reach installed users on their next online launch. When adding or renaming static assets (fonts, icons, data), also bump the `CACHE` version in `sw.js`.
