# Math and study tools

Status: planned for Phase 10, with one part (quick math) in Phase 7. Early work on the math parser and grapher curves has started. No release exists yet, so none of this works in a download today. See [Roadmap and status](Roadmap-and-Status).

## Math

| Feature | What it does | Phase |
|---|---|---|
| Quick math | Type an expression such as `2.5*9.81=` and press Space to add the result. One Ctrl+Z removes it. | 7 |
| Math blocks | LaTeX equations as blocks, or inline in a line of text | 10 |
| Equation editing | Edit equations with a pen or a keyboard | 10 |
| Function grapher | A Desmos-style graph with zoom and pan that exports as vector graphics | 10 |
| Variables and units | Write `rent = 1,200`, then `rent * 12 =`, and the result updates. Units work too, as in `5 mi in km =`. | 10 |
| Math that screen readers speak | Equations carry MathML behind them, so screen readers can read them aloud, show them in braille, and step through them term by term. Copy them as MathML or LaTeX. | 10 |
| Handwritten math | Handwriting becomes editable equations: fractions, roots, integrals, matrices, and Greek letters | 5 and 12 |

The grapher, Quick math, and smart tables use the same calculation engine, so results match everywhere. The goal is that math looks the same on screen and in a PDF.

## Study tools

| Feature | What it does | Phase |
|---|---|---|
| Flashcards and quizzes | Blocks that you can place in any page | 10 |
| Card types | Question and answer, fill-in-the-blank, multiple choice, and image occlusion, which hides part of a diagram | 10 |
| Make cards from notes | Build cards by hand, or generate them from a page, a section, or a transcript | 10 |
| Inline flashcards | Type a question, `::`, and an answer on one line to make a card. Double braces hide words as a blank. | 10 |
| Spaced repetition | A schedule shows which cards are due. Decks export to Anki and CSV. | 10 |
| Exam dates for decks | Set a date, and the plan spreads new and due cards so you see them all in time. There are no streaks or scores. | 10 |
| Deck import | Bring in Anki packages, CSV, and text files, with a report of what was skipped | 10 |
| Study tape | Draw tape over ink, text, or an image to hide it, then tap to reveal it. Tape hides content on screen only, and isn't a lock. | 10 |

Generating cards from your notes uses [on-device intelligence](On-Device-Intelligence), which stays off until you turn it on.

## Related pages

- [Productivity and study tools](Productivity-and-Study-Tools) for timers, the calculator, and the upcoming list.
- [Tables and charts](Tables-and-Charts) for the formula engine.
- [Page views, printing, and PDF](Page-Views-Printing-and-PDF) for printing study tape as blanks with an answer key.
