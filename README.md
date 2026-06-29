# Term Check — Medical Vocabulary Quiz

A small static web app for self-testing the **114 Career Path Medical** midterm vocabulary
(B2 Units 9–15, B3 Units 1–4). It shows an English medical term and four Arabic options;
words you miss are saved to a **review pile** (in `localStorage`) so you can retest just the
weak ones later. Built with plain HTML, CSS, and JavaScript — no build step, no dependencies.

## Files
- `index.html` — markup and page structure
- `styles.css` — all styling
- `data.js` — the 116-term deck (English term + Arabic meaning)
- `app.js` — quiz engine, scoring, and the review-pile logic
- `.nojekyll` — tells GitHub Pages to serve the files as-is

## Run it locally
Just open `index.html` in a browser. (Everything is client-side; no server needed.)

## Publish on GitHub Pages
1. Create a new repository on GitHub, e.g. `medical-vocab-quiz`.
2. Upload these files to the repo root (drag-and-drop in the GitHub web UI, or push with git):
   ```bash
   git init
   git add .
   git commit -m "Term Check medical vocab quiz"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/medical-vocab-quiz.git
   git push -u origin main
   ```
3. In the repo, go to **Settings → Pages**.
4. Under **Build and deployment → Source**, choose **Deploy from a branch**.
5. Set **Branch** to `main` and folder to `/ (root)`, then **Save**.
6. Wait ~1 minute. Your site goes live at:
   `https://YOUR-USERNAME.github.io/medical-vocab-quiz/`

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
