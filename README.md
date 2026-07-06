# Term Check — Medical Vocabulary Quiz

A small static web app for self-testing the **114 Career Path Medical** midterm vocabulary
(B2 Units 9–15, B3 Units 1–4). It shows an English medical term and four Arabic options;
words you miss are saved to a **review pile** (in `localStorage`) so you can retest just the
weak ones later. Built with plain HTML, CSS, and JavaScript — no build step, no dependencies.

**Live site:** https://redrezo11.github.io/medical-vocab-quiz/

## Files
- `index.html` — markup and page structure (English→Arabic quiz + QR modal)
- `styles.css` — all styling (shared by both pages)
- `data.js` — the term deck (English term + Arabic meaning)
- `app.js` — quiz engine, scoring, review-pile logic, and the QR modal
- `modules.html` / `modules.js` — the English **multiple-choice modules** page
- `modules/` — module registry (`manifest.json`) + one JSON file per module
- `qr-home.svg` — pre-generated QR code linking to the live site (shown in the QR modal)
- `.github/workflows/deploy.yml` — GitHub Actions workflow that deploys the site to Pages
- `.nojekyll` — tells GitHub Pages to serve the files as-is

## Features
- **English→Arabic quiz** (`index.html`): read a medical term, pick its Arabic meaning; misses are saved to a review pile.
- **Multiple-choice modules** (`modules.html`): registry-driven MC quizzes with bilingual (Arabic + English) hints and per-question feedback. Each module keeps its own review pile. Add modules by dropping a JSON file in `modules/` and registering it in `modules/manifest.json` — see [`documentations/module-authoring-guide.md`](documentations/module-authoring-guide.md).
- **QR code**: the “Show QR code” button opens a modal with a static QR (`qr-home.svg`) that points at the live site — no runtime third-party calls, works offline.

> **Note:** the modules page uses `fetch()`, which browsers block on `file://`. To try it locally, run a static server (`python -m http.server`) instead of double-clicking `modules.html`. The English→Arabic quiz still works offline.

## Run it locally
Just open `index.html` in a browser. (Everything is client-side; no server needed.)

## Publish on GitHub Pages (GitHub Actions)
This repo deploys via a **GitHub Actions** workflow (`.github/workflows/deploy.yml`) rather than
the legacy “Deploy from a branch” builder — it gives build logs and handles rapid pushes cleanly.

To make everyday updates, just push to `main`:
```bash
git add .
git commit -m "Update quiz"
git push
```
The workflow rebuilds and redeploys automatically; the live site is
`https://redrezo11.github.io/medical-vocab-quiz/` (~1 minute after the run finishes).

**One-time setup** (already done for this repo): point Pages at Actions —
```bash
gh api -X PUT repos/redrezo11/medical-vocab-quiz/pages -f build_type=workflow
```
Then in **Settings → Pages**, **Source** should read **GitHub Actions**.

> After a deploy, GitHub Pages caches assets for ~10 minutes. If a change doesn’t show up, hard-refresh (Ctrl/Cmd+F5) before assuming the deploy failed.

## Editing the vocabulary
Open `data.js` and edit the list. Each card is one object:
```js
{ t: "asthma", a: "الرَّبْو" }
```
`t` is the English term shown on the card; `a` is the Arabic answer. Add, remove, or edit
freely — the quiz, the multiple-choice distractors, and the counts all update automatically.

## How the review pile works
- A **wrong** answer adds that term to the review pile.
- A **correct** answer removes it.
- **Review misses** runs a round drawn only from the pile.

Progress is stored in the visitor's own browser via `localStorage`, so each student keeps
their own review pile. It is **per-browser and per-device** — it does not sync between
devices and clearing browser data will reset it. (For shared cross-device progress you'd
need a backend, which is out of scope for a static Pages site.)

## Notes
- Web fonts (Inter, Tajawal, JetBrains Mono) load from Google Fonts with system fallbacks,
  so the app still works if those are blocked.
- No data leaves the browser; there is no tracking or analytics.
