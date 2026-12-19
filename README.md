# Ang Pasalubong Para Kay Belay — Interactive Digital Flipbook

An interactive Filipino digital storybook built with **Vite**, **PageFlip (`page-flip`)**, and vanilla JavaScript/CSS — featuring animated scene clips, WebP illustrations, per-page audio narration, zoom/font/line-spacing controls, keyboard navigation, and a guided onboarding tour.

## Live Demo

- Deployed app: https://flipbooknibelay.vercel.app/

## Features

- **Realistic 2-page spread & mobile portrait reading** via `page-flip` with dynamic stack-edge shadows
- **Lazy-loaded animated scenes** (`data-src` + `preload="none"`) that load nearby spreads (`current - 2` to `+ 3`) and release distant decoders to keep memory and initial load fast
- **Synchronized narration** (continuous auto-advance or individual per-page speaker trigger)
- **Reader customization** (zoom, text size, line spacing, page jump slider, keyboard arrows / Home / End)

## Performance Optimization (`perf/debloat-assets`)

| Asset / Metric | Before | After | Reduction |
|---|---:|---:|---:|
| Total repo content (excl. `.git`) | 524.86 MB | **21.86 MB** | **-95.8%** |
| Videos (`public/videos/`) | 121.64 MB (41 files) | **10.50 MB** (39 files) | H.264 640px, 24 fps, CRF 28, `-an`, `+faststart` |
| Images (`public/images/`) | 122.7 MB (56 files, 43 unused) | **2.04 MB** (13 WebP files) | Unused PNGs removed; converted to WebP q82 |
| Narration (`public/audio/`) | 24.36 MB (43 stereo MP3s) | **9.16 MB** (43 mono MP3s) | Mono 24 kHz, 48 kbps speech |
| Duplicate raw source folders | ~249.6 MB | **Removed** | Kept only runtime assets under `public/` |
| Initial `<video>` eager downloads | 38 videos on load | **0** (loads active spread only) | Instant book open |

## Tech Stack

- Vite 6
- `page-flip` 2.0
- Vanilla JavaScript & CSS
- Vercel Analytics

## Local Development

```bash
npm install
npm run dev
```

To build for production:

```bash
npm run build
npm run preview
```

## Story Authors

Erica Joy Pascua · Gellie A. Alberto · Sandara Ponce · Janina Susane Membrado · Kemverly Derige
