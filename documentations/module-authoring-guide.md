# Module Authoring Guide

**Audience:** an LLM (or a human) generating a multiple-choice **module** file for the Term Check
medical quiz at [`modules.html`](../modules.html).

**Your job:** output **one JSON file** that contains a list of multiple-choice question objects.
The app (`modules.js`) reads that file and renders the quiz. Follow this spec exactly — anything
that doesn't match is silently skipped, and a whole file that isn't valid JSON won't load at all.

---

## 0. The single most important rule: output format

- Output **pure JSON only**. No prose before or after. **No ` ```json ` code fences.** No comments
  (JSON does not allow `//` or `/* */`). No trailing commas.
- The file is UTF-8. Arabic text is expected and fully supported.
- One file = **one module** = one quiz.

---

## 1. Language policy (critical for this project)

This quiz is for **Arabic-speaking medical-English learners**. Therefore:

| Field | Language |
|---|---|
| `prompt` | **English only** — this is the question being tested. |
| `options` | **English only** — these are the answers being tested. |
| `hint` | **Mainly Arabic**, using English only when necessary. |
| `feedback.correct` | **Mainly Arabic**, using English only when necessary. |
| `feedback.incorrect` | **Mainly Arabic**, using English only when necessary. |

"English only when necessary" means: keep the explanation in Arabic, and switch to English **only**
for (a) the target English medical term itself, and (b) unavoidable labels. For example, refer to
the word as `auscultation` (English) but explain what it means **in Arabic** (`تعني «التسمّع بالسمّاعة»`).

> Rule of thumb: a learner who reads only the Arabic parts of your feedback should still fully
> understand why the answer is right and why the others are wrong.

---

## 2. File shape

```json
{
  "schemaVersion": 1,
  "id": "med-unit4-diagnostics",
  "title": "Unit 4 — Diagnostics",
  "description": "اختيار المصطلح الطبي الصحيح في سياق التشخيص.",
  "shuffleQuestions": true,
  "shuffleOptions": true,
  "questions": [
    {
      "id": "q1",
      "prompt": "Which test records the electrical activity of the heart?",
      "options": ["ECG", "urinalysis", "biopsy", "x-ray"],
      "answerIndex": 0,
      "hint": "ECG = تخطيط كهربية القلب — يسجّل النشاط الكهربائي للقلب.",
      "feedback": {
        "correct": "أحسنت ✓ ECG هو «تخطيط كهربية القلب».",
        "incorrect": "الإجابة الصحيحة ECG (تخطيط كهربية القلب). أمّا urinalysis فهي «تحليل البول»، و biopsy «خَزعة»، و x-ray «أشعة سينية»."
      }
    }
  ]
}
```

---

## 3. Field-by-field reference

### Module-level fields

| Field | Required | Type | Notes |
|---|---|---|---|
| `schemaVersion` | ✅ | integer | Always `1`. |
| `id` | ✅ | string | **Unique** kebab-case identifier (e.g. `med-unit4-diagnostics`). It namespaces the learner's saved progress — **never reuse an id** across different files. |
| `title` | ✅ | string | Short display name shown in the module list. |
| `description` | ⬜ | string | One line under the title. |
| `shuffleQuestions` | ⬜ | boolean | Default `true`. Set `false` only for decks that must stay in order. |
| `shuffleOptions` | ⬜ | boolean | Default `true`. **Set `false`** for any module whose questions use "All of the above", "Both A and B", or otherwise depend on option order. |
| `questions` | ✅ | array | One or more question objects. No upper limit. |

### Question-level fields

| Field | Required | Type | Notes |
|---|---|---|---|
| `id` | ✅ | string | **Stable, unique within the file** (e.g. `q1`, `q2`). The review pile references questions by this id — changing or removing an id drops that saved entry. |
| `prompt` | ✅ | string | The question, **in English**. Non-empty. Rendered as plain text (write real quotes; they are safe). |
| `options` | ✅ | array of strings | **At least 2** options (4 is typical). **English.** |
| `answerIndex` | ✅ | integer | **0-based** index into `options`. `0` = first option. Must be within range. |
| `hint` | ⬜ | string **or** array of strings | Shown when the learner presses **Hint** *before* answering. Mainly Arabic. Use an **array** for multiple bullet lines; a **string** for one line. |
| `feedback` | ✅ | object | Contains `correct` and `incorrect` (below). |
| `feedback.correct` | ⬜ | string | Shown on a right answer. If omitted, the app shows a plain "Correct!". Prefer to provide it (mainly Arabic). |
| `feedback.incorrect` | ✅ | string | The **universal** explanation shown for **any** wrong answer. Not per-option: write one explanation that (1) states the correct word + its Arabic meaning, and (2) briefly says why the others don't fit. Mainly Arabic. |

---

## 4. `answerIndex` — the #1 source of mistakes

`answerIndex` is **0-based**. If the correct answer is the **first** option, `answerIndex` is `0`
(not `1`). Double-check every question: `options[answerIndex]` must be the correct word.

---

## 5. What the app enforces (so you don't waste questions)

`modules.js` validates each question on load and **silently skips** any that fail:

- `prompt` is a non-empty string.
- `options` is an array of **≥ 2** non-empty strings.
- `answerIndex` is an integer **in range** `0 … options.length - 1`.
- `feedback.incorrect` is a non-empty string.

A question missing `feedback.correct` is **kept** (falls back to "Correct!"). A module with
**zero** valid questions won't open.

---

## 6. After you produce the file (registration step)

GitHub Pages cannot list a directory, so the app finds modules through a registry. The webmaster must:

1. Save the JSON as `modules/<name>.json` (e.g. `modules/unit4.json`).
2. Add one entry to [`modules/manifest.json`](../modules/manifest.json):
   ```json
   {
     "id": "med-unit4-diagnostics",
     "file": "unit4.json",
     "title": "Unit 4 — Diagnostics",
     "description": "اختيار المصطلح الطبي الصحيح في سياق التشخيص.",
     "count": 12
   }
   ```
   The manifest `id` **must match** the `id` inside the module file. `count` is display-only.
3. Commit and push. The GitHub Actions deploy rebuilds Pages and the module appears in the list.

---

## 7. Final checklist before returning a module

- [ ] Output is **pure JSON**, no fences, no comments, no trailing commas.
- [ ] `schemaVersion` is `1`; `id` is unique kebab-case; `title` present.
- [ ] Every question has a unique `id`.
- [ ] `prompt` and `options` are **English**; `options` has ≥ 2 entries.
- [ ] `answerIndex` is **0-based** and `options[answerIndex]` is truly the correct answer.
- [ ] `feedback.incorrect` is present on **every** question and is **mainly Arabic**.
- [ ] `hint` and `feedback.correct` (where used) are **mainly Arabic**, English only for the
      target medical term.
- [ ] If any question depends on option order, set `"shuffleOptions": false` at module level.
