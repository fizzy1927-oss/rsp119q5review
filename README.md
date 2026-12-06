# RSP-119 Quiz 5 Review

A study app for RSP-119 Quiz 5 (airway management): BVMs and basic airways, trachs, ET tubes, suctioning, intubation, airway troubleshooting, post-extubation care and bronchoscopy.

The whole app is one file, `index.html`, so there's nothing to install and no build step.

## What's inside

| Section | What it does |
|---|---|
| **Home** | Must-know numbers, your own missed questions, and the places where the course materials disagree |
| **Study Guide** | The review sheet organized by topic, with a "Quiz me" button on each topic |
| **Flashcards** | Jeopardy clues plus extra key-fact cards. Flip, mark "Got it", and hide the cards you already know |
| **Practice Quiz** | 60 questions (the 20 real Quiz 5 questions + 40 written from the review sheet and Jeopardy board). Choices shuffle each time, every answer has an explanation, and you can retry just your misses |
| **Jeopardy** | The class review board with scoring |

Progress (missed questions, known cards, Jeopardy score) is saved in each person's own browser, so everyone who opens the link gets their own private progress.

**Keyboard shortcuts:** Quiz: `1`–`4` or `A`–`D` to answer, `Enter` for the next question. Flashcards: `Space` to flip, `←` `→` to move, `K` = got it, `L` = still learning. Jeopardy: `Space` to reveal, `Y` / `N` to score, `Esc` to close.

## Put it on GitHub Pages

1. Create a new repository on GitHub (for example `rsp119-quiz5-review`).
2. Click **Add file → Upload files**, drag in `index.html` (and this `README.md` if you want it), then click **Commit changes**.
3. Go to **Settings → Pages**. Under *Build and deployment*, set **Source: Deploy from a branch**, **Branch: `main`**, folder **`/ (root)`**, and click **Save**.
4. After a minute your site is live at `https://<your-username>.github.io/rsp119-quiz5-review/`.

To try it on your own computer, just double-click `index.html`.

## Adding or fixing questions

All the content is near the top of **`index.html`**, in the first `<script>` block. Search the file for `window.QUESTIONS` to find the questions.

```js
{ id: "g41", source: "guide", topic: "suction",
  q: "Your question here?",
  options: ["Correct answer FIRST", "Wrong 1", "Wrong 2", "Wrong 3"],
  why: "Short explanation shown after answering." }
```

- Put the **correct answer first**; the app shuffles the choices.
- `topic` is one of: `airways`, `trach`, `ett`, `suction`, `intubation`, `trouble`, `extubation`, `bronch`.
- `source` is `quiz` (real quiz question), `guide` (review sheet) or `board` (Jeopardy board).
- Give every question a unique `id`.

## Project structure

```
index.html   the whole app: page, styles, study content and app logic
README.md    this file
```

---

*A study aid built from the course review sheet, Quiz 5 and the class Jeopardy board. Your instructor and textbook come first.*
