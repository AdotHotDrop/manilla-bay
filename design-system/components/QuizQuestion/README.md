A multiple-choice question with stacked answers.

Supply the question, two or more answers, and one sentence explaining the right one. Set `is-right` or `is-wrong` on the chosen answer.

**Do**
- Set `aria-live="polite"` on the answer note.
- Always write “Correct.” or “Not quite.” under the answers.
- Mix the order of the answers.

**Don't**
- Don't reveal the right answer after a miss.

**Markup:** copy it from `components/QuizQuestion/preview.html`. Styles are in `components/bundle.css`; put `class="asc"` on the page body.
