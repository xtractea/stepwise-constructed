# Stepwise

**Turn any learning goal into tiny next steps.**

Stepwise is an offline-first, single-file web app built for
[ConstructEd 2026](https://constructed-2026.devpost.com/)
(App/Software Development; thematic fit: *Support and Empower* +
*Understand and Diagnose*).

## The problem

Most self-directed learning doesn't fail from lack of content — it fails
because the goal ("learn Spanish", "pass the exam") is too big to start,
and because what was learned last week is forgotten this week. Learners
stall, feel guilty, and quit, even though motivation was never the issue:
the *next step* was unclear, and review was never scheduled.

## What Stepwise does

- **Goal decomposition** — pick a template (Language, Programming, Exam
  prep) or enter any goal; Stepwise breaks it into 8 micro-steps sized for
  one 15–25 minute sitting, adjusted for your starting level (beginner /
  some knowledge / previously stuck — the "stuck" path starts with a kind
  restart step that names the blocker).
- **Spaced repetition** — after finishing a step you rate recall
  (Forgot / Shaky / Confident); a simplified SM-2 scheduler sets the next
  review date, with due/overdue highlighting.
- **Focus timer** — built-in 15/25-minute timer so a step and a sitting
  are the same thing.
- **Progress you can see** — steps done, reviews due, day streak, progress
  bar, and a 7-day completion chart (canvas, no libraries).
- **Your "why"** — you record why the goal matters; Stepwise shows it back
  on the plan page as a persistence aid.
- **Keyboard friendly** — `N` jumps to the next unfinished step; the timer
  supports `Space` (start/pause) and `R` (reset).
- **Private & offline** — no account, no server, no network calls. State
  lives in `localStorage` on your device only.

## Run it

Open `index.html` in any modern browser. That's it — no build step, no
dependencies. It also works from a `file://` URL, fully offline.

## Design choices

- **One file, zero dependencies** so it can be shared as a single
  attachment and used on low-end devices / poor connections — an equity
  choice, not just an engineering one.
- **Micro-steps over curricula**: each step is an action with a visible
  finish line, because completion feedback is what sustains persistence.
- **Recall rating instead of quizzes**: self-rating keeps the tool
  subject-agnostic while still driving a real spacing algorithm.

## Roadmap

- Import/export plans as JSON; shareable template packs for teachers.
- Gentle reminders (opt-in notifications) for due reviews.
- Optional AI-assisted decomposition of arbitrary goals into micro-steps,
  with human editing before saving.
- Accessibility audit with screen-reader users; multilingual UI.

## AI-use disclosure

AI assistants were used during development, as permitted by ConstructEd
2026 (disclosure encouraged). See the Devpost write-up for details.

## License

MIT — see [LICENSE](LICENSE).
