# Mental Math Trainer

A small browser app for timed mental-arithmetic drills, the kind of fast, accurate
arithmetic that trading and quant interviews test. It has no dependencies and no
build step, and it installs as an offline-capable app on a phone.

**Live:** https://trevorislam.github.io/mentalmath/

| Setup | Practice |
|---|---|
| ![Setup screen](docs/screenshot-config.png) | ![Practice screen](docs/screenshot-practice.png) |

## Features

- Multiplication, addition, subtraction, exact division, or a mixed mode that draws
  from all four. Choose the digit count of each operand (1 to 6) and the number of
  problems (1 to 200).
- Division problems are generated as divisor x quotient, so every answer is an integer.
  Subtraction never goes negative.
- Per-problem timing with `performance.now()`, plus skip and end-early controls.
- A session summary showing accuracy, average time and every problem with your answer.
- History of the last 200 sessions, stored in `localStorage` (it stays on your device).
- Optional text-to-speech through the Web Speech API, so you can practice by ear, the
  same as when a problem is given out loud. You can pick the voice.
- Installable PWA: a web manifest and a service worker that caches the app shell for
  offline use.

## Run locally

Any static file server works. The service worker needs `http://localhost` or HTTPS,
not `file://`.

```sh
python3 -m http.server 8000
# open http://localhost:8000/
```

## Files

| File | Purpose |
|---|---|
| `index.html` | Markup and styles for the three screens (setup, practice, summary) |
| `main.js` | Problem generation, timing, scoring, history, text-to-speech |
| `sw.js` | Service worker: caches the app shell, serves from cache when offline |
| `manifest.webmanifest`, `icons/` | PWA metadata and home-screen icons |

All URLs are relative, so the app works both at a domain root and under the
`/mentalmath/` path on GitHub Pages.

## Ideas for later

- A chart of accuracy and speed over time, built from the saved history.
- Decimals, percentages and fractions.
- Adaptive difficulty that moves toward the problem types you are slowest on.
